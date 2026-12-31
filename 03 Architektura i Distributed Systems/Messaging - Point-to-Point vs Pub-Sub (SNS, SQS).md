---
tags:
  - architektura
  - messaging
  - azure
  - aws
  - eda
  - mikroserwisy
  - dotnet
  - system-design
  - rekrutacja
created: 2026-12-03
aliases:
  - Message Broker
  - Dead Letter Queue
---

> **TL;DR:** **Point-to-Point (Kolejka / Queue)** dostarcza wiadomość dokładnie do jednego logicznego konsumenta i po potwierdzeniu ją usuwa (idealne dla **Commands** i kolejkowania zadań). **Publish-Subscribe (Topik / Topic)** rozsyła kopię wiadomości do wszystkich zainteresowanych subskrybentów jednocześnie (idealne dla **Events**).

---

## 1. Point-to-Point (Kolejki / Queues)

Model komunikacji bezpośredniej „jeden do jednego” na poziomie logicznym, wykorzystywany tam, gdzie konkretny serwis ma wykonać zadaną pracę.

* **Mechanizm działania:** Producent wysyła wiadomość na konkretny adres kolejki. Broker przechowuje ją trwale na dysku do momentu, aż konsument ją pobierze, przetworzy i odeśle potwierdzenie (**ACK**). Po otrzymaniu ACK wiadomość jest **bezpowrotnie usuwana z kolejki**.
* **Skalowanie horyzontalne (Competing Consumers Pattern):** Jeśli pod tę samą kolejkę podepniemy np. 5 instancji (replik) serwisu `PaymentService`, broker zadba o to, aby każdą pojedynczą wiadomość odebrała i przetworzyła **tylko jedna** z nich. Pozwala to naturalnie równoważyć obciążenie (*load leveling*) i pochłaniać nagłe skoki ruchu (*traffic spikes*).
* **Implementacje rynkowe:** Azure Service Bus Queue, RabbitMQ Queue, AWS SQS (Simple Queue Service).
* **Typowe zastosowanie:** Wysyłka **Commands** (np. `ExecutePayment`) oraz zlecanie ciężkich operacji asynchronicznych w tle (np. generowanie raportów PDF, przetwarzanie wideo).

---

## 2. Publish-Subscribe (Topiki / Topics)

Model rozgłaszania „jeden do wielu”, który zapewnia pełne rozdzielenie nadawcy od odbiorców (*Loose Coupling*).

* **Mechanizm działania:** Wydawca (*Publisher*) wysyła wiadomość na nazwany kanał (**Topic** lub **Exchange**), nie mając wiedzy o tym, kto (ani czy ktokolwiek) jej słucha. Broker duplikuje wiadomość i przekazuje jej niezależną kopię do każdego aktywnego subskrybenta.
* **Implementacje rynkowe:** Azure Service Bus Topic + Subscriptions, RabbitMQ Fanout / Topic Exchange, AWS SNS (Simple Notification Service), Google Cloud Pub/Sub.
* **Typowe zastosowanie:** Publikacja **Integration Events** (np. `OrderCreated`), na które jednocześnie musi zareagować wiele niezależnych domen (np. płatności, magazyn, powiadomienia e-mail, analityka).

> [!info] A gdzie w tym wszystkim Apache Kafka i Azure Event Hubs?
> Apache Kafka (oraz jej odpowiednik w chmurze Microsoftu – **Azure Event Hubs**) nie jest klasyczną kolejką ani czystym topikiem – to **rozproszony, niezmienny dziennik zdarzeń (Append-Only Log)**:
> * Wiadomości **nie są usuwane** po ich odczytaniu – pozostają na dysku przez czas określony w polityce retencji (np. 7 dni, 30 dni lub bezterminowo).
> * Każdy mikroserwis (identyfikowany jako osobna **Consumer Group**) przechowuje własny wskaźnik pozycji odczytu (**Offset**).
> * Pozwala to na ponowne odtworzenie historii zdarzeń od dowolnego momentu w czasie (**Replay**), np. przy budowie nowego mikroserwisu analitycznego lub odbudowie uszkodzonego modelu odczytowego w [[CQRS]].

---

## 3. Wzorzec Fanout w chmurze (Azure Service Bus vs AWS SNS+SQS)

W systemach chmurowych łączy się elastyczność rozgłaszania (Pub/Sub) z niezawodnym buforowaniem (Point-to-Point), aby żaden mikroserwis nie stracił wiadomości podczas awarii lub deploymentu:

### A. Podejście natywne w Microsoft Azure (Azure Service Bus)
Azure Service Bus łączy oba światy w jednej usłudze bez potrzeby sklejania dwóch osobnych produktów:
1. `OrderService` publikuje event `OrderCreated` na **Service Bus Topic**.
2. Pod topik podpięte są dedykowane subskrypcje (**Subscriptions**), np. `sub-payment` oraz `sub-notification` – każda z nich zachowuje się pod spodem jak **niezależna kolejka** (z własnym buforem, licznikiem ponowień i własną kolejką błędów DLQ).
3. Dodatkowo każda subskrypcja może posiadać **SQL Filter / Correlation Filter** (np. odbieraj tylko zamówienia powyżej 1000 PLN), dzięki czemu konsument nie marnuje zasobów na odrzucanie nieistotnych wiadomości w kodzie.

### B. Podejście w chmurze AWS (Wzorzec SNS + SQS)
W AWS sam **SNS** (Pub/Sub) nie przechowuje wiadomości (jeśli odbiorca nie odpowiada, wiadomość ginie), a sam **SQS** (Kolejka) obsługuje tylko jednego logicznego odbiorcę. Dlatego stosuje się wzorzec **Fanout**:
1. `OrderService` wysyła event `OrderCreated` na **SNS Topic**.
2. Każdy mikroserwis posiada własną kolejkę **SQS** podpiętą jako subskrybent tego topiku (`payment-sqs`, `notification-sqs`).
3. SNS automatycznie wrzuca kopię wiadomości do każdej podpiętej kolejki SQS, gwarantując trwałość i izolację błędów.

---

## 4. Kontekst .NET: Konfiguracja w MassTransit

W ekosystemie .NET biblioteka **MassTransit** automatycznie mapuje wzorce Pub/Sub oraz Point-to-Point na odpowiednią infrastrukturę (RabbitMQ lub Azure Service Bus):

```csharp
// Rejestracja konsumentów w Program.cs (ASP.NET Core)
builder.Services.AddMassTransit(x =>
{
    x.AddConsumer<OrderCreatedPaymentConsumer>();
    x.AddConsumer<OrderCreatedNotificationConsumer>();

    x.UsingAzureServiceBus((context, cfg) =>
    {
        cfg.Host(builder.Configuration.GetConnectionString("AzureServiceBus"));

        // MassTransit automatycznie tworzy Topic dla 'OrderCreatedEvent'
        // oraz dwie niezależne subskrypcje/kolejki (Fanout) – po jednej dla każdego konsumenta!
        cfg.ConfigureEndpoints(context);
    });
});
```

---

## 5. Uzupełnienie Seniorskie: Pułapki Produkcyjne w Messagingu

### A. Poison Messages i Dead Letter Queue (DLQ)
* **Poison Message (Zatruta wiadomość):** Wiadomość, której konsument nie jest w stanie przetworzyć mimo ponowień (np. błąd deserializacji JSON, bug w kodzie rzucający `NullReferenceException` lub niespójne dane). Bez zabezpieczenia taki komunikat wpadłby w nieskończoną pętlę przetwarzania, blokując kolejkę.
* **Dead Letter Queue (DLQ – Kolejka Martwych Listów):** Specjalna podkolejka, do której broker automatycznie przenosi wiadomość po przekroczeniu maksymalnej liczby prób dostarczenia (np. `MaxDeliveryCount = 5` w Azure Service Bus) lub po wygaśnięciu czasu życia wiadomości (**TTL – Time To Live**).
* **Dobra praktyka na produkcji:** Zawsze monitoruj rozmiar DLQ (alerty w Azure Monitor / Application Insights) i posiadaj narzędzie/procedurę do ponownego wstrzyknięcia (*resubmit*) naprawionych wiadomości z DLQ z powrotem na główną kolejkę.

### B. Kolejność przetwarzania (FIFO) vs Skalowanie
* Domyślnie kolejki nie gwarantują ścisłej kolejności (szczególnie przy wielu instancjach konsumentów i ponowieniach błędów).
* Jeśli kolejność dla konkretnej encji jest krytyczna (np. `OrderCreated` musi wejść przed `OrderCancelled`), należy użyć **partycjonowania po kluczu encji** (w Azure Service Bus służy do tego mechanizm **Sessions** z ustawionym `SessionId = OrderId`, a w Kafce **Partition Key**). Gwarantuje to przetwarzanie FIFO w obrębie jednego zamówienia, przy jednoczesnym zachowaniu równoległości dla różnych zamówień.

### C. Gwarancja dostarczenia (Delivery Guarantees)
* **At-Most-Once (Co najwyżej raz):** *Fire-and-forget* – wiadomość może zginąć, ale nigdy nie pojawi się duplikat (np. metryki telemetryczne).
* **At-Least-Once (Co najmniej raz):** Domyślny standard w RabbitMQ, SQS, Azure Service Bus i Kafce. Wiadomość nigdy nie zginie, ale w razie awarii sieci przed wysłaniem ACK może zostać dostarczona wielokrotnie – wymusza to **[[Idempotency]]** po stronie konsumenta.
* **Exactly-Once (Dokładnie raz):** W systemach rozproszonych w czystej postaci niemal niemożliwe do osiągnięcia bez ogromnego narzutu wydajnościowego; w praktyce realizuje się je jako **At-Least-Once + Idempotent Consumer**.

---

## 6. Słowniczek skrótów
* **ACK / NACK** (*Acknowledgement / Negative Acknowledgement*) – potwierdzenie poprawnego przetworzenia wiadomości (broker ją usuwa) lub zgłoszenie błędu (broker ponawia dostarczenie).
* **DLQ** (*Dead Letter Queue*) – kolejka martwych listów, izolująca uszkodzone lub wielokrotnie odrzucone wiadomości od głównego strumienia ruchu.
* **FIFO** (*First-In, First-Out*) – tryb przetwarzania gwarantujący zachowanie dokładnej kolejności wysłania wiadomości.
* **Pub/Sub** (*Publish-Subscribe*) – wzorzec komunikacji asynchronicznej, w którym wydawca rozgłasza zdarzenia na topik, a subskrybenci odbierają ich kopie.
* **TTL** (*Time To Live*) – maksymalny czas, przez jaki nieodebrana wiadomość może czekać w kolejce, zanim wygaśnie i trafi do DLQ.

---

## 7. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* **Gdy pytają o dobór kolejki lub topiku w architekturze:**
  > *„Do bezpośredniego zlecania operacji (Commands) i równoważenia obciążenia między instancjami (Competing Consumers) stosujemy kolejki Point-to-Point. Natomiast do publikacji faktów biznesowych (Events) wybieramy topiki Pub/Sub w modelu Fanout, dzięki czemu każdy zainteresowany mikroserwis otrzymuje własną kopię zdarzenia i może je przetwarzać niezależnie.”*
* **Gdy pytają o obsługę błędów na kolejkach (Azure Service Bus / RabbitMQ):**
  > *„Projektując komunikację asynchroniczną, zawsze zabezpieczamy się przed tzw. Poison Messages. Konfigurujemy mechanizm ponowień z wykładniczym opóźnieniem (Exponential Backoff), a po wyczerpaniu limitu prób broker przenosi uszkodzony komunikat do Dead Letter Queue (DLQ), co chroni główną kolejkę przed zablokowaniem i pozwala nam bezpiecznie zdiagnozować oraz ponownie przetworzyć wiadomość po poprawce.”*

---

## Powiązane notatki
* [[Command vs Event w Event-Driven Architecture (EDA)]]
* [[DDD vs EDA - Jak modelowanie domeny łączy się z komunikacją]]
* [[Transactional Outbox]]
* [[Saga pattern]]
* [[Typy Eventów]]
* [[Idempotency]]
* [[CQRS]]