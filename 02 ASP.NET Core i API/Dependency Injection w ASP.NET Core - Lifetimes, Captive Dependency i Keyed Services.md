---
tags:
  - aspnet
  - dotnet
  - di
  - architektura
  - wzorce
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **Dependency Injection (DI)** to realizacja zasady *Dependency Inversion* – klasy nie tworzą zależności przez `new`, tylko otrzymują je z kontenera. Kluczowe są 3 cykle życia: **`Transient`** (nowa instancja za każdym razem), **`Scoped`** (jedna na request HTTP) oraz **`Singleton`** (jedna na całe życie aplikacji). **Nigdy nie wstrzykuj `Scoped` do `Singleton` (*Captive Dependency*)!**

---

## 1. Cykle życia (*Lifetimes*) w kontenerze DI

| Lifetime | Kiedy powstaje nowa instancja? | Kiedy wywoływane jest `Dispose()`? | Typowe użycie |
| :--- | :--- | :--- | :--- |
| **`Transient`** | **Za każdym razem**, gdy klasa prosi o zależność. | Na końcu zakresu (scope), który ją utworzył (dla Singletona – na końcu aplikacji!). | Lekkie, bezstanowe serwisy pomocnicze, walidatory. |
| **`Scoped`** | **Raz na żądanie HTTP** (jeden `IServiceScope`). | Po zakończeniu żądania HTTP. | **`DbContext` (EF Core)**, repozytoria, Unit of Work, serwisy domenowe z kontekstem użytkownika. |
| **`Singleton`** | **Raz na cały czas życia aplikacji** (przy pierwszym użyciu). | Przy zamknięciu aplikacji. | Cache (`IMemoryCache`), konfiguracja, `HttpClientFactory`, bezpieczne wątkowo narzędzia i stany współdzielone. |

---

## 2. Najgroźniejsza pułapka: *Captive Dependency*

**Co się stanie, gdy wstrzykniesz serwis `Scoped` (np. `DbContext`) do `Singletona`?**
* `Singleton` żyje wiecznie, więc „uwięzi” (*captures*) jedną instancję `DbContext` na całe życie aplikacji.
* Skutki: **wyciek pamięci** (Change Tracker rośnie bez końca), **błędy współbieżności** (`DbContext` nie jest *thread-safe*) oraz **nieaktualne dane** z pamięci podręcznej EF Core.
* Domyślnie w środowisku `Development` ASP.NET Core włącza `ValidateScopes = true` i rzuci wyjątek przy starcie aplikacji.

**Jak to naprawić (np. w `BackgroundService` / `IHostedService`, który jest Singletonem)?**
Wstrzyknij **`IServiceScopeFactory`** i utwórz scope ręcznie:
```csharp
public class MyWorker(IServiceScopeFactory scopeFactory) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        using var scope = scopeFactory.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        // Bezpieczna praca na świeżym Scoped DbContext
    }
}
```

---

## 3. Nowość w .NET 8+: *Keyed Services*

Gdy masz kilka implementacji tego samego interfejsu (np. wzorzec Strategii dla płatności lub wysyłki):
```csharp
builder.Services.AddKeyedScoped<IShippingStrategy, InPostStrategy>("InPost");
builder.Services.AddKeyedScoped<IShippingStrategy, DpdStrategy>("DPD");

public class CheckoutService([FromKeyedServices("InPost")] IShippingStrategy strategy)
{
    // ...
}
```

---

## 4. `IDisposable` w kontenerze DI

* Jeśli **kontener DI utworzył obiekt** (zarejestrowany jako `Transient`/`Scoped`/`Singleton`), kontener sam wywoła na nim `Dispose()`.
* Jeśli **Ty ręcznie utworzyłeś obiekt** i przekazałeś instancję (`builder.Services.AddSingleton(new MyService())`), kontener **nie wywoła** na nim `Dispose()` – odpowiedzialność zostaje po Twojej stronie.

---

## 5. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Dobieram cykl życia pod stan i bezpieczeństwo wątkowe: bezstanowe lekkie klasy to Transient, wszystko związane z bazą danych i kontekstem requestu (jak `DbContext`) to Scoped, a współdzielone komponenty thread-safe to Singleton. Pilnuję, by nie doszło do Captive Dependency (wstrzyknięcia Scoped do Singletona) – w workerach w tle zawsze tworzę scope przez `IServiceScopeFactory`.”*
