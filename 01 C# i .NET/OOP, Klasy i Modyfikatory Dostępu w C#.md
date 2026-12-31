---
tags:
  - csharp
  - oop
  - dotnet
  - interview
created: 2026-12-31
aliases:
  - "OOP-Klasy-i-Modyfikatory"
---

# OOP, Klasy i Modyfikatory Dostępu w C#

> **TL;DR:** C# opiera się na 4 filarach OOP (hermetyzacja, dziedziczenie, abstrakcja, polimorfizm), wszystkie typy dziedziczą po `System.Object`, a wielokrotne dziedziczenie klas jest zablokowane (zastępują je interfejsy i kompozycja). Klasa abstrakcyjna dzieli wspólny stan i logikę („jest czymś”), a interfejs definiuje kontrakt („potrafi coś zrobić”). Klasy statyczne utrudniają testowanie i wprowadzają *tight coupling*.

## 1. Cztery filary OOP

| Filar | Co oznacza | Jak realizujemy w C# |
| :--- | :--- | :--- |
| **Hermetyzacja (Enkapsulacja)** | Ukrycie stanu wewnętrznego i wystawienie tylko bezpiecznego API. | Prywatne pola (`private`), właściwości z `private set`, metody domenowe chroniące niezmienniki. |
| **Dziedziczenie** | Przekazywanie cech i zachowań klasy bazowej do pochodnej (relacja *is-a*). | Składnia `class Dog : Animal`. W C# tylko **jedna** klasa bazowa. |
| **Abstrakcja** | Skupienie się na *co* obiekt robi, a nie *jak* to robi. | `interface`, `abstract class`, ukrywanie szczegółów implementacyjnych. |
| **Polimorfizm** | Różne zachowanie tego samego wywołania w zależności od typu obiektu. | `virtual`/`override` (runtime), przeciążanie metod (compile-time), interfejsy. |

### `System.Object` i brak wielokrotnego dziedziczenia
* Każdy typ w C# (zarówno referencyjny, jak i wartościowy – przez `ValueType`) dziedziczy ostatecznie po `System.Object`. Daje to metody bazowe: `ToString()`, `Equals()`, `GetHashCode()`, `GetType()`, `MemberwiseClone()`.
* **Dlaczego C# nie pozwala na wielokrotne dziedziczenie klas?** Z powodu tzw. **problemu diamentu** (*Diamond Problem*) – niejednoznaczności, którą implementację metody lub które pole wybrać, gdy dwie klasy bazowe dziedziczą po wspólnym przodku. Rozwiązaniem jest **kompozycja ponad dziedziczeniem** oraz implementacja wielu interfejsów.

## 2. Klasa abstrakcyjna vs Interfejs

| Kryterium | Klasa abstrakcyjna (`abstract class`) | Interfejs (`interface`) |
| :--- | :--- | :--- |
| **Relacja** | *Is-a* (jest czymś, np. `EmailNotification` jest `Notification`). | *Can-do* (potrafi coś zrobić, np. `IDisposable`, `IValidator`). |
| **Dziedziczenie / implementacja** | Klasa może dziedziczyć tylko po **1** klasie abstrakcyjnej. | Klasa może implementować **wiele** interfejsów. |
| **Stan i konstruktory** | Może mieć pola i konstruktory. | Brak pól instancyjnych i konstruktorów. |
| **Modyfikatory dostępu** | Dowolne (`public`, `protected`, `private`, `internal`). | Domyślnie `public` (w C# 8+ możliwe też `private`/`protected` przy domyślnych implementacjach). |
| **Domyślna implementacja** | Tak (metody wirtualne lub zwykłe). | Od C# 8 tak (*Default Interface Methods*), ale używa się ostrożnie. |

## 3. Klasa zwykła vs Klasa statyczna

* **Klasa zwykła:** można tworzyć jej instancje (`new`), implementować interfejsy, wstrzykiwać przez Dependency Injection (DI) i łatwo mockować w testach.
* **Klasa statyczna (`static class`):** nie można jej tworzyć ani po niej dziedziczyć, wszystkie składowe są `static`, żyje przez cały cykl życia aplikacji (`AppDomain`).

> [!WARNING] Antywzorzec w kodzie biznesowym
> Używanie klas statycznych do logiki biznesowej (np. `PriceCalculator.Calculate()`) lub dostępu do I/O (`FileHelper.Save()`) wprowadza **silne sprzężenie (*tight coupling*)** i uniemożliwia podmianę implementacji w testach jednostkowych. Klasy statyczne rezerwuj dla **czystych funkcji (*pure functions*)** oraz **metod rozszerzających (*extension methods*)**.

## 4. Modyfikatory dostępu w C#

| Modyfikator | Ta sama klasa | Klasa pochodna (ten sam assembly) | Dowolna klasa (ten sam assembly) | Klasa pochodna (inne assembly) | Dowolna klasa (inne assembly) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `public` | Tak | Tak | Tak | Tak | Tak |
| `internal` | Tak | Tak | Tak | Nie | Nie |
| `protected internal` | Tak | Tak | Tak | Tak | Nie |
| `protected` | Tak | Tak | Nie | Tak | Nie |
| `private protected` | Tak | Tak | Nie | Nie | Nie |
| `private` | Tak | Nie | Nie | Nie | Nie |

> [!TIP]
> Domyślny modyfikator dla klasy w przestrzeni nazw to `internal`, a dla składowych klasy (pól, metod) to `private`. W nowoczesnych projektach .NET warto świadomie zamykać klasy domenowe/serwisy jako `internal` lub `sealed`, jeśli nie są częścią publicznego API biblioteki.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Zamiast recytować podręcznikową definicję 4 filarów OOP, od razu połącz je z utrzymywalnością kodu: *"W praktyce najczęściej preferuję kompozycję nad dziedziczeniem – głębokie hierarchie klas szybko stają się kruche. Klasę abstrakcyjną biorę tylko wtedy, gdy chcę współdzielić stan i szkielet algorytmu (Template Method), a interfejs zawsze na granicach modułów, żeby ułatwić DI i testowanie."*
* Przy modyfikatorach dostępu wspomnij, że `internal` świetnie wspiera budowę **Modularnego Monolitu** (ukrywa implementację modułu przed innymi modułami w tym samym repozytorium).
