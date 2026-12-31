---
tags:
  - csharp
  - dotnet
  - fundamenty
  - pamiec
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **Value Types** (`struct`, `int`, `bool`, `enum`, `DateTime`) przechowują **samą wartość** i przy przypisaniu/przekazaniu do metody są **kopiowane**. **Reference Types** (`class`, `string`, `array`, `delegate`, `record class`) przechowują **referencję (adres)** do obiektu na stercie – przy przypisaniu kopiujesz tylko adres, więc obie zmienne wskazują na ten sam obiekt.

---

## 1. Kluczowe różnice

| Cecha | Value Type (`struct`, `enum`, prymitywy) | Reference Type (`class`, `string`, tablice) |
| :--- | :--- | :--- |
| **Co zawiera zmienna?** | Bezpośrednio dane (wartość). | Referencję (wskaźnik/adres) do obiektu w pamięci. |
| **Gdzie żyje?** | Zwykle na **stosie (*stack*)**, *chyba że* jest polem klasy, elementem tablicy, lub został zboxowany/przechwycony przez domknięcie (wtedy ląduje na **stercie (*heap*)**!). | Zawsze na **stercie (*heap*)** (sama referencja żyje na stosie lub w innym obiekcie na stercie). |
| **Przypisanie `b = a`** | Tworzy **niezależną kopię** wartości. | Kopiuje **referencję** – zmiana pola przez `b` jest widoczna przez `a`. |
| **Wartość domyślna / `null`** | Zero/domyślne pola (nie może być `null`, chyba że `Nullable<T>` / `int?`). | `null`. |
| **Dziedziczenie** | Nie mogą dziedziczyć po innych structach/klasach (mogą implementować interfejsy). Dziedziczą niejawnie po `System.ValueType`. | Pełne dziedziczenie jednokrotne (klasy bazowe + interfejsy). |
| **Zarządzanie pamięcią** | Czyszczone automatycznie przy wyjściu ze scope'u (jeśli na stosie). | Zarządzane przez **Garbage Collector (GC)**. |

> [!warning] Pułapka rekrutacyjna: „Struct zawsze jest na stosie”
> To **fałsz**! Poprawna odpowiedź seniorska brzmi: *„Typ wartościowy opisuje **semantykę kopiowania**, a nie miejsce w pamięci. Jeśli `struct` jest polem klasy, elementem tablicy, parametrem w metodzie `async` (maszyna stanów) albo jest przechwycony przez lambdę/closure, ląduje na stercie razem z otaczającym obiektem.”*

---

## 2. Boxing i Unboxing (ukryty koszt wydajnościowy)

* **Boxing:** Zamiana typu wartościowego na `object` (lub interfejs, np. `IComparable`). Alokuje nowy obiekt na stercie i kopiuje tam wartość.
* **Unboxing:** Wyciągnięcie wartości z powrotem z `object` (`(int)obj`). Wymaga sprawdzenia typu w runtime i skopiowania wartości.

```csharp
int number = 42;
object boxed = number;      // BOXING: alokacja na stercie + kopia
int unboxed = (int)boxed;   // UNBOXING: rzutowanie + kopia
```

**Gdzie to boli na produkcji?**
* Stare kolekcje niegeneryczne (`ArrayList`, `Hashtable` z `System.Collections`, sprzed generyków w C# 2.0) przechowują elementy jako `object`: nie zapewniają bezpieczeństwa typów i powodują boxing/unboxing wartości. Zastępuj je odpowiednikami generycznymi (`List<T>`, `Dictionary<TKey, TValue>`, `HashSet<T>`) lub kolekcjami współbieżnymi, np. `ConcurrentDictionary<TKey, TValue>`.
* Przekazanie `struct` do metody przyjmującej `object` (np. nieoptymalne logowanie / interpolacja stringów w starszych wersjach .NET).
* Wywołanie metody z interfejsu bezpośrednio na strukturze, jeśli nie użyjesz generycznego ograniczenia `where T : ISomeInterface`.

---

## 3. Kiedy pisać własny `struct` (a kiedy `class`)?

Twórz `readonly struct` (najlepiej `readonly record struct` w nowoczesnym C#), gdy spełnione są **wszystkie** warunki (wytyczne Microsoftu):
* Logicznie reprezentuje **pojedynczą wartość** (jak liczba, współrzędna `Point`, `Money`, `Color`).
* Jest **mały** (zazwyczaj do 16 bajtów).
* Jest **niezmienny (*immutable*)**.
* Nie będzie często boxowany.

Jeśli modelujesz encję z tożsamością lub coś większego – **zawsze `class`**.

### Bezparametrowe konstruktory `struct`

* Przed C# 10 struktury nie mogły deklarować jawnego konstruktora bezparametrowego. Od C# 10 jest to dozwolone.
* `default(MyStruct)` oraz elementy tablicy struktur nadal otrzymują stan wyzerowany; te sposoby inicjalizacji nie wywołują jawnego konstruktora bezparametrowego.
* Projektuj strukturę tak, by stan złożony z samych wartości domyślnych był poprawny (*all-zero valid state*).

---

## 4. `string` – specjalny typ referencyjny i `StringBuilder`

* **`string` jest typem referencyjnym**, ale zachowuje się jak wartościowy, ponieważ jest **niemutowalny (*immutable*)**. Każda operacja typu `s += "abc"` alokuje **nowy obiekt string** na stercie.
* **`StringBuilder`:** Używaj go, gdy składasz tekst w **pętli** lub z nieznanej liczby fragmentów (pracuje na mutowalnym buforze znaków). Dla 2–4 prostych połączeń nowoczesny kompilator C# i tak świetnie optymalizuje interpolację (`$"A: {a}, B: {b}"` przez `DefaultInterpolatedStringHandler`).

---

## 5. `ref`, `in`, `out` (przekazywanie parametrów)

* **`ref`:** Przekazanie zmiennej przez referencję – metoda może ją **odczytać i zmienić**. Zmienna musi być zainicjalizowana przed wywołaniem.
* **`out`:** Metoda **musi** przypisać wartość przed wyjściem (np. `int.TryParse(s, out var result)`).
* **`in`:** Przekazanie przez **referencję tylko do odczytu** (*readonly ref*) – używane głównie przy dużych strukturach (`struct`), żeby uniknąć kosztownego kopiowania w pamięci bez ryzyka mutacji.

---

## 6. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Kluczowa różnica to semantyka kopiowania: typy wartościowe kopiują dane, a referencyjne kopiują adres. Nie mówię, że struct zawsze żyje na stosie, bo jako pole klasy czy w maszynie stanów async trafia na stertę. Przy wydajności pilnuję unikania boxingu (generyki, brak niepotrzebnego rzutowania na `object`/interfejs), używam `readonly record struct` dla małych niezmiennych wartości, a dla gorących ścieżek z tekstem sięgam po `StringBuilder` lub `Span<char>`.”*
