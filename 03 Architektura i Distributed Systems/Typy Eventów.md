---
tags:
  - architektura
  - eda
  - ddd
  - mikroserwisy
  - messaging
  - dotnet
  - system-design
  - rekrutacja
source: "JavaSenior - Typy Eventów"
url: http://www.youtube.com/watch?v=w3zbtoZeqj0
created: 2026-12-03
aliases:
  - Event types
  - Event Sourcing
---

> **TL;DR:** Eventy dzielimy ze względu na zasięg i intencję biznesową: **Domain Events** działają wyłącznie lokalnie wewnątrz jednego [[Bounded Context]], natomiast na zewnątrz (jako **Integration Events**) wychodzą jako lekkie **Notification Events** (wyzwalanie akcji w innych serwisach) lub bogate **Event-Carried State Transfer** (replikacja stanu do lokalnych modeli odczytowych).

---

## 1. Podstawowa taksonomia Eventów

W branży funkcjonuje wiele określeń (*wąskie/grube*, *prywatne/publiczne*, *domenowe/integracyjne*), jednak w praktyce architektonicznej kluczowe jest rozróżnienie problemu, jaki dany typ zdarzenia rozwiązuje. Najbardziej ugruntowany podział pochodzi od Martina Fowlera oraz z metodyki DDD:

### A. Domain Event (Zdarzenie domenowe)
* **Zasięg:** Wewnętrzny – **nigdy nie opuszcza granic jednego [[Bounded Context]]** (jednego mikroserwisu lub modułu).
* **Cel:** Poinformowanie innych agregatów lub komponentów w ramach tej samej domeny o zmianie stanu (np. `ProjectSuspended`), aby wyzwolić lokalne reguły biznesowe (zazwyczaj w pamięci procesu, np. przez `MediatR` / in-memory event bus) jeszcze przed zatwierdzeniem lub tuż przy zatwierdzaniu transakcji.
* **Charakterystyka:** Bogaty w kontekst domenowy, może ewoluować tak często, jak zmienia się wewnętrzny model domeny. *(Uwaga: w [[Event Sourcing]] termin ten oznacza także niezmienne zdarzenia zapisywane w Event Store służące do odtwarzania aktualnego stanu agregatu).*

### B. Integration Events (Zdarzenia integracyjne – publiczny kontrakt)
Wychodzą na [[Message Broker]] (np. RabbitMQ, Azure Service Bus, Apache Kafka) do innych mikroserwisów. Dzielą się na dwa główne podtypy:

#### 1. Notification Event (Zdarzenie powiadamiające / „Thin Event”)
* **Cel:** Poinformowanie innych serwisów, że zaszło konkretne, nazwane zdarzenie biznesowe, aby **wyzwolić po ich stronie odpowiedni proces** (np. `ProjectSuspended` → `FinanceService` zamraża budżet projektu).
* **Payload:** Minimalny – zazwyczaj tylko identyfikator zasobu, znacznik czasu i kluczowe metadane (`{ "projectId": "42", "suspendedAt": "2026-12-03T10:00:00Z" }`).
* **Zalety:**
  * Bardzo stabilny kontrakt (rzadko wymaga zmian, niski *coupling*).
  * Konsument nie musi analizować struktury całego obiektu ani pisać skomplikowanej logiki porównującej stany (`if (oldStatus != newStatus)`), żeby zgadnąć, co właściwie się zmieniło.
* **Wady:** Jeśli konsument potrzebuje dodatkowych danych do wykonania swojej pracy, musi dopytać producenta synchronicznie po REST/gRPC (tworzy to zależność czasową i obciąża API producenta przy skokach ruchu).

#### 2. Event-Carried State Transfer (ECST / „Fat Event”)
* **Cel:** **Replikacja stanu** między usługami – stworzenie lokalnej kopii danych (cache / *Read Model*, np. w Elasticsearch, Redis lub lokalnej bazie innego serwisu) na potrzeby szybkich odczytów w [[CQRS]].
* **Payload:** Pełny stan encji po zmianie (np. `ProjectUpdated` zawierający nazwę, opis, status, budżet, właściciela i daty).
* **Zalety:**
  * Wysoka wydajność odczytów (dane są lokalnie pod ręką, bez zapytań sieciowych do innych serwisów).
  * Pełna autonomia i odporność na awarie (**Temporal Decoupling**) – jeśli `ProjectManagerService` chwilowo nie działa, `DashboardService` nadal wyświetla dane ze swojej lokalnej repliki.
* **Wady:**
  * Silniejsze sprzężenie strukturalne (zmiana schematu danych po stronie producenta wymusza aktualizację konsumentów).
  * Duży rozmiar wiadomości i duplikacja danych (wymaga akceptacji [[Eventual Consistency]]).
  * Słabo nadaje się do wyzwalania logiki biznesowej (konsument dostaje event nawet przy poprawieniu literówki w opisie projektu).

---

## 2. Porównanie typów Eventów

| Cecha | Domain Event | Notification Event | Event-Carried State Transfer (ECST) |
| :--- | :--- | :--- | :--- |
| **Zasięg** | Wewnątrz Bounded Contextu | Zewnętrzny (Integration Event) | Zewnętrzny (Integration Event) |
| **Główny cel** | Spójność i efekty uboczne w domenie | Wyzwolenie procesu w innym serwisie | Replikacja danych / budowa Read Modelu |
| **Rozmiar payloadu** | Średni (szczegóły domenowe) | Mały (ID + fakt biznesowy) | Duży (pełny snapshot stanu) |
| **Sprzężenie (Coupling)** | Wewnętrzne (wysokie w ramach modułu) | Niskie (luźny kontrakt) | Średnie/Wysokie (zależność od schematu danych) |
| **Przykład nazwy** | `ProjectSuspendedDomainEvent` | `ProjectSuspendedIntegrationEvent` | `ProjectStateUpdatedIntegrationEvent` |

---

## 3. Wzorce uzupełniające i dylematy projektowe

### A. Claim Check Pattern (Wzorzec kwitu bagażowego)
Gdy payload zdarzenia jest bardzo duży (np. dokumenty PDF, raporty, obrazy) lub zawiera **dane wrażliwe (RODO / PII)**, nie wrzucamy ich bezpośrednio na broker wiadomości (który ma limity rozmiaru wiadomości, np. 256 KB / 1 MB w Azure Service Bus, i długą retencję):
1. Producent zapisuje pełne dane w bezpiecznym magazynie (np. **Azure Blob Storage**, AWS S3 lub chroniona baza danych) i wysyła na broker lekki **Notification Event** zawierający jedynie **wskaźnik / URI (claim check)** do zasobu.
2. Konsument odbiera event i pobiera z magazynu tylko te dane, których potrzebuje (i do których ma uprawnienia).
* **Korzyść RODO:** Gdy klient zażąda usunięcia danych (*prawo do bycia zapomnianym*), usuwasz plik w jednym miejscu (w Blob Storage / bazie), zamiast walczyć z niezmiennym logiem zdarzeń na Kafce.

### B. Czy można wysłać Domain Event bezpośrednio na zewnątrz?
* **Podejście książkowe (zalecane):** Nie. Na granicy Bounded Contextu powinna stać **warstwa translacji (Mapper)**, która zamienia wewnętrzny *Domain Event* na publiczny *Integration Event* (Notification lub ECST). Chroni to inne mikroserwisy przed skutkami refaktoryzacji Twojego modelu domenowego.
* **Podejście pragmatyczne:** Dopuszczalne wyłącznie wtedy, gdy zdarzenie jest proste, stabilne, rozumiane identycznie w obu kontekstach i świadomie traktujemy je od tego momentu jako publiczny kontrakt objęty wersjonowaniem.

---

## 4. Kontekst .NET: Claim Check w MassTransit i ECST Upsert

W ekosystemie .NET biblioteka **MassTransit** wspiera wzorzec *Claim Check* natywnie poprzez `MessageData<T>` (automatycznie zapisuje duże pola w Azure Blob Storage przed wysłaniem wiadomości i pobiera je po stronie konsumenta):

```csharp
// 1. Kontrakt wykorzystujący wzorzec Claim Check (MessageData<T>)
public record ReportGeneratedIntegrationEvent(
    Guid ReportId,
    MessageData<byte[]> PdfContent // MassTransit zamieni to na URI w Azure Blob Storage!
);

// 2. Po stronie konsumenta ECST – idempotentny UPSERT na podstawie wersji encji
public async Task Consume(ConsumeContext<ProjectStateUpdatedIntegrationEvent> context)
{
    var msg = context.Message;
    var existing = await _readDbContext.Projects.FindAsync(msg.ProjectId);

    // Ochrona przed wiadomościami przychodzącymi w złej kolejności (Out-of-Order)
    if (existing is not null && existing.Version >= msg.Version)
    {
        return; // Ignorujemy starszy snapshot stanu
    }

    if (existing is null)
        _readDbContext.Projects.Add(ProjectReadModel.FromEvent(msg));
    else
        existing.UpdateFromEvent(msg);

    await _readDbContext.SaveChangesAsync(context.CancellationToken);
}
```

---

## 5. Uzupełnienie Seniorskie: Pułapki Produkcyjne

### A. Delta Events (Partial State) vs Full Snapshot w ECST
Wzorzec *Event-Carried State Transfer* ma dwa warianty implementacyjne:
* **Full Snapshot (Pełny zrzut stanu):** Każda wiadomość zawiera cały obiekt (`id`, `status`, `title`, `owner`, `version`). Konsument wykonuje idempotentny **UPSERT** w swojej bazie. Bardzo odporne na zgubione lub przestawione w kolejności wiadomości.
* **Delta Event (Tylko zmienione pola):** Event zawiera tylko różnicę (np. `{ "projectId": 42, "newStatus": "SUSPENDED" }`). Oszczędza transfer sieciowy, ale jeśli konsument zgubi choć jedną wiadomość lub przetworzy je w złej kolejności, jego lokalna replika danych zostanie trwale uszkodzona. **Na produkcji bezpieczniejszy jest Full Snapshot + numer wersji encji.**

### B. Problem „Event Dualism” (Mieszanie intencji w jednym zdarzeniu)
Częsty błąd architektoniczny: `OrderService` publikuje jeden ogólny event `OrderUpdated`, ponieważ `ReportingService` potrzebuje replikować stan (ECST), a `BillingService` chce wystawić fakturę po opłaceniu zamówienia (Notification).
* **Rozwiązanie:** Nie mieszaj intencji! Publikuj **precyzyjne Notification Events** dla zdarzeń biznesowych (`OrderCreated`, `OrderPaid`, `OrderCancelled`), a jeśli potrzebujesz replikacji stanu do hurtowni danych lub wyszukiwarki, użyj osobnego strumienia ECST lub [[Change Data Capture (CDC)]] (np. Debezium czytający bezpośrednio z logów transakcyjnych bazy).

### C. Crypto-Shredding (Alternatywa dla Claim Check przy RODO)
Jeśli musisz przesyłać dane osobowe bezpośrednio w eventach na Kafkę (gdzie wiadomości leżą miesiącami lub latami w ramach retencji), stosuje się **Crypto-Shredding**:
* Dane wrażliwe w payloadzie są szyfrowane unikalnym kluczem przypisanym do konkretnego użytkownika (klucze przechowujesz w dedykowanym magazynie, np. **Azure Key Vault**).
* Gdy użytkownik żąda usunięcia danych zgodnie z RODO, **usuwasz jego klucz szyfrujący**. Wiadomości w logu Kafki pozostają nietknięte, ale zaszyfrowane pola stają się bezużytecznym ciągiem bajtów niemożliwym do odszyfrowania.

---

## 6. Słowniczek skrótów
* **CDC** (*Change Data Capture*) – technika przechwytywania zmian bezpośrednio z logu transakcyjnego bazy danych (np. przez **Debezium**).
* **ECST** (*Event-Carried State Transfer*) – wzorzec zdarzenia niosącego pełny stan encji w celu replikacji danych między serwisami.
* **PII** (*Personally Identifiable Information*) – dane osobowe umożliwiające identyfikację konkretnej osoby fizycznej (objęte regulacjami RODO/GDPR).
* **UPSERT** (*Update + Insert*) – atomowa operacja bazodanowa aktualizująca rekord, jeśli istnieje, lub wstawiająca nowy, jeśli jeszcze go nie ma.

---

## 7. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* **Gdy pytają o projektowanie payloadu eventów między mikroserwisami:**
  > *„Rozróżniamy dwa główne podejścia: lekkie Notification Events, które niosą tylko identyfikator i fakt biznesowy w celu wyzwolenia procesu w innym serwisie, oraz Event-Carried State Transfer (ECST), gdy chcemy zreplikować pełny stan do lokalnego Read Modelu i uniezależnić odczyty od dostępności serwisu źródłowego. W ECST zawsze przesyłamy pełny snapshot wraz z numerem wersji encji, aby konsument mógł wykonać idempotentny Upsert.”*
* **Gdy pytają o duże załączniki lub RODO w architekturze opartej o zdarzenia:**
  > *„Nie wrzucamy dużych plików ani wrażliwych danych osobowych bezpośrednio na broker wiadomości. Stosujemy wzorzec Claim Check – zapisujemy payload w Azure Blob Storage lub chronionej bazie, a w evencie przesyłamy jedynie referencję. Dzięki temu nie przekraczamy limitów brokera i zachowujemy pełną zgodność z RODO przy usuwaniu danych.”*

---

## Powiązane notatki
* [[Command vs Event w Event-Driven Architecture (EDA)]]
* [[DDD vs EDA - Jak modelowanie domeny łączy się z komunikacją]]
* [[Saga pattern]]
* [[Transactional Outbox]]
* [[Change Data Capture (CDC)]]
* [[CQRS]]
* [[Event Sourcing]]
* [[Eventual Consistency]]