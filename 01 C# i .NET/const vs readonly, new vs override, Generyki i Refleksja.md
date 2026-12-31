---
tags:
  - csharp
  - dotnet
  - oop
  - generyki
  - refleksja
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **`const`** to stała czasu kompilacji (wpisana na sztywno w IL u konsumenta), a **`readonly`** to stała czasu wykonania (można ją ustawić w konstruktorze). **`override`** realizuje polimorfizm, a **`new`** go zrywa (ukrywa metodę bazową). **Generyki** w .NET są materializowane w *runtime* przez JIT (brak *type erasure* jak w Javie), a **Refleksja** pozwala badać/wywoływać typy w *runtime* kosztem wydajności.

---

## 1. `const` vs `readonly`

| Cecha | `const` | `readonly` |
| :--- | :--- | :--- |
| **Kiedy znana jest wartość?** | W czasie **kompilacji** (*compile-time*). | W czasie **wykonania** (*runtime*). |
| **Gdzie można przypisać?** | Wyłącznie w miejscu deklaracji. | W deklaracji lub **w konstruktorze**. |
| **Czy jest statyczna?** | Tak, niejawnie `static`. | Nie (domyślnie per instancja; można dodać `static readonly`). |
| **Jakie typy obsługuje?** | Tylko prymitywy, `string`, `enum` (oraz `null` dla ref). | **Dowolny typ** (np. `DateTime`, `TimeSpan`, własna klasa/DTO). |
| **Ryzyko wersjonowania (DLL)** | Wartość jest **wypiekana bezpośrednio** w kodzie wywołującym. Zmiana w bibliotece wymaga **rekompilacji** projektów zależnych! | Wartość jest odczytywana z biblioteki w *runtime* – wystarczy podmienić `.dll`. |

```csharp
public class Config
{
    public const int MaxRetries = 3; // Stała kompilacji, niejawnie static
    public readonly DateTime CreatedAt; // Może być inna dla każdej instancji
    public static readonly TimeSpan DefaultTimeout = TimeSpan.FromSeconds(30);

    public Config()
    {
        CreatedAt = DateTime.UtcNow; // OK
        // MaxRetries = 5;           // BŁĄD kompilacji
    }
}
```

> [!warning] Pułapka seniorska
> Jeśli wystawiasz publiczną stałą w paczce NuGet i może się ona kiedyś zmienić – użyj **`public static readonly`**, a nie `public const`. W przeciwnym razie klienci nadal będą mieli wkompilowaną starą wartość, dopóki sami nie przebudują swojego projektu.

---

## 2. `override` vs `new` (nadpisywanie vs ukrywanie metod)

| Cecha | `override` (nadpisywanie) | `new` (ukrywanie / *hiding*) |
| :--- | :--- | :--- |
| **Polimorfizm** | **Działa** – wywoła się metoda z rzeczywistego typu obiektu. | **Przerwany** – wywoła się metoda zależna od *typu zmiennej*. |
| **Wymagania na metodzie bazowej** | Musi być `virtual`, `abstract` lub `override`. | Działa nawet bez `virtual` w klasie bazowej. |

```csharp
class Base
{
    public virtual void Print() => Console.WriteLine("Base");
}

class ChildOverride : Base
{
    public override void Print() => Console.WriteLine("Override");
}

class ChildNew : Base
{
    public new void Print() => Console.WriteLine("New");
}

Base a = new ChildOverride();
Base b = new ChildNew();

a.Print(); // "Override" (polimorfizm działa)
b.Print(); // "Base"     (new ukryło metodę tylko dla typu ChildNew)
```

---

## 3. Generyki (*Generics*) – jak działają pod spodem w .NET?

Generyki (`List<T>`, `Dictionary<TKey, TValue>`, `Task<T>`) zapewniają **bezpieczeństwo typów (*type safety*)**, eliminują duplikację kodu i **zapobiegają boxingowi** dla typów wartościowych.

**Kiedy powstaje konkretny typ? (Różnica względem Javy i C++):**
* Kompilator C# generuje w IL **otwarty szablon generyczny**.
* Dopiero kompilator **JIT w czasie wykonania (*runtime*)** tworzy fizyczny kod maszynowy (*reified generics*):
  * Dla **typów referencyjnych** (`List<string>`, `List<User>`) JIT generuje **jeden współdzielony** kod maszynowy (wszystkie referencje mają ten sam rozmiar wskaźnika).
  * Dla **typów wartościowych** (`List<int>`, `List<double>`) JIT generuje **osobny, dedykowany** kod maszynowy dla każdego typu – dzięki temu nie ma boxingu!

---

## 4. Refleksja (*System.Reflection*)

Mechanizm pozwalający aplikacji **inspekcjonować i modyfikować własną strukturę w *runtime***: odczytywać atrybuty, tworzyć instancje typów (`Activator.CreateInstance`), wywoływać metody, a nawet sięgać do prywatnych pól.

* **Gdzie się tego używa?** Kontenery DI, ORM-y (EF Core), serializatory JSON, testy jednostkowe, biblioteki typu AutoMapper/MediatR.
* **Wady:** Jest znacznie wolniejsza od zwykłych wywołań, omija sprawdzanie typów na etapie kompilacji i utrudnia *trimming* / **Native AOT**.
* **Alternatywa seniorska:** W nowoczesnym .NET zamiast refleksji na *hot-pathach* używa się **Source Generators** (generowanie kodu w czasie kompilacji, np. `System.Text.Json`), skompilowanych **Expression Trees** albo cachowania delegatów.

---

## 5. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„`const` to stała wypiekana w IL u konsumenta w czasie kompilacji, dlatego w bibliotekach dla wartości mogących się zmienić wolę `static readonly`. `override` zachowuje polimorfizm w v-table, podczas gdy `new` go zrywa i zależy od typu zmiennej. Generyki w .NET są materializowane w runtime przez JIT – współdzielą kod dla referencji, a dla typów wartościowych tworzą dedykowane implementacje bez boxingu. Refleksję traktuję jako narzędzie infrastrukturalne, a na gorących ścieżkach lub pod AOT zastępuję ją Source Generatorami.”*
