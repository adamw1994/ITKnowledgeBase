---
tags:
  - architektura
  - mikroserwisy
  - polly
  - rabbitmq
  - kafka
  - azure-service-bus
  - dotnet
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **Polly** (od .NET 8 zintegrowane z `Microsoft.Extensions.Http.Resilience`) chroni przed kaskadowymi awariami przez polityki **Retry (Exponential Backoff + Jitter)**, **Circuit Breaker**, **Timeout**, **Fallback** i **Bulkhead**. **RabbitMQ**, **Kafka** i **Azure Service Bus** różnią się modelem pracy i semantyką dostawy (*at-least-once* wymaga idempotentnych konsumentów!). **Microsoft Orleans** to model wirtualnych aktorów pod bardzo wysoką współbieżność ze stanem.

---

## 1. Polly – 5 kluczowych polityk odporności (*Resilience*)

1. **Retry:** Ponawia operację przy błędach przejściowych (*transient faults*). Zawsze z **Exponential Backoff + Jitter** (np. 1s, 2s, 4s + losowe opóźnienie, żeby uniknąć *Thundering Herd*).
2. **Circuit Breaker (Bezpiecznik):** Gdy docelowy serwis zawodzi $X$ razy z rzędu, „otwiera obwód” i natychmiast zwraca błąd (*fail-fast*), chroniąc własne wątki i dając tamtemu serwisowi czas na wstanie. Po czasie przechodzi w stan *Half-Open* i testuje pojedyncze żądanie.
3. **Timeout:** Przerywa wiszące zapytanie po określonym czasie (np. 3 s).
4. **Fallback:** Plan B, gdy wszystko zawiedzie (np. zwrot domyślnej listy bestsellerów zamiast rekomendacji AI).
5. **Bulkhead Isolation (Grodzie):** Limituje liczbę jednoczesnych wywołań do danej zależności, żeby jeden wolny serwis nie zjadł 100% puli wątków.

```csharp
// Nowoczesny standard w .NET 8+ (Program.cs)
builder.Services.AddHttpClient("ExternalApi", c =>
{
    c.BaseAddress = new Uri("[https://api.example.com](https://api.example.com)");
})
.AddStandardResilienceHandler(); // Retry + Timeout + Circuit Breaker + Rate Limiter
```

---

## 2. Message Brokery: RabbitMQ vs Apache Kafka vs Azure Service Bus

| Cecha | RabbitMQ | Apache Kafka | Azure Service Bus |
| :--- | :--- | :--- | :--- |
| **Model** | Smart broker, dumb consumer (Exchanges → Queues). | Rozproszony log zdarzeń (*Event Streaming*, partycje, offsety). | Zarządzany broker PaaS w Azure (Queues & Topics). |
| **Co się dzieje z wiadomością po odczycie?** | Usuwana po potwierdzeniu (`ACK`). | **Zostaje na dysku** (można ją ponownie odtworzyć – *replay*!). | Usuwana po `Complete`. |
| **Kiedy wybrać?** | Klasyczne kolejkowanie zadań w tle, elastyczny routing, mikroserwisy. | Ogromne wolumeny (dziesiątki/setki tys. msg/s), analityka, *Event Sourcing*, *replayability*. | Projekty w chmurze Azure (brak utrzymania infrastruktury, *scheduled messages*, sesje FIFO). |

**Semantyki dostawy:**
* **At-most-once:** Wyślij i zapomnij (brak ponowień – możliwe utraty, np. telemetria/IoT).
* **At-least-once:** Ponawiaj aż do `ACK` (standard biznesowy – **możliwe duplikaty**, więc konsument **musi być idempotentny**!).
* **Exactly-once:** Bardzo trudne do osiągnięcia w rozproszonym świecie (w praktyce realizowane przez *at-least-once* + idempotentnego konsumenta / `ProcessedEvents` lub transakcyjną Kafkę).

---

## 3. Microsoft Orleans (Virtual Actor Model)

* **Problem:** W tradycyjnych systemach wielowątkowych zarządzanie stanem w pamięci dla milionów obiektów (np. koszyki e-commerce, sesje gier, urządzenia IoT) wymaga skomplikowanych blokad (`lock`) lub ciągłego bicia do bazy.
* **Rozwiązanie (Virtual Actors):** Każdy **Grain** (aktor) ma prywatny stan, jest **jednowątkowy** (brak *race conditions* i `lock`-ów wewnątrz aktora) i komunikuje się wyłącznie asynchronicznie. Framework sam decyduje, kiedy aktywować aktora w pamięci, a kiedy go zdezaktywować, gdy jest bezczynny.

---

## 4. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Do odporności wywołań HTTP używam `AddStandardResilienceHandler` opartego o Polly v8 (Retry z backoffem i jitterem, Timeout, Circuit Breaker). Przy wyborze brokera patrzę na wzorzec użycia: RabbitMQ dla elastycznego routingu i zadań w tle, Azure Service Bus w chmurze Azure (PaaS), a Kafkę tam, gdzie potrzebujemy ogromnej przepustowości lub odtwarzania historii zdarzeń (*replay*). Zakładam dostawę `at-least-once`, dlatego konsumentów zawsze projektuję jako idempotentnych.”*
