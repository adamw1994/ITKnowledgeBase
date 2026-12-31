---
tags:
  - architektura
  - eda
  - mikroserwisy
  - messaging
  - bazy-danych
  - dotnet
  - system-design
  - rekrutacja
source: "JavaSenior - Outbox Pattern"
url: "http://www.youtube.com/watch?v=oZ85jpvYbzM"
created: 2026-12-03
aliases:
  - Change Data Capture (CDC)
---

> **TL;DR:** **Transactional Outbox Pattern** rozwiązuje **Dual Write Problem** (problem podwójnego zapisu) – sytuację, w której serwis zapisuje dane do bazy, ale nie udaje mu się wysłać zdarzenia na [[Message Broker]]. Zamiast wysyłać wiadomość bezpośrednio po sieci w trakcie obsługi żądania, zapisujemy ją w dedykowanej tabeli `OutboxMessages` **w ramach tej samej lokalnej transakcji bazodanowej (ACID)** co encję biznesową, a niezależny proces w tle wypycha ją na broker.

---

## 1. Jaki problem rozwiązuje Outbox? (Dual Write Problem)

W architekturze rozproszonej każda akcja biznesowa (np. złożenie zamówienia w `OrderService`) wymaga wykonania dwóch operacji na dwóch różnych, niezależnych systemach infrastrukturalnych:
1. Zapisu stanu w lokalnej bazie danych (`INSERT INTO Orders...`).
2. Publikacji zdarzenia na broker wiadomości (`Publish(OrderCreated)` na Kafkę, RabbitMQ lub Azure Service Bus).

Ponieważ baza danych i broker wiadomości to dwa osobne byty, nie możemy objąć ich jedną wspólną transakcją (rozproszone transakcje 2PC nie skalują się i blokują zasoby). Prowadzi to do dwóch scenariuszy awarii:

* **Scenariusz A (Najpierw wysyłka eventu, potem zapis do bazy):**
  Wysyłasz zdarzenie `OrderCreated`, po czym baza danych odrzuca zapis zamówienia (np. błąd połączenia, naruszenie klucza lub walidacji). Efekt: `PaymentService` pobiera pieniądze od klienta za zamówienie, które **nie istnieje** w systemie. *(Błąd krytyczny – łamie definicję eventu jako niepodważalnego faktu z przeszłości).*
* **Scenariusz B (Najpierw zapis do bazy, potem wysyłka eventu):**
  Zapisujesz zamówienie ze statusem `Pending`, ale w milisekundzie przed wysłaniem wiadomości broker jest niedostępny albo kontener aplikacji zostaje zrestartowany (np. podczas deploymentu). Efekt: zamówienie wisi wiecznie w statusie `Pending`, nikt za nie nie zapłaci i nikt go nie zrealizuje (**cicha utrata spójności danych**).

---

## 2. Jak działa Transactional Outbox?

Zamiast komunikować się z brokerem wiadomości bezpośrednio w trakcie obsługi żądania HTTP, traktujemy bazę danych jako tymczasowy, niezawodny bufor wysyłki.

### Przepływ krok po kroku:
1. **Atomowy zapis (1 lokalna transakcja ACID):** `OrderService` otwiera transakcję w swojej bazie danych i w jednym kroku wykonuje dwa zapisy:
   * zapisuje encję biznesową do tabeli `Orders`,
   * zapisuje zserializowany payload zdarzenia (`OrderCreated`) wraz z metadanymi (`MessageId`, `Type`, `OccurredAt`) do tabeli `OutboxMessages`.
   * *Gwarancja:* Albo zapiszą się oba rekordy, albo żaden (`ROLLBACK`). Nie ma ryzyka stanu pośredniego.
2. **Asynchroniczne wypychanie (Message Relay / Publisher):** Niezależny proces w tle odczytuje nieprzetworzone rekordy z tabeli `OutboxMessages` i publikuje je na [[Message Broker]].
3. **Potwierdzenie wysyłki:** Po otrzymaniu technicznego potwierdzenia (*ACK*) od brokera, proces oznacza rekord w tabeli `OutboxMessages` jako wysłany (ustawia `ProcessedAt`) lub go usuwa.

> [!warning] Konsekwencja: Gwarancja At-Least-Once i wymóg Idempotentności
> Co się stanie, jeśli *Publisher* wyśle wiadomość na broker, ale aplikacja padnie tuż przed oznaczeniem rekordu w bazie jako `ProcessedAt`? Po restarcie proces ponownie odczyta ten sam wiersz i wyśle **duplikat eventu**.
> Dlatego Outbox gwarantuje dostarczenie **At-Least-Once** (co najmniej raz, nigdy zero), ale bezwzględnie wymaga, aby każdy konsument implementował wzorzec **[[Idempotency]]** (najczęściej poprzez bliźniaczy **Inbox Pattern**).

---

## 3. Dwa sposoby wypychania wiadomości z Outboxa

Sam wzorzec Outbox nie narzuca, w jaki sposób dane mają trafić z tabeli na broker. Na produkcji stosuje się dwa podejścia:

### A. Polling Publisher (Cykliczne odpytywanie z poziomu aplikacji)
* **Mechanizm:** Wewnątrz aplikacji działa proces w tle (w .NET: `BackgroundService` / `IHostedService` lub biblioteka **Quartz.NET** / **Hangfire**), który co określony interwał (np. 200–500 ms) wykonuje zapytanie `SELECT TOP 50 * FROM OutboxMessages WHERE ProcessedAt IS NULL ORDER BY OccurredAt` i wypycha wiadomości na broker.
* **Plusy:** Proste wdrożenie bez dodatkowej infrastruktury zewnętrznej (wbudowane np. bezpośrednio w bibliotekę **MassTransit** w .NET).
* **Minusy:** Dodatkowe obciążenie bazy ciągłym odpytywaniem (*polling*) oraz niewielkie opóźnienie równe interwałowi pętli.

### B. Transaction Log Tailing / [[Change Data Capture (CDC)]] (np. Debezium)
* **Mechanizm:** Zewnętrzne narzędzie CDC (np. **Debezium** działające na Kafka Connect) podpina się bezpośrednio pod **log transakcyjny bazy danych** (WAL w PostgreSQL, Transaction Log w MS SQL Server). Gdy tylko w tabeli `OutboxMessages` pojawi się nowy zatwierdzony wpis, CDC w czasie rzeczywistym zamienia go na zdarzenie i publikuje na broker.
* **Plusy:** Prawie zerowe opóźnienie (*near real-time*), brak dodatkowych zapytań `SELECT` obciążających bazę, brak konieczności pisania własnego kodu publishera.
* **Minusy:** Większa złożoność infrastrukturalna (konieczność utrzymania klastra Kafka Connect / Debezium).

---

## 4. Outbox w bazach nierelacyjnych (NoSQL)

W bazach dokumentowych (np. MongoDB, Azure Cosmos DB) nie zawsze dysponujemy wielotabelowymi transakcjami ACID o wysokiej wydajności.
* **Rozwiązanie (Embedding / Dokument zagnieżdżony):** Zamiast tworzyć dwie osobne kolekcje (`Orders` i `Outbox`), wykorzystujemy fakt, że operacja zapisu na **pojedynczym dokumencie w bazie NoSQL jest zawsze atomowa**.
* Zapisujemy tablicę zdarzeń bezpośrednio wewnątrz dokumentu zamówienia:

```json
{
  "orderId": "ord-991",
  "status": "Pending",
  "totalAmount": 149.99,
  "outboxEvents": [
    {
      "eventId": "evt-551",
      "type": "OrderCreated",
      "published": false
    }
  ]
}
```

* Proces w tle (lub w Cosmos DB wbudowany mechanizm **Change Feed**) odczytuje nieopublikowane zdarzenia z pola `outboxEvents`, wypycha je na broker, a następnie ustawia `"published": true` (lub usuwa element z tablicy).

---

## 5. Praktyczny przykład w .NET (EF Core)

Tak wygląda produkcyjny szkielet zapisu w C# przy użyciu `DbContext` w Entity Framework Core:

```csharp
// 1. Encja OutboxMessage zapisywana w tej samej bazie co agregat Order
public sealed class OutboxMessage
{
    public Guid Id { get; init; }
    public string Type { get; init; } = string.Empty;      // np. nazwa typu eventu
    public string Content { get; init; } = string.Empty;   // zserializowany payload JSON
    public DateTime OccurredOnUtc { get; init; }
    public DateTime? ProcessedOnUtc { get; set; }
    public string? Error { get; set; }
}

// 2. Zapis biznesowy i zapis do Outboxa w jednej transakcji (SaveChangesAsync)
public async Task PlaceOrderAsync(Order order, CancellationToken ct)
{
    _dbContext.Orders.Add(order);

    var integrationEvent = new OrderCreatedIntegrationEvent(order.Id, order.CustomerId);
    var outboxMessage = new OutboxMessage
    {
        Id = Guid.NewGuid(),
        Type = integrationEvent.GetType().Name,
        Content = JsonSerializer.Serialize(integrationEvent),
        OccurredOnUtc = DateTime.UtcNow
    };

    _dbContext.OutboxMessages.Add(outboxMessage);

    // EF Core automatycznie owija wszystkie zmiany w pojedynczą transakcję SQL!
    await _dbContext.SaveChangesAsync(ct);
}
```

### Gotowe biblioteki produkcyjne w ekosystemie .NET
Na produkcji nie pisze się tego mechanizmu od zera:
* **MassTransit:** Posiada wbudowany *Transactional Outbox* oraz *Inbox* dla EF Core i MongoDB (konfiguruje się go kilkoma linijkami w `AddMassTransit(...)` poprzez `x.AddEntityFrameworkOutbox<AppDbContext>(...)`).
* **Wolverine / NServiceBus:** Również posiadają natywne, bardzo wydajne wsparcie dla wzorca Outbox/Inbox.

---

## 6. Uzupełnienie Seniorskie: Pułapki Produkcyjne

### A. Inbox Pattern (Druga połówka Outboxa)
Outbox zabezpiecza **producenta** przed zgubieniem wiadomości. **Inbox Pattern** zabezpiecza **konsumenta** przed przetworzeniem duplikatu (gdy Outbox wyśle tę samą wiadomość dwa razy):
1. Konsument odbiera event z `MessageId = X`.
2. W jednej lokalnej transakcji bazodanowej wykonuje zmianę biznesową u siebie **oraz** próbuje wstawić `MessageId = X` do tabeli `InboxMessages` (gdzie `MessageId` jest kluczem głównym / posiada unikalny indeks).
3. Jeśli `MessageId = X` już istnieje w tabeli `InboxMessages`, baza rzuca naruszenie unikalności – transakcja jest przerywana, a konsument bezpiecznie ignoruje duplikat.

### B. Kolejność wiadomości (FIFO) i Retencja tabeli Outbox
* **Zachowanie kolejności:** Przy odpytywaniu tabeli `OutboxMessages` zawsze sortuj po czasie utworzenia (`ORDER BY OccurredOnUtc ASC`) lub sekwencyjnym kluczu rosnącym (`BIGINT IDENTITY`), aby zdarzenie `OrderCancelled` nie wyszło przed `OrderCreated`.
* **Sprzątanie (Purge Job):** Tabela `OutboxMessages` przy dużym ruchu puchnie błyskawicznie, degradując wydajność indeksów. Zamiast robić kosztowny `DELETE` po każdej wysłanej wiadomości, oznaczaj tylko kolumnę `ProcessedOnUtc`, a cykliczny job (np. raz w nocy lub co godzinę) usuwa przetworzone rekordy starsze niż np. 24–72 godziny.

---

## 7. Słowniczek skrótów
* **ACID** (*Atomicity, Consistency, Isolation, Durability*) – zestaw właściwości gwarantujących niezawodne przetwarzanie transakcji w relacyjnych bazach danych (wszystko albo nic).
* **ACK** (*Acknowledgement*) – techniczne potwierdzenie wysłane przez broker lub konsumenta, że wiadomość została bezpiecznie odebrana i zapisana.
* **CDC** (*Change Data Capture*) – technika przechwytywania zmian bezpośrednio z logu transakcyjnego bazy danych (np. przez narzędzie **Debezium**).
* **FIFO** (*First-In, First-Out*) – kolejność przetwarzania „pierwsze weszło, pierwsze wyszło”.
* **WAL** (*Write-Ahead Logging*) – log transakcyjny w PostgreSQL (odpowiednik *Transaction Log* w MS SQL Server), do którego baza zapisuje każdą operację przed zmianą właściwych tabel.

---

## 8. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* **Gdy pytają o spójność danych w mikroserwisach:**
  > *„Unikamy problemu podwójnego zapisu (Dual Write) dzięki wzorcowi Transactional Outbox. Zamiast publikować zdarzenie bezpośrednio na broker w trakcie transakcji HTTP, zapisujemy stan encji oraz zserializowany event w jednej lokalnej transakcji ACID, a osobny proces w tle lub mechanizm CDC wypycha go asynchronicznie dalej.”*
* **Gdy pytają o niezawodność i duplikaty wiadomości:**
  > *„Ponieważ Outbox w połączeniu z brokerem daje gwarancję dostarczenia At-Least-Once, po stronie konsumentów wymuszamy idempotentność – zazwyczaj poprzez wzorzec Inbox, w którym zapisujemy identyfikatory przetworzonych wiadomości w ramach tej samej transakcji co logikę biznesową.”*
* **Gdy pytają o technologię w .NET:**
  > *„W ekosystemie .NET nie trzeba pisać Outboxa od zera – korzystamy z gotowej implementacji w MassTransit zintegrowanej z EF Core, co od razu daje nam obsługę ponowień, kolejkowanie i sprzątanie przetworzonych wpisów.”*

---
---

## Implementacja od zera w .NET (Dapper + PostgreSQL + MassTransit)
*Źródło: [Milan Jovanović – Implementing the Transactional Outbox Pattern from Scratch](http://www.youtube.com/watch?v=RjO2AH8JmV8)*

### 1. Model `OutboxMessage` (tabela z kolumną `jsonb` w PostgreSQL)
```csharp
internal sealed class OutboxMessage
{
    public Guid Id { get; init; }
    public required string Type { get; init; }
    public required string Content { get; init; } // jsonb w PostgreSQL
    public DateTime OccurredOnUtc { get; init; }
    public DateTime? ProcessedOnUtc { get; init; }
    public string? Error { get; init; }
}
```

### 2. Zapis w jednej transakcji (zamiast `Publish`)
```csharp
internal static class OutboxExtensions
{
    public static async Task InsertOutboxMessage<T>(
        this IDbConnection connection,
        T message,
        IDbTransaction? transaction = null) where T : notnull
    {
        var outboxMessage = new OutboxMessage
        {
            Id = Guid.NewGuid(),
            Type = message.GetType().FullName!,
            Content = JsonSerializer.Serialize(message),
            OccurredOnUtc = DateTime.UtcNow
        };

        const string sql = """
            INSERT INTO outbox_messages (id, type, content, occurred_on_utc)
            VALUES (@Id, @Type, @Content::jsonb, @OccurredOnUtc);
            """;

        await connection.ExecuteAsync(sql, outboxMessage, transaction: transaction);
    }
}
```
W endpoincie otwieramy jedną transakcję (`BeginTransactionAsync`), wstawiamy `Order`, wołamy `connection.InsertOutboxMessage(orderCreatedEvent, transaction)` i dopiero na końcu `CommitAsync()`.

### 3. Przetwarzanie w tle (`OutboxProcessor`)
1. `OutboxBackgroundService` (lub Quartz/Hangfire) uruchamia `OutboxProcessor.Execute()` co określony interwał.
2. Pobranie batcha najstarszych nieprzetworzonych rekordów:
   ```sql
   SELECT *
   FROM outbox_messages
   WHERE processed_on_utc IS NULL
   ORDER BY occurred_on_utc
   LIMIT @BatchSize
   ```
3. Dla każdej wiadomości: odszukanie typu w assembly kontraktów (`GetType(outboxMessage.Type)`), deserializacja JSON i wywołanie `await publishEndpoint.Publish(deserializedMessage, messageType, cancellationToken)`.
4. Aktualizacja `processed_on_utc = UtcNow` (lub zapis błędu w kolumnie `error`).

### 4. Uwagi produkcyjne
* **Semantyka *At-Least-Once*:** Outbox nie daje gwarancji *exactly-once* – konsument musi być **idempotentny** (np. poprzez tabelę przetworzonych `MessageId` / Inbox Pattern).
* **Archiwizacja / retencja:** Osobny job okresowo usuwa lub archiwizuje stare rekordy z `processed_on_utc IS NOT NULL`, aby tabela nie puchła bez końca.
* **Dead Letter / Retry:** Wiadomości wielokrotnie kończące się błędem powinny trafiać do osobnej obsługi/DLQ.

## Powiązane notatki
* [[Command vs Event w Event-Driven Architecture (EDA)]]
* [[Saga pattern]]
* [[Typy Eventów]]
* [[Change Data Capture (CDC)]]
* [[Idempotency]]
* [[Eventual Consistency]]