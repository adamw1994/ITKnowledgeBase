---
tags:
  - architektura
  - eda
  - mikroserwisy
  - ddd
  - messaging
  - dotnet
  - system-design
  - rekrutacja
source: "JavaSenior - Command vs Event"
url: http://www.youtube.com/watch?v=H8c-u7qa-r8
created: 2026-12-03
aliases:
  - Command Bus
---

> **TL;DR:** **Command** (komenda) to skierowany do konkretnego odbiorcy rozkaz wykonania operacji (może zostać odrzucony), natomiast **Event** (zdarzenie) to niepodważalny fakt z przeszłości rozgłaszany w eter do nieznanej liczby subskrybentów. Wybór między tymi dwoma typami wiadomości bezpośrednio determinuje kierunek zależności oraz stopień sprzężenia (*coupling*) między mikroserwisami.

---

## 1. Kontekst pojęcia „Command” (*Context is the King*)

Słowo *Command* jest jednym z najbardziej przeciążonych znaczeniowo pojęć w inżynierii oprogramowania. Przed projektowaniem systemu należy precyzyjnie odróżnić warstwę, o której rozmawiamy:
* **Wzorzec projektowy (GoF):** Behawioralny wzorzec hermetyzujący żądanie jako samodzielny obiekt, co pozwala na kolejkowanie, logowanie lub cofanie operacji (oraz jego rozwinięcie: [[Command Bus]]).
* **Bazy danych:** Pojedyncza instrukcja modyfikująca dane (np. zapytanie `INSERT` / `UPDATE` w SQL).
* **[[CQRS]] (*Command Query Responsibility Segregation*):** Operacja zmieniająca stan aplikacji (w opozycji do *Query*, które stan wyłącznie odczytuje bez efektów ubocznych).
* **[[Event-Driven Architecture]] (EDA):** Typ wiadomości przesyłanej asynchronicznie przez [[Message Broker]] (np. RabbitMQ, Azure Service Bus, Apache Kafka), zlecającej innemu serwisowi wykonanie konkretnego zadania.

---

## 2. Command (Komenda)

Komenda reprezentuje **intencję wykonania operacji** – jest jawnym poleceniem skierowanym do innego komponentu systemu.

* **Charakter:** Rozkaz / polecenie.
* **Konwencja nazewnicza:** Tryb rozkazujący (czasownik + rzeczownik), np. `ExecutePayment`, `ChangeUserPassword`, `ReserveInventory`.
* **Relacja Nadawca ↔ Odbiorca (N:1):**
  * **Dokładnie jeden logiczny odbiorca:** Nadawca wie, kto jest odpowiedzialny za obsługę polecenia i zakłada, że ten odbiorca istnieje w topologii systemu (nawet jeśli odbiorca skaluje się horyzontalnie do wielu instancji, komendę przetworzy tylko jedna z nich).
  * **Wielu nadawców:** Tę samą komendę może wysłać wiele różnych serwisów (np. zarówno `OrderService`, jak i `SubscriptionService` mogą wysyłać komendę `ExecutePayment` do `PaymentService`).
* **Obsługa i wynik:** Odbiorca ma pełne prawo **odrzucić komendę** (np. z powodu błędu walidacji, braku środków na koncie lub naruszenia reguł biznesowych).

> [!warning] Pułapka „komend na brokerze wiadomości”
> Wysyłanie komendy przez broker wiadomości zapewnia rozdzielenie w czasie (**temporal decoupling** – nadawca nie czeka synchronicznie na odpowiedź), ale **nie usuwa sprzężenia logicznego (functional decoupling)**. Nadawca nadal jest ściśle powiązany z odbiorcą i jego kontraktem. W praktyce komendy wysyła się przez kolejkę (np. RabbitMQ / Azure Service Bus) głównie dla odporności na awarie (mechanizmy *retry*, [[Dead Letter Queue]]) oraz spłaszczania pików ruchu (**load leveling**), a nie dla luźnej architektury.

---

## 3. Event (Zdarzenie)

Event reprezentuje **fakt biznesowy**, który już się wydarzył. Nie można go anulować, zignorować ani odrzucić – można na niego jedynie zareagować (ewentualnie uruchamiając w przyszłości proces kompensujący).

* **Charakter:** Niepodważalna informacja o zmianie stanu w przeszłości.
* **Konwencja nazewnicza:** Czas przeszły, np. `OrderCreated`, `PaymentCompleted`, `ShipmentDispatched`.
* **Relacja Nadawca ↔ Odbiorca (1:N):**
  * **Dokładnie jeden nadawca:** Wyłącznie właściciel danego zasobu ([[Bounded Context]]) ma prawo wyemitować zdarzenie dotyczące zmiany jego stanu (np. tylko `OrderService` może opublikować `OrderCreated`).
  * **Od 0 do wielu odbiorców:** Nadawca rozgłasza zdarzenie „w eter” i nie ma pojęcia, kto (ani czy ktokolwiek) na nie nasłuchuje (np. `PaymentService`, `NotificationService` oraz `AnalyticsService` mogą niezależnie subskrybować `OrderCreated`).

---

## 4. Porównanie kluczowych cech

| Cecha | Command (Komenda) | Event (Zdarzenie) |
| :--- | :--- | :--- |
| **Intencja** | Zlecenie wykonania akcji (rozkaz) | Poinformowanie o fakcie z przeszłości |
| **Konwencja nazewnicza** | Tryb rozkazujący (`ExecutePayment`) | Czas przeszły (`PaymentCompleted`) |
| **Liczba nadawców** | Wielu (1..N) | Jeden (właściciel zasobu / kontekstu) |
| **Liczba odbiorców** | Dokładnie jeden logiczny (1) | Dowolna (0..N) |
| **Świadomość topologii** | Nadawca zna odbiorcę | Nadawca nie zna odbiorców |
| **Możliwość odrzucenia** | Tak (błąd biznesowy / walidacji) | Nie (fakt już zaistniał) |
| **Kierunek zależności** | Nadawca zależy od odbiorcy (zna jego kontrakt) | Odbiorca zależy od nadawcy (odwrócenie zależności) |
| **Typowa infrastruktura** | Kolejki Point-to-Point (RabbitMQ, Azure Service Bus Queue, SQS) | Topiki Pub/Sub i logi zdarzeń (Kafka, Azure Service Bus Topic, SNS) |

---

## 5. Łączenie podejść i wpływ na architekturę (DDD)

W ramach jednego procesu biznesowego oba typy wiadomości naturalnie się przeplatają, stanowiąc fundament wzorca [[Saga pattern]]:
1. `OrderService` zapisuje zamówienie (`Pending`) i wysyła **Command** `ExecutePayment` do `PaymentService`.
2. `PaymentService` realizuje płatność i publikuje **Event** `PaymentCompleted`.
3. Na ten event reagują jednocześnie `NotificationService` (wysyła potwierdzenie e-mail) oraz `OrderService` (aktualizuje status zamówienia na `Paid`).

### Kierunek zależności między Bounded Contexts

Komenda kieruje intencję do właściciela odpowiedzialnego za wykonanie operacji. Zdarzenie opisuje fakt opublikowany przez właściciela kontekstu i może być konsumowane przez niezależne konteksty. Kontrakt zdarzenia integracyjnego powinien być stabilny i nie ujawniać prywatnego modelu ani schematu bazy producenta.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Podkreśl, że komenda wyraża intencję i ma jednego logicznego odbiorcę, a event jest faktem z przeszłości i może mieć wielu subskrybentów. Przy komunikacji asynchronicznej uwzględnij retry, DLQ, idempotentność i wersjonowanie kontraktu.