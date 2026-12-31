---
tags:
  - csharp
  - delegates
  - lambda
  - dotnet
  - interview
created: 2026-12-31
aliases:
  - "Delegaty-Lambda-i-Extension-Methods"
---

# Delegaty, Wyrażenia Lambda i Extension Methods

> **TL;DR:** Delegat to typowany wskaźnik na metodę. W nowoczesnym C# zamiast definiować własne typy `delegate`, używamy wbudowanych generyków: `Action<...>` (nic nie zwraca), `Func<..., TResult>` (zwraca wartość) oraz `Predicate<T>` (zwraca `bool`). Metody rozszerzające (`Extension methods`) to statyczne metody w statycznych klasach, które kompilator tłumaczy na zwykłe wywołanie statyczne – dlatego można je wywołać na referencji `null`.

## 1. `delegate` vs `Action` vs `Func` vs `Predicate`

| Typ | Zwracana wartość | Liczba parametrów | Zastosowanie |
| :--- | :--- | :--- | :--- |
| **`delegate`** | Dowolna | Dowolna | Własny typ delegata (rzadko dziś potrzebny, np. gdy parametry mają `ref`/`out` lub chcemy jawnej nazwy w API). |
| **`Action<T1, ...>`** | `void` | 0–16 | Efekty uboczne (logowanie, callback, publikacja zdarzenia). |
| **`Func<T1, ..., TResult>`** | Ostatni typ generyczny (`TResult`) | 0–16 (+ wynik) | Transformacje, LINQ (`.Select()`, `.Where()`). |
| **`Predicate<T>`** | Zawsze `bool` | 1 | Warunki logiczne (np. w `List<T>.FindAll()`). W praktyce częściej używa się `Func<T, bool>`. |

```csharp
// Własny delegat
public delegate int MathOperation(int a, int b);

// Nowoczesny odpowiednik z Func / Action
Func<int, int, int> add = (a, b) => a + b;
Action<string> log = message => Console.WriteLine(message);
```

> [!TIP] Lambda i domknięcia (*Closures*)
> Jeśli wyrażenie lambda przechwytuje zmienną z zewnętrznego zakresu, kompilator generuje ukrytą klasę (*display class*) na stercie (**alokacja pamięci!**). W ścieżkach krytycznych dla wydajności używaj słowa kluczowego `static` przed lambdą (`static x => x * 2`), aby wymusić brak przechwytywania.

## 2. Multicast Delegate i `event`

* Każdy delegat w C# jest *multicast* – może przechowywać listę metod podpiętych operatorem `+=` (i odpinanych przez `-=`).
* Słowo kluczowe **`event`** to bezpieczna nakładka na delegat: z zewnątrz klasy można tylko subskrybować (`+=`) i odsubskrybować (`-=`), ale nie można nadpisać całej listy (`=`) ani wywołać zdarzenia (`Invoke()`).

> [!WARNING] Wycieki pamięci (*Memory Leaks*)
> Jeśli długo żyjący obiekt (np. Singleton) subskrybuje zdarzenie krótko żyjącego obiektu i nie odepnie się (`-=`), Garbage Collector nie będzie mógł usunąć subskrybenta.

## 3. Metody rozszerzające (*Extension Methods*)

Pozwalają „dopisać” nową metodę do istniejącego typu (nawet `sealed`, jak `string` czy interfejs `IEnumerable<T>`) bez modyfikowania jego kodu źródłowego.

```csharp
public static class StringExtensions
{
    public static bool IsNullOrEmpty(this string? value)
        => string.IsNullOrEmpty(value);
}

// Wywołanie:
string? text = null;
bool result = text.IsNullOrEmpty(); // Zwróci true! Brak NullReferenceException!
```

### Dlaczego wywołanie Extension Method na `null` nie rzuca `NullReferenceException`?
Ponieważ jest to wyłącznie **cukier składniowy (*syntactic sugar*)**. Kompilator zamienia:
```csharp
text.IsNullOrEmpty();
```
na zwykłe wywołanie metody statycznej:
```csharp
StringExtensions.IsNullOrEmpty(text);
```
Jeśli ciało metody samo w sobie nie odwoła się do składowych `value`, kod wykona się bez błędu.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Zaznacz, że w praktyce własne `delegate` definiuje się rzadko, a `Func`/`Action` to standard w DI, LINQ i konfiguracji middleware w ASP.NET Core.
* Przy pytaniu o lambdy koniecznie wspomnij o **domknięciach (*closures*)** i nieoczekiwanych alokacjach na stercie w gorących ścieżkach (oraz o `static` lambda w C# 9+).
* Wspomnij, że nadużywanie Extension Methods dla logiki domenowej ukrywa zależności i pogarsza czytelność (lepiej używać ich do drobnych helperów, konfiguracji `IServiceCollection` typu `AddInfrastructure()` oraz w LINQ).
