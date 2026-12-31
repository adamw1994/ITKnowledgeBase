---
tags:
  - csharp
  - dotnet
  - sql
  - javascript
  - algorytmy
  - system-design
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** Kompletny zbiór zadań praktycznych (kodowanie C#, SQL, JavaScript, refaktoryzacja, pułapki runtime'u oraz *System Design*) podzielony na poziomy Junior, Middle i Senior – gotowy do szybkiej powtórki przed live codingiem.

---

## 1. Poziom Junior

### 1.1. Projekt kalkulatora + dodanie systemu rzymskiego
* **Podejście zgodne z Open/Closed (OCP):** Tworzysz interfejs `ICalculator` z operacjami (`Add`, `Subtract`, itp.) oraz klasę `StandardCalculator`.
* **Rozszerzenie o liczby rzymskie:** Nie modyfikujesz istniejącej klasy – dodajesz nową klasę `RomanCalculator : ICalculator`, która parsuje liczby rzymskie na arabskie, wykonuje obliczenia i zwraca wynik. Do wyboru implementacji możesz użyć wzorca **Factory** lub **Keyed Services** (DI).

### 1.2. Czy liczba jest liczbą pierwszą?
```csharp
public bool IsPrime(int number)
{
    if (number <= 1) return false;
    if (number == 2) return true;
    if (number % 2 == 0) return false;

    int boundary = (int)Math.Floor(Math.Sqrt(number));
    for (int i = 3; i <= boundary; i += 2)
    {
        if (number % i == 0) return false;
    }
    return true;
}
```
* **Złożoność:** $O(\sqrt{n})$ – sprawdzamy tylko dzielniki nieparzyste do pierwiastka kwadratowego z $n$.

### 1.3. Najmniejszy element w tablicy
* **LINQ:** `array.Min()`
* **Ręcznie (bez LINQ):**
```csharp
public int FindMin(int[] array)
{
    ArgumentNullException.ThrowIfNull(array);
    if (array.Length == 0) throw new ArgumentException("Array cannot be empty.");

    int min = array[0];
    for (int i = 1; i < array.Length; i++)
    {
        if (array[i] < min) min = array[i];
    }
    return min;
}
```

### 1.4. Uporządkowanie struktury folderów w systemie plików
* Wykorzystujesz klasy z `System.IO` (`Directory`, `DirectoryInfo`, `File`, `Path`).
* Do przejścia po zagnieżdżonym drzewie katalogów stosujesz **rekurencję** albo **jawny stos (`Stack<string>`)** (bezpieczniejsze dla bardzo głębokich drzew – brak ryzyka `StackOverflowException`).

### 1.5. FizzBuzz
```csharp
public void FizzBuzz()
{
    for (int i = 1; i <= 100; i++)
    {
        if (i % 15 == 0) Console.WriteLine("FizzBuzz");
        else if (i % 3 == 0) Console.WriteLine("Fizz");
        else if (i % 5 == 0) Console.WriteLine("Buzz");
        else Console.WriteLine(i);
    }
}
```

### 1.6. Code Review i refaktoryzacja
* **A. Sprawdzanie pustej tablicy:** Zamiast `if (array.Length > 0) return false; else return true;` (brak sprawdzenia `null` i zbędny `if/else`):
  ```csharp
  public bool IsArrayEmpty(string[]? array) => array is null || array.Length == 0;
  ```
* **B. `GetClass(object url)`:** Wzorzec *early return* + bezpieczne porównanie stringów:
  ```csharp
  protected string GetClass(object? url)
  {
      if (url is null || SiteMap.CurrentNode is null) return string.Empty;

      return string.Equals(SiteMap.CurrentNode.Url, url.ToString(), StringComparison.OrdinalIgnoreCase)
          ? "class=\"active\""
          : string.Empty;
  }
  ```

---

## 2. Poziom Middle

### 2.1. Ciąg Fibonacciego (leniwy iterator)
```csharp
public IEnumerable<int> GenerateFibonacci(int count)
{
    if (count < 1) yield break;
    yield return 0;
    if (count == 1) yield break;
    yield return 1;

    int a = 0, b = 1;
    for (int i = 2; i < count; i++)
    {
        int next = a + b;
        yield return next;
        a = b;
        b = next;
    }
}
```

### 2.2. SQL: Lekarze mający więcej niż $N$ pacjentów
Relacja wiele-do-wielu: `Doctors(Id, Name)`, `Patients(Id, Name)`, tabela łącząca `DoctorPatients(DoctorId, PatientId)`.
```sql
CREATE PROCEDURE GetDoctorsWithMoreThanNPatients
    @PatientCount INT
AS
BEGIN
    SELECT d.Id, d.Name, COUNT(dp.PatientId) AS PatientTotal
    FROM Doctors d
    JOIN DoctorPatients dp ON d.Id = dp.DoctorId
    GROUP BY d.Id, d.Name
    HAVING COUNT(dp.PatientId) > @PatientCount;
END
```

### 2.3. Sprawdzanie duplikatów w kolekcji – $O(n)$
```csharp
public bool HasDuplicates<T>(IEnumerable<T> collection)
{
    var seen = new HashSet<T>();
    foreach (var item in collection)
    {
        if (!seen.Add(item)) return true; // Add() zwraca false, jeśli element już istnieje
    }
    return false;
}
```
* **Alternatywa LINQ (mniej wydajna, więcej alokacji):** `collection.GroupBy(x => x).Any(g => g.Count() > 1)`.

### 2.4. Thread-safe Singleton w C#
```csharp
public sealed class Singleton
{
    private static readonly Lazy<Singleton> _instance = new(() => new Singleton());
    public static Singleton Instance => _instance.Value;
    private Singleton() { }
}
```

### 2.5. Zapis do bazy i wysłanie komunikatu bez utraty danych (*Dual Write*)
* Rozwiązanie: **[[Transactional Outbox]]**. Encja domenowa oraz zdarzenie (np. jako JSON) zapisywane są w **tej samej lokalnej transakcji SQL**. Osobny proces w tle (*background worker*) czyta niewysłane rekordy z tabeli Outbox i publikuje je na brokerze, oznaczając jako wysłane po `ACK`.

### 2.6. Trzy serwisy – gwarancja dostarczenia i brak duplikacji
* Broker komunikatów z semantyką **`at-least-once`** (np. RabbitMQ z `ACK`).
* Ponieważ `at-least-once` może dostarczyć duplikat, konsumenci muszą być **idempotentni** (unikalny `CorrelationId` / `MessageId` zapisywany w tabeli `ProcessedEvents` lub weryfikacja stanu biznesowego przed wykonaniem akcji).

### 2.7. Pułapki w kodzie C#
* **A. Wywołanie metody na `null`:**
  ```csharp
  SomeClass myClass = null;
  myClass.SomeMethod();
  ```
  Zazwyczaj rzuci `NullReferenceException`. **Zadziała**, jeśli `SomeMethod` jest **metodą rozszerzającą (*Extension Method*)**, bo kompilator tłumaczy to na `StaticClass.SomeMethod(myClass)`.
* **B. Zwracanie obiektu utworzonego w `using`:**
  ```csharp
  private SomeClass GetTable()
  {
      using var table = new SomeClass();
      return table; // Dispose() wykona się przed wyjściem z metody!
  }
  ```
  Skompiluje się, ale próba użycia zwróconego obiektu rzuci **`ObjectDisposedException`**.

---

## 3. Poziom Senior

### 3.1. System Design: Serwer FTP / Web serwer / Klon Facebooka
* **Wejście:** DNS → CDN (zasoby statyczne, zdjęcia, wideo) → Load Balancer (Nginx / HAProxy) → API Gateway.
* **Logika:** Bezstanowe mikroserwisy podzielone domenowo (Posty, Użytkownicy, Powiadomienia).
* **Dane:** Cache w **Redisie** (sesje, hot feed), **SQL** pod relacje/transakcje, **NoSQL** (np. Cassandra/ScyllaDB) pod ogromny strumień postów/feed.
* **Asynchroniczność:** Kolejki (**RabbitMQ / Kafka**) do ciężkiej pracy w tle (obróbka zdjęć, generowanie powiadomień, fan-out feedu).

### 3.2. System Design: Licznik umów w *Bidding Service* i partnerów w *Partners Service*
Problem składania danych z wielu mikroserwisów na jednym ekranie:
* **API Composition (API Gateway):** Brama odpytuje oba serwisy i łączy odpowiedź (proste, ale wolniejsze przy dużym ruchu i zależne od dostępności obu usług).
* **CQRS + Materialized View (Read Model):** Serwisy publikują eventy (np. `PartnerAddedToBid`), a osobny model odczytowy aktualizuje zdenormalizowany licznik w swojej bazie – błyskawiczny odczyt jednym zapytaniem.

### 3.3. LINQ: posortowana kolekcja bez duplikatów
```csharp
var result = collection.Distinct().OrderBy(x => x).ToList();
```

### 3.4. Walidacja poprawnego wypełnienia Sudoku (9×9)
* Sprawdzasz 3 warunki, używając `HashSet<int>` (lub maski bitowej) do wykrywania duplikatów cyfr 1–9:
  1. Każdy z 9 wierszy.
  2. Każda z 9 kolumn.
  3. Każdy z 9 podkwadratów 3×3 (`boxRow = (r / 3) * 3`, `boxCol = (c / 3) * 3`).

### 3.5. Własny `Select`, `Where`, `SelectMany` (*Eager Validation* + *Deferred Execution*)
```csharp
public static IEnumerable<TResult> MySelect<TSource, TResult>(
    this IEnumerable<TSource> source,
    Func<TSource, TResult> selector)
{
    ArgumentNullException.ThrowIfNull(source);
    ArgumentNullException.ThrowIfNull(selector);

    return MySelectIterator(source, selector);
}

private static IEnumerable<TResult> MySelectIterator<TSource, TResult>(
    IEnumerable<TSource> source,
    Func<TSource, TResult> selector)
{
    foreach (var item in source)
        yield return selector(item);
}
```
* **Dlaczego 2 metody?** Gdy `yield return` i walidacja są w jednej metodzie, wyjątek `ArgumentNullException` rzuci się dopiero przy pierwszym `foreach`, a nie od razu przy wywołaniu `MySelect(null, ...)`.
* `MyWhere` – ten sam schemat z `if (predicate(item)) yield return item;`.
* `MySelectMany` – ten sam schemat z zagnieżdżoną pętlą `foreach`.

### 3.6. Filtrowanie liczb podzielnych przez $N$, sortowanie malejące
```csharp
public List<int> Filter(IEnumerable<int> collection, int n)
{
    ArgumentNullException.ThrowIfNull(collection);
    if (n == 0) throw new DivideByZeroException("n cannot be zero.");

    return collection
        .Where(x => x % n == 0)
        .OrderByDescending(x => x)
        .ToList();
}
```

### 3.7. JavaScript: Suma wszystkich parzystych elementów tablicy
```javascript
function sumEvenNumbers(arr) {
    return arr
        .filter(num => num % 2 === 0)
        .reduce((sum, current) => sum + current, 0);
}
```

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* W zadaniu kodowym najpierw doprecyzuj kontrakt, przypadki brzegowe i oczekiwaną złożoność, potem implementuj i uzasadniaj kompromisy. W System Design zacznij od wymagań i skali, a dopiero później dobieraj cache, broker, CQRS lub podział na usługi.
