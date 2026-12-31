---
tags:
  - csharp
  - dotnet
  - kolekcje
  - linq
  - iqueryable
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **`IEnumerable<T>`** wykonuje zapytania **w pamięci aplikacji** (*LINQ to Objects*), a **`IQueryable<T>`** buduje **drzewo wyrażeń (*Expression Tree*)**, które dostawca ORM (np. EF Core) tłumaczy na **SQL** i wykonuje po stronie bazy danych. Większość metod LINQ (`Where`, `Select`) jest **leniwa (*deferred execution*)** – wykonują się dopiero przy iteracji (`foreach`) lub materializacji (`.ToList()`, `.Count()`).

---

## 1. Najważniejsze kolekcje i złożoność obliczeniowa (Big O)

| Kolekcja | Co to jest pod spodem? | Odczyt po indeksie / kluczu | Wstawianie / usuwanie | Kiedy używać? |
| :--- | :--- | :--- | :--- | :--- |
| **`T[]` (Array)** | Ciągły blok pamięci o stałym rozmiarze (na stercie). | $O(1)$ | Brak zmiany rozmiaru (wymaga nowej tablicy). | Stała liczba elementów, maksymalna wydajność, bufory. |
| **`List<T>`** | Dynamiczna tablica (gdy brakuje miejsca, alokuje $2\times$ większą i kopiuje dane). | $O(1)$ | Na końcu: amortyzowane $O(1)$; w środku: $O(n)$. | Domyślny wybór w 90% przypadków. |
| **`Dictionary<K, V>`** | Tablica mieszająca (*hash table*) + tablica `Entry[]` do obsługi kolizji. | $O(1)$ (pesymistycznie $O(n)$ przy kolizjach) | $O(1)$ (okazjonalny *rehash* $O(n)$). | Błyskawiczne mapowanie po unikalnym kluczu. |
| **`HashSet<T>`** | Tablica mieszająca przechowująca **unikalne** wartości. | $O(1)$ (`Contains`) | $O(1)$ | Deduplikacja, sprawdzanie przynależności do zbioru. |
| **`LinkedList<T>`** | Dwukierunkowa lista powiązana (węzły rozrzucone na stercie). | $O(n)$ (brak indeksatora) | $O(1)$ (jeśli masz referencję do węzła). | Rzadko – słaba lokalność pamięci (*cache misses*). |
| **`Stack<T>` / `Queue<T>`** | Tablica dynamiczna realizująca **LIFO** / **FIFO** (kolejka kołowa). | Tylko góra/przód $O(1)$ | `Push`/`Pop`, `Enqueue`/`Dequeue` $O(1)$ | Algorytmy, przetwarzanie kolejek, historia/undo. |

> [!tip] Pułapka z `Dictionary<K, V>`
> * Nigdy nie używaj jako klucza obiektu **mutowalnego**, którego pola wpływają na `GetHashCode()`. Jeśli zmienisz pole po dodaniu do słownika, klucz „zniknie” w złym *buckecie*!
> * W kodzie wielowątkowym używaj **`ConcurrentDictionary<K, V>`**, bo zwykły `Dictionary` może się zepsuć (nawet zawiesić w pętli!) przy jednoczesnym zapisie z wielu wątków.

---

## 2. `IEnumerable<T>` vs `IList<T>` vs `IQueryable<T>` vs `IAsyncEnumerable<T>`

* **`IEnumerable<T>` (Pull / synchroniczny):** Podstawowy kontrakt do iterowania „tylko do przodu” (`GetEnumerator()`, `MoveNext()`, `Current`). Nie gwarantuje ani dostępu po indeksie, ani taniego `.Count()`.
* **`IList<T>`:** Dziedziczy po `IEnumerable<T>`, gwarantuje kolekcję w pamięci z dostępem po indeksie (`[i]`), `.Count` w $O(1)$ oraz modyfikację (`.Add()`, `.Remove()`).
* **`IQueryable<T>`:** Dziedziczy po `IEnumerable<T>`, ale przechowuje **Expression Tree** zamiast skompilowanego delegatu (`Func<T, bool>`). Dzięki temu EF Core tłumaczy `.Where(u => u.Age > 18)` na SQL `WHERE Age > 18` i filtruje po stronie bazy danych.
* **`IAsyncEnumerable<T>`:** Asynchroniczny model *pull* (`await foreach`). Idealny do **strumieniowania** dużych zbiorów z bazy danych lub API kawałek po kawałku, bez ładowania wszystkiego do RAM-u naraz.

---

## 3. Odroczone (*Deferred*) vs natychmiastowe (*Immediate*) wykonanie LINQ

* **Odroczone (*Deferred*):** Metody `Where()`, `Select()`, `OrderBy()`, `Take()`, `Skip()` **nie wykonują żadnego zapytania** – budują tylko „przepis” (maszynę stanów z `yield return` lub `Expression Tree`).
* **Natychmiastowe (*Immediate*):** Metody `.ToList()`, `.ToArray()`, `.Count()`, `.First()`, `.Single()`, `.Any()`, `.Sum()` wymuszają **natychmiastowe wykonanie i materializację**.

```csharp
var query = users.Where(u => u.Age >= 18); // Deferred - nic się jeszcze nie wykonało!
users.Add(new User("Jan", 25));

var result = query.ToList(); // Immediate - Jan ZOSTANIE uwzględniony w wyniku!
```

**`yield return` pod spodem:**
Kompilator zamienia metodę z `yield return` na klasę-iterator (maszynę stanów), która zwraca elementy **po jednym na żądanie** – bez alokowania całej listy w pamięci.

---

## 4. `FirstOrDefault()` vs `SingleOrDefault()`

* **`FirstOrDefault()`:** Zwraca pierwszy pasujący element (lub wartość domyślną / `null`). Jeśli pasuje 10 elementów – zignoruje pozostałe 9. Używaj, gdy dopuszczasz wiele dopasowań (np. „najnowsze zamówienie użytkownika”).
* **`SingleOrDefault()`:** Gwarantuje, że pasuje **co najwyżej jeden** element. Jeśli znajdzie 2 lub więcej – rzuca **`InvalidOperationException`**. Używaj tam, gdzie duplikat oznacza błąd integralności danych (np. szukanie po unikalnym e-mailu lub ID).

---

## 5. `Expression Trees` (Drzewa Wyrażeń)

**Expression Tree** to struktura danych reprezentująca **kod jako dane (AST)**. Zamiast kompilować lambdę do kodu IL, kompilator buduje drzewo węzłów (np. operator `GreaterThan`, właściwość `Age`, stała `18`).

* **Główne zastosowania:** ORM-y (EF Core tłumaczy drzewo na SQL), budowanie dynamicznych filtrów w *runtime*, biblioteki mapujące i walidacyjne (FluentValidation).
* `Func<User, bool>` → skompilowany delegat (wykonywany w pamięci C#).
* `Expression<Func<User, bool>>` → drzewo wyrażeń (możliwe do przeanalizowania i przetłumaczenia na SQL przez *Query Provider*).

---

## 6. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„`IEnumerable` filtruje w pamięci przez delegat `Func`, podczas gdy `IQueryable` przekazuje do ORM-a `Expression Tree`, dzięki czemu `QueryProvider` tłumaczy je na SQL. Zwracam uwagę na deferred execution (np. unikanie wielokrotnej enumeracji `IEnumerable` czy zamykania `DbContext` przed materializacją `.ToList()`). Dla dużych strumieni danych sięgam po `IAsyncEnumerable`, a w słownikach pilnuję niemutowalności kluczy i poprawnego `GetHashCode()`.”*
