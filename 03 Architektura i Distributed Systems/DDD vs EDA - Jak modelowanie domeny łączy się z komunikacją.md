---
tags:
  - architektura
  - ddd
  - eda
  - mikroserwisy
  - dotnet
  - system-design
  - rekrutacja
created: 2026-12-03
aliases:
  - CQRS
  - Schema Registry
  - Event-Driven Architecture
  - Event-Driven Architecture (EDA)
---

> **TL;DR:** **DDD (Domain-Driven Design)** odpowiada na pytanie strategiczne: *„Jak pociąć złożony biznes na niezależne moduły (Bounded Contexts) i ułożyć między nimi relacje?”*, natomiast **EDA (Event-Driven Architecture)** odpowiada na pytanie techniczne: *„Jak te moduły mają komunikować się asynchronicznie bez synchronicznego dzwonienia do siebie po HTTP?”*. Nie są dla siebie konkurencją – w nowoczesnych systemach rozproszonych uzupełniają się na dwóch różnych poziomach abstrakcji.

---

## 1. Podstawowe różnice między DDD a EDA

| Aspekt | DDD (Domain-Driven Design) | EDA (Event-Driven Architecture) |
| :--- | :--- | :--- |
| **Czym jest?** | Metodyka projektowania oprogramowania wokół domeny biznesowej | Styl architektoniczny oparty na asynchronicznej produkcji i konsumpcji zdarzeń |
| **Główny cel** | Opanowanie złożoności biznesowej, spójny język (*Ubiquitous Language*) i wyznaczenie granic | Luźne powiązanie (*Loose Coupling*), skalowalność i odporność na awarie (*Temporal Decoupling*) |
| **Kluczowe pojęcia** | *Bounded Context, Context Mapping, Aggregate, Entity, Value Object, Domain Event* | *Event, Command, Message Broker, Producer, Consumer, Pub/Sub, Outbox* |
| **Poziom abstrakcji** | Strategiczny i taktyczny (model domeny, granice odpowiedzialności i kod biznesowy) | Komunikacyjny i infrastrukturalny (przepływ wiadomości między usługami) |
| **Czy wymaga brokera?** | Nie (świetnie sprawdza się także w dobrze ustrukturyzowanym monolicie modularnym) | Tak (wymaga szyny zdarzeń / brokera, np. RabbitMQ, Azure Service Bus, Kafka) |

---

## 2. Jak DDD wpływa na EDA? (Strategiczny Context Mapping)

W DDD granice spójności modelu biznesowego wyznacza **[[Bounded Context]]** (np. kontekst *Zamówień*, *Płatności*, *Magazynu*). W jednym kontekście słowo „Produkt” oznacza cenę i promocję, a w innym wagę, gabaryty i numer regału w magazynie.

Relacje organizacyjne i kontraktowe między tymi kontekstami nazywamy **Context Mappingiem** – i to właśnie one dyktują, jakiego typu wiadomości użyjemy w warstwie EDA:

### A. Relacja Upstream / Downstream (Nadrzędny – Podrzędny)
* **Upstream (Nadrzędny):** Kontekst, który dyktuje warunki, jest właścicielem danych i publikuje informacje o zmianach (np. `OrderService`). Nie musi wiedzieć, kto korzysta z jego danych.
* **Downstream (Podrzędny):** Kontekst, który zależy od Upstreamu i musi dostosować się do jego harmonogramu oraz kontraktów (np. `NotificationService` lub `ReportingService`).
* **Przełożenie na EDA:** Serwis Upstream publikuje **Event** (`OrderCreated`). Dzięki temu zachowuje pełną autonomię, a serwisy Downstream subskrybują to zdarzenie i reagują na nie we własnym tempie.

### B. Strategiczne wzorce ochrony modelu w EDA
Gdy serwis Downstream odbiera event z innego Bounded Contextu, ma dwie główne strategie integracji:
1. **Anti-Corruption Layer (ACL – Warstwa Antykorupcyjna):**
   * *Mechanizm:* Na wejściu serwisu Downstream budujemy dedykowany adapter/translator, który tłumaczy obcy kontrakt zdarzenia na wewnętrzne pojęcia naszej domeny.
   * *Dlaczego to kluczowe?* Jeśli `OrderService` zmieni nazewnictwo pól w swoim evencie, aktualizujesz tylko jedno miejsce (translator ACL), zamiast refaktoryzować całą logikę biznesową swojego mikroserwisu.
2. **Conformist (Konformista):**
   * *Mechanizm:* Serwis Downstream bezkrytycznie przyjmuje model narzucony przez Upstream (brak warstwy tłumaczącej).
   * *Kiedy ma sens?* Wyłącznie wtedy, gdy model Upstreamu jest bardzo prosty, stabilny (np. standard rynkowy) lub tworzymy prosty serwis pomocniczy (np. wysyłka prostych powiadomień e-mail).
3. **Published Language (Opublikowany Język):**
   * *Mechanizm:* Konteksty umawiają się na wspólny, dobrze udokumentowany i wersjonowany schemat wymiany danych (np. kontrakty w Avro, Protobuf lub JSON Schema w [[Schema Registry]]).

> [!tip] Kiedy w relacji DDD pojawia się Command zamiast Eventu?
> Gdy jeden Bounded Context nie tylko informuje o fakcie, ale **jawnie deleguje odpowiedzialność** za wykonanie operacji innemu kontekstowi i oczekuje jej realizacji (np. `OrderService` zleca `PaymentService` pobranie środków przez komendę `ExecutePayment`), odwracamy kierunek zależności kontraktowej – nadawca musi znać kontrakt odbiorcy.

---

## 3. Domain Event (DDD) vs Integration Event (EDA)

Jednym z najczęstszych błędów architektonicznych w mikroserwisach jest serializowanie wewnętrznych obiektów domenowych i wysyłanie ich bezpośrednio na Kafkę lub RabbitMQ.

### A. Domain Event (Wewnętrzny – poziom DDD)
* **Zasięg:** Działa wyłącznie **wewnątrz jednego Bounded Contextu** (jednego mikroserwisu lub modułu). Nigdy nie wychodzi na zewnątrz na broker wiadomości.
* **Cel:** Poinformowanie innych agregatów lub komponentów w tej samej domenie o istotnym fakcie biznesowym (np. `OrderDiscountApplied`), aby wyzwolić lokalne reguły biznesowe (np. przeliczenie punktów lojalnościowych) przed zatwierdzeniem transakcji w bazie danych.
* **Transport:** Obsługiwany w pamięci procesu (*in-memory*), np. przy użyciu biblioteki **MediatR** lub własnego dyspozytora zdarzeń w EF Core.

### B. Integration Event (Zewnętrzny – poziom EDA)
* **Zasięg:** Publiczny kontrakt wychodzący na [[Message Broker]] do innych mikroserwisów (np. `OrderCreatedIntegrationEvent`).
* **Cel:** Komunikacja między różnymi Bounded Contextami (integracja między usługami).
* **Budowa:** Powinien być **płaski, stabilny i minimalistyczny** (zgodny z zasadą *Notification Event* lub kontrolowanym *ECST* – patrz: [[Typy Eventów]]). Nie może ujawniać wewnętrznej struktury bazy danych, kluczy obcych ani prywatnych encji agregatu.

---

## 4. Kontekst .NET: Translacja Domain Event → Integration Event

W dojrzałej architekturze .NET (Clean Architecture / DDD) agregat generuje wewnętrzny *Domain Event*, który po zapisie (lub w ramach tej samej transakcji z [[Transactional Outbox]]) jest mapowany przez dedykowany handler na publiczny *Integration Event*:

```csharp
// 1. Wewnętrzny Domain Event (bogaty w obiekty domenowe, tylko wewnątrz OrderService)
public sealed record OrderPlacedDomainEvent(Order Order) : IDomainEvent;

// 2. Publiczny Integration Event (płaski kontrakt wysyłany na Azure Service Bus / RabbitMQ)
public sealed record OrderCreatedIntegrationEvent(
    Guid OrderId,
    Guid CustomerId,
    decimal TotalAmount,
    DateTime OccurredOnUtc);

// 3. Handler tłumaczący świat DDD na świat EDA i zapisujący wiadomość do Outboxa
internal sealed class OrderPlacedDomainEventHandler(AppDbContext dbContext)
    : INotificationHandler<OrderPlacedDomainEvent>
{
    public async Task Handle(OrderPlacedDomainEvent notification, CancellationToken ct)
    {
        var order = notification.Order;

        // Translacja modelu domenowego na stabilny kontrakt integracyjny
        var integrationEvent = new OrderCreatedIntegrationEvent(
            order.Id,
            order.CustomerId,
            order.TotalPrice.Amount,
            DateTime.UtcNow);

        // Zapis do tabeli Outbox w ramach tej samej transakcji bazodanowej!
        dbContext.OutboxMessages.Add(OutboxMessage.Create(integrationEvent));
        await Task.CompletedTask;
    }
}
```

---

## 5. Uzupełnienie Seniorskie: Pułapki na styku DDD i EDA

* **Pułapka 1: Mikroserwis per tabela zamiast per Bounded Context.**
  Podział systemu na `UserService`, `OrderService` i `OrderItemService` prowadzi do tzw. **rozproszonego monolitu** (*Distributed Monolith*), gdzie każda operacja wymaga dziesiątek synchronicznych wywołań lub rozbudowanych Sag. Granice usług wyznaczamy według **zdolności biznesowych (Business Capabilities)** i Bounded Contextów z DDD, a nie tabel w bazie SQL.
* **Pułapka 2: Wyciek modelu wewnętrznego (*Leaky Abstraction*).**
  Jeśli opublikujesz wewnętrzny `Domain Event` prosto na broker, każda refaktoryzacja Twojego kodu domenowego (np. zmiana nazwy właściwości w agregacie) złamie kontrakty w 5 innych mikroserwisach. Zawsze stosuj jawną warstwę mapowania na `Integration Event`.
* **Pułapka 3: Brak spójności między zmianą w agregacie a publikacją eventu.**
  Jeśli `Domain Event` wywoła publikację na broker bezpośrednio w pamięci, a transakcja bazodanowa zrobi `ROLLBACK`, wyślesz w świat fałszywy fakt. Dlatego handler zdarzenia domenowego powinien jedynie zapisać rekord w tabeli [[Transactional Outbox]] w ramach tej samej transakcji `SaveChangesAsync()`.

---

## 6. Słowniczek skrótów
* **ACL** (*Anti-Corruption Layer*) – warstwa izolująca i tłumacząca modele z zewnętrznego systemu lub innego Bounded Contextu na własny model domenowy.
* **Bounded Context** – wyraźna granica (logiczna i techniczna), wewnątrz której dany model domenowy i słownictwo biznesowe mają jednoznaczne znaczenie.
* **DDD** (*Domain-Driven Design*) – metodyka projektowania oprogramowania skoncentrowana na logice biznesowej i ścisłej współpracy z ekspertami domenowymi.
* **EDA** (*Event-Driven Architecture*) – styl architektoniczny oparty na produkcji i konsumpcji zdarzeń za pośrednictwem brokera wiadomości.
* **Ubiquitous Language** – wspólny, jednoznaczny język wypracowany przez programistów i ekspertów biznesowych, używany zarówno w rozmowach, jak i bezpośrednio w nazwach klas i metod w kodzie.

---

## 7. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* **Gdy pytają o związek między DDD a mikroserwisami / EDA:**
  > *„DDD i EDA działają na dwóch różnych poziomach, ale świetnie się uzupełniają. Strategiczne DDD pomaga nam poprawnie wyznaczyć granice mikroserwisów poprzez Bounded Contexts, dzięki czemu unikamy rozproszonego monolitu. Z kolei relacje między tymi kontekstami (Context Mapping) decydują, czy w warstwie komunikacji EDA zastosujemy zdarzenia w relacji Upstream-Downstream, czy komendy.”*
* **Gdy pytają o różnicę między Domain Event a Integration Event:**
  > *„Domain Event to zdarzenie wewnętrzne, które nigdy nie opuszcza granic jednego Bounded Contextu – służy do wyzwalania efektów ubocznych między agregatami w pamięci procesu. Na zewnątrz, na broker wiadomości, wystawiamy wyłącznie płaskie i wersjonowane Integration Events, chroniąc pozostałe serwisy przed wyciekiem naszej wewnętrznej struktury bazy danych.”*

---

## Powiązane notatki
* [[Command vs Event w Event-Driven Architecture (EDA)]]
* [[Messaging - Point-to-Point vs Pub-Sub (SNS, SQS)]]
* [[Typy Eventów]]
* [[Transactional Outbox]]
* [[Saga pattern]]
* [[CQRS]]
* [[Event Sourcing]]