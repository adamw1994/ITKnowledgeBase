---
tags:
  - aspnet
  - dotnet
  - webapi
  - middleware
  - filtry
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** Każde żądanie HTTP w ASP.NET Core trafia najpierw do serwera **Kestrel**, następnie przechodzi przez sekwencyjny potok **Middleware** (obsługa wyjątków, HTTPS, CORS, routing, auth), a dopiero na końcu wchodzi w potok **Filtrów MVC** (autoryzacja, zasoby, akcja, wyjątki, wynik). **Kolejność rejestracji Middleware ma krytyczne znaczenie.**

---

## 1. Jak wygląda Request Pipeline (od klienta do kontrolera i z powrotem)?

1. **Kestrel** odbiera surowe żądanie HTTP (w produkcji często stoi za *Reverse Proxy* typu Nginx/IIS/YARP).
2. **Middleware Pipeline** (w `Program.cs`) – każde żądanie przepływa przez middleware'y *od góry do dołu* (a odpowiedź wraca *od dołu do góry*, jak cebula).
3. **Routing (`UseRouting`)** – dopasowuje URL do konkretnego endpointu.
4. **CORS / Auth (`UseCors` → `UseAuthentication` → `UseAuthorization`)** – uwierzytelnienie (kim jesteś?) i autoryzacja (co wolno?).
5. **Filter Pipeline (MVC)** – uruchamia się już *wewnątrz* dopasowanego kontrolera:
   * `Authorization Filters` → `Resource Filters` → **Model Binding & Walidacja** → `Action Filters` → **Metoda kontrolera** → `Action Filters` → `Exception Filters` (jeśli poleciał wyjątek) → `Result Filters`.
6. Serializacja wyniku (np. JSON) i powrót odpowiedzi przez wszystkie middleware'y.

---

## 2. Poprawna kolejność Middleware w `Program.cs`

```csharp
var app = builder.Build();

app.UseExceptionHandler(); // 1. Globalna obsługa wyjątków zawsze na samej górze
app.UseHsts();             // 2. Bezpieczeństwo transportu
app.UseHttpsRedirection();
app.UseStaticFiles();      // 3. Pliki statyczne (opcjonalnie, przed routingiem)
app.UseRouting();          // 4. Rozpoznanie endpointu
app.UseCors("AllowWeb");   // 5. CORS musi być PO UseRouting i PRZED Auth/Cachingiem
app.UseAuthentication();   // 6. Kto to? (np. parsowanie JWT)
app.UseAuthorization();    // 7. Czy ma uprawnienia?
app.UseOutputCache();      // 8. Cache odpowiedzi
app.MapControllers();      // 9. Wykonanie endpointu
```

> [!warning] Antywzorzec z rozmów
> Jeśli wrzucisz `UseAuthorization()` **przed** `UseAuthentication()`, autoryzacja zawsze odrzuci użytkownika (401/403), bo kontekst `HttpContext.User` nie zdążył się jeszcze wypełnić.

---

## 3. Middleware vs Filtry – kiedy co wybrać?

| Cecha | Middleware | Filtry (MVC / Endpoint Filters) |
| :--- | :--- | :--- |
| **Zakres działania** | **Globalny** – działa dla każdego żądania (nawet plików statycznych i błędów 404). | **Lokalny** – działa tylko dla dopasowanego kontrolera/akcji (lub Minimal API). |
| **Dostęp do kontekstu** | Tylko surowy `HttpContext`. | Pełny dostęp do `ModelState`, parametrów akcji, `ActionResult`, atrybutów. |
| **Kiedy używać?** | Globalne logowanie, obsługa wyjątków (`IExceptionHandler`), korelacja (`TraceId`), rate limiting, kompresja, CORS. | Walidacja modelu, autoryzacja specyficzna dla akcji, modyfikacja wyniku kontrolera, audyt konkretnych endpointów. |

**5 typów filtrów (w kolejności wykonywania):**
1. **Authorization Filters** – pierwsze w kolejności; tną żądanie z kodem `401`/`403`.
2. **Resource Filters** – przed Model Bindingiem; idealne do cache'owania lub skracania drogi (*short-circuiting*).
3. **Action Filters** – tuż przed i po wykonaniu metody kontrolera (np. logowanie, walidacja).
4. **Exception Filters** – przechwytują wyjątki rzucone w obrębie kontrolera/akcji (w .NET 8+ często zastępowane przez globalny `IExceptionHandler`).
5. **Result Filters** – tuż przed i po wygenerowaniu odpowiedzi (np. dodawanie nagłówków).

---

## 4. Kestrel i Reverse Proxy

* **Kestrel** to domyślny, wieloplatformowy, bardzo szybki serwer HTTP w ASP.NET Core.
* W produkcji często stawia się go za **Reverse Proxy** (Nginx, IIS, Cloudflare, Azure Application Gateway), który przejmuje terminację TLS, kompresję, ochronę przed DDoS, buforowanie i *load balancing* między wieloma instancjami aplikacji.

---

## 5. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Middleware to globalny potok otaczający każde żądanie HTTP (gdzie kolejność np. `UseRouting` → `UseCors` → `UseAuthentication` → `UseAuthorization` jest kluczowa). Filtry działają już wewnątrz MVC po dopasowaniu endpointu, mając dostęp do `ModelState` i parametrów akcji. Do globalnych cross-cutting concerns jak `TraceId` czy obsługa wyjątków używam Middleware (lub `IExceptionHandler` w .NET 8+), a filtry zostawiam do logiki specyficznej dla kontrolerów.”*
