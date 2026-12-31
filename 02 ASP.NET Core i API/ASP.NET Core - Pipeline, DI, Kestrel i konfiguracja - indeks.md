---
tags:
  - aspnetcore
  - kestrel
  - dependency-injection
  - caching
  - interview
created: 2026-12-31
aliases:
  - ASPNetCore-Pipeline-DI-i-Kestrel
---

> **TL;DR:** Kestrel, middleware i filtry opisują obsługę żądania HTTP; DI oraz cache mają osobne cykle życia i kompromisy; CORS i sekrety mają własne granice bezpieczeństwa. Szczegóły są podzielone na notatki tematyczne.

## Tematy

* [[ASP.NET Core - Request Pipeline, Middleware i Filtry]] – Kestrel, reverse proxy, routing, middleware i filtry MVC.
* [[Dependency Injection w ASP.NET Core - Lifetimes, Captive Dependency i Keyed Services]] – lifetimes, captive dependency i rejestracja usług.
* [[Caching w ASP.NET Core - Response, Output, IMemoryCache i IDistributedCache]] – cache odpowiedzi, procesowy i rozproszony.
* [[CORS w ASP.NET Core]] – originy, preflight i kolejność middleware.
* [[Azure Key Vault]] – sekrety i konfiguracja aplikacji.
* [[.NET Runtime i CLR]] – IL, JIT, runtime i .NET Standard.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Podziel problem według odpowiedzialności: HTTP pipeline, cykl życia zależności, cache, polityka przeglądarki, sekrety i runtime .NET. Wskaż kompromisy oraz wpływ konfiguracji na bezpieczeństwo i skalowanie.
