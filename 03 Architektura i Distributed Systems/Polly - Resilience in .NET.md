---
tags:
  - resilience
  - polly
  - dotnet
  - distributed-systems
  - interview
created: 2026-12-22
---

> **TL;DR:** Polly and `Microsoft.Extensions.Http.Resilience` protect .NET services from transient dependency failures with bounded retries, timeouts, circuit breakers, fallbacks and concurrency limits. Retry policies need backoff and jitter, and should only be used for operations that are safe to retry.

## Resilience policies

1. **Retry:** retries transient failures. Use exponential backoff and jitter (for example 1s, 2s, 4s plus a random delay) to reduce synchronized retries and thundering-herd effects.
2. **Circuit Breaker:** after repeated failures, fail fast for a period so the dependency can recover and the caller avoids spending resources on requests unlikely to succeed. The breaker later enters *Half-Open* and probes the dependency.
3. **Timeout:** bounds how long a dependency call may occupy resources.
4. **Fallback:** supplies a deliberate alternative result when the primary operation fails, such as a cached or reduced response.
5. **Bulkhead Isolation:** limits concurrent calls to a dependency so a slow service cannot consume all available capacity.

```csharp
// .NET 8+ HTTP resilience pipeline
builder.Services.AddHttpClient("ExternalApi", client =>
{
    client.BaseAddress = new Uri("https://api.example.com");
})
.AddStandardResilienceHandler();
```

The standard handler composes common resilience strategies, including retry, timeout, circuit breaker and rate limiting. Configure retry only for transient failures and account for request idempotency; retries can otherwise repeat side effects.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Wyjaśnij, że retry nie jest uniwersalną naprawą: ogranicz próby, używaj backoffu z jitterem i ponawiaj tylko błędy przejściowe.
* Dobieraj timeouty do budżetu opóźnień całego żądania, a circuit breaker i limity współbieżności traktuj jako ochronę przed kaskadowymi awariami.
