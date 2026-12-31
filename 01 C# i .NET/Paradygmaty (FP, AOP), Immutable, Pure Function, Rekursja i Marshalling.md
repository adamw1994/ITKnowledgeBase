---
tags:
  - csharp
  - paradigms
  - dotnet
  - interview
created: 2026-12-31
aliases:
  - "Paradygmaty-Immutable-i-Marshalling"
---

# Paradygmaty (FP, AOP), `Immutable`, `Pure Function`, Rekursja i Marshalling

> **TL;DR:** Obiekty niemutowalne (*immutable*) nie mogą zmienić stanu po utworzeniu, co eliminuje błędy współbieżności. Czysta funkcja (*pure function*) zawsze zwraca ten sam wynik dla tych samych argumentów i nie ma efektów ubocznych. AOP (programowanie aspektowe) wydziela przekrojowe zadania (*cross-cutting concerns*), a *marshalling* to konwersja danych między kodem zarządzanym (.NET) a niezarządzanym (C/C++/OS API).

## 1. Obiekty niemutowalne (*Immutable*) i Czyste funkcje (*Pure Functions*)

* **Obiekt niemutowalny (*immutable*):** po utworzeniu jego stanu nie można zmienić (np. `string`, `DateTime`, `record` z `init`). Każda „modyfikacja” zwraca nową instancję (np. `record with { Name = "Nowa" }`).
  * *Zalety:* naturalne bezpieczeństwo wielowątkowe (*thread-safe*), brak niespodziewanych efektów ubocznych, idealne jako klucze w `Dictionary` i Value Objecty w DDD.
* **Czysta funkcja (*pure function*):**
  1. Dla tych samych danych wejściowych zawsze zwraca ten sam wynik (determinizm).
  2. Nie wywołuje efektów ubocznych (nie modyfikuje stanu globalnego/pól, nie robi I/O, nie odczytuje `DateTime.Now` bezpośrednio).
  * *Zalety:* banalne testowanie jednostkowe (brak mocków), możliwość *memoizacji* (cache'owania wyników) i bezpiecznego zrównoleglania.

## 2. Paradygmaty: FP i AOP

| Paradygmat | Główna idea | Jak wykorzystujemy w C# / .NET |
| :--- | :--- | :--- |
| **FP (Programowanie Funkcyjne)** | Modelowanie logiki jako składania czystych funkcji i operacji na niemutowalnych danych, bez mutacji stanu. | LINQ (`Select`, `Where`, `Aggregate`), `record`, *pattern matching*, `Func`/`Action`, Result Pattern (`Bind`/`Map`). |
| **AOP (Programowanie Aspektowe)** | Oddzielenie głównej logiki biznesowej od aspektów przekrojowych (*cross-cutting concerns*), takich jak logowanie, walidacja, transakcje, caching, retry. | **Middleware** w ASP.NET Core, **Filtry**, **Dekoratory** (np. z biblioteką *Scrutor*), **`IPipelineBehavior` w MediatR**. |

## 3. Przestrzenie nazw (`namespace`) i Rekursja

* **`namespace`:** logiczne grupowanie typów, które zapobiega konfliktom nazw (np. `MyApp.Domain.Orders.Order` vs `MyApp.Contracts.Order`). Nie musi odpowiadać strukturze folderów, choć jest to dobra praktyka. Od C# 10 stosuje się *file-scoped namespaces* (`namespace MyApp.Domain;`), które zmniejszają wcięcia.
* **Rekursja:** funkcja wywołująca samą siebie. Wymaga **warunku bazowego (stopu)** – bez niego skończy się `StackOverflowException`, bo każde wywołanie odkłada nową ramkę na stosie (*call stack*).
  * *Uwaga w .NET:* kompilator C# nie gwarantuje optymalizacji rekursji ogonowej (*Tail Call Optimization*), dlatego przy bardzo głębokich drzewach/grafach bezpieczniej jest przepisać algorytm na wersję iteracyjną z użyciem własnego `Stack<T>` lub `Queue<T>`.

## 4. Kod zarządzany vs niezarządzany i *Marshalling*

* **Kod zarządzany (*Managed Code*):** kod wykonywany pod kontrolą CLR (Garbage Collector, bezpieczeństwo typów, obsługa wyjątków) – standardowy C#.
* **Kod niezarządzany (*Unmanaged Code*):** kod wykonywany bezpośrednio przez system operacyjny (biblioteki C/C++, Win32 API), gdzie programista sam zarządza pamięcią.
* **Marshalling:** proces konwersji danych (ich układu w pamięci, kodowania znaków, typów) podczas przekazywania ich między światem zarządzanym a niezarządzanym (np. przez **P/Invoke** / `[LibraryImport]` / `[DllImport]`). Przykładowo `string` w .NET (UTF-16 na zarządzanej stercie) musi zostać przekonwertowany na wskaźnik `char*` w kodzie C.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Przy FP zaznacz pragmatyzm: *"C# to język wieloparadygmatowy – nie piszę w nim czystego Haskella, ale chętnie łączę OOP z elementami FP: `record` dla niemutowalnych DTO/Value Objectów, czyste funkcje do logiki kalkulacyjnej i Result Pattern dla błędów biznesowych."*
* Przy AOP od razu pokaż, że znasz czyste rozwiązania w .NET (Middleware, Dekorator, `IPipelineBehavior`) zamiast ciężkiego *IL weavingu* w czasie kompilacji.
