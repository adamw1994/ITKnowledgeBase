---
tags:
  - rabbitmq
  - kafka
  - azure-service-bus
  - orleans
  - system-design
  - interview
created: 2026-12-31
aliases:
  - "Brokerzy-Orleans-CPU-vs-IO-i-System-Design"
---

# Brokerzy Wiadomości, Microsoft Orleans, CPU vs I/O i System Design

> **TL;DR:** **RabbitMQ** to inteligentny broker (*push*, elastyczny routing przez *exchanges*), **Kafka** to rozproszony dziennik zdarzeń (*pull*, ogromny throughput, *replay*), a **Azure Service Bus** to zarządzany broker PaaS w chmurze (kolejki/topiki, sesje FIFO, DLQ). **Microsoft Orleans** realizuje model *Virtual Actors* (automatyczna aktywacja/dezaktywacja stanowych *grains*).

## 1. Porównanie brokerów wiadomości

| Cecha | **RabbitMQ** | **Apache Kafka** | **Azure Service Bus** |
| :--- | :--- | :--- | :--- |
| **Model** | *Smart broker / dumb consumer* (Push). Wiadomość znika po `ACK`. | *Dumb broker / smart consumer* (Pull). Trwały log zdarzeń (*retention*). | Zarządzany broker PaaS (kolejki P2P + topiki/subskrypcje Pub-Sub). |
| **Routing** | Bardzo elastyczne **`Exchanges`** (`Direct`, `Fanout`, `Topic`, `Headers`). | Proste topiki podzielone na partycje. | Reguły/filtry SQL na subskrypcjach topików. |
| **Replay zdarzeń** | Nie (po potwierdzeniu wiadomość jest usuwana). | **Tak** – konsument może cofnąć *offset* i odtworzyć historię. | Nie (ale wspiera *Dead-Letter Queue* i *Scheduled Messages*). |
| **Typowe użycie** | Zlecanie zadań w tle, komunikacja mikroserwisów, skomplikowany routing. | Strumieniowanie danych, wysoki wolumen, *Event Sourcing*, analityka. | Systemy enterprise na Azure, zero utrzymania infrastruktury, sesje FIFO. |

### Semantyki dostawy

* **At-most-once:** wiadomość jest wysyłana bez ponowień; może zaginąć, co bywa akceptowalne dla części telemetrii.
* **At-least-once:** broker ponawia dostarczenie do potwierdzenia. Duplikaty są możliwe, więc konsument musi być idempotentny (np. przez `MessageId` i tabelę przetworzonych wiadomości).
* **Exactly-once:** end-to-end jest trudne do zagwarantowania w systemie rozproszonym. Zwykle osiąga się pojedynczy efekt biznesowy przez dostawę at-least-once i idempotentny zapis konsumenta; Kafka oferuje też transakcje w obrębie swojego ekosystemu.

## 2. Actor Model i Microsoft Orleans

* **Actor Model:** jednostką obliczeniową jest **aktor** (*grain*), który enkapsuluje **stan i zachowanie** oraz przetwarza wiadomości **pojedynczo** (brak klasycznych `lock`ów i wyścigów w obrębie jednego aktora).
* **Microsoft Orleans (*Virtual Actors*):**
  * Aktorzy (`Grain`) zawsze logicznie „istnieją” – nie musisz ich ręcznie tworzyć ani usuwać.
  * Środowisko (*Silo*) samo aktywuje *grain* w pamięci przy pierwszym wywołaniu i dezaktywuje przy bezczynności.
  * Świetne do systemów o ogromnej liczbie niezależnych stanowych encji (np. sesje użytkowników, gry multiplayer, urządzenia IoT, liczniki/koszyki w czasie rzeczywistym).

## 3. CPU-bound vs I/O-bound w architekturze

* **I/O-bound** (zapytania SQL, HTTP, Redis, dysk): wątek głównie **czeka**. Rozwiązanie: **`async`/`await`** (nie blokuje wątków z `ThreadPool`), cache, indeksy, równoległe wywołania `Task.WhenAll`.
* **CPU-bound** (szyfrowanie, kompresja, przetwarzanie obrazu, ML, ciężkie obliczenia): procesor jest w pełni obciążony. Rozwiązanie: `Task.Run` / `Parallel.ForEach`, skalowanie w górę (więcej vCPU) lub wydzielenie do osobnego workera, żeby nie blokować API.

## 4. Scenariusze System Design (z bazy pytań)

### Scenariusz A: Licznik umów z dwóch mikroserwisów
Masz mikroserwisy `ServiceA` i `ServiceB` i chcesz wyświetlić łączną liczbę umów:
1. **API Composition (prostsze):** API Gateway (lub BFF) wysyła równolegle `GET /count` do obu serwisów i sumuje wynik. *Wada:* zależy od dostępności obu serwisów i większe opóźnienie (*tail latency*).
2. **CQRS / Read Model (skalowalne):** oba serwisy publikują zdarzenia (`ContractCreated`, `ContractTerminated`). Osobny serwis subskrybuje je i aktualizuje mały, zdenormalizowany licznik w bazie/Redisie. *Zaleta:* błyskawiczny odczyt O(1), pełna niezależność od awarii `ServiceA`/`ServiceB`.

### Scenariusz B: Projekt klonu FB / serwisu do plików (FTP-like)
* **Rozdzielenie metadanych od binariów:** metadane (kto, co, uprawnienia, rozmiar) trafiają do SQL/NoSQL, a same pliki (zdjęcia, wideo) bezpośrednio do **Object Storage** (Azure Blob Storage / AWS S3) z użyciem **Pre-signed / SAS URL** (klient wysyła plik prosto do chmury, nie zapychając API!).
* **Dystrybucja:** CDN przed Blob Storage.
* **Karmienie tablicy (feed):** dla większości użytkowników *fan-out on write* (zapis ID posta do cache'u/skrzynki znajomych w Redisie); dla celebrytów z milionami obserwujących *fan-out on read*.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* W **System Design** zawsze zaczynaj od **pytań doprecyzowujących** (wymagania funkcjonalne, skala RPS, rozmiar danych, SLA/opóźnienia, spójność vs dostępność) i rysuj najprostszą architekturę, która działa – dopiero potem proponuj CQRS, cache i partycjonowanie.
* Przy wyborze brokera dopasuj narzędzie do wzorca użycia: RabbitMQ do elastycznego routingu i zadań, Service Bus jako zarządzana usługa Azure, a Kafka do strumieniowania i replay. Zakładaj at-least-once i projektuj konsumentów jako idempotentnych.
