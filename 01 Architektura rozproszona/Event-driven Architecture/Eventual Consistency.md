---
tags:
  - architektura
  - eda
  - cqrs
  - rest-api
  - bazy-danych
  - dotnet
  - system-design
  - rekrutacja
source: "[[JavaSenior - Eventual Consistency]]"
url: http://www.youtube.com/watch?v=eByMsy8W094
created: 2026-12-03
---

> **TL;DR:** **Eventual Consistency** (spójność ostateczna) oznacza, że po zapisie danych w źródle prawdy (*Write Model*), lokalne projekcje odczytowe (*Read Models*) zaktualizują się z pewnym opóźnieniem. Aby zapobiec sytuacji, w której użytkownik odczyta nieaktualne dane i nadpisze zmiany innego użytkownika (*Lost Update*), stosujemy **Optymistyczne Blokowanie Współbieżności (Optimistic Concurrency)** oparte na wersji zasobu przekazywanej w eventach **ECST** oraz nagłówkach HTTP **`ETag`** i **`If-Match`**.

---

## 1. Na czym polega problem nieaktualnych odczytów (*Stale Reads*)?

W architekturach opartych o [[CQRS]] oraz [[Event-Driven Architecture (EDA)]] rozdzielamy bazę zapisu (źródło prawdy, np. `OrderService`) od zoptymalizowanych modeli odczytowych (projekcji, np. w Elasticsearch, Redis lub bazie innego serwisu), które zasilane są asynchronicznie przez zdarzenia typu **ECST** (*Event-Carried State Transfer*).

### Scenariusz awarii (Problem *Lost Update* przy opóźnionej replikacji):
1. W bazie źródłowej produkt ma stan `quantity = 15`. Stan ten jest zreplikowany do projekcji odczytowej.
2. **Użytkownik A** odczytuje z projekcji `quantity = 15` i wysyła żądanie `PUT` ustawiające nową wartość `quantity = 5` (odjął 10 sztuk). Baza źródłowa zapisuje `5` i emituje event replikujący.
3. W milisekundzie **zanim** event zdąży zaktualizować projekcję odczytową, **Użytkownik B** odpytuje projekcję i nadal widzi nieaktualną wartość `quantity = 15`.
4. Użytkownik B (nieświadomy zmiany Użytkownika A) odejmuje 3 sztuki i wysyła `PUT` z wartością `quantity = 12` do serwisu źródłowego.
5. Bez zabezpieczeń serwis źródłowy bezkrytycznie nadpisuje wartość: zamiast prawidłowego wyniku `15 - 10 - 3 = 2`, w bazie ląduje `12` (**utracona aktualizacja – Lost Update**).

> [!important] Kluczowy wniosek architektoniczny
> Problem nadpisywania cudzych zmian na podstawie nieaktualnego odczytu **nie wynika wyłącznie z Eventual Consistency**! Występuje on w **każdej architekturze klient-serwer (nawet w zwykłym monolicie REST API z jedną bazą SQL)**, ponieważ dane opuszczające transakcję bazodanową i wysłane do przeglądarki użytkownika stają się nieaktualne w momencie zakończenia zapytania `GET`. Różnica polega na tym, że przy asynchronicznej replikacji okno czasowe niespójności (*replication lag*) jest szersze.

---

## 2. Rozwiązanie w REST API: Wersjonowanie zasobu i ETag

Nie możemy utrzymywać otwartej transakcji ani blokady pesymistycznej (*Pessimistic Lock*) w bazie danych przez czas, w którym użytkownik patrzy na formularz w przeglądarce. Zamiast tego rozszerzamy mechanizm **Optimistic Concurrency Control (OCC)** na warstwę komunikacji HTTP:

### Krok 1: Śledzenie wersji w bazie danych
Każda encja w źródle prawdy posiada kolumnę wersji (np. `long Version` inkrementowane przy każdej modyfikacji lub `byte[] RowVersion` w SQL Server / `xmin` w PostgreSQL).

### Krok 2: Wykorzystanie nagłówków HTTP `ETag` i `If-Match`
Zamiast zaśmiecać ciało żądania (*JSON Body*) technicznym polem `version` (co jest szczególnie problematyczne przy żądaniach `PATCH`), używamy standardu protokołu HTTP:
1. **Odczyt (`GET /products/42`):** Backend zwraca dane produktu wraz z nagłówkiem odpowiedzi **`ETag: "5"`** (reprezentującym aktualną wersję encji w bazie).
2. **Modyfikacja (`PUT` lub `PATCH /products/42`):** Klient wysyła zmienione dane wraz z nagłówkiem żądania **`If-Match: "5"`** – co oznacza: *„Zapisz moją zmianę tylko wtedy, gdy zasób na serwerze nadal jest w wersji 5”*.
3. **Weryfikacja po stronie backendu:**
   * Jeśli w bazie nadal jest wersja `5` → backend zapisuje zmianę, podbija wersję na `6` i zwraca `200 OK` z nowym nagłówkiem `ETag: "6"`.
   * Jeśli w międzyczasie inny użytkownik zmienił zasób na wersję `6` → backend odrzuca żądanie kodem **`412 Precondition Failed`** (lub `409 Conflict`). Frontend informuje użytkownika, że dane uległy zmianie w trakcie edycji i należy odświeżyć widok.

> [!tip] Druga rola nagłówka `ETag`: Oszczędność transferu (`If-None-Match` + `304 Not Modified`)
> Nagłówek `ETag` służy również do walidacji pamięci podręcznej (*HTTP Caching*). Gdy klient wysyła kolejne żądanie `GET` z nagłówkiem **`If-None-Match: "5"`**, a zasób nie uległ zmianie (lub hash z DTO jest identyczny), serwer zwraca pustą odpowiedź **`304 Not Modified`** bez ponownego przesyłania JSON-a przez sieć (kluczowe w aplikacjach mobilnych).

---

## 3. Rozwiązanie w Eventual Consistency (Replikacja ECST)

Aby ten sam mechanizm zadziałał w środowisku rozproszonym z osobnymi modelami odczytowymi ([[CQRS]]), łączymy **wersjonowanie encji** ze wzorcem **Event-Carried State Transfer** ([[Event types]]):

1. **Źródło prawdy (`Command / Write Service`):** Przy każdej zmianie encji podbija numer wersji (`Version = 6`) i publikuje zdarzenie ECST zawierające zarówno nowy stan, jak i **numer wersji** (`{ "productId": 42, "quantity": 5, "version": 6 }`).
2. **Projekcja odczytowa (`Query / Read Service`):** Konsument zapisuje stan oraz numer wersji (`Version = 6`) w swojej lokalnej bazie odczytowej (wykonując idempotentny *Upsert* tylko wtedy, gdy `event.Version > local.Version` – chroni to również przed wiadomościami przychodzącymi w złej kolejności!).
3. **Odczyt z projekcji (`GET`):** Serwis odczytowy zwraca klientowi dane z projekcji wraz z nagłówkiem `ETag: "6"`.
4. **Zapis do źródła prawdy (`PUT`):** Klient wysyła modyfikację bezpośrednio do serwisu zapisu z nagłówkiem `If-Match: "6"`. Nawet jeśli klient czytał dane z opóźnionej projekcji (np. w wersji `5`, podczas gdy źródło prawdy ma już wersję `6`), serwis zapisu natychmiast wykryje rozbieżność wersji i odrzuci żądanie kodem `412 Precondition Failed`.

---

## 4. Kontekst .NET: Optymistyczna współbieżność w EF Core i ASP.NET Core

W ekosystemie .NET EF Core posiada natywne wsparcie dla optymistycznego blokowania współbieżności, które w prosty sposób spinamy z nagłówkami `ETag` / `If-Match`:

```csharp
// 1. Encja domenowa z jawnym licznikiem wersji (lub [Timestamp] byte[] RowVersion)
public sealed class Product
{
    public Guid Id { get; init; }
    public int Quantity { get; private set; }

    [ConcurrencyCheck] // EF Core doda "WHERE Id = @id AND Version = @originalVersion" do UPDATE!
    public long Version { get; private set; }

    public void UpdateQuantity(int newQuantity)
    {
        Quantity = newQuantity;
        Version++;
    }
}

// 2. Endpoint w ASP.NET Core (Minimal API) weryfikujący nagłówek If-Match
app.MapPut("/products/{id:guid}", async (
    Guid id,
    UpdateProductRequest request,
    [FromHeader(Name = "If-Match")] string? ifMatchHeader,
    AppDbContext dbContext,
    CancellationToken ct) =>
{
    if (string.IsNullOrWhiteSpace(ifMatchHeader) || !long.TryParse(ifMatchHeader.Trim('"'), out var expectedVersion))
        return Results.StatusCode(StatusCodes.Status428PreconditionRequired); // Brak wymaganego nagłówka

    var product = await dbContext.Products.FirstOrDefaultAsync(p => p.Id == id, ct);
    if (product is null) return Results.NotFound();

    // Weryfikacja wersji przed zapisem (również gdy klient czytał ze starej projekcji!)
    if (product.Version != expectedVersion)
        return Results.StatusCode(StatusCodes.Status412PreconditionFailed);

    product.UpdateQuantity(request.Quantity);

    try
    {
        await dbContext.SaveChangesAsync(ct);
        return Results.Ok();
    }
    catch (DbUpdateConcurrencyException)
    {
        // Wyścig dwóch równoległych żądań na poziomie samej bazy SQL
        return Results.StatusCode(StatusCodes.Status412PreconditionFailed);
    }
});
```

---

## 5. Uzupełnienie Seniorskie: Jak radzić sobie z Eventual Consistency w UX i API?

Optymistyczne blokowanie chroni przed utratą danych przy współbieżnej edycji, ale w systemach rozproszonych musisz znać też inne wzorce łagodzące skutki opóźnionej replikacji dla pojedynczego użytkownika:

### A. Gwarancja *Read-Your-Own-Writes* (Czytaj własne zapisy)
* **Problem:** Użytkownik dodaje komentarz lub zmienia adres dostawy (`POST / PUT`), po czym frontend natychmiast odświeża listę (`GET`), uderza w projekcję odczytową, która jeszcze nie przetworzyła eventu – i użytkownik myśli, że jego zapis zniknął.
* **Rozwiązania:**
  1. **Zwracanie stanu w odpowiedzi na komendę:** Endpoint zapisu (`POST`/`PUT`) zwraca zaktualizowany obiekt DTO od razu w odpowiedzi HTTP (`200 OK` / `201 Created`), dzięki czemu frontend aktualizuje swój stan w pamięci bez ponownego odpytywania projekcji.
  2. **Monotonic Reads / Wersja oczekiwana (`minVersion`):** Backend po zapisie zwraca nagłówek z nową wersją (`Version: 6`), a kolejne żądanie `GET` przekazuje parametr `?minVersion=6`. Jeśli projekcja ma jeszcze wersję `5`, może przez ułamek sekundy poczekać (*short polling*) lub przekierować odczyt awaryjnie do źródła prawdy.

### B. Optimistic UI (Optymistyczny interfejs użytkownika)
* Stosowany w nowoczesnych aplikacjach webowych i mobilnych (np. polubienia, zmiana statusu zadania na tablicy Kanban): frontend zakłada z góry, że operacja zakończy się sukcesem i natychmiast aktualizuje widok dla użytkownika, a w tle wysyła żądanie. Jeśli serwer zwróci błąd (`412` lub `500`), UI cofa zmianę i wyświetla powiadomienie.

### C. Twierdzenie CAP / PACELC – świadomy kompromis
* Akceptując *Eventual Consistency* (czyli rezygnując ze ścisłej spójności **Strong Consistency** na każdym węźle odczytowym), zyskujemy wysoką dostępność (**Availability**) i niskie opóźnienia (**Low Latency**) przy partycjonowaniu sieci (zgodnie z twierdzeniem **CAP** i jego rozszerzeniem **PACELC**). Kluczem jest dopasowanie modelu spójności do domeny: stan magazynu przy finalizacji płatności wymaga *Strong Consistency*, ale liczba polubień pod postem czy katalog produktów świetnie działa na *Eventual Consistency*.

---

## 6. Słowniczek skrótów
* **CAP / PACELC** – twierdzenia systemów rozproszonych opisujące kompromisy między spójnością (*Consistency*), dostępnością (*Availability*), odpornością na podział sieci (*Partition Tolerance*) i opóźnieniami (*Latency*).
* **ECST** (*Event-Carried State Transfer*) – wzorzec zdarzenia integracyjnego przenoszącego pełny stan zasobu (wraz z jego wersją) do modeli odczytowych.
* **ETag** (*Entity Tag*) – nagłówek HTTP identyfikujący konkretną wersję zasobu, używany do wykrywania konfliktów edycji (`If-Match`) oraz walidacji cache (`If-None-Match`).
* **OCC** (*Optimistic Concurrency Control*) – optymistyczne sterowanie współbieżnością zakładające brak konfliktów podczas odczytu i weryfikujące wersję rekordu dopiero w momencie zapisu.
* **Stale Read** – odczyt nieaktualnych (przestarzałych) danych z repliki lub cache'u, który jeszcze nie zsynchronizował najnowszej zmiany ze źródła prawdy.

---

## 7. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* **Gdy pytają, jak radzisz sobie z problemem nieaktualnych danych w Eventual Consistency:**
  > *„Problem nadpisywania zmian na podstawie nieaktualnego odczytu (Lost Update) występuje w każdej architekturze klient-serwer, a Eventual Consistency jedynie poszerza okno czasowe replikacji. Rozwiązujemy to poprzez Optymistyczne Blokowanie Współbieżności: źródło prawdy inkrementuje numer wersji encji przy każdej zmianie i przesyła go w zdarzeniach ECST do projekcji odczytowych. Projekcja zwraca tę wersję klientowi w nagłówku HTTP ETag, a klient przy zapisie odsyła ją w nagłówku If-Match – dzięki czemu serwis zapisu natychmiast odrzuci przestarzałą modyfikację kodem 412 Precondition Failed.”*
* **Gdy pytają o problem znikających danych tuż po zapisie (Read-Your-Own-Writes):**
  > *„Aby uniknąć sytuacji, w której użytkownik po zapisie odświeża stronę i nie widzi swojej zmiany z powodu opóźnienia projekcji CQRS, zwracamy zaktualizowany stan DTO bezpośrednio w odpowiedzi na żądanie zapisu lub przekazujemy oczekiwaną wersję zasobu (minVersion) przy kolejnym odczycie.”*

---

## Powiązane notatki
* [[Event types]]
* [[CQRS]]
* [[Command vs Event w Event-Driven Architecture (EDA)]]
* [[Transactional Outbox]]
* [[Saga pattern]]
* [[Idempotency]]