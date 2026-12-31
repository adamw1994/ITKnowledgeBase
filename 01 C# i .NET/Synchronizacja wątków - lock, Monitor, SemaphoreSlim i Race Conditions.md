---
tags:
  - csharp
  - dotnet
  - wielowatkowosc
  - lock
  - synchronizacja
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **`lock (obj)`** to cukier składniowy dla `Monitor.Enter` / `Monitor.Exit` w bloku `try...finally`. **Nigdy nie używaj w `lock` typu wartościowego (`struct`)**, bo boxing stworzy za każdym razem nowy obiekt i blokada przestanie działać. W nowoczesnym kodzie **`async/await`** zamiast `lock` używaj **`SemaphoreSlim(1, 1)`** (bo wewnątrz `lock` nie wolno użyć `await`).

---

## 1. Jak działa `lock` pod spodem?

```csharp
private readonly Lock _syncLock = new(); // W .NET 9+ preferowany nowy typ System.Threading.Lock!
// (Starszy standard: private readonly object _syncLock = new();)

public void Increment()
{
    lock (_syncLock)
    {
        _counter++;
    }
}
```

Dla klasycznego `object`, kompilator rozwija `lock` do:
```csharp
bool lockTaken = false;
try
{
    Monitor.Enter(_syncLock, ref lockTaken);
    _counter++;
}
finally
{
    if (lockTaken) Monitor.Exit(_syncLock);
}
```

**Dlaczego NIE wolno używać `struct` wewnątrz `lock`?**
* `Monitor.Enter` przyjmuje `object`.
* Przekazanie `struct` powoduje **boxing** – na stercie za każdym razem alokowany jest **nowy, niezależny obiekt**.
* Każdy wątek blokuje swój własny obiekt → **brak jakiejkolwiek synchronizacji**.

**Na czym również NIE blokować?**
* `lock(this)` – kod zewnętrzny może też zablokować na tej samej instancji (ryzyko deadlocka).
* `lock(typeof(MyClass))` – współdzielone w całej domenie aplikacji.
* `lock("moj_string")` – przez *string interning* dwa różne miejsca w aplikacji mogą zablokować ten sam obiekt!

---

## 2. Dlaczego `lock` nie działa z `async/await`?

Kompilator C# **zabroni** użycia `await` wewnątrz bloku `lock`.
* Powód: `Monitor` jest przypisany do **konkretnego wątku**. Po `await` metoda może zostać wznowiona na **zupełnie innym wątku z `ThreadPool`**, co uniemożliwiłoby poprawne wywołanie `Monitor.Exit()`.

**Rozwiązanie w kodzie asynchronicznym: `SemaphoreSlim(1, 1)`**
```csharp
private readonly SemaphoreSlim _semaphore = new(1, 1);

public async Task UpdateAsync(CancellationToken ct)
{
    await _semaphore.WaitAsync(ct);
    try
    {
        await DoAsyncWorkAsync(ct);
    }
    finally
    {
        _semaphore.Release();
    }
}
```

---

## 3. Inne narzędzia synchronizacji w .NET (ściągawka)

* **`Interlocked`** (`Interlocked.Increment(ref _count)`): Atomowe operacje na prostych liczbach bez ciężkich blokad (najszybsza synchronizacja na poziomie instrukcji CPU).
* **`ConcurrentDictionary<K, V>`, `ConcurrentQueue<T>`**: Bezpieczne wątkowo kolekcje – zamiast ręcznego `lock` wokół zwykłego `Dictionary`.
* **`ReaderWriterLockSlim`:** Pozwala na **wielu jednoczesnych czytelników**, ale tylko jednego pisarza (świetne, gdy odczytów jest 99%, a zapisów 1%).
* **`Lazy<T>`:** Najprostszy i w 100% *thread-safe* sposób na implementację wzorca Singleton lub kosztownej leniwej inicjalizacji.

---

## 4. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Klasyczny `lock` opiera się na `Monitor` i wymaga prywatnego obiektu referencyjnego (od .NET 9 dedykowanego typu `Lock`). Nigdy nie blokuję na `struct` (boxing), `this` ani na `string` (interning). W kodzie asynchronicznym nie używam `lock`, tylko `SemaphoreSlim` z `WaitAsync` i `try...finally`. Dla prostych liczników wybieram atomowy `Interlocked`, a dla współdzielonych kolekcji typy z `System.Collections.Concurrent`.”*
	