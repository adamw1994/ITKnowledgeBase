---
tags:
  - architektura
  - solid
  - wzorce-projektowe
  - oop
  - dotnet
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **SOLID** to 5 zasad projektowania obiektowego ograniczających sprzężenie (*coupling*) i ułatwiających zmiany. **Wzorce GoF** to sprawdzone rozwiązania powtarzalnych problemów – w nowoczesnym .NET większość z nich (Strategy, Decorator, Factory, Observer) spina się naturalnie z kontenerem **Dependency Injection**.

---

## 1. Zasady SOLID (ściągawka z przykładami)

| Litera | Nazwa | O co chodzi? | Antywzorzec → Poprawka |
| :--- | :--- | :--- | :--- |
| **S** | **Single Responsibility** *(SRP)* | Klasa ma **jeden powód do zmiany**. | `Invoice` liczy rabaty, zapisuje do SQL i generuje PDF → rozbij na `Invoice`, `InvoiceRepository`, `InvoicePdfGenerator`. |
| **O** | **Open/Closed** *(OCP)* | Otwarte na **rozszerzenia**, zamknięte na **modyfikacje**. | Wielki `switch` na typ klienta → interfejs `IDiscountRule` i osobne klasy (`VipDiscount`, `StudentDiscount`). |
| **L** | **Liskov Substitution** *(LSP)* | Klasa pochodna musi **bezpiecznie zastąpić** bazową. | `Ostrich : Bird` rzuca `NotSupportedException` w `Fly()` → wydziel interfejs `IFlyingBird`. |
| **I** | **Interface Segregation** *(ISP)* | Wiele małych interfejsów zamiast jednego „kombajnu”. | `IMachine` (`Print`, `Scan`, `Fax`) → rozbij na `IPrinter`, `IScanner`, `IFax`. |
| **D** | **Dependency Inversion** *(DIP)* | Zależ od **abstrakcji** (interfejsów), nie konkretnych klas. | `new GmailSender()` w `OrderProcessor` → wstrzyknij `IEmailService` przez konstruktor. |

---

## 2. Najważniejsze wzorce GoF w praktyce .NET

### Kreacyjne (tworzenie obiektów)
* **Factory Method:** Wydziela tworzenie obiektów poza logikę biznesową (ukrywa `new`). W .NET np. `ILoggerFactory`, `IHttpClientFactory`.
* **Builder:** Budowanie złożonych obiektów krok po kroku (*Fluent API* – metody zwracają `this`). W .NET np. `WebApplication.CreateBuilder(args)`, `StringBuilder`.
* **Singleton:** Gwarantuje jedną instancję w całej aplikacji.
  * **Dlaczego bywa antywzorcem?** Działa jak ukryta zmienna globalna, utrudnia testy (stan przecieka między testami) i ukrywa zależności. W .NET zamiast ręcznego `Singleton.Instance` rejestrujemy klasę jako `AddSingleton` w DI.

### Strukturalne (składanie obiektów)
* **Facade:** Prosty interfejs ukrywający złożoność wielu serwisów pod spodem (np. `OrderCheckoutFacade.ProcessOrder()`, który woła `Inventory`, `Payment`, `Email`, `Invoice`).
* **Decorator:** Dynamicznie dodaje nowe zachowanie przez „owinięcie” obiektu implementującego ten sam interfejs (bez zmiany jego kodu – idealne pod **OCP**).
  * W .NET: `FileStream` → `GZipStream` → `CryptoStream` lub `CachedProductRepository` owijające `SqlProductRepository`.

### Behawioralne (komunikacja i zachowanie)
* **Strategy:** Rodzina wymiennych algorytmów za wspólnym interfejsem (eliminuje długie `if/else` i `switch`). W .NET 8+ świetnie łączy się z **Keyed Services**:
  ```csharp
  builder.Services.AddKeyedScoped<IShippingStrategy, InPostStrategy>("InPost");
  builder.Services.AddKeyedScoped<IShippingStrategy, DpdStrategy>("DPD");
  ```
* **Observer:** Zależność jeden-do-wielu – wydawca powiadamia subskrybentów o zmianie stanu (w .NET: `event` / `EventHandler`, `IObservable<T>`).

---

## 3. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„W codziennym kodzie nie używam wzorców GoF na siłę – traktuję je jako wspólny słownik. Strategię i Dekorator wdrażam naturalnie przez kontener DI (w tym Keyed Services w .NET 8+), a ręczny wzorzec Singleton zastępuję rejestracją `AddSingleton`. Przy SOLID zawsze podkreślam, że SRP to nie 'jedna metoda w klasie', tylko 'jeden powód do zmiany biznesowej'.”*
