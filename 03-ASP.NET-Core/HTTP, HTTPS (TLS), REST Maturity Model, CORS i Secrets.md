---
tags:
  - http
  - rest
  - bezpieczenstwo
  - aspnet
  - dotnet
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **HTTPS** łączy szyfrowanie asymetryczne (TLS Handshake – wymiana kluczy i weryfikacja certyfikatu) z symetrycznym (szybki transfer danych). **REST** opiera się na zasobach, metodach HTTP i kodach odpowiedzi (**Richardson Maturity Model** poziomy 0–3). **CORS** to polityka bezpieczeństwa *przeglądarki*, a nie serwera, a **sekrety** lokalnie trzymamy w `user-secrets`, zaś na produkcji w **Azure Key Vault** / zmiennych środowiskowych.

---

## 1. Co się dzieje po wpisaniu `google.com` i jak działa HTTPS (TLS)?

1. **DNS Lookup:** Zamiana domeny na adres IP serwera.
2. **TCP 3-Way Handshake:** `SYN` → `SYN-ACK` → `ACK`.
3. **TLS Handshake (faza asymetryczna):** Serwer wysyła certyfikat z kluczem publicznym; przeglądarka go weryfikuje i obie strony bezpiecznie uzgadniają wspólny **klucz sesji**.
4. **Transmisja HTTPS (faza symetryczna):** Właściwe żądania (`GET / HTTP/1.1` lub HTTP/2/3) są szyfrowane wspólnym kluczem symetrycznym (znacznie szybszym dla CPU).
5. Przeglądarka parsuje HTML i wysyła kolejne żądania po CSS, JS, obrazki.

---

## 2. REST API: GET vs POST, Idempotentność i Kody HTTP

| Metoda | Zastosowanie | Body? | Idempotentna? | Bezpieczna (*Safe*)? |
| :--- | :--- | :--- | :--- | :--- |
| **`GET`** | Odczyt zasobu | Nie | **Tak** | **Tak** |
| **`POST`** | Tworzenie nowego zasobu | Tak | **Nie** | Nie |
| **`PUT`** | Pełna podmiana zasobu | Tak | **Tak** | Nie |
| **`PATCH`** | Częściowa aktualizacja | Tak | Nie zawsze | Nie |
| **`DELETE`** | Usunięcie zasobu | Zazwyczaj nie | **Tak** | Nie |

**Kody odpowiedzi HTTP (podstawa):**
* **`2xx` (Sukces):** `200 OK`, `201 Created` (+ nagłówek `Location`), `204 No Content`.
* **`3xx` (Przekierowania):** `301 Moved Permanently`, `302 Found`, `304 Not Modified`.
* **`4xx` (Błąd klienta):** `400 Bad Request` (błędne dane), `401 Unauthorized` (brak autentykacji – nie wiemy kim jesteś), `403 Forbidden` (wiemy kim jesteś, brak uprawnień), `404 Not Found`, `409 Conflict`, `429 Too Many Requests`.
* **`5xx` (Błąd serwera):** `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`.

---

## 3. REST Maturity Model (Model dojrzałości Richardsona)

* **Poziom 0 (POX – Swamp of POX):** HTTP używane tylko jako tunel (np. jeden endpoint `/api` i wszystko przez `POST` z akcją w JSON/XML – w praktyce RPC).
* **Poziom 1 (Zasoby):** Wprowadzenie osobnych URI dla zasobów (`/users`, `/orders/42`).
* **Poziom 2 (Czasowniki HTTP i kody statusu):** Poprawne użycie `GET`/`POST`/`PUT`/`DELETE` oraz adekwatnych kodów odpowiedzi (`201 Created`, `404 Not Found`). *(To poziom 95% produkcyjnych REST API).*
* **Poziom 3 (HATEOAS):** API zwraca w odpowiedzi linki nawigacyjne opisujące, jakie kolejne akcje są dostępne dla zasobu (np. `cancel`, `pay`).

---

## 4. CORS (*Cross-Origin Resource Sharing*) w ASP.NET Core

* **Co to jest?** Mechanizm bezpieczeństwa **wbudowany w przeglądarkę** (Postman/curl go ignoruje!). Domyślnie przeglądarka blokuje żądania JS do innej domeny/portu/protokołu (*Origin*).
* Dla żądań złożonych (np. z nagłówkiem `Authorization` lub `PUT`/`DELETE`) przeglądarka najpierw wysyła żądanie wstępne **`OPTIONS` (*preflight*)**.
* **Konfiguracja w `Program.cs`:**
```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
        policy.WithOrigins("[https://moja-apka.pl](https://moja-apka.pl)")
              .AllowAnyHeader()
              .AllowAnyMethod());
});

// W pipeline: PO UseRouting(), PRZED UseAuthentication() i UseAuthorization()
app.UseCors("AllowFrontend");
```

---

## 5. Przechowywanie sekretów (Secrets) w .NET Core

* **Lokalnie (deweloper):** **`dotnet user-secrets`** (trzyma `secrets.json` poza repozytorium Git w folderze systemowym użytkownika).
* **Produkcja (chmura/kontenery):** **Azure Key Vault** (podpięty przez `builder.Configuration.AddAzureKeyVault(...)`), zmienne środowiskowe wstrzykiwane z CI/CD / Kubernetes Secrets.
* **Złota zasada:** Nigdy nie commituj connection stringów, kluczy API ani haseł do `appsettings.json` w repozytorium!

---

## 6. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„HTTPS łączy szyfrowanie asymetryczne podczas TLS Handshake (uwierzytelnienie serwera i wymiana klucza) z szybkim szyfrowaniem symetrycznym dla transmisji. Większość komercyjnych API kończy na Poziomie 2 modelu Richardsona (zasoby, poprawne czasowniki i kody HTTP). Wiem też, że `401` to brak uwierzytelnienia, a `403` to brak uprawnień, a CORS to polityka przeglądarki wymuszająca czasem żądanie preflight `OPTIONS` – w ASP.NET Core zawsze konfiguruję go po `UseRouting` i przed `UseAuthentication`.”*
