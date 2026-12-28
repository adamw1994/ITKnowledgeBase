---
tags:
  - azure
  - event-hubs
  - big-data
  - streaming
  - kafka
  - rekrutacja
created: 2026-12-27
---

> **TL;DR:** **Azure Event Hubs** to w pełni zarządzana usługa do **strumieniowania ogromnych wolumenów zdarzeń** (miliony zdarzeń na sekundę, terabajty danych) – chmurowy odpowiednik Apache Kafka (obsługuje nawet protokół Kafki, AMQP i HTTPS). Zdarzenia nie znikają po odczycie, lecz leżą w **partycjach** przez określony czas retencji (1–7 dni), a każda aplikacja odbiorcza (**Consumer Group**) samodzielnie zapisuje swój postęp odczytu (**Offset / Checkpointing**).

---

## 1. Kiedy Event Hubs? (vs Event Grid vs Service Bus)

* **Event Hubs:** Gdy masz **ciągły strumień ogromnej ilości danych** – telemetria IoT, logi aplikacji, wykrywanie anomalii, dashboardy *live*, clickstream.
* Zobacz pełne porównanie: [[Azure Event Grid - Routing zdarzeń i porównanie z Service Bus]] oraz [[Polly (Resilience), Message Brokery (RabbitMQ vs Kafka vs Service Bus) i Microsoft Orleans]].

---

## 2. Kluczowe pojęcia (architektura)

* **Event Hub Namespace:** Logiczny kontener grupujący wiele Event Hubów (dzielą wspólny limit wydajności *Throughput Units*, ustawienia sieciowe i koszty).
* **Event Hub:** Jeden konkretny strumień danych (np. `telemetry-stream`).
* **Event Producer:** Aplikacja wysyłająca zdarzenia (przez AMQP, HTTPS lub natywny protokół **Apache Kafka**).
* **Partitions (Partycje):**
  * Strumień jest dzielony na partycje (od 1/2 do 32 w standardzie), co pozwala na równoległe skalowanie.
  * **Liczby partycji nie da się zmienić po utworzeniu Event Huba!**
  * **Kolejność (FIFO)** jest gwarantowana **tylko wewnątrz jednej partycji**, nigdy między różnymi partycjami. Jeśli potrzebujesz ścisłej kolejności dla grupy zdarzeń (np. dla jednego urządzenia), wysyłaj je z tym samym **`PartitionKey`**.
* **Throughput Units (TU):** Jednostka wydajności (przepustowości). Możesz włączyć **Auto-Inflate** – automatyczne skalowanie TU w górę przy skokach ruchu.
* **Retention (Retencja):** Czas, przez jaki zdarzenia zostają w strumieniu (przesuwane okno: 1 dzień w *Basic*, do 7 dni w *Standard*).
* **Consumer Group:** Niezależny „widok” na cały strumień danych (zazwyczaj osobna aplikacja/mikroserwis czytająca ten sam strumień we własnym tempie). Domyślna grupa to **`$Default`**.
  * *Dobra praktyka skalowania:* Liczba instancji konsumentów w grupie nie powinna przekraczać liczby partycji.
* **Offset i Checkpointing:**
  * **Offset** to numer/pozycja zdarzenia w danej partycji.
  * **Checkpointing** to zapisywanie przez klienta aktualnego offsetu (w SDK .NET odbywa się to automatycznie do **Azure Blob Storage**). Dzięki temu po restarcie lub awarii konsument wznawia pracę dokładnie tam, gdzie skończył, zamiast czytać miliony zdarzeń od zera.
* **Event Capture:** Automatyczne zrzucanie całego strumienia w tle do **Azure Blob Storage** lub **Data Lake** w efektywnym formacie **Apache Avro** (np. pod archiwizację i późniejszą analitykę w Data Factory / Databricks).

---

## 3. Implementacja w .NET (SDK)

Wymagane paczki NuGet: `Azure.Messaging.EventHubs`, `Azure.Messaging.EventHubs.Processor` oraz (do checkpointów) `Azure.Storage.Blobs`.

### Wysyłanie zdarzeń (Producer)
WYSYŁAMY **batchami** (`EventDataBatch`), zamiast pojedynczo:
```csharp
await using var producerClient = new EventHubProducerClient(connectionString, eventHubName);
using EventDataBatch eventBatch = await producerClient.CreateBatchAsync();

eventBatch.TryAdd(new EventData(Encoding.UTF8.GetBytes("Event 1")));
eventBatch.TryAdd(new EventData(Encoding.UTF8.GetBytes("Event 2")));

await producerClient.SendAsync(eventBatch);
```

### Odbieranie zdarzeń z checkpointingiem (Consumer)
```csharp
var storageClient = new BlobContainerClient(blobConnectionString, "checkpoints");
var processor = new EventProcessorClient(
    storageClient,
    EventHubConsumerClient.DefaultConsumerGroupName, // "$Default"
    eventHubConnectionString,
    eventHubName);

processor.ProcessEventAsync += async (ProcessEventArgs args) =>
{
    var data = Encoding.UTF8.GetString(args.Data.EventBody.ToArray());
    // Logika przetwarzania...

    // Zapis offsetu do Blob Storage (w produkcji częściej co N zdarzeń lub co X czasu, nie po każdej wiadomości!)
    await args.UpdateCheckpointAsync(args.CancellationToken);
};

processor.ProcessErrorAsync += (ProcessErrorEventArgs args) => Task.CompletedTask;

await processor.StartProcessingAsync();
```

> [!tip] Bezpieczeństwo (Shared Access Policies)
> Zawsze rozdzielaj uprawnienia na poziomie konkretnego Event Huba (nie używaj klucza `RootManageSharedAccessKey` z Namespace'u w aplikacjach!): osobna polityka z claimem **`Send`** dla producenta i osobna z **`Listen`** dla konsumenta.

---

## 4. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Azure Event Hubs to mój wybór pod scenariusze Big Data streaming (telemetria, logi, analityka w czasie rzeczywistym), gdzie potrzebujemy przepustowości rzędu milionów zdarzeń na sekundę i możliwości odtwarzania strumienia dzięki retencji. Wiem, że kolejność jest gwarantowana tylko w ramach partycji (wymusza się ją przez `PartitionKey`), a każda aplikacja odbiorcza używa własnej `Consumer Group` i zapisuje swój offset poprzez checkpointing (np. w Blob Storage). Do archiwizacji i analityki batchowej włączam Event Capture do formatu Avro.”*
