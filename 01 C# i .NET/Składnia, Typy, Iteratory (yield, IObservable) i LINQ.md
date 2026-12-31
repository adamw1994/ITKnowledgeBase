---
tags:
  - csharp
  - linq
  - iterators
  - dotnet
  - interview
created: 2026-12-31
aliases:
  - "Skladnia-Typy-i-Iteratory-CSharp"
---

# Składnia, Typy, Iteratory (`yield`, `IObservable`) i LINQ

> **TL;DR:** `ValueTuple` to lekka struktura na stosie (zamiast referencyjnego `Tuple`), `yield return` tworzy leniwą maszynę stanów zwracającą elementy na żądanie, a `IObservable<T>` odwraca model z *pull* na *push*. W LINQ `FirstOrDefault()` bierze pierwszy pasujący element, a `SingleOrDefault()` rzuca wyjątek, jeśli pasuje więcej niż jeden.

## 1. Przydatne mechanizmy składniowe

| Mechanizm | Jak działa | Kiedy używać |
| :--- | :--- | :--- |
| **`ValueTuple` vs `Tuple`** | `Tuple<T1, T2>` to klasa (alokacja na stercie, pola `Item1`, `Item2`). `ValueTuple` `(int Age, string Name)` to mutowalna struktura (`struct`) z nazwanymi polami. | Zwracanie 2–3 prostych wartości z metody prywatnej bez tworzenia dedykowanego DTO/recordu. |
| **Indeksator (`this[...]`)** | Pozwala indeksować obiekt jak tablicę (`myObj[0]` lub `myObj["key"]`). | Własne kolekcje, cache, wrappery na słowniki. |
| **`[Flags]` na `enum`** | Pozwala łączyć wartości operacjami bitowymi (`\|`, `&`, `HasFlag`). Wartości muszą być potęgami dwójki (`1, 2, 4, 8...`). | Uprawnienia, opcje konfiguracyjne. |
| **`Nullable<T>` (`int?`)** | Struktura opakowująca typ wartościowy i dodająca flagę `bool HasValue`. | Opcjonalne wartości liczbowe/daty (np. kolumny `NULL` w bazie). |

```csharp
[Flags]
public enum Permissions
{
    None   = 0,
    Read   = 1 << 0, // 1
    Write  = 1 << 1, // 2
    Delete = 1 << 2  // 4
}

var userPerms = Permissions.Read | Permissions.Write;
bool canWrite = userPerms.HasFlag(Permissions.Write); // true
```

### Proste typy danych i typy wskaźnikowe (`unsafe`)

W C# wyróżniamy typy wartościowe, referencyjne i wskaźnikowe:
* **Wartościowe:** m.in. typy liczbowe (`byte`, `int`, `long`, `float`, `double`, `decimal`), `bool`, `char`, `struct` i `enum`.
* **Referencyjne:** m.in. `class`, `string`, interfejsy, delegaty i tablice (`T[]`).
* **Wskaźnikowe:** np. `int*` i `byte*`; można ich używać wyłącznie w kontekście `unsafe`. Przydają się głównie w interopie z kodem natywnym i w ściśle uzasadnionych operacjach niskopoziomowych; oznaczają rezygnację z części kontroli bezpieczeństwa pamięci CLR.

## 2. `yield return` – leniwe iteratory

Operator `yield return` pozwala zwracać elementy kolekcji po jednym, bez konieczności budowania całej listy w pamięci. Pod spodem kompilator generuje **maszynę stanów (*state machine*)** implementującą `IEnumerator<T>`.

```csharp
public IEnumerable<int> GetEvenNumbers(int max)
{
    for (int i = 0; i <= max; i++)
    {
        if (i % 2 == 0)
            yield return i; // Zatrzymuje wykonanie i oddaje wartość
    }
}
```
* **Zaleta:** minimalne zużycie pamięci (O(1)), możliwość pracy na nieskończonych strumieniach danych.
* **Pułapka:** kod w metodzie z `yield` wykona się dopiero podczas iteracji (`foreach`, `.ToList()`). Jeśli walidujesz argumenty (np. `ArgumentNullException`), wydziel walidację do metody zewnętrznej, żeby wyjątek poleciał od razu, a nie dopiero w pętli.

## 3. Modele danych: `IEnumerable<T>` vs `IAsyncEnumerable<T>` vs `IObservable<T>`

| Interfejs | Model | Charakter | Typowe użycie |
| :--- | :--- | :--- | :--- |
| **`IEnumerable<T>`** | **Pull** (konsument ciągnie dane) | Synchroniczny | Kolekcje w pamięci, LINQ to Objects. |
| **`IAsyncEnumerable<T>`** | **Pull** (konsument ciągnie dane) | Asynchroniczny (`await foreach`) | Strumieniowanie wierszy z bazy danych / plików / HTTP. |
| **`IObservable<T>`** | **Push** (producent wypycha dane) | Reaktywny (Rx.NET) | Zdarzenia w czasie rzeczywistym, WebSockety, telemetria, UI. |

## 4. LINQ: `FirstOrDefault` vs `SingleOrDefault` oraz Deferred Execution

### `FirstOrDefault()` vs `SingleOrDefault()`
* **`FirstOrDefault(predicate)`:** zatrzymuje się na **pierwszym** pasującym elemencie. Jeśli nie ma żadnego – zwraca `default(T)`. Nie sprawdza, czy istnieją duplikaty.
* **`SingleOrDefault(predicate)`:** oczekuje, że w kolekcji jest **0 lub dokładnie 1** pasujący element. Jeśli znajdzie drugi – rzuca `InvalidOperationException`. (W SQL często wymusza pobranie `TOP(2)` zamiast `TOP(1)`).

### *Deferred Execution* vs *Immediate Execution*
* **Deferred (opóźnione):** metody zwracające `IEnumerable<T>` / `IQueryable<T>` (np. `Where`, `Select`, `OrderBy`) budują tylko **plan zapytania**. Zapytanie wykona się dopiero przy iteracji.
  * *Ryzyko:* wielokrotna iteracja po tym samym `IEnumerable` (np. wywołanie `.Count()`, a potem `foreach`) uruchomi zapytanie/logikę dwa razy (*multiple enumeration*).
* **Immediate (natychmiastowe):** metody zwracające konkretną wartość lub kolekcję (`ToList()`, `ToArray()`, `ToDictionary()`, `Count()`, `First()`, `Any()`) wykonują zapytanie od razu i materializują wynik.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Przy `SingleOrDefault` vs `FirstOrDefault` zaznacz świadomość bazodanową: *"Kiedy szukam po kluczu głównym lub kolumnie `UNIQUE`, w bazie nie potrzebuję dodatkowego narzutu `SingleOrDefault` – `FirstOrDefault` jest bezpieczniejszy i nieco szybszy. `SingleOrDefault` używam tam, gdzie pojawienie się duplikatu jest realnym błędem integralności danych, który chcę od razu wykryć."*
* Przy `yield return` i *Deferred Execution* wspomnij o pułapce **multiple enumeration** i zawsze rozdzielaj warstwę zapytań (np. `IQueryable` w repozytorium) od zmaterializowanych wyników (`ToListAsync()`).
