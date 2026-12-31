---
tags:
  - azure
  - azure-service-bus
  - messaging
  - dotnet
  - eda
  - mikroserwisy
created: 2026-12-23
---

> **TL;DR:** Azure Service Bus to w pełni zarządzany broker wiadomości w chmurze do asynchronicznej, rozproszonej komunikacji między serwisami. Oferuje kolejki (Point-to-Point) oraz topiki z subskrypcjami (Pub-Sub), a w .NET obsługuje się go przez pakiet `Azure.Messaging.ServiceBus` za pomocą singletonowego `ServiceBusClient`.

## 1. Queue vs Topic (Topologia)

W obrębie jednego **Service Bus Namespace** (zwykle jeden na środowisko: dev / staging / prod) tworzymy encje: kolejki lub topiki.

| Cecha | Queue (Kolejka) | Topic + Subscriptions (Pub-Sub) |
| :--- | :--- | :--- |
| **Wzorzec** | Point-to-Point (1 do 1) | Publish-Subscribe (1 do wielu) |
| **Liczba konsumentów** | Jedna wiadomość → dokładnie jeden konsument | Kopia wiadomości trafia do każdej subskrypcji |
| **Cykl życia wiadomości** | Po przetworzeniu znika z kolejki | Znika niezależnie w ramach każdej subskrypcji |
| **Filtrowanie** | Brak | Filtry na subskrypcjach (np. po `ApplicationProperties`) |
| **Plan cenowy Azure** | Dostępne od planu **Basic** | Wymaga minimum planu **Standard** (lub Premium) |

> [!warning] Uwaga na subskrypcje w Topikach
> Subskrypcję trzeba utworzyć **zanim** zaczniesz wysyłać wiadomości do topiku. Subskrypcja odbiera tylko te zdarzenia, które zostały opublikowane po jej utworzeniu — wcześniejsze bezpowrotnie przepadną.

## 2. Kluczowe mechanizmy Azure Service Bus

* **Scheduled Messages:** planowanie wysyłki wiadomości na przyszłość (np. uruchomienie procesu tydzień po utworzeniu zamówienia).
* **Dead-Letter Queue (DLQ):** automatyczne przeniesienie wiadomości do kolejki błędów po przekroczeniu `MaxDeliveryCount` lub wygaśnięciu TTL (`Time to Live`).
* **Deduplication:** oparta na `MessageId`. Rozwiązuje głównie problemy sieciowe po stronie producenta (gdy ta sama wiadomość zostanie wysłana dwukrotnie).
* **Subscription Filters:** filtrowanie wiadomości na podstawie standardowych właściwości (np. `Subject`) lub własnych metadanych (`ApplicationProperties`).

> [!tip] Deduplikacja po stronie konsumenta
> Wbudowana deduplikacja w Service Busie nie zastępuje idempotentności konsumenta! Jeśli chcesz mieć pewność, że wiadomość nie zostanie przetworzona biznesowo dwa razy (np. po restarcie lub ponowieniu), musisz wdrożyć [[Inbox Pattern]].

## 3. Implementacja w .NET (`Azure.Messaging.ServiceBus`)

### Rejestracja klienta
`ServiceBusClient` jest thread-safe i ciężki w tworzeniu — rejestrujemy go jako **Singleton**.

```csharp
builder.Services.AddSingleton(sp =>
{
    var connectionString = builder.Configuration.GetConnectionString("AzureServiceBus");
    return new ServiceBusClient(connectionString);
});
```

### Wysyłanie wiadomości (Producer)
Do wysyłki (zarówno do kolejki, jak i topiku) używamy `CreateSender`.

```csharp
public class ServiceBusPublisher(ServiceBusClient client)
{
    private const string QueueName = "orders";
    private const string TopicName = "order-events";

    public async Task PublishOrderCreatedAsync(OrderCreatedEvent @event)
    {
        var body = JsonSerializer.Serialize(@event);
        var message = new ServiceBusMessage(body)
        {
            MessageId = @event.OrderId.ToString(),
            Subject = @event.EventType
        };

        // Własne metadane przydatne do filtrowania na subskrypcjach
        message.ApplicationProperties["CustomerId"] = @event.CustomerId;
        message.ApplicationProperties["TotalAmount"] = @event.TotalAmount;

        await using var sender = client.CreateSender(QueueName); // lub TopicName
        await sender.SendMessageAsync(message);
    }
}
```

### Odbieranie wiadomości (Consumer / `BackgroundService`)
Do nasłuchiwania używamy `CreateProcessor`. Kluczowe jest wyłączenie `AutoCompleteMessages`, żeby ręcznie potwierdzać sukces dopiero po wykonaniu logiki biznesowej.

```csharp
public class OrderNotificationService(
    ServiceBusClient client,
    ILogger<OrderNotificationService> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await using var processor = client.CreateProcessor(
            topicName: "order-events",
            subscriptionName: "notifications",
            new ServiceBusProcessorOptions
            {
                AutoCompleteMessages = false,
                MaxConcurrentCalls = 1
            });

        processor.ProcessMessageAsync += ProcessMessageAsync;
        processor.ProcessErrorAsync += ProcessErrorAsync;

        await processor.StartProcessingAsync(stoppingToken);
        await Task.Delay(Timeout.Infinite, stoppingToken);
        await processor.StopProcessingAsync(stoppingToken);
    }

    private async Task ProcessMessageAsync(ProcessMessageEventArgs args)
    {
        try
        {
            var body = args.Message.Body.ToString();
            var @event = JsonSerializer.Deserialize<OrderCreatedEvent>(body);

            // ... logika biznesowa ...

            // Usuwa wiadomość z kolejki / subskrypcji dopiero po sukcesie
            await args.CompleteMessageAsync(args.Message);
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Błąd przetwarzania wiadomości");
            // Zwalnia blokadę (lock), wiadomość wraca do kolejki do ponowienia
            await args.AbandonMessageAsync(args.Message);
        }
    }

    private Task ProcessErrorAsync(ProcessErrorEventArgs args)
    {
        logger.LogError(args.Exception, "Błąd Service Bus: {Source}", args.ErrorSource);
        return Task.CompletedTask;
    }
}
```

> [!warning] Najczęstsze pułapki
> - **Używanie `AutoCompleteMessages = true`:** jeśli aplikacja wysypie się w połowie przetwarzania, wiadomość zostanie uznana za obsłużoną i bezpowrotnie zginie.
> - **Brak `Shared Access Policies` o minimalnych uprawnieniach:** zamiast głównego klucza `RootManageSharedAccessKey`, twórz osobne polityki z samymi uprawnieniami `Send` lub `Listen` (a produkcyjnie najlepiej przejść na [[Azure Identity - Entra ID i Managed Identity]] i pobierać sekrety z [[Azure Key Vault]]).
> - **Tworzenie `ServiceBusClient` jako Transient/Scoped:** wycieki połączeń i drastyczny spadek wydajności.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

> „Azure Service Bus stosuję do niezawodnej komunikacji biznesowej: kolejki wybieram dla komend w modelu point-to-point, a topiki z subskrypcjami i filtrami na `ApplicationProperties` dla zdarzeń w modelu pub-sub — pamiętając, że topiki wymagają minimum planu Standard i muszą mieć skonfigurowane subskrypcje przed pierwszą wysyłką. W .NET rejestruję `ServiceBusClient` jako singleton, a w konsumentach zawsze wyłączam `AutoCompleteMessages`, żeby jawnie wywoływać `CompleteMessageAsync` dopiero po sukcesie logiki biznesowej lub `AbandonMessageAsync` w razie błędu, opierając obsługę awarii na `MaxDeliveryCount` i Dead-Letter Queue. Jednocześnie wbudowaną deduplikację po `MessageId` traktuję wyłącznie jako ochronę przed duplikatami sieciowymi od producenta, a prawdziwą idempotentność konsumenta zapewniam po swojej stronie wzorcem Inbox.”

---
Źródło: [Build Async Messaging in .NET with Azure Service Bus (Step-by-Step)](http://www.youtube.com/watch?v=mDnd1RlmXMA) – Milan Jovanović
