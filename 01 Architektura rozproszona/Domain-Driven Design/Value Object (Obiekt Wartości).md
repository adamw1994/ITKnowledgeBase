---
tags:
  - architektura
  - ddd
  - oop
  - clean-code
  - dotnet
  - ef-core
  - system-design
  - rekrutacja
source: "[[JavaSenior - Value Object]]"
url: http://www.youtube.com/watch?v=iAPS7licX8Y
created: 2026-12-04
---

> **TL;DR:** **Value Object (Obiekt Wartości)** to niemutowalny (*immutable*), samowalidujący się obiekt z DDD, którego tożsamość definiują wyłącznie jego atrybuty (wartość), a nie unikalny identyfikator w bazie danych. Wyciąganie powiązanych pól (np. kwoty i waluty, zakresu dat, adresu e-mail) do Value Objectów radykalnie podnosi [[Kohezja i Coupling|kohezję]], eliminuje obsesję typów prymitywnych (*Primitive Obsession*) oraz zamyka walidację i logikę domenową w jednym miejscu.

---

## 1. Cztery fundamenty Value Objectu

Wzorzec pochodzi z Domain-Driven Design, ale można go z powodzeniem stosować w każdym projekcie obiektowym (nawet bez wdrażania pełnego DDD):

1. **Tożsamość przez wartość (*Structural Equality*):**
   * Dwa banknoty o nominale `50 PLN` są dla siebie w pełni wymienne – nie interesuje nas, który egzemplarz trzymamy, liczy się tylko jego wartość.
   * Dwa obiekty `Address("Wrocław", "50-101", "Rynek 1")` są sobie równe (`Equals == true`), jeśli wszystkie ich pola składowe mają identyczne wartości.
2. **Niemutowalność (*Immutability*):**
   * Po utworzeniu instancji Value Objectu **nie można zmienić jego stanu** (brak publicznych setterów).
   * Każda operacja modyfikująca (np. `money.Add(otherMoney)` lub `dateRange.ExtendByDays(7)`) nie mutuje istniejącego obiektu, lecz **zwraca nową instancję** przechodzącą ponownie przez walidację w konstruktorze.
   * *Korzyść:* Pełne bezpieczeństwo wielowątkowe (*thread-safety*), brak ukrytych efektów ubocznych (*side effects*) i banalne testowanie jednostkowe.
3. **Samowalidacja (*Self-Validation / Always-Valid Domain Model*):**
   * Value Object pilnuje własnych niezmienników (*invariants*) już w momencie tworzenia (w konstruktorze lub statycznej metodzie fabrykującej `Create(...)`).
   * Jeśli obiekt istnieje w pamięci, to z definicji jest **w 100% poprawny** (np. nie istnieje ujemny `Money` ani `DateRange`, w którym `EndDate < StartDate`). Eliminuje to rozproszone instrukcje `if` powielane w dziesiątkach serwisów.
4. **Brak własnego cyklu życia w bazie danych:**
   * Value Object nie posiada własnego klucza głównego (`Id`) i nie istnieje samodzielnie w bazie – jest zawsze częścią składową **Encji** lub **Agregatu**.

---

## 2. Value Object vs Encja (Entity) – *Context is the King*

| Cecha | Value Object (Obiekt Wartości) | Entity (Encja) |
| :--- | :--- | :--- |
| **Kryterium równości** | Wartości wszystkich pól składowych (*Structural Equality*) | Unikalny identyfikator `Id` (*Reference / Identifier Equality*) |
| **Mutowalność** | **Niemutowalny** (*Immutable*) – zmiana tworzy nowy obiekt | **Mutowalna** – stan zmienia się w czasie przez metody biznesowe |
| **Cykl życia** | Zależny od encji nadrzędnej (brak osobnej tabeli) | Niezależny cykl życia i ciągłość w czasie (persystencja w bazie) |
| **Walidacja** | Wewnątrz konstruktora / metody fabrykującej przy tworzeniu | Wewnątrz metod zmieniających stan agregatu (ochrona niezmienników) |

> [!important] Ten sam koncept może być Value Objectem lub Encją zależnie od kontekstu!
> * **Pieniądz (`Money`):** W systemie e-commerce kwota `50 PLN` to **Value Object** (liczy się tylko wartość i waluta). W systemie mennicy państwowej lub banku centralnego ten sam banknot posiada unikalny numer seryjny i status (*w obiegu / wycofany*) – tam jest **Encją**.
> * **Książka:** Dla czytelnika wypożyczającego tytuł *„Clean Code”* to **Value Object** (interesuje go autor i tytuł). Dla systemu bibliotecznego konkretny fizyczny egzemplarz z kodem kreskowym i stanem (*wypożyczona / zniszczona*) to **Encja**.

---

## 3. Jakie problemy rozwiązuje Value Object w kodzie?

1. **Eliminacja *Primitive Obsession* (Obsesji typów prymitywnych):**
   * Zamiast przekazywać w sygnaturze metody `(decimal price, string currency, string email, long customerId, long rewardId)`, gdzie łatwo pomylić kolejność parametrów tego samego typu (`long` z `long`), używamy silnie typowanych obiektów: `(Money price, EmailAddress email, CustomerId customerId, RewardId rewardId)`. Kompilator wyłapie pomyłkę jeszcze przed uruchomieniem kodu.
2. **Enkapsulacja zachowań i ograniczenie powierzchni API:**
   * Zwykły typ `decimal` wystawia dziesiątki operacji matematycznych (dzielenie, potęgowanie, zmiana precyzji), które nie zawsze mają sens biznesowy. Value Object `Money` udostępnia wyłącznie operacje dozwolone w domenie (np. `Add`, `Subtract`, `ApplyDiscount` z odpowiednią polityką zaokrąglania bankowego).
3. **Wzrost kohezji i redukcja obciążenia kognitywnego:**
   * Gdy w encji `Reward` widzisz pola `StartDate` i `EndDate` oraz metody `IsAvailableAt()` i `ExtendEndDate()`, wydzielenie ich do `DateRange` odciąża główną encję i pozwala przetestować logikę dat w izolacji w 5 sekund.

---

## 4. Kontekst .NET: Implementacja i Persystencja w EF Core

### A. Jak modelować Value Object w nowoczesnym C# (.NET 8 / 9 / 10)?
Najlepszym narzędziem w C# jest `record` (referencyjny – gdy Value Object ma kilka pól lub jest często przekazywany) lub `readonly record struct` (wartościowy – gdy opakowuje pojedynczy prymityw, np. `Money` czy `OrderId`, ponieważ nie alokuje pamięci na stercie / GC!):

```csharp
// 1. Value Object oparty o 'record' (automatyczne Equals, GetHashCode, ToString oraz 'with')
public sealed record Money
{
    public decimal Amount { get; }
    public string Currency { get; }

    private Money(decimal amount, string currency)
    {
        Amount = amount;
        Currency = currency;
    }

    // Statyczna metoda fabrykująca (Static Factory Method) – czytelniejsza niż rzucanie wyjątków z konstruktora
    public static Money Create(decimal amount, string currency)
    {
        if (amount < 0)
            throw new DomainException("Kwota nie może być ujemna.");

        if (string.IsNullOrWhiteSpace(currency) || currency.Length != 3)
            throw new DomainException("Niepoprawny kod waluty ISO (wymagane 3 znaki, np. PLN).");

        var rounded = Math.Round(amount, 2, MidpointRounding.ToEven);
        return new Money(rounded, currency.ToUpperInvariant());
    }

    public Money Add(Money other)
    {
        if (Currency != other.Currency)
            throw new DomainException($"Nie można sumować różnych walut: {Currency} oraz {other.Currency}.");

        return new Money(Amount + other.Amount, Currency);
    }
}

// 2. Strongly-Typed ID jako 'readonly record struct' (zero alokacji na stercie!)
public readonly record struct OrderId(Guid Value)
{
    public static OrderId New() => new(Guid.NewGuid());
    public static OrderId Empty => new(Guid.Empty);
}
```

### B. Zapis do bazy danych w Entity Framework Core (`ComplexProperty` vs `OwnsOne`)
W EF Core Value Objecty mapuje się jako dodatkowe kolumny w tabeli encji nadrzędnej (np. `Orders.TotalPrice_Amount`, `Orders.TotalPrice_Currency`):
* **EF Core 8+ (`ComplexProperty` – zalecane):** Natywne wsparcie dla Value Objectów (zarówno `record`, jak i `struct`). Rozwiązuje dawne problemy z `OwnsOne` (m.in. pozwala na współdzielenie tej samej instancji Value Objectu między dwoma właściwościami encji bez błędów trackera EF Core!).
* **EF Core 7 i starsze (`OwnsOne`):** Starszy mechanizm (*Owned Entity Types*), który pod spodem traktował Value Object jak ukrytą encję ze sztucznym kluczem obcym.

```csharp
// Konfiguracja w IEntityTypeConfiguration<Order> (EF Core 8+)
builder.ComplexProperty(o => o.TotalPrice, priceBuilder =>
{
    priceBuilder.Property(m => m.Amount)
        .HasColumnName("TotalAmount")
        .HasPrecision(18, 2);

    priceBuilder.Property(m => m.Currency)
        .HasColumnName("Currency")
        .HasMaxLength(3);
});
```

---

## 5. Uzupełnienie Seniorskie: Pułapki Produkcyjne w .NET

* **Pułapka 1: Serializacja JSON (`System.Text.Json`) i walidacja na granicy API.**
  Nie wystawiaj Value Objectów bezpośrednio jako modeli wejściowych w kontrolerach REST API (`[FromBody] CreateOrderRequest`). Jeśli klient przyśle niepoprawny JSON, konstruktor Value Objectu rzuci wyjątek domenowy zamiast zwrócić ładny błąd walidacji HTTP `400 Bad Request` (`ValidationProblemDetails`).
  * *Zasada:* Na granicy API przyjmuj płaskie **DTO** z prymitywami (`decimal Amount, string Currency`), zwaliduj format (np. przez **FluentValidation**), a dopiero w warstwie aplikacji/domeny zamień je na silnie typowane Value Objecty.
* **Pułapka 2: Zbyt wczesne wprowadzanie *Strongly-Typed IDs* wszędzie.**
  Opakowywanie każdego klucza obcego w `CustomerId`, `OrderId`, `ProductId` świetnie chroni przed pomyleniem parametrów, ale wymaga napisania konwerterów dla EF Core (`ValueConverter`), JSON-a (`JsonConverter`) oraz Swaggera/OpenAPI. Stosuj je świadomie w złożonych domenach (*Core Subdomain*) zamiast w prostych mikroserwisach CRUD.
* **Pułapka 3: Równość kolekcji wewnątrz C# `record`.**
  Domyślnie `record` w C# porównuje pola przez wartość, **ale dla kolekcji (`List<T>`, `T[]`) sprawdza równość referencji**! Jeśli Value Object zawiera listę (np. listę tagów lub współrzędnych), musisz nadpisać `Equals` i `GetHashCode` używając `SequenceEqual`.

---

## 6. Słowniczek skrótów
* **DDD** (*Domain-Driven Design*) – metodyka projektowania oprogramowania skupiona na głębokim modelowaniu logiki biznesowej.
* **DTO** (*Data Transfer Object*) – płaski obiekt pozbawiony zachowań i walidacji domenowej, służący wyłącznie do transportu danych przez sieć (API / Broker).
* **GC** (*Garbage Collector*) – mechanizm automatycznego zarządzania pamięcią w .NET; użycie `readonly record struct` dla małych Value Objectów unika alokacji na stercie (*Heap*) i odciąża GC.
* **Primitive Obsession** – antywzorzec projektowy polegający na używaniu prostych typów (`string`, `int`, `decimal`, `Guid`) do reprezentowania złożonych pojęć domenowych (np. numeru PESEL, kwoty pieniężnej czy adresu e-mail).

---

## 7. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* **Gdy pytają o różnicę między Encją a Value Objectem:**
  > *„Encję identyfikujemy po unikalnym ID i śledzimy jej ciągłość oraz zmiany stanu w czasie. Value Object nie ma własnego ID ani cyklu życia w bazie – jego tożsamość definiują wyłącznie wartości jego atrybutów. Jest w pełni niemutowalny (immutable) i samowalidujący się w momencie utworzenia, dzięki czemu model domenowy jest zawsze w poprawnym stanie.”*
* **Gdy pytają, jak implementujesz Value Objecty w nowoczesnym .NET:**
  > *„W C# wykorzystuję niemutowalne rekordy (record lub readonly record struct dla małych typów jak Strongly-Typed ID, aby uniknąć alokacji na stercie), wystawiając statyczną metodę fabrykującą pilnującą niezmienników. W bazie danych utrwalany jest jako część encji nadrzędnej przy użyciu ComplexProperty w EF Core, natomiast na granicy API zawsze mapujemy go z płaskiego DTO, aby nie wyciekać wyjątków domenowych bezpośrednio do warstwy HTTP.”*

---

## Powiązane notatki
* [[Kohezja i Coupling]]
* [[Domain-Driven Design (DDD) Strategiczne]]
* [[DDD vs EDA - Jak modelowanie domeny łączy się z komunikacją]]
* [[EF Core - Optymalizacja i Wnętrze]]