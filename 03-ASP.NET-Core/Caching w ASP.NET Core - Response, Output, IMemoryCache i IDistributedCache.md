---
tags:
  - aspnet
  - dotnet
  - caching
  - redis
  - wydajnosc
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** W ASP.NET Core masz 4 główne poziomy cache'owania: **Response Caching** (nagłówki HTTP `Cache-Control` dla przeglądarki/proxy), **Output Caching** (.NET 7+, serwerowy cache gotowych odpowiedzi HTTP z omijaniem kontrolera), **`IMemoryCache`** (lokalny RAM jednej instancji) oraz **`IDistributedCache`** (współdzielony cache rozproszony, np. Redis, dla wielu instancji aplikacji).

---

## 1. Porównanie mechanizmów cachingowych

| Mechanizm | Gdzie żyją dane? | Dla kogo? | Kiedy używać? |
| :--- | :--- | :--- | :--- |
| **Response Caching** | Przeglądarka klienta / proxy / CDN. | Klient HTTP (sterowane nagłówkiem `Cache-Control`). | Statyczne/publiczne dane; oszczędza transfer sieciowy. |
| **Output Caching** (.NET 7+) | Pamięć serwera lub Redis. | **Wszystkich klientów** (omija wykonanie kontrolera/Minimal API). | Gdy chcesz skeszować pełny JSON/HTML po stronie serwera, niezależnie od nagłówków klienta. |
| **`IMemoryCache`** | Pamięć RAM **jednej instancji** aplikacji. | Warstwa serwisów/aplikacji. | Szybkie, pojedyncze instancje, małe słowniki/konfiguracja. |
| **`IDistributedCache` / Redis** | Zewnętrzny serwer (np. Redis, SQL Server). | **Wiele instancji** (skalowanie horyzontalne, K8s). | Systemy rozproszone, sesje, współdzielone dane między nodami. |

---

## 2. Jak skonfigurować Output Caching (.NET 7+)?

```csharp
// Program.cs
builder.Services.AddOutputCache(options =>
{
    options.AddBasePolicy(b => b.Expire(TimeSpan.FromSeconds(30)));
    options.AddPolicy("Products", b => b
        .Expire(TimeSpan.FromMinutes(5))
        .SetVaryByQuery("page", "category")
        .Tag("products"));
});

var app = builder.Build();
app.UseOutputCache(); // Po UseCors()!

// Kontroler / Minimal API
app.MapGet("/products", GetProducts)
   .CacheOutput("Products");
```

> [!tip] Cache Stampede (Thundering Herd) i HybridCache
> Gdy wygasa popularny klucz w cache i w tej samej milisekundzie 1000 użytkowników uderza do API, wszyscy naraz odpytują bazę danych (**Cache Stampede**). W nowoczesnym .NET (.NET 9+) problem ten rozwiązuje **`HybridCache`** (łączy szybki lokalny L1 `IMemoryCache` + rozproszony L2 Redis oraz automatycznie blokuje równoległe zapytania dla tego samego klucza!).

---

## 3. Pułapki i zasady produkcyjne

1. **Nigdy nie używaj `Response Caching` dla prywatnych danych użytkownika** bez `Vary` lub `no-store` (ryzyko wycieku danych na współdzielonym proxy).
2. **`IMemoryCache` nie ma automatycznego limitu pamięci** – zawsze ustawiaj `AbsoluteExpirationRelativeToNow` lub `SlidingExpiration`, a najlepiej `SizeLimit` na kontenerze, żeby nie wywołać `OutOfMemoryException`.
3. **Invalidacja cache** to najtrudniejszy problem – w **Output Cache** świetnie sprawdzają się **tagi** (`EvictByTagAsync("products")`).

---

## 4. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Rozróżniam caching po stronie klienta (Response Caching oparty o nagłówki HTTP) od serwerowego Output Caching, który faktycznie omija wykonanie kontrolera i wspiera invalidację przez tagi. W pojedynczej instancji wystarczy `IMemoryCache`, ale przy skalowaniu horyzontalnym przechodzę na `IDistributedCache` z Redisem (lub `HybridCache` w .NET 9+ dla połączenia L1+L2 i ochrony przed Cache Stampede).”*
