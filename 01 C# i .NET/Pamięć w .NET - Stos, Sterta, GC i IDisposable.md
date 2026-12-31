---
tags:
  - csharp
  - dotnet
  - pamiec
  - gc
  - wydajnosc
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **.NET zarządza pamięcią zarządzaną (*managed*) za pomocą Garbage Collectora (GC)**, dzielącego stertę na generacje (**Gen 0, Gen 1, Gen 2**) oraz **LOH** (*Large Object Heap* $\ge$ 85 000 bajtów). Dla zasobów **niezarządzanych** (połączenia SQL, pliki, sockety) zawsze stosujemy **`IDisposable` / `using`**, a nie finalizatory.

---

## 1. Stos (*Stack*) vs Sterta (*Heap*)

| Cecha | Stos (*Stack*) | Sterta (*Heap*) |
| :--- | :--- | :--- |
| **Struktura** | LIFO (Last In, First Out). | Dynamicznie zarządzany obszar pamięci. |
| **Szybkość alokacji/zwalniania** | Ekstremalnie szybka (przesunięcie wskaźnika stosu). | Wolniejsza (alokacja + późniejsze skanowanie/kompaktowanie przez GC). |
| **Zakres życia** | Osobny stos dla **każdego wątku**; ramka znika wraz z wyjściem z metody. | Wspólna dla całego procesu; obiekty żyją, dopóki istnieje do nich referencja (*GC Root*). |
| **Błąd przepełnienia** | `StackOverflowException` (np. nieskończona rekurencja). | `OutOfMemoryException`. |

---

## 2. Garbage Collector (GC) – jak działa pod spodem?

GC działa w oparciu o **hipotezę generacyjną**: *większość obiektów umiera bardzo młodo* (np. obiekty utworzone na czas jednego żądania HTTP).

* **Gen 0:** Najmłodsze, małe obiekty (świeżo zaalokowane). Kolekcja bardzo częsta i błyskawiczna (milisekundy).
* **Gen 1:** Bufor między krótkotrwałymi a długotrwałymi obiektami (te, które przeżyły Gen 0).
* **Gen 2:** Obiekty długowieczne (np. Singletony, cache, `static`). Pełna kolekcja (*Full GC*) jest najdroższa i powoduje najdłuższe pauzy (*Stop-The-World*).
* **LOH (*Large Object Heap*):** Obiekty o rozmiarze **$\ge$ 85 000 bajtów** (np. duże tablice `byte[]`, ogromne `string`). Alokowane od razu w LOH, zbierane dopiero razem z **Gen 2**. Domyślnie **nie są kompaktowane** (ryzyko fragmentacji pamięci!).

> [!tip] Optymalizacja pod produkcję
> * Zamiast wywoływać `GC.Collect()` (prawie zawsze antywzorzec!), ograniczaj alokacje w gorących ścieżkach: **`ArrayPool<T>`** (zamiast ciągłego `new byte[100_000]`), **`Span<T>` / `Memory<T>`** (wycinki pamięci bez kopiowania), `StringBuilder`.

---

## 3. `IDisposable`, `IAsyncDisposable` i wzorzec `using`

GC **nie wie**, jak zwolnić zasoby spoza .NET (*unmanaged resources*): otwarty plik na dysku, połączenie do bazy danych, `HttpResponseMessage`, uchwyt systemowy. Do tego służy **`IDisposable`**.

```csharp
// Nowoczesna składnia using declaration (C# 8+)
await using var connection = new NpgsqlConnection(connectionString);
await connection.OpenAsync(ct);
// Po wyjściu z metody automatycznie wywoła się DisposeAsync()
```

**Finalizator (`~MyClass()`) – dlaczego unikamy?**
* Nie wiadomo *kiedy* się uruchomi (niedeterministyczny).
* Obiekt z finalizatorem **przeżywa co najmniej jedną dodatkową kolekcję GC** (trafia do kolejki *Finalization Queue* i zostaje promowany do wyższej generacji).
* Używamy go wyłącznie jako „deski ratunku” (*safety net*), gdy sami piszemy wrapper na surowy uchwyt OS (`IntPtr`) – w normalnym kodzie aplikacyjnym korzystamy z `SafeHandle` i samego `IDisposable`.

**Wzorzec Dispose (skrót):**
* W metodzie `Dispose()` zwalniasz zasoby i na końcu wołasz **`GC.SuppressFinalize(this)`**, żeby GC nie wrzucał już obiektu do kolejki finalizacji.

---

## 4. Wycieki pamięci (*Memory Leaks*) w .NET – mimo że jest GC!

GC usuwa tylko obiekty **nieosiągalne z GC Roots** (zmienne statyczne, aktywne wątki, stos). Wyciek powstaje, gdy *nieświadomie trzymasz referencję*:
1. **Eventy (`+=`) bez odpięcia (`-=`):** Obiekt subskrybujący żyje tak długo, jak wydawca (szczególnie gdy wydawca jest `static` / Singletonem).
2. **Nieograniczony `static` cache / `Dictionary`**, do którego ciągle dopisujesz bez polityki wygasania (*eviction* / `IMemoryCache`).
3. **Brak `Dispose()`** na obiektach trzymających zasoby niezarządzane lub `Timer` / `CancellationTokenRegistration`.
4. **Captured variables (Closures)** w długowiecznych lambdach/delegate'ach.

---

## 5. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„GC w .NET wykorzystuje hipotezę generacyjną (Gen 0/1/2) oraz LOH dla obiektów od 85 KB. Na produkcji unikam `GC.Collect()`, a walczę z ciśnieniem na pamięć przez redukcję alokacji (`Span<T>`, `ArrayPool<T>`). Pamiętam też, że GC nie chroni przed wyciekami pamięci — najczęściej wynikają one z nieodpiętych eventów, rosnących kolekcji statycznych albo niezwalnianych zasobów niezarządzanych przez `using`/`IDisposable`.”*
