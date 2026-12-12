---
tags:
  - architektura
  - oop
  - solid
  - ddd
  - mikroserwisy
  - clean-code
  - dotnet
  - system-design
  - rekrutacja
source: "[[JavaSenior - Kohezja i Coupling]]"
url: http://www.youtube.com/watch?v=WKjzU6XSHHw
created: 2026-12-03
---

> **TL;DR:** **High Cohesion (Wysoka kohezja)** oznacza, że elementy wewnątrz jednego modułu (klasy, pakietu, mikroserwisu) są ze sobą ściśle powiązane biznesowo, zmieniają się razem i realizują jedną spójną odpowiedzialność. **Low Coupling (Niskie sprzężenie)** oznacza minimalizację zależności między różnymi modułami, dzięki czemu zmiana w jednym miejscu nie wymusza lawiny poprawek w całym systemie. Obie te zasady stanowią fundament wzorców GRASP, SOLID, DDD oraz architektury mikroserwisowej.

---

## 1. Czym jest Coupling (Sprzężenie) i jego rodzaje?

**Coupling** to miara stopnia, w jakim jeden moduł zależy od innego modułu (wiedzy o jego wewnętrznej strukturze, implementacji, czasie dostępności czy kontrakcie). W zależności od warstwy abstrakcji modułem może być pojedyncza **klasa**, **przestrzeń nazw / projekt (.csproj)** lub cały **mikroserwis**.

> [!important] Czy da się osiągnąć zerowy Coupling?
> Nie. Gdyby moduły miały zerowe sprzężenie, nie mogłyby się ze sobą komunikować i system nie realizowałby żadnego procesu biznesowego. Celem architekta nie jest eliminacja couplingu do zera, lecz **ograniczenie go do najzdrowszej formy** i skierowanie zależności w stronę stabilnych abstrakcji.

### Hierarchia Couplingu (od najgorszego do najzdrowszego):
1. **Content Coupling (Sprzężenie zawartości – najgorsze):**
   * Moduł A bezpośrednio zagląda w prywatne bebechy modułu B i modyfikuje jego wewnętrzny stan (np. przez refleksję, publiczne pola bez hermetyzacji lub bezpośrednie zapytania SQL do bazy danych innego mikroserwisu).
2. **Temporal Coupling (Sprzężenie czasowe – na poziomie usług):**
   * Serwis A wywołuje serwis B synchronicznie (REST / gRPC). Jeśli serwis B chwilowo nie odpowiada, operacja w serwisie A natychmiast kończy się błędem. Rozwiązaniem jest wprowadzenie [[Message Broker]] (rozdzielenie w czasie).
3. **Semantic / Contract Coupling (Sprzężenie kontraktowe):**
   * Serwisy są rozdzielone w czasie przez broker, ale nadawca wysyła komendę (`ExecutePayment`), więc musi znać istnienie odbiorcy i jego schemat danych. Odwrócenie tej zależności uzyskujemy publikując zdarzenia (`OrderCreated`).
4. **Data / Interface Coupling (Sprzężenie przez dane i abstrakcję – najzdrowsze):**
   * Moduł A komunikuje się z modułem B wyłącznie za pośrednictwem wąskiego, stabilnego interfejsu (lub kontraktu zdarzenia), przekazując jedynie niezbędne prymitywy/dane wejściowe, bez wiedzy o tym, jak moduł B realizuje operację pod spodem.

### Jak obniżać Coupling na różnych poziomach?
* **Poziom klas:** Zasada odwracania zależności (**DIP** z SOLID) – zależymy od interfejsów i stabilnych kontraktów zamiast od konkretnych implementacji.
* **Poziom struktury projektu (Packaging):** Rezygnacja z klasycznego podziału poziomego na warstwy techniczne (`Controllers/`, `Services/`, `Repositories/`, `Models/`), gdzie jedna prosta zmiana biznesowa wymaga otwarcia i modyfikacji 5 folderów naraz. Zamiast tego stosujemy **Package by Feature / Vertical Slice Architecture** (zamykanie całej funkcjonalności w jednym folderze/module).
* **Poziom mikroserwisów:** Wyznaczanie granic według **Bounded Contexts** ([[Domain-Driven Design (DDD) Strategiczne]]) oraz zastępowanie łańcuchów synchronicznych zapytań HTTP asynchroniczną komunikacją opartą o zdarzenia ([[Command vs Event w Event-Driven Architecture (EDA)]]).

---

## 2. Czym jest Cohesion (Kohezja) i jego rodzaje?

**Cohesion** to miara spójności wewnętrznej – określa, na ile pola, metody i klasy wewnątrz jednego modułu należą do siebie logicznie i wspólnie realizują jeden cel biznesowy.

### Hierarchia Kohezji (od najgorszej do najlepszej):
1. **Coincidental Cohesion (Kohezja przypadkowa – najgorsza):**
   * Wrzucenie do jednej klasy (np. `CommonHelpers.cs`, `Utils.cs`) całkowicie niepowiązanych ze sobą metod (formatowanie daty, walidacja NIP-u i wysyłka maila).
2. **Logical Cohesion (Kohezja logiczna):**
   * Grupowanie elementów wyłącznie dlatego, że należą do tej samej kategorii technicznej (np. `MathHelper` zawierający 30 różnych funkcji matematycznych albo folder `Repositories/` zawierający wszystkie repozytoria w systemie). Dopuszczalne dla bibliotek narzędziowych (*utilities*), ale nieoptymalne dla kodu biznesowego.
3. **Functional Cohesion (Kohezja funkcjonalna – cel docelowy):**
   * Wszystkie elementy wewnątrz klasy lub modułu współpracują ze sobą, aby zrealizować **jedną, ściśle określoną funkcjonalność biznesową** (bezpośredni odpowiednik zasady **SRP – *Single Responsibility Principle*** z SOLID).
   * **Złota reguła rozpoznawania:** Jeśli w klasie masz 6 pól i 4 metody, z czego 2 metody operują wyłącznie na polach `A` i `B`, a pozostałe 2 metody operują wyłącznie na polach `C`, `D`, `E`, `F` – masz **niską kohezję** i oczywistego kandydata do wydzielenia osobnej klasy (np. **Value Object** w DDD).

> [!warning] Obiekt domenowy vs Struktura danych (DTO)
> Wysokiej kohezji (łączenia danych z zachowaniami/metodami) szukamy w **obiektach domenowych** (Encjach, Agregatach, Value Objects). Obiekty typu **DTO** (*Data Transfer Object*), kontrakty zdarzeń czy modele zapytań to czyste struktury danych (*Data Structures*) pozbawione zachowań – tam nie ma sensu sztucznie wymuszać metryk kohezji.

---

## 3. Relacja: High Cohesion ↔ Low Coupling (Dwie strony tej samej monety)

Kohezja i sprzężenie są ze sobą nierozerwalnie sprzężone zwrotnie:
* Gdy moduł ma **niską kohezję** (nie ma kompletu danych i logiki do samodzielnego wykonania zadania biznesowego), musi wielokrotnie odpytywać inne moduły o dane i pomocnicze operacje → **automatycznie rośnie Coupling** (*chatty communication*).
* Gdy zamkniemy wszystkie powiązane dane i reguły biznesowe wewnątrz jednego modułu (**High Cohesion**), komunikacja z innymi modułami ogranicza się do pojedynczego wywołania na początku lub na końcu procesu → **automatycznie spada Coupling**.

### Kiedy NIE przesadzać? (Świadomy Trade-off)
Wzorce takie jak Clean Architecture, Hexagonal Architecture czy DDD Taktyczne podnoszą kohezję i obniżają coupling, ale wprowadzają dodatkowy narzut kodu (więcej klas, interfejsów, mapowań).
* **Bogata domena (*Core Subdomain*):** Wysoka kohezja i niski coupling zwracają się wielokrotnie (łatwe testy jednostkowe, bezpieczny refaktoring, praca wielu zespołów równolegle).
* **Prosty CRUD (*Supporting / Generic Subdomain*):** Rozbijanie prostego formularza „zapisz do bazy i wyświetl tabelkę” na 10 warstw abstrakcji to *overengineering* – tam zwykły *Transaction Script* lub prosty endpoint z EF Core jest szybszy i tańszy w utrzymaniu.

---

## 4. Kontekst .NET: Refaktoryzacja pod High Cohesion & Low Coupling

### A. Poziom kodu C#: Podnoszenie kohezji przez wydzielenie `Value Object`
Zamiast trzymać w agregacie `Reward` luźne pola `StartDate` i `EndDate` oraz metody operujące tylko na nich, zamykamy je w niemutowalnym rekordzie/klasie `DateRange` o 100% kohezji:

```csharp
// PRZED: Niska kohezja w klasie Reward (metody dat nie używają PointsCost ani Name)
public class Reward
{
    public string Name { get; private set; }
    public int PointsCost { get; private set; }
    public DateTime StartDate { get; private set; }
    public DateTime EndDate { get; private set; }

    public bool IsAvailableAt(DateTime date) => date >= StartDate && date <= EndDate;
    public void ExtendEndDate(int days) => EndDate = EndDate.AddDays(days);
}

// PO: Wysoka kohezja (Value Object DateRange hermetyzuje walidację i logikę dat)
public sealed record DateRange
{
    public DateTime Start { get; }
    public DateTime End { get; }

    public DateRange(DateTime start, DateTime end)
    {
        if (end < start) throw new DomainException("Data końcowa nie może być wcześniejsza niż początkowa.");
        Start = start;
        End = end;
    }

    public bool Contains(DateTime date) => date >= Start && date <= End;
    public DateRange ExtendByDays(int days) => this with { End = End.AddDays(days) };
}

public class Reward
{
    public string Name { get; private set; }
    public int PointsCost { get; private set; }
    public DateRange ValidityPeriod { get; private set; } // Czysta delegacja odpowiedzialności
}
```

### B. Poziom architektury aplikacji w .NET: Vertical Slices + ArchUnitNET
* **Vertical Slice Architecture:** Zamiast dzielić projekt na `Services/` i `Repositories/`, tworzymy folder `Features/Orders/PlaceOrder/`, w którym obok siebie leżą: `PlaceOrderCommand`, `PlaceOrderValidator`, `PlaceOrderHandler` oraz `PlaceOrderEndpoint`. Zmiana w składaniu zamówienia dotyka jednego folderu.
* **Testy architektury w .NET:** W ekosystemie .NET używamy bibliotek **NetArchTest** lub **ArchUnitNET**, aby w testach jednostkowych CI/CD automatycznie pilnować niskiego couplingu (np. asercja: *„Moduł `Catalog` nie może bezpośrednio referencjonować przestrzeni nazw `Orders.Infrastructure`”*).

---

## 5. Uzupełnienie Seniorskie: Metryki i Analiza Statyczna

Na poziomie Seniora / Architekta nie oceniamy jakości architektury wyłącznie „na oko” – wykorzystujemy narzędzia analizy statycznej (w świecie .NET: **NDepend**, **SonarQube**, wbudowane *Code Metrics* w Visual Studio):

* **Afferent Coupling ($Ca$ – sprzężenie przychodzące):** Liczba zewnętrznych modułów/klas, które zależą od naszego modułu. Wysokie $Ca$ oznacza, że nasz moduł jest kluczowy – każda zmiana w jego publicznym API jest ryzykowna, bo może zepsuć wielu konsumentów.
* **Efferent Coupling ($Ce$ – sprzężenie wychodzące):** Liczba zewnętrznych modułów, od których zależy nasz moduł. Wysokie $Ce$ oznacza wrażliwość na zmiany zewnętrzne.
* **Instability ($I = \frac{Ce}{Ca + Ce}$):** Wskaźnik niestabilności od `0` (maksymalnie stabilny moduł, od którego wszyscy zależą, np. `Domain.Abstractions`) do `1` (maksymalnie niestabilny moduł na obrzeżach systemu, np. `WebApi`). **Zasada Stabilnych Zależności (SDP):** Moduły niestabilne powinny zależeć od stabilnych, nigdy odwrotnie!
* **LCOM (*Lack of Cohesion of Methods*):** Metryka mierząca, jak bardzo metody w klasie współdzielą pola. Wysoki wynik LCOM to sygnał ostrzegawczy, że klasę należy rozbić na mniejsze klasy lub Value Objects.

> [!tip] Złota zasada zależności (Stable Dependencies)
> Zawsze lepiej zależeć od **5 klas/interfejsów, które zmieniają się raz na dwa lata**, niż od **2 klas, które zmieniają się co tydzień**.

---

## 6. Słowniczek skrótów
* **DIP** (*Dependency Inversion Principle*) – piąta zasada SOLID mówiąca, że moduły wysokiego poziomu nie powinny zależeć od modułów niskiego poziomu, lecz oba powinny zależeć od abstrakcji.
* **DTO** (*Data Transfer Object*) – prosty obiekt służący wyłącznie do przenoszenia danych między warstwami lub przez sieć, pozbawiony logiki biznesowej.
* **GRASP** (*General Responsibility Assignment Software Patterns*) – zbiór 9 fundamentalnych zasad projektowania obiektowego (zdefiniowanych przez Craiga Larmana), wśród których kluczowe są *High Cohesion* i *Low Coupling*.
* **LCOM** (*Lack of Cohesion of Methods*) – metryka jakości kodu określająca brak spójności między metodami a polami wewnątrz klasy.
* **SDP** (*Stable Dependencies Principle*) – zasada projektowania pakietów/modułów mówiąca, że kierunek zależności powinien zawsze prowadzić w stronę bardziej stabilnych modułów.

---

## 7. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* **Gdy pytają, jak organizujesz strukturę projektu i dzielisz kod na moduły:**
  > *„Kieruję się zasadami High Cohesion i Low Coupling. Unikam klasycznego podziału poziomego na foldery Services i Repositories w złożonych domenach, ponieważ rozbija on pojedynczą funkcję biznesową na wiele pakietów i zwiększa coupling. Zamiast tego stosuję Vertical Slice Architecture lub podział na Bounded Contexts, zamykając dane i operujące na nich zachowania razem (np. w postaci agregatów i Value Objects), a komunikację między modułami opieram na stabilnych interfejsach lub zdarzeniach.”*
* **Gdy pytają, jak w praktyce kontrolujesz dług techniczny i zależności w dużej solucji .NET:**
  > *„Poza Code Review pilnujemy granic architektonicznych automatycznie w pipeline CI/CD przy użyciu testów architektury (np. NetArchTest / ArchUnitNET), blokując niedozwolone referencje między modułami. Dodatkowo analizujemy metryki takie jak Efferent/Afferent Coupling oraz LCOM (np. w NDepend lub SonarQube), aby wyłapywać klasy typu God Class zanim zaczną blokować rozwój systemu.”*

---

## Powiązane notatki
* [[Domain-Driven Design (DDD) Strategiczne]]
* [[DDD vs EDA - Jak modelowanie domeny łączy się z komunikacją]]
* [[Command vs Event w Event-Driven Architecture (EDA)]]
* [[Event types]]
* [[Saga pattern]]