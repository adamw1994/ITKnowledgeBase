---
tags:
  - http
  - rest
  - networking
  - security
  - interview
created: 2026-12-31
aliases:
  - "HTTP-HTTPS-TLS-i-REST"
---

# Cykl Życia HTTP, HTTPS/TLS, REST i Formaty Danych

> **TL;DR:** Wpisanie adresu w przeglądarce uruchamia kolejno: **DNS → TCP (three-way handshake) → TLS handshake (asymetryczny, wymienia klucz sesji) → żądanie HTTP (już szyfrowane symetrycznie)**. REST opiera się na zasobach, metodach HTTP i bezstanowości, a kluczowym elementem niezawodnych API jest **idempotentność** (`Idempotency-Key` dla `POST`).

## 1. Cykl życia żądania HTTP („wpisujesz `google.com`”)

1. **DNS Lookup:** przeglądarka sprawdza cache (swój, OS, router), a w razie braku pyta serwer DNS o zamianę domeny na adres IP.
2. **TCP *Three-Way Handshake*:** nawiązanie niezawodnego połączenia:
   * Klient → Serwer: `SYN`
   * Serwer → Klient: `SYN-ACK`
   * Klient → Serwer: `ACK`
3. **TLS Handshake (dla HTTPS):** weryfikacja certyfikatu serwera i bezpieczne uzgodnienie wspólnego klucza sesji.
4. **Żądanie HTTP:** wysłanie np. `GET / HTTP/2` z nagłówkami (`Host`, `User-Agent`, `Accept`, `Authorization`).
5. **Odpowiedź HTTP:** serwer zwraca kod statusu (np. `200 OK`), nagłówki i ciało (HTML/JSON).
6. **Renderowanie / Zamknięcie:** przeglądarka parsuje odpowiedź; połączenie jest zwykle utrzymywane (*Keep-Alive* / HTTP/2 multiplexing).

## 2. HTTPS i TLS: faza asymetryczna vs symetryczna

| Faza | Rodzaj szyfrowania | Co się dzieje | Dlaczego tak? |
| :--- | :--- | :--- | :--- |
| **TLS Handshake** | **Asymetryczne** (klucz publiczny i prywatny, np. ECDHE/RSA) | Weryfikacja certyfikatu (CA) i bezpieczna wymiana/wyliczenie **klucza sesji**. | Pozwala bezpiecznie ustalić wspólny sekret bez wcześniejszego kontaktu, ale jest wolne obliczeniowo. |
| **Transmisja danych** | **Symetryczne** (np. AES-GCM, ChaCha20) | Cały właściwy ruch HTTP (nagłówki + body) jest szyfrowany jednym wspólnym kluczem sesji. | Jest o rzędy wielkości szybsze i mniej obciąża CPU. |

## 3. REST: metody, kody statusu, Richardson i Idempotentność

### `GET` vs `POST`
* **`GET`:** służy do pobierania zasobów. Parametry w URL (*query string*), brak ciała żądania, **bezpieczny (*safe*) i idempotentny**, może być cache'owany.
* **`POST`:** służy do tworzenia zasobu lub wykonania operacji z efektem ubocznym. Dane w *body*, **nie jest idempotentny** (dwukrotne wysłanie może utworzyć dwa zamówienia).

### Kody odpowiedzi HTTP
* **`2xx` (Sukces):** `200 OK`, `201 Created` (z nagłówkiem `Location`), `202 Accepted` (przetwarzanie asynchroniczne), `204 No Content` (np. po `DELETE`/`PUT`).
* **`3xx` (Przekierowanie):** `301 Moved Permanently`, `302 Found`, `304 Not Modified` (cache).
* **`4xx` (Błąd klienta):** `400 Bad Request` (błąd walidacji), `401 Unauthorized` (brak autentykacji), `403 Forbidden` (brak uprawnień), `404 Not Found`, `409 Conflict` (np. konflikt wersji/stanu), `429 Too Many Requests` (rate limit).
* **`5xx` (Błąd serwera):** `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`.

### Richardson Maturity Model (poziomy REST)
* **Poziom 0 (Swamp of POX):** jeden endpoint (np. `POST /api`), wszystko tunelowane przez body (jak SOAP/RPC).
* **Poziom 1 (Resources):** osobne URI dla zasobów (np. `/orders`, `/users`), ale wciąż często samo `POST`.
* **Poziom 2 (HTTP Verbs):** poprawne użycie metod (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) oraz kodów statusu (`201`, `404`, `409`). *To standard w większości komercyjnych API.*
* **Poziom 3 (HATEOAS):** odpowiedź zawiera linki nawigacyjne do możliwych kolejnych akcji (np. `_links: { cancel: "/orders/1/cancel" }`). W praktyce rzadko wdrażany w pełni.

### Idempotentność w REST
Operacja jest **idempotentna**, jeśli wykonanie jej *N* razy daje dokładnie taki sam stan końcowy serwera, jak wykonanie jej raz.
* Idempotentne z definicji: `GET`, `HEAD`, `PUT`, `DELETE`.
* Nieidempotentne z definicji: `POST` (oraz często `PATCH`).
* **Jak zabezpieczyć `POST` (np. płatność lub utworzenie zamówienia)?** Używając nagłówka **`Idempotency-Key: <UUID>`**. Serwer zapisuje wynik pierwszej operacji powiązany z tym kluczem (np. w Redisie lub tabeli SQL z unikalnym indeksem). Przy ponowieniu żądania z tym samym kluczem zwraca zapisaną odpowiedź bez ponownego wykonania logiki biznesowej.

## 4. Formaty serializacji i pojęcia webowe

| Format | Typ | Charakterystyka i zastosowanie |
| :--- | :--- | :--- |
| **JSON** | Tekstowy | Lekki, czytelny dla człowieka, standard w REST API (`System.Text.Json`). |
| **XML** | Tekstowy | Rozbudowany (schemy XSD, przestrzenie nazw), starsze integracje (SOAP, bankowość). |
| **Protobuf** | Binarny | Bardzo mały rozmiar, szybka serializacja, ścisły kontrakt `.proto` – standard w **gRPC**. |
| **BSON** | Binarny | „Binary JSON” używany m.in. w **MongoDB** (obsługuje dodatkowe typy, np. `ObjectId`, daty). |

* **SPA (*Single Page Application*):** aplikacja webowa (np. React, Angular), która ładuje jeden plik HTML i paczkę JS, a dalsza nawigacja i komunikacja odbywają się asynchronicznie przez API (bez przeładowywania całej strony).
* **Web Service:** usługa udostępniająca komunikację między systemami po sieci (szersze pojęcie obejmujące m.in. REST, SOAP, gRPC).

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Przy **REST** od razu zaznacz: *"Większość produkcyjnych API to w praktyce poziom 2 modelu Richardsona – dobrze zaprojektowane zasoby, poprawne metody/kody HTTP i `ProblemDetails` (RFC 9457) dla błędów. HATEOAS wprowadzam tylko tam, gdzie faktycznie ułatwia ewolucję klienta."*
* Przy **`Idempotency-Key`** wspomnij o **warunkach wyścigu (*race condition*)**: dwa identyczne `POST` mogą trafić równolegle, dlatego klucz idempotentności musi być zabezpieczony unikalnym indeksem w bazie lub atomowym zapisem (`SETNX`) w Redisie.
