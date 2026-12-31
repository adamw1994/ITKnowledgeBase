---
tags:
  - architektura
  - ddd
  - mikroserwisy
  - eda
  - dotnet
  - system-design
  - rekrutacja
source: "JavaSenior - DDD Strategiczne"
url: http://www.youtube.com/watch?v=eeP3-xeMVrM
created: 2026-12-03
aliases:
   - Bounded Context
---

> **TL;DR:** **DDD Strategiczne** odpowiada na pytanie *„Co i dlaczego budujemy?”* oraz *„Jak pociąć złożony problem biznesowy na niezależne moduły?”*. Zamiast przekazywać wymagania w „głuchym telefonie” przez analityków, programiści współpracują bezpośrednio z ekspertami domenowymi, dzielą **Problem Space** na subdomeny (*Core, Supporting, Generic*), a w **Solution Space** wyznaczają granice modeli pojęciowych (**Bounded Contexts**) i mapują relacje między nimi (**Context Mapping**).

---

## 1. DDD Strategiczne vs DDD Taktyczne

Większość dyskusji w internecie dotyczy wzorców taktycznych, jednak prawdziwa wartość DDD leży w części strategicznej:

| Wymiar | DDD Strategiczne | DDD Taktyczne |
| :--- | :--- | :--- |
| **Główne pytanie** | *Co i dlaczego budujemy? Gdzie postawić granice?* | *Jak implementujemy kod wewnątrz danego modułu?* |
| **Narzędzia i pojęcia** | *Ubiquitous Language*, *Subdomains*, *Bounded Context*, *Context Map*, *Event Storming* | *Aggregate*, *Entity*, *Value Object*, *Domain Event*, *Repository*, *Domain Service* |
| **Kogo dotyczy?** | Cały zespół (Architekci, Seniorzy, Eksperci Domenowi, Biznes) | Zespół deweloperski pracujący nad konkretnym modułem |
| **Gdzie stosować?** | W całym systemie (od początku projektu) | Wyłącznie w **Core Subdomain** (tam, gdzie jest złożona logika biznesowa) |

### Eliminacja „głuchego telefonu” (*Push* → *Pull*)
W klasycznym modelu kaskadowym analityk zbiera wymagania, tworzy wielostronicową dokumentację (*Push*) i rzuca ją deweloperom. Prowadzi to do zniekształceń, braku kluczowych przypadków brzegowych i marnotrawstwa (implementacji funkcji, których biznes nie potrzebuje).
* **Podejście DDD:** Programista (w roli **Modelarza**) współpracuje bezpośrednio z **Ekspertem Domenowym** (osobą posiadającą wiedzę o biznesie – np. księgową, kierownikiem magazynu, lekarzem, niezależnie od jej stanowiska w firmie) i dociąga wymagania iteracyjnie (*Pull*), często wykorzystując warsztaty **Event Storming**.

---

## 2. Ubiquitous Language (Wszędobylski Język)

**Ubiquitous Language** to wspólny, precyzyjny słownik pojęć biznesowych wypracowany razem przez ekspertów domenowych i programistów.
* **Zasada:** Ten sam język obowiązuje podczas spotkań, w dokumentacji, w testach oraz **bezpośrednio w nazwach klas, metod i zdarzeń w kodzie**.
* **Przykład:** Jeśli biznes mówi *„akceptujemy zamówienie”*, w kodzie agregatu istnieje metoda `order.Accept()`, a nie techniczny setter `order.SetStatus(OrderStatus.Approved)`.
* **Wskazówka praktyczna (AI-Assisted Development):** Utrzymywanie pliku `ubiquitous-language.md` w repozytorium drastycznie podnosi jakość kodu generowanego przez narzędzia AI (Copilot, Cursor, Claude), ponieważ agent od razu rozumie mapowanie pojęć biznesowych na klasy w solucji.

---

## 3. Problem Space: Klasyfikacja Subdomen

W **Przestrzeni Problemu (*Problem Space*)** dzielimy całą domenę biznesową (np. platformę e-commerce lub system klasy Uber) na mniejsze obszary – **Subdomeny** – i klasyfikujemy je według ich znaczenia dla przewagi konkurencyjnej firmy:

| Typ Subdomeny | Charakterystyka | Strategia wytwarzania i inwestycji | Przykład (System typu Uber / E-commerce) |
| :--- | :--- | :--- | :--- |
| **Core Subdomain** *(Kluczowa)* | **Przewaga konkurencyjna firmy** – powód, dla którego klienci wybierają nasz produkt zamiast konkurencji. | Najlepsi deweloperzy w zespole, najwyższa jakość kodu, pełne **DDD Taktyczne**, bogate testy domenowe. | Algorytm dynamicznego dopasowania kierowców i wyceny przejazdów; silnik rekomendacji. |
| **Supporting Subdomain** *(Wspierająca)* | Niezbędna do działania biznesu i specyficzna dla naszej firmy, ale nie stanowi przewagi rynkowej. | Tworzona wewnętrznie prostszymi wzorcami (np. *Transaction Script* / prosty CRUD) lub zlecana na zewnątrz. | Panel zarządzania kierowcami, system ocen i opinii, katalog produktów. |
| **Generic Subdomain** *(Generyczna)* | Problem powtarzalny w każdej firmie na świecie, mimo że technicznie może być bardzo złożony. | **Kupujemy gotowca (SaaS / bibliotekę)** – nie piszemy od zera, bo nie zarabiamy na byciu lepszym w tym obszarze. | Bramki płatności (Stripe/PayU), wysyłka e-maili/SMS, uwierzytelnianie (Entra ID / Auth0). |

---

## 4. Solution Space: Bounded Context (Kontekst Ograniczony)

Gdy przechodzimy z *Problem Space* (co biznes robi) do **Solution Space** (jak układamy kod i moduły), wyznaczamy **Bounded Contexts**.

> [!important] Czym naprawdę jest Bounded Context?
> **Bounded Context to nie „każdy osobny mikroserwis” ani „osobna tabela w bazie”.**
> Bounded Context to **granica lingwistyczna i logiczna w kodzie**, wewnątrz której każde pojęcie z *Ubiquitous Language* ma **jednoznaczne, niezmienne znaczenie** i spójny model.

### Analiza lingwistyczna i unikanie *God Class*
Różni eksperci domenowi często używają tego samego słowa, ale mają na myśli zupełnie inne atrybuty i zachowania:
* Dla eksperta od **Sprzedaży** *Krzesło* to obiekt posiadający cenę, rabat, opis marketingowy i zdjęcie.
* Dla eksperta od **Logistyki / Magazynu** *Krzesło* to paczka o konkretnej wadze, wymiarach gabarytowych i numerze regału (kolor i cena nie mają żadnego znaczenia przy pakowaniu na paletę).

Gdybyśmy zamodelowali jeden wspólny obiekt `Product` dla całej firmy, powstałaby tzw. **God Class** (klasa-bóg) z setkami pól i powiązań, której nikt nie odważy się refaktoryzować.
* **Rozwiązanie DDD:** Tworzymy osobny model `Product` w kontekście `CatalogContext` (z ceną i opisem) oraz osobny model `PackageItem` / `StockItem` w kontekście `LogisticsContext` (z wagą i wymiarami), powiązane jedynie wspólnym identyfikatorem `ProductId`.

---

## 5. Context Mapping (Mapa Kontekstów i Relacje Zespołów)

Ponieważ system składa się z wielu współpracujących ze sobą Bounded Contextów (często rozwijanych przez różne zespoły), tworzymy **Context Map** – wizualizację z lotu ptaka pokazującą zależności organizacyjne i techniczne między modułami.

### Główne wzorce relacji między Bounded Contexts:
1. **Upstream / Downstream (Nadrzędny – Podrzędny):**
   * *Upstream* dostarcza dane/zdarzenia i dyktuje tempo zmian; *Downstream* zależy od Upstreamu i musi dostosować się do jego kontraktów.
2. **Anti-Corruption Layer (ACL – Warstwa Antykorupcyjna):**
   * *Downstream* buduje na swojej granicy translator/adapter, który tłumaczy model *Upstreamu* (lub starego systemu Legacy) na własny, czysty język domenowy. Chroni przed wyciekiem obcych pojęć do naszej domeny.
3. **Conformist (Konformista):**
   * *Downstream* bezkrytycznie akceptuje model *Upstreamu* bez żadnego tłumaczenia (opłacalne tylko wtedy, gdy model Upstreamu jest bardzo prosty lub stanowi standard zewnętrzny).
4. **Open Host Service (OHS) + Published Language (PL):**
   * *Upstream* wystawia ustandaryzowane, publiczne i dobrze udokumentowane API lub kontrakty zdarzeń (np. schematy Protobuf / JSON Schema w [[Schema Registry]]), z których może korzystać wielu konsumentów.
5. **Customer / Supplier (Klient – Dostawca):**
   * Zespół *Upstream* (Dostawca) planuje swoje prace w oparciu o potrzeby zespołu *Downstream* (Klienta) – priorytety są negocjowane wspólnie.
6. **Partnership (Partnerstwo):**
   * Dwa zespoły muszą ściśle koordynować wdrożenia i zmiany, ponieważ ich konteksty rozwijają się razem i oba odnoszą sukces lub porażkę jednocześnie.
7. **Separate Ways (Osobne drogi):**
   * Dwa konteksty nie mają żadnej integracji – koszt połączenia przewyższa korzyści (lepiej zduplikować prostą logikę).

### Przykład Context Map w Mermaid (do trzymania bezpośrednio w repozytorium)

```mermaid
flowchart LR
    Catalog["Catalog Context\n(Core)"] -->|OHS / Published Language\nProductPriceChanged| Sales["Sales & Orders Context\n(Core)"]
    Sales -->|Upstream / Downstream\nOrderPlacedEvent| Logistics["Logistics Context\n(Supporting)"]
    PaymentGateway["External Payment Provider\n(Generic)"] -->|ACL\nAnti-Corruption Layer| Sales
```

---

## 6. Kontekst .NET: Dwa modele tego samego bytu w różnych kontekstach

W ekosystemie .NET (np. w Monolicie Modularnym lub mikroserwisach) każdy Bounded Context posiada własną przestrzeń nazw (lub osobny projekt), własny `DbContext` i własną definicję encji dostosowaną wyłącznie do swoich zachowań:

```csharp
// 1. Kontekst Sprzedaży (Sales.Domain) – liczy się cena, rabat i dostępność w koszyku
namespace Sales.Domain.Products;

public sealed class SellableProduct
{
    public Guid ProductId { get; private set; }
    public decimal UnitPrice { get; private set; }
    public bool IsAvailableForSale { get; private set; }

    public decimal CalculateLineTotal(int quantity, decimal discountPercentage)
    {
        if (!IsAvailableForSale) throw new DomainException("Produkt wycofany ze sprzedaży.");
        return UnitPrice * quantity * (1 - discountPercentage);
    }
}

// 2. Kontekst Logistyki (Logistics.Domain) – liczy się tylko waga i gabaryty przesyłki
namespace Logistics.Domain.Shipment;

public sealed class ShippableItem
{
    public Guid ProductId { get; private set; }
    public double WeightInKg { get; private set; }
    public Dimensions BoxDimensions { get; private set; }

    public bool FitsInStandardParcel() => WeightInKg <= 25.0 && BoxDimensions.Volume <= 0.064;
}
```

---

## 7. Uzupełnienie Seniorskie: Pułapki przy wdrażaniu DDD

* **Błąd 1: Relacja 1:1 między Bounded Context a Mikroserwisem.**
  Każdy mikroserwis powinien być jednym Bounded Contextem, ale **nie każdy Bounded Context musi być osobnym mikroserwisem**. Jeśli zespół liczy 4–6 osób, dzielenie systemu na 12 mikroserwisów zabije produktywność narzutem infrastrukturalnym. Lepiej zacząć od **Monolitu Modularnego**, gdzie każdy Bounded Context to odizolowany moduł z własnym schematem w bazie SQL (np. `sales.*`, `logistics.*`) i komunikacją przez zdarzenia w pamięci, a wydzielać mikroserwisy dopiero wtedy, gdy wymagają tego niezależne skalowanie lub autonomiczne zespoły.
* **Błąd 2: Stosowanie wzorców taktycznych DDD w Generic/Supporting Subdomain.**
  Budowanie bogatych agregatów, obiektów wartości (Value Objects) i Event Sourcingu dla prostego panelu administracyjnego lub słownika miast to klasyczny *overengineering*. Tam zwykły CRUD (np. EF Core lub Dapper) jest w zupełności wystarczający.
* **Błąd 3: Współdzielenie biblioteki `SharedKernel` z encjami domenowymi.**
  Wrzucanie encji bazodanowych lub klas domenowych do wspólnego projektu `Shared.Domain` między modułami natychmiast niszczy autonomię Bounded Contextów i tworzy silne sprzężenie (*Tight Coupling*). W `SharedKernel` mogą znajdować się wyłącznie prymitywy techniczne (np. klasa bazowa `Entity`, `IDomainEvent`, `Result<T>`).

---

## 8. Słowniczek skrótów
* **ACL** (*Anti-Corruption Layer*) – warstwa izolująca i tłumacząca kontrakty zewnętrzne na czysty model własnego Bounded Contextu.
* **Bounded Context** – wyraźna granica (lingwistyczna, logiczna i techniczna), wewnątrz której obowiązuje jeden spójny model domenowy i *Ubiquitous Language*.
* **Event Storming** – technika warsztatowa wymyślona przez Alberto Brandoliniego, służąca do szybkiego odkrywania procesów biznesowych i granic kontekstów wspólnie z ekspertami domenowymi.
* **OHS / PL** (*Open Host Service / Published Language*) – wzorzec integracji polegający na udostępnieniu przez serwis nadrzędny stabilnego, otwartego API oraz ustandaryzowanego schematu wymiany danych.
* **Ubiquitous Language** – wspólny, jednoznaczny język biznesowo-techniczny używany zarówno w rozmowach z biznesem, jak i bezpośrednio w kodzie źródłowym.

---

## 9. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* **Gdy pytają, jak dzielisz duży system na moduły lub mikroserwisy:**
  > *„Zaczynam od DDD Strategicznego, a nie od tabel w bazie danych. Wspólnie z ekspertami domenowymi mapujemy procesy biznesowe (np. za pomocą Event Stormingu), dzielimy domenę na subdomeny Core, Supporting i Generic, a następnie szukamy granic językowych – czyli Bounded Contexts. Jeśli słowo takie jak Produkt czy Klient oznacza zupełnie inny zestaw zachowań i danych w dwóch działach firmy, rozdzielamy je na dwa autonomiczne modele zamiast tworzyć jedną God Class.”*
* **Gdy pytają, jak chronisz swój mikroserwis przed zmianami w innych systemach:**
  > *„Na podstawie Context Mappingu definiujemy relacje Upstream–Downstream. Jeśli integrujemy się z systemem zewnętrznym lub legacy, którego model nie pasuje do naszej domeny, na granicy naszego kontekstu stawiamy Anti-Corruption Layer (ACL) – warstwę tłumaczącą obce kontrakty na nasz wewnętrzny Ubiquitous Language.”*

---

## Powiązane notatki
* [[DDD vs EDA - Jak modelowanie domeny łączy się z komunikacją]]
* [[Command vs Event w Event-Driven Architecture (EDA)]]
* [[Event types]]
* [[Eventual Consistency]]
* [[Transactional Outbox]]
* [[Saga pattern]]