---
tags:
  - csharp
  - data-structures
  - multithreading
  - dotnet
  - interview
created: 2026-12-31
aliases:
  - "Struktury-Danych-Hash-i-Lock"
---

# Struktury Danych pod Spodem (`GetHashCode`, Drzewa, `Stack<T>`) i `lock`

> **TL;DR:** `Dictionary<TKey, TValue>` i `HashSet<T>` opierają się na tablicach mieszających (O(1) w średnim przypadku), dlatego `GetHashCode()` musi być spójny z `Equals()` i oparty na niemutowalnych polach. `SortedDictionary<K, V>` używa drzewa czerwono-czarnego (O(log n)). Instrukcja `lock` w C# to cukier składniowy dla `Monitor.Enter`/`Exit` oparty na `SyncBlockIndex` obiektu referencyjnego – dlatego nie wolno blokować na strukturach (`struct`).

## 1. Funkcja skrótu (`GetHashCode`) i tablice mieszające

### Właściwości idealnej funkcji skrótu
1. **Determinizm:** dla tego samego obiektu (dopóki się nie zmienia) zawsze zwraca tę samą wartość.
2. **Spójność z `Equals()`:** jeśli `a.Equals(b)` jest `true`, to `a.GetHashCode() == b.GetHashCode()` **musi** być `true`. (Odwrotnie nie musi – to kolizja).
3. **Równomierny rozkład (uniform distribution):** minimalizuje liczbę kolizji.
4. **Szybkość:** obliczanie skrótu musi być bardzo tanie obliczeniowo.

### Jak `Dictionary<TKey, TValue>` obsługuje kolizje?
* **Separate Chaining (stosowane w .NET):** tablica *bucketów* wskazuje na wpisy (`entries[]`), które w razie kolizji tworzą jednokierunkową listę wiązaną (w obrębie tablicy wewnętrznej).
* **Open Addressing (adresowanie otwarte):** w razie kolizji szukany jest kolejny wolny slot w tablicy (np. *linear probing*).

> [!WARNING] Mutowalny klucz w `Dictionary`
> Jeśli użyjesz jako klucza obiektu, którego pole biorące udział w `GetHashCode()` zmieni się po wstawieniu do słownika, **zgubisz ten wpis** – słownik będzie go szukał w innym *buckecie*. Dlatego jako kluczy używaj typów niemutowalnych (`string`, `Guid`, `int`, `record`).

## 2. Drzewa zrównoważone i `Stack<T>`

* **`SortedDictionary<TKey, TValue>`:** pod spodem to **drzewo czerwono-czarne (*Red-Black Tree*)** – samobalansujące się drzewo BST. Gwarantuje operacje wstawiania, usuwania i wyszukiwania w czasie **O(log n)** (nawet w najgorszym przypadku) oraz iterację w posortowanej kolejności.
* **`SortedList<TKey, TValue>`:** pod spodem dwie posortowane tablice (mniejsze zużycie pamięci, szybsze wyszukiwanie binarne, ale wolniejsze wstawianie/usuwanie w środku – O(n)).
* **Implementacja `Stack<T>`:** w .NET jest zaimplementowany jako **dynamiczna tablica (`T[] _array`)** z licznikiem `_size` wskazującym szczyt stosu. `Push()` dodaje na koniec i podwaja tablicę, gdy braknie miejsca (zamortyzowane O(1)), a `Pop()` zdejmuje ostatni element (O(1)).

### Bufor kołowy (`RingBuffer`)

Bufor kołowy wykorzystuje stały blok pamięci i indeksy `head` oraz `tail`, które zawijają się po osiągnięciu końca bufora. Operacje odczytu i zapisu mają koszt O(1); użycie istniejącego bufora `Span<T>` pozwala uniknąć dodatkowych alokacji sterty.

```csharp
public ref struct SpanRingBuffer<T>
{
    private readonly Span<T> _buffer;
    private int _head;
    private int _tail;
    private int _count;

    public SpanRingBuffer(Span<T> buffer)
    {
        _buffer = buffer;
        _head = 0;
        _tail = 0;
        _count = 0;
    }

    public bool TryEnqueue(T item)
    {
        if (_count == _buffer.Length) return false;
        _buffer[_tail] = item;
        _tail = (_tail + 1) % _buffer.Length;
        _count++;
        return true;
    }

    public bool TryDequeue(out T? item)
    {
        if (_count == 0) { item = default; return false; }
        item = _buffer[_head];
        _head = (_head + 1) % _buffer.Length;
        _count--;
        return true;
    }
}
```

## 3. Jak działa `lock` pod spodem?
* Przy `lock` zaznacz, że **nie wolno używać `await` wewnątrz bloku `lock`** (wątek może się zmienić po powrocie z `await`). Do kodu asynchronicznego używamy `SemaphoreSlim(1, 1)` z metodą `WaitAsync()`.
* Jeśli pracujesz na .NET 9+, wspomnij o nowym typie `System.Threading.Lock`, który zastępuje blokowanie na zwykłym `object` i redukuje narzut pamięciowy/CPU.
* Przy własnym `RingBuffer` podkreśl pragmatyzm: po `ref struct` i `Span<T>` sięgaj dopiero, gdy profiler (`dotMemory` / `BenchmarkDotNet`) potwierdzi, że alokacje GC są rzeczywistym wąskim gardłem.

W C# słowo kluczowe `lock (syncRoot)` jest tłumaczone przez kompilator na `Monitor.Enter` w bloku `try...finally` (od C# 13 / .NET 9 dla nowego typu `System.Threading.Lock` używany jest szybszy `Lock.EnterScope()`).

```csharp
private readonly object _lock = new(); // W .NET 9+ lepiej: private readonly Lock _lock = new();

public void CriticalSection()
{
    lock (_lock)
    {
        // kod chroniony
    }
}
```

### Co się dzieje w pamięci (CLR)?
* Każdy obiekt referencyjny na stercie ma tzw. **Object Header** (zawiera m.in. `SyncBlockIndex`) oraz wskaźnik na `MethodTable`.
* Gdy wątek wchodzi do `lock (_lock)`, CLR rezerwuje wpis w globalnej tabeli blokad (*SyncBlock table*) i zapisuje jego indeks w nagłówku obiektu `_lock`.
* **Dlaczego nie wolno blokować na `struct`?** Struktura nie ma nagłówka obiektu (`SyncBlockIndex`). Przy próbie użycia jej jako argumentu `lock` musiałaby zostać zapakowana (**boxing**) na stertę – za każdym razem tworząc *nowy*, zupełnie inny obiekt, więc **żadna synchronizacja by nie zadziałała** (kompilator C# nawet na to nie pozwala).
* **Dlaczego nie `lock (this)` ani `lock (typeof(MyClass))` ani `lock ("string")`?** Ponieważ inne klasy mogą zablokować na tym samym obiekcie (np. stringi są internowane w całym procesie), co prowadzi do **deadlocków**. Zawsze używaj dedykowanego pola `private readonly`.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Przy `GetHashCode()` wspomnij o wbudowanej metodzie `HashCode.Combine(Prop1, Prop2)`, która bezpiecznie i szybko miesza bity (zamiast ręcznego `a ^ b`).
* Przy `lock` zaznacz, że **nie wolno używać `await` wewnątrz bloku `lock`** (wątek może się zmienić po powrocie z `await`). Do kodu asynchronicznego używamy `SemaphoreSlim(1, 1)` z metodą `WaitAsync()`.
* Jeśli pracujesz na .NET 9+, wspomnij o nowym typie `System.Threading.Lock`, który zastępuje blokowanie na zwykłym `object` i redukuje narzut pamięciowy/CPU.
