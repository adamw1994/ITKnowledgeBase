---
tags:
  - csharp
  - exceptions
  - dotnet
  - interview
created: 2026-12-31
aliases:
  - "Wyjatki-i-Przeplyw-Sterowania"
---

# Obsługa Wyjątków w C# (`try-catch-finally`, `throw`, CSE)

> **TL;DR:** Wyjątki służą do obsługi błędów nieoczekiwanych, a nie do sterowania przepływem logiki biznesowej. W bloku `catch` zawsze używaj `throw;` zamiast `throw ex;`, żeby nie zniszczyć oryginalnego `StackTrace`. Blok `finally` wykona się prawie zawsze – poza krytycznymi awariami procesu, takimi jak `StackOverflowException` czy `Environment.FailFast()`.

## 1. Struktura `try...catch...finally`

* `try` – kod, który może rzucić wyjątek.
* `catch` – łapie wyjątki (od najbardziej szczegółowego typu do najbardziej ogólnego, np. `SqlException` przed `Exception`). Można używać filtrów wyjątków: `catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.TooManyRequests)`.
* `finally` – kod sprzątający (np. zwalnianie zasobów).

> [!TIP] Dlaczego `when (...)` jest lepsze niż `if` w środku `catch`?
> Filtr `when` nie rozwija stosu (*stack unwinding*), jeśli warunek nie jest spełniony – zachowuje pełny stan debugowania dla kolejnego bloku `catch`.

### Kiedy blok `finally` się NIE wykona?
1. Wywołanie `Environment.FailFast("krytyczny błąd")`.
2. Przepełnienie stosu (`StackOverflowException`) – proces zostaje natychmiast zabity przez CLR.
3. Krytyczny błąd środowiska wykonawczego (`ExecutionEngineException`, `OutOfMemoryException` w skrajnych sytuacjach).
4. Zabicie procesu z zewnątrz (`SIGKILL` / `kill -9` / brak zasilania).
5. Nieskończona pętla w bloku `try` lub `catch`.

## 2. `throw;` vs `throw ex;`

```csharp
try
{
    ProcessOrder();
}
catch (Exception ex)
{
    _logger.LogError(ex, "Błąd podczas przetwarzania zamówienia");

    throw;    // ✅ DOBRZE: zachowuje oryginalny StackTrace
    // throw ex; // ❌ ŹLE: resetuje StackTrace do TEJ linii!
}
```

Jeśli chcesz owinąć wyjątek we własny typ (np. dodać kontekst domenowy), przekaż oryginalny wyjątek jako `InnerException`:
```csharp
throw new OrderProcessingException("Nie udało się przetworzyć zamówienia", ex);
```

### Call Stack i `StackTrace`

* **Call Stack (stos wywołań)** jest strukturą LIFO utrzymywaną dla wątku. Każde wywołanie metody dodaje ramkę ze stanem potrzebnym do jej wykonania, m.in. argumentami i zmiennymi lokalnymi; powrót z metody usuwa tę ramkę.
* **`StackTrace`** pokazuje ścieżkę wywołań w chwili powstania wyjątku i pomaga znaleźć miejsce błędu. Użycie `throw;` zachowuje oryginalny stos, podczas gdy `throw ex;` resetuje go do miejsca ponownego rzucenia.
* Zbyt głęboka rekurencja może wyczerpać stos i zakończyć proces przez `StackOverflowException`.

## 3. Wyjątki nieprzechwytywalne i CSE (*Corrupted State Exceptions*)

W starszych wersjach .NET Framework istniały wyjątki CSE oznaczające uszkodzenie stanu procesu (np. `AccessViolationException`, `StackOverflowException`).
* **`StackOverflowException`:** w .NET Core / .NET 5+ **nie da się go złapać** w `try...catch` – zawsze kończy proces (zazwyczaj powoduje go nieskończona rekurencja).
* **`OutOfMemoryException`:** teoretycznie można złapać, ale proces jest wtedy w niepewnym stanie i jedyną bezpieczną rzeczą jest logowanie i zamknięcie aplikacji.
* **`AccessViolationException`:** od .NET Core nie jest domyślnie łapany przez zwykłe `catch (Exception)`, bo oznacza naruszenie pamięci na poziomie natywnym.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Wspomnij o koszcie wydajnościowym wyjątków i wzorcu **Result Pattern** (`Result<T>` / `ErrorOr`): *"Wyjątki w C# są kosztowne przy rzucaniu i nie powinny służyć do obsługi przewidywalnych błędów biznesowych, takich jak brak środków na koncie czy błąd walidacji. Tam używam Result Pattern, a wyjątki zostawiam dla sytuacji naprawdę wyjątkowych – jak awaria bazy danych czy błąd sieci."*
* Zaznacz, że na poziomie API najlepiej mieć jeden **globalny handler wyjątków** (np. `IExceptionHandler` w .NET 8+ / `ProblemDetails`), zamiast rozrzucać `try...catch` po każdym kontrolerze.
