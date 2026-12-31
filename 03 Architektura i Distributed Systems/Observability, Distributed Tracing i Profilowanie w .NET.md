---
tags:
  - observability
  - opentelemetry
  - serilog
  - profiling
  - interview
created: 2026-12-31
aliases:
  - "Observability-Logowanie-i-Profilowanie"
---

# Observability, Distributed Tracing i Profilowanie w .NET

> **TL;DR:** Obserwowalność (*Observability*) opiera się na 3 filarach: **logach strukturalnych** (Serilog), **metrykach** (Prometheus / OpenTelemetry) i **śladach rozproszonych (*Distributed Tracing*)** (OpenTelemetry + Jaeger/Zipkin/App Insights z `TraceId`). Do optymalizacji wydajności i pamięci służą: **BenchmarkDotNet**, **dotTrace** oraz **dotMemory / Memory Dumps**.

## 1. Distributed Tracing i `TraceId` / `CorrelationId`

W architekturze mikroserwisów jedno żądanie użytkownika przechodzi przez kilka serwisów, kolejek i baz. Aby je prześledzić:
* **OpenTelemetry (OTel):** otwarty standard do zbierania *Traces*, *Metrics* i *Logs* niezależnie od dostawcy (eksport do **Jaeger**, **Zipkin**, **Grafana Tempo**, **Azure Application Insights**).
* **W3C Trace Context (`traceparent`):** standardowy nagłówek HTTP przenoszący:
  * **`TraceId`** – wspólny identyfikator całej podróży żądania przez wszystkie mikroserwisy.
  * **`SpanId`** – identyfikator pojedynczej operacji (np. jedno wywołanie HTTP lub zapytanie SQL).
* **`CorrelationId`:** biznesowy/aplikacyjny identyfikator (często mapowany 1:1 na `TraceId` lub przekazywany w nagłówku `X-Correlation-Id`), ułatwiający klientom i supportowi wskazanie konkretnego żądania.

## 2. Logowanie strukturalne (Serilog)

Zamiast zwykłego konkatenowania stringów (`$"Zamówienie {id} utworzone"`), logujemy **wzorzec wiadomości + właściwości** jako JSON:

```csharp
// ❌ Źle – interpolacja gubi strukturę i zawsze alokuje string
_logger.LogInformation($"Zamówienie {orderId} dla klienta {customerId} na kwotę {amount}");

// ✅ Dobrze – Structured Logging
_logger.LogInformation("Zamówienie {OrderId} dla klienta {CustomerId} na kwotę {Amount}",
    orderId, customerId, amount);
```
Dzięki temu w systemach typu Seq, Kibana/ELK czy Azure Log Analytics możesz filtrować bezpośrednio po `OrderId` lub `Amount > 1000`.

## 3. Analiza wydajności i pamięci w .NET

| Narzędzie | Do czego służy | Kiedy używać |
| :--- | :--- | :--- |
| **BenchmarkDotNet** | Precyzyjne mikro-benchmarki kodu C# (czas wykonania + **alokacje pamięci**). | Porównywanie dwóch algorytmów/implementacji (nigdy nie mierz tego ręcznie przez `Stopwatch`!). |
| **dotTrace** (JetBrains) | Profiler **CPU** (znajduje gorące ścieżki, blokady, wolne metody). | Wysokie użycie CPU, wolne endpointy. |
| **dotMemory** (JetBrains) | Profiler **pamięci** (analiza *heap*, generacji GC, LOH, wycieków pamięci). | Rosnące zużycie RAM (*memory leak*), częste *GC pause*. |
| **Memory Dumps** (`dotnet-dump`, `dotnet-gcdump`) | Zrzut pamięci procesu z produkcji do analizy offline. | Diagnoza awarii `OutOfMemoryException` lub zawieszonych wątków na serwerze, gdzie nie możesz podpiąć profilera. |

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Zaznacz, że w nowoczesnym .NET do wydajnego logowania w gorących ścieżkach używa się **`[LoggerMessage]`** (*source generator*), który eliminuje boxing i alokacje przy wyłączonym poziomie logowania.
* Podkreśl, że w produkcji **nigdy nie zgadujesz**, co jest wolne – najpierw mierzysz (trace w OpenTelemetry / Application Insights → lokalnie dotTrace / BenchmarkDotNet).
