---
tags:
  - csharp
  - design-patterns
  - gof
  - architecture
  - interview
created: 2026-12-31
aliases:
  - "Wzorce-Projektowe-GoF-i-Cross-Cutting"
---

# Wzorce Projektowe (GoF) i Cross-Cutting Concerns w .NET

> **TL;DR:** Wzorce GoF dzielą się na kreacyjne (Singleton, Factory Method, Builder), strukturalne (Decorator, Facade) i behawioralne (Strategy, Observer, Command). W nowoczesnym .NET wiele z nich jest wbudowanych w sam framework (DI Singleton, `StringBuilder`, Keyed Services dla Strategy, MediatR dla Command). Aspekty przekrojowe (*cross-cutting concerns*) najczyściej obsługuje się przez Middleware, Decorator (Scrutor) lub `IPipelineBehavior`.

## 1. Wzorce kreacyjne (*Creational*)

### Singleton
* **Cel:** gwarantuje istnienie dokładnie jednej instancji klasy w aplikacji i globalny punkt dostępu.
* **Dlaczego klasyczny Singleton bywa antywzorcem?** Wprowadza ukryty stan globalny, silne sprzężenie (*tight coupling*), utrudnia testowanie jednostkowe i generuje problemy we współbieżności.
* **Jak robić to dobrze?** W ASP.NET Core używaj cyklu życia `builder.Services.AddSingleton<IMyService, MyService>()`. Jeśli musisz zaimplementować go ręcznie i *thread-safe*, użyj `Lazy<T>`:

```csharp
public sealed class ConfigManager
{
    private static readonly Lazy<ConfigManager> _instance = new(() => new ConfigManager());
    public static ConfigManager Instance => _instance.Value;
    private ConfigManager() { }
}
```

### Factory Method
* **Cel:** deleguje tworzenie obiektu do metody fabrykującej lub klasy pochodnej, ukrywając konkretny typ (`new`) przed kodem wywołującym.
* **Przykład w .NET:** `IHttpClientFactory`, `ILoggerFactory`, metody typu `Order.Create(...)`.

### Builder
* **Cel:** stopniowe budowanie złożonego obiektu krok po kroku (zamiast konstruktora z 10 parametrami – *telescoping constructor*).
* **Przykład w .NET:** `StringBuilder`, `WebApplication.CreateBuilder()`, `FluentValidation` / konfiguracja EF Core `OnModelCreating`.

## 2. Wzorce strukturalne (*Structural*)

### Decorator
* **Cel:** dynamiczne dokładanie nowego zachowania (np. cache'owania, logowania, retry) do istniejącego obiektu poprzez owinięcie go w inną klasę implementującą **ten sam interfejs**.
* **Przewaga:** spełnia OCP i nie modyfikuje oryginalnej klasy.

```csharp
public sealed class CachedOrderRepository(IOrderRepository inner, IMemoryCache cache) : IOrderRepository
{
    public Task<Order?> GetByIdAsync(Guid id)
        => cache.GetOrCreateAsync($"order:{id}", _ => inner.GetByIdAsync(id));
}
```

### Facade (Fasada)
* **Cel:** udostępnienie prostego, zunifikowanego interfejsu do złożonego podsystemu (wielu serwisów, bibliotek, API).
* **Przykład:** `CheckoutFacade.PlaceOrder()`, która pod spodem koordynuje płatność, magazyn i wysyłkę maila.

## 3. Wzorce behawioralne (*Behavioral*)

### Strategy (Strategia)
* **Cel:** wydzielenie wymiennych algorytmów do osobnych klas o wspólnym interfejsie (np. różne strategie naliczania rabatów czy wysyłki).
* **Nowoczesna rejestracja w .NET 8+ (*Keyed Services*):**

```csharp
// Rejestracja
builder.Services.AddKeyedScoped<IPaymentStrategy, StripePaymentStrategy>("stripe");
builder.Services.AddKeyedScoped<IPaymentStrategy, BlikPaymentStrategy>("blik");

// Wstrzyknięcie
public class CheckoutService([FromKeyedServices("blik")] IPaymentStrategy payment) { }
```

Przykład dla wymiennych strategii dostawy:

```csharp
builder.Services.AddKeyedScoped<IShippingStrategy, InPostStrategy>("InPost");
builder.Services.AddKeyedScoped<IShippingStrategy, DpdStrategy>("DPD");
```

### Observer (Obserwator)
* **Cel:** mechanizm subskrypcji 1-do-wielu – gdy obiekt zmienia stan, powiadamia wszystkich zarejestrowanych obserwatorów.
* **Przykład w .NET:** zdarzenia `event`, `IObservable<T>` / `IObserver<T>` (Rx.NET), Domain Events.

### Command (Polecenie)
* **Cel:** enkapsulacja żądania jako osobnego obiektu (umożliwia kolejkowanie, logowanie, undo/redo, walidację w pipeline).
* **Przykład w .NET:** `ICommand` w WPF/MAUI oraz **CQRS / MediatR** (`IRequest<TResponse>` + `IRequestHandler<TRequest, TResponse>`).

## 4. Cross-Cutting Concerns (Aspekty przekrojowe)

To zadania, które dotyczą wielu miejsc w aplikacji, ale nie są logiką biznesową (np. **logowanie, walidacja, autoryzacja, caching, obsługa wyjątków, transakcje, metryki**).

| Narzędzie | Gdzie działa | Kiedy wybrać |
| :--- | :--- | :--- |
| **Middleware** | Pipeline HTTP (ASP.NET Core) | Globalne zadania na poziomie żądania HTTP (CORS, auth, rate limiting, `IExceptionHandler`, `CorrelationId`). |
| **Decorator (np. *Scrutor*)** | Warstwa serwisów / repozytoriów | Dodanie cache'u, retry lub logowania do konkretnego interfejsu (np. `services.Decorate<IOrderRepository, CachedOrderRepository>()`). |
| **`IPipelineBehavior` (MediatR)** | Każde żądanie CQRS (Command/Query) | Spójny pipeline dla walidacji (`FluentValidation`), logowania czasu wykonania, transakcji DB (*Unit of Work*). |

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Przy **Singletonie** od razu zaznacz: *"Rozróżniam wzorzec GoF Singleton (który jest często antywzorcem przez ukryty stan globalny) od cyklu życia `Singleton` w kontenerze DI – tego drugiego używam chętnie dla bezstanowych lub thread-safe serwisów, jak `IHttpClientFactory` czy konfiguracja."*
* Przy **Strategy** wspomnij o **Keyed Services z .NET 8**, bo to świetny sygnał, że na bieżąco śledzisz ekosystem .NET.
