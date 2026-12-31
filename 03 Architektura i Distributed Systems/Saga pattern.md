---
tags:
  - architektura
  - mikroserwisy
  - eda
  - ddd
  - transakcje
  - dotnet
  - system-design
  - rekrutacja
source: "JavaSenior - Saga Pattern"
url: http://www.youtube.com/watch?v=FAAURIjdG5o
created: 2026-12-03
aliases:
  - Database per Service
---


> **TL;DR:** **Saga Pattern** to wzorzec zarządzania spójnością danych w procesach biznesowych rozpiętych na wiele mikroserwisów (każdy z własną bazą danych). Zamiast jednej globalnej, blokującej transakcji ACID wykonujemy sekwencję lokalnych transakcji, a w przypadku błędu na którymś etapie uruchamiamy **transakcje kompensujące** (logicznie cofające skutki wcześniejszych kroków).

---

## 1. Geneza i problem do rozwiązania

* **Historia:** Koncept powstał w **1987 roku** (Hector Garcia-Molina, Kenneth Salem) pierwotnie dla długotrwałych transakcji w pojedynczej bazie danych, dzielonych na mniejsze kroki w celu uniknięcia długotrwałych blokad rekordów (*locks*).
* **Współczesny kontekst (Mikroserwisy):** W architekturze **[[Database per Service]]** każdy mikroserwis posiada własną, izolowaną bazę danych. Nie możemy zrobić prostego `ROLLBACK` na poziomie jednego silnika SQL, a rozproszone transakcje oparte o protokół **2PC (*Two-Phase Commit*)** nie skalują się w chmurze – wymagają synchronicznej dostępności wszystkich węzłów naraz i trzymają blokady na zasobach do momentu zakończenia całego procesu.
* **Przykład biznesowy:** Proces składania zamówienia na jedzenie przechodzący przez trzy niezależne usługi: `OrderService` → `PaymentService` → `RestaurantService`, komunikujące się asynchronicznie za pośrednictwem brokera wiadomości (np. RabbitMQ, Azure Service Bus, Kafka).

---

## 2. Dwa główne podejścia do implementacji Sagi

### A. Choreografia (*Choreography*)
Brak centralnego koordynatora. Serwisy reagują na swoje zdarzenia i komunikują się wyłącznie za pomocą **Integration Events** (`OrderCreated` → `PaymentCompleted` → `OrderAccepted`).

* **Zalety:**
  * Niskie sprzężenie (*Loose Coupling*) i brak dodatkowego komponentu (orkiestratora) do utrzymania.
  * Niski koszt dodania nowego uczestnika (np. `NotificationService` po prostu podpina się pod istniejący event `PaymentCompleted` bez modyfikacji pozostałych serwisów).
  * Mniejsza liczba wiadomości krążących po brokerze (wyższa wydajność i niższe opóźnienia).
* **Wady:**
  * Brak jednego źródła prawdy o bieżącym stanie procesu (np. `RestaurantService` może odebrać `PaymentCompleted` i zacząć przygotowywać posiłek, zanim `OrderService` zdąży zaktualizować swój status zamówienia na `Paid` – klasyczny objaw [[Eventual Consistency]]).
  * Trudne debugowanie, monitorowanie i zarządzanie kompensacją przy procesach mających 4 i więcej kroków (tzw. *event spaghetti*).
  * Ryzyko powstania zapętleń i niejawnych cyklicznych zależności między serwisami.
* **Kiedy stosować:** Proste, liniowe procesy składające się z 2–3 kroków.

### B. Orkiestracja (*Orchestration*)
Pojawia się centralny komponent (**Orchestrator / Process Manager**), który zna całą definicję procesu biznesowego – wysyła skierowane **Commands** do konkretnych serwisów (`ExecutePayment`, `AcceptOrder`) i nasłuchuje na ich odpowiedzi (**Events**).

* **Zalety:**
  * Jednoznaczna wiedza o aktualnym stanie procesu w jednym miejscu (najczęściej modelowana jako **maszyna stanów – State Machine**).
  * Znacznie prostsza i bezpieczniejsza implementacja kompensacji (orkiestrator dokładnie wie, które kroki już zaszły i w jakiej kolejności musi je wycofać).
  * Łatwe monitorowanie, audytowanie i wizualizacja przepływu (np. ile zamówień utknęło na etapie płatności).
* **Wady:**
  * Dodatkowy komponent infrastrukturalny/logiczny do wdrożenia i utrzymania (potencjalny *Single Point of Failure*, jeśli nie jest skalowany horyzontalnie).
  * Większe sprzężenie orkiestratora z usługami domenowymi (musi znać kontrakty komend wszystkich uczestników).
  * Większy narzut komunikacyjny na brokerze (więcej przesyłanych wiadomości w tę i z powrotem).
* **Kiedy stosować:** Złożone, wieloetapowe procesy biznesowe z rozbudowaną logiką warunkową i obsługą błędów.

### C. Podejście hybrydowe (Mix)
W praktyce często łączy się oba podejścia: rolę orkiestratora przejmuje główny właściciel procesu (np. `OrderService`), który steruje kolejnością przejść stanów, ale komunikacja nadal odbywa się przez dedykowane eventy zamiast osobnego mikroserwisu orkiestrującego. Ogranicza to liczbę bytów w infrastrukturze przy zachowaniu pełnej kontroli nad przebiegiem procesu.

---

## 3. Kompensacja i obsługa błędów

Gdy jeden z kroków zawiedzie (np. płatność przeszła pomyślnie, ale `RestaurantService` odrzuca zamówienie z braku składników), Saga nie wykonuje technicznego rollbacku bazy, lecz uruchamia **akcje kompensujące w odwrotnej kolejności**:

1. `RestaurantService` publikuje zdarzenie odrzucenia (`OrderRejected`).
2. Orkiestrator (lub `OrderService`) przełącza proces w stan pośredni (`Canceling`) i rozpoczyna kompensację.
3. `PaymentService` otrzymuje polecenie zwrotu środków (`RefundPayment`), wykonuje przelew zwrotny i publikuje potwierdzenie (`PaymentRefunded`).
4. Orkiestrator zamyka proces ze statusem finalnym `Canceled` / `Compensated`.

> [!warning] Co jeśli sama transakcja kompensująca się nie powiedzie?
> Jeśli podczas próby zwrotu pieniędzy bramka płatnicza (np. Stripe/PayU) jest niedostępna:
> 1. **Mechanizmy automatyczne:** Ponawianie z wykładniczym opóźnieniem (*Exponential Backoff*), przeniesienie na [[Dead Letter Queue]] (DLQ) lub cykliczny proces w tle (*Scheduler*), który wyłapuje Sagi utknięte w stanie `Canceling` dłużej niż np. 5 minut.
> 2. **Interwencja manualna (pragmatyzm biznesowy):** Dla ułamka promila najrzadszych awarii budowanie rozbudowanej automatyki naprawczej bywa nieopłacalne – alert trafia do zespołu wsparcia / BOK, który ręcznie zleca zwrot środków i generuje klientowi kod rabatowy.

---

## 4. Terminologia: Saga vs Process Manager

W literaturze architektonicznej (np. *Enterprise Integration Patterns*) rozróżnia się dwa pojęcia, które w codziennej praktyce bywają używane zamiennie:
* **Saga (w ścisłym ujęciu):** Bezstanowy lub prosty mechanizm skupiony wyłącznie na **sekwencji transakcji i ich kompensacji** w razie błędu (odpowiednik **Choreografii**).
* **Process Manager:** Stanowy komponent przechowujący bieżący stan długotrwałego procesu biznesowego w bazie danych (np. tabelę `OrderSagaState`) i podejmujący decyzje o kolejnych krokach na podstawie nadchodzących zdarzeń (odpowiednik **Orkiestracji**).

---

## 5. Kontekst .NET: Maszyna stanów Sagi w MassTransit

W ekosystemie .NET standardem do budowania orkiestrowanych Sag jest **MassTransit Automatonymous State Machine**, gdzie stan Sagi jest utrwalany w bazie (np. PostgreSQL / Azure SQL) przez EF Core:

```csharp
// 1. Encja przechowująca stan Sagi w bazie danych (Process Manager State)
public class OrderSagaState : SagaStateMachineInstance
{
    public Guid CorrelationId { get; set; } // Klucz wiążący wszystkie wiadomości jednego zamówienia
    public string CurrentState { get; set; } = string.Empty;
    public Guid OrderId { get; set; }
    public decimal Amount { get; set; }
}

// 2. Definicja maszyny stanów Sagi w MassTransit
public class OrderStateMachine : MassTransitStateMachine<OrderSagaState>
{
    public State AwaitingPayment { get; private set; } = null!;
    public State AwaitingRestaurant { get; private set; } = null!;
    public State Canceling { get; private set; } = null!;
    public State Completed { get; private set; } = null!;

    public Event<OrderCreatedEvent> OrderCreated { get; private set; } = null!;
    public Event<PaymentCompletedEvent> PaymentCompleted { get; private set; } = null!;
    public Event<OrderRejectedEvent> OrderRejected { get; private set; } = null!;
    public Event<PaymentRefundedEvent> PaymentRefunded { get; private set; } = null!;

    public OrderStateMachine()
    {
        InstanceState(x => x.CurrentState);

        // Powiązanie eventów z instancją Sagi po OrderId
        Event(() => OrderCreated, x => x.CorrelateById(ctx => ctx.Message.OrderId));
        Event(() => PaymentCompleted, x => x.CorrelateById(ctx => ctx.Message.OrderId));
        Event(() => OrderRejected, x => x.CorrelateById(ctx => ctx.Message.OrderId));
        Event(() => PaymentRefunded, x => x.CorrelateById(ctx => ctx.Message.OrderId));

        Initially(
            When(OrderCreated)
                .Then(ctx =>
                {
                    ctx.Saga.OrderId = ctx.Message.OrderId;
                    ctx.Saga.Amount = ctx.Message.Amount;
                })
                .Send(new Uri("queue:payment-service"), ctx => new ExecutePaymentCommand(ctx.Saga.OrderId, ctx.Saga.Amount))
                .TransitionTo(AwaitingPayment));

        During(AwaitingPayment,
            When(PaymentCompleted)
                .Send(new Uri("queue:restaurant-service"), ctx => new AcceptOrderCommand(ctx.Saga.OrderId))
                .TransitionTo(AwaitingRestaurant));

        // Ścieżka kompensacji: restauracja odrzuca opłacone zamówienie -> zwrot płatności
        During(AwaitingRestaurant,
            When(OrderRejected)
                .Send(new Uri("queue:payment-service"), ctx => new RefundPaymentCommand(ctx.Saga.OrderId, ctx.Saga.Amount))
                .TransitionTo(Canceling));

        During(Canceling,
            When(PaymentRefunded)
                .Finalize());

        SetCompletedWhenFinalized(); // Opcjonalne usuwanie zakończonych instancji Sagi z bazy
    }
}
```

### Konfiguracja repozytorium i współbieżności
```csharp
x.AddSagaStateMachine<OrderStateMachine, OrderSagaState>()
    .EntityFrameworkRepository(r =>
    {
        r.ExistingDbContext<AppDbContext>();
        r.UsePostgres(); // lub UseSqlServer()
        r.ConcurrencyMode = ConcurrencyMode.Optimistic; // Ochrona przed nadpisaniem stanu przez równoległe zdarzenia
    });
```

---

## 6. Uzupełnienie Seniorskie: Teoria i Pułapki Produkcyjne

### A. Klasyfikacja kroków w Sadze (wg Chrisa Richardsona)
Projektując Sagę, każdy krok musisz zakwalifikować do jednej z trzech kategorii, ponieważ determinuje to ich kolejność w procesie:
1. **Compensatable Transactions (Kompensowalne):** Kroki, które mogą zawieść na późniejszym etapie i **da się je logicznie cofnąć** (np. wstępna blokada środków na karcie, rezerwacja towaru w magazynie).
2. **Pivot Transaction (Punkt zwrotny / nieodwracalny):** Punkt krytyczny Sagi. Jeśli transakcja Pivot zakończy się sukcesem, **Saga musi dobiec do końca** – nie ma już odwrotu do stanu początkowego. Przykładem jest fizyczne wydanie paczki kurierowi lub nieodwracalny przelew zewnętrzny.
3. **Retryable Transactions (Powtarzalne):** Kroki występujące **po** transakcji Pivot. Nie mogą zostać wycofane, dlatego muszą być zaprojektowane tak, aby zawsze zakończyły się sukcesem przy ponawianiu (*At-Least-Once* + [[Idempotency]]), np. wygenerowanie faktury PDF lub aktualizacja statusu w modelu odczytowym.

> [!tip] Złota zasada projektowania Sagi
> Zawsze układaj kroki w kolejności: **Compensatable → Pivot → Retryable**. Nigdy nie umieszczaj kroku, który może wymagać kompensacji, po kroku nieodwracalnym (Pivot).

### B. Brak izolacji (Brak litery „I” z ACID) i anomalie
Saga gwarantuje **ACD** (Atomowość na poziomie całego procesu biznesowego, Spójność ostateczną, Trwałość), ale **nie gwarantuje Izolacji (Isolation)**. Ponieważ każda lokalna transakcja od razu zatwierdza zmiany w swojej bazie, inne równoległe procesy widzą stany pośrednie:
* **Lost Updates (Utracone aktualizacje):** Jedna Saga nadpisuje zmiany drugiej, zanim pierwsza się zakończy.
* **Dirty Reads (Brudne odczyty):** Klient lub inny serwis widzi zamówienie jako `Paid`, mimo że za sekundę zostanie ono anulowane przez brak towaru w restauracji.
* **Środki zaradcze (*Countermeasures*):** **Semantic Lock**, **Commutative Updates**, **Reread Value** – szerzej opisane w notatce [[Saga - Izolacja, Semantic Lock i Pivot Transaction]].

### C. Gwarancja spójności wysyłki wiadomości
Każdy krok Sagi wykonuje dwie operacje: zmienia stan w lokalnej bazie danych i publikuje komendę/event na brokerze. Aby uniknąć sytuacji, w której baza zapisała stan Sagi, a aplikacja padła przed wysłaniem wiadomości na broker, niezbędny jest wzorzec [[Transactional Outbox]] oraz pełna [[Idempotency]] po stronie konsumentów.

---

## 7. Słowniczek skrótów
* **2PC** (*Two-Phase Commit*) – protokół rozproszonych transakcji koordynujący zapis w wielu bazach jednocześnie; unikany w mikroserwisach ze względu na niską wydajność i blokowanie zasobów.
* **ACID** (*Atomicity, Consistency, Isolation, Durability*) – zestaw gwarancji transakcyjnych relacyjnych baz danych; Saga rezygnuje z litery **I** (*Isolation*) na rzecz skalowalności.
* **CorrelationId** – unikalny identyfikator przepływający przez wszystkie wiadomości w ramach jednego procesu biznesowego, pozwalający powiązać zdarzenia z konkretną instancją Sagi i śledzić je w logach (Distributed Tracing).
* **DLQ** (*Dead Letter Queue*) – kolejka martwych listów, na którą trafiają wiadomości po wyczerpaniu limitu ponowień.
* **Pivot Transaction** – nieodwracalny punkt zwrotny w Sadze, po przekroczeniu którego proces nie może już zostać wycofany, a jedynie ponawiany aż do skutku.

---

## 8. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* **Gdy pytają o zarządzanie transakcjami w mikroserwisach:**
  > *„W architekturze Database per Service unikamy rozproszonych transakcji 2PC ze względu na blokady i problemy ze skalowaniem. Zamiast tego stosujemy wzorzec Saga – dzielimy proces biznesowy na sekwencję lokalnych transakcji ACID, a w razie błędu na późniejszym etapie uruchamiamy transakcje kompensujące w odwrotnej kolejności, układając kroki według zasady: Compensatable, Pivot, Retryable.”*
* **Gdy pytają o wybór między Orkiestracją a Choreografią:**
  > *„Dla prostych procesów składających się z 2–3 kroków wybieramy choreografię opartą wyłącznie o zdarzenia, co minimalizuje sprzężenie. Natomiast przy złożonych procesach biznesowych stosujemy orkiestrację – najczęściej w postaci stanowej maszyny stanów (np. w MassTransit z utrwalaniem w SQL), co daje nam jedno źródło prawdy o stanie procesu, łatwe monitorowanie oraz pełną kontrolę nad ścieżką kompensacji.”*
* **Gdy pytają o brak izolacji w Sadze:**
  > *„Ponieważ Saga nie gwarantuje izolacji z modelu ACID i naraża system na brudne odczyty stanów pośrednich, stosujemy blokady semantyczne – oznaczamy rekordy statusami przejściowymi typu Pending czy Canceling, a współbieżne modyfikacje zabezpieczamy optymistycznym blokowaniem za pomocą RowVersion.”*

---
Źródło uzupełniające: [materiał wideo](https://www.youtube.com/watch?v=_UdAj1qbzs4)
## Powiązane notatki
* [[Saga - Izolacja, Semantic Lock i Pivot Transaction]]
* [[Command vs Event w Event-Driven Architecture (EDA)]]
* [[DDD vs EDA - Jak modelowanie domeny łączy się z komunikacją]]
* [[Messaging - Point-to-Point vs Pub-Sub (SNS, SQS)]]
* [[Transactional Outbox]]
* [[Idempotency]]
* [[Eventual Consistency]]
* [[CQRS]]
