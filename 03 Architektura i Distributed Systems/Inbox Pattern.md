---
tags:
    - architecture
    - messaging
    - reliability
    - interview
created: 2026-12-31
aliases:
    - Idempotency
    - Idempotency i Deduplikacja
---

## Inbox Pattern – Druga połowa Outboxa (Idempotentność Konsumenta)
*Źródło: [Milan Jovanović – The Inbox Pattern in .NET](http://www.youtube.com/watch?v=vS9_WsNwLlo)*

> **TL;DR:** Ponieważ brokerzy (RabbitMQ, Azure Service Bus) działają w semantyce **at-least-once delivery**, konsument prędzej czy później dostanie tę samą wiadomość dwa razy. **Inbox Pattern** to tabela buforująca po stronie odbiorcy, która deduplikuje przychodzące wiadomości po `MessageId`, gwarantując efekt **exactly-once side effects**.

### 1. Outbox vs Inbox

| Cecha | Outbox Pattern (Wydawca) | Inbox Pattern (Konsument) |
| :--- | :--- | :--- |
| **Problem** | **Dual-Write:** zapis w bazie się udał, ale wysłanie na broker padło (utrata wiadomości). | **Redelivery:** broker wysłał tę samą wiadomość drugi raz (duplikat efektów ubocznych). |
| **Zapis do tabeli** | W jednej transakcji z encją biznesową (`orders` + `outbox_messages`). | Atomowy `INSERT` przychodzącej wiadomości (`inbox_messages`). |
| **Procesor w tle** | `OutboxProcessor` wypycha nieprzetworzone rekordy na broker (`Publish`). | `InboxProcessor` pobiera nieprzetworzone rekordy i przekazuje je do handlerów biznesowych. |

### 2. Tabela `inbox_messages` + Filtered Index (PostgreSQL)
Kolumna `id` to `MessageId` (najlepiej wspólny dla Outboxa i Inboxa, np. z bazowej klasy `IntegrationEvent` lub `ConsumeContext.MessageId`).

```sql
CREATE TABLE inbox_messages (
    id UUID PRIMARY KEY,
    type TEXT NOT NULL,
    content JSONB NOT NULL,
    received_on_utc TIMESTAMPTZ NOT NULL,
    processed_on_utc TIMESTAMPTZ NULL,
    error TEXT NULL
);

-- Filtered index dla szybkiego wybierania nieprzetworzonych wiadomości przez job w tle
CREATE INDEX idx_inbox_messages_unprocessed
ON inbox_messages (received_on_utc)
WHERE processed_on_utc IS NULL;
```

### 3. Konsument w MassTransit (`ON CONFLICT DO NOTHING`)
Zamiast uruchamiać logikę biznesową w konsumencie brokera, zapisujemy wyłącznie payload i po cichu ignorujemy duplikaty na poziomie bazy danych:

```csharp
internal sealed class InboxConsumer(NpgsqlDataSource dataSource)
    : IConsumer<OrderCreatedIntegrationEvent>
{
    public async Task Consume(ConsumeContext<OrderCreatedIntegrationEvent> context)
    {
        await using var connection = await dataSource.OpenConnectionAsync(context.CancellationToken);

        const string sql = """
            INSERT INTO inbox_messages (id, type, content, received_on_utc)
            VALUES (@Id, @Type, @Content::jsonb, @ReceivedOnUtc)
            ON CONFLICT (id) DO NOTHING;
            """;

        await connection.ExecuteAsync(sql, new
        {
            Id = context.MessageId ?? context.Message.MessageId,
            Type = context.Message.GetType().FullName,
            Content = JsonSerializer.Serialize(context.Message),
            ReceivedOnUtc = DateTime.UtcNow
        });
    }
}
```
*W MassTransit można też zarejestrować konsumenta generycznego (`InboxConsumer<T>`), aby nie powielać tego kodu dla każdego typu zdarzenia.*

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Outbox zabezpiecza tylko stronę wydawcy przed problemem Dual-Write, dając gwarancję at-least-once delivery. Aby uniknąć podwójnych efektów ubocznych przy redelivery po stronie konsumenta, stosuję Inbox Pattern: zapisuję przychodzącą wiadomość do tabeli z unikalnym kluczem MessageId używając `ON CONFLICT DO NOTHING` w PostgreSQL, co po cichu odrzuca duplikaty bez zbędnego round-tripa z SELECT-em ani łapania wyjątków. Własną logikę biznesową odłączam do procesora w tle z filtered indexem na nieprzetworzone rekordy, a w realnych projektach chętnie korzystam z gotowego wsparcia Outbox/Inbox w MassTransit lub Wolverine.”*
