---
tags:
  - csharp
  - solid
  - oop
  - architecture
  - interview
created: 2026-12-31
aliases:
  - "Zasady-SOLID"
---

# Zasady SOLID w C# i .NET

> **TL;DR:** SOLID to pięć zasad projektowania obiektowego, które ograniczają sprzężenie (*coupling*), ułatwiają testowanie i pozwalają rozwijać system bez psucia istniejącego kodu. Największą wartość w praktyce daje traktowanie ich jak kompasu, a nie sztywnej religii (balansowanie ich z KISS i YAGNI).

## Przegląd 5 zasad SOLID

| Litera | Nazwa | Idea w jednym zdaniu | Jak rozpoznać złamanie? |
| :--- | :--- | :--- | :--- |
| **S** | **Single Responsibility Principle (SRP)** | Klasa powinna mieć tylko **jeden powód do zmiany** (jednego aktora biznesowego). | *God Object* (np. `OrderService`, który liczy rabaty, zapisuje do SQL, wysyła maile i generuje PDF). |
| **O** | **Open/Closed Principle (OCP)** | Kod powinien być **otwarty na rozszerzenia, ale zamknięty na modyfikacje**. | Rosnący `switch`/`if-else`, do którego przy każdym nowym typie klienta/płatności trzeba dopisywać kolejny `case`. |
| **L** | **Liskov Substitution Principle (LSP)** | Obiekt klasy pochodnej musi dać się **bezpiecznie podstawić** w miejsce klasy bazowej bez zmiany poprawności programu. | Klasa pochodna rzuca `NotImplementedException` / `NotSupportedException` w odziedziczonej metodzie. |
| **I** | **Interface Segregation Principle (ISP)** | Lepiej mieć **kilka małych, specyficznych interfejsów** niż jeden wielki („tłusty”). | Klasa implementująca interfejs zostawia połowę metod pustych lub rzuca wyjątek, bo ich nie potrzebuje. |
| **D** | **Dependency Inversion Principle (DIP)** | Moduły wysokiego poziomu nie powinny zależeć od modułów niskiego poziomu – **oba powinny zależeć od abstrakcji**. | Tworzenie zależności przez `new SqlRepository()` wewnątrz serwisu biznesowego zamiast wstrzyknięcia `IOrderRepository`. |

## Przykłady w C#

### S – SRP (Jeden powód do zmiany)
Zamiast jednej klasy `InvoiceService` robiącej wszystko, rozbijamy odpowiedzialności:
* `InvoiceCalculator` – logika finansowa (zmienia się, gdy zmieniają się przepisy podatkowe).
* `InvoiceRepository` – zapis do bazy (zmienia się, gdy zmienia się schemat DB/ORM).
* `InvoiceEmailSender` – wysyłka powiadomień (zmienia się, gdy zmienia się dostawca maili).

### O – OCP (Rozszerzanie bez modyfikacji)
Zamiast `switch (discountType)` w środku `OrderProcessor`, wprowadzamy interfejs `IDiscountStrategy`. Dodanie nowego rabatu = dopisanie nowej klasy, bez dotykania istniejącego i przetestowanego `OrderProcessor`.

### L – LSP (Poprawne podstawianie)
Klasyczny antyprzykład: `Square : Rectangle` (zmiana `Width` w kwadracie niespodziewanie zmienia `Height`, co psuje kod oczekujący prostokąta). W .NET częsty przykład to dziedziczenie po `Stream` lub `IList<T>` i rzucanie `NotSupportedException` dla `Write()` / `Add()`.

### I – ISP (Małe interfejsy)
Zamiast jednego `IWorker` z metodami `Work()` i `Eat()` (co zmusza `Robot` do implementowania `Eat()`), dzielimy go na `IWorkable` i `IEatable`. W .NET dobry przykład to `IReadOnlyCollection<T>` vs `ICollection<T>`.

### D – DIP (Odwrócenie zależności)
* **Dependency Inversion (DIP)** to zasada architektoniczna (wysoki i niski poziom zależą od interfejsu).
* **Dependency Injection (DI)** to technika/wzorzec, który realizuje DIP w praktyce (wstrzykiwanie zależności przez konstruktor w `builder.Services`).

> [!TIP]
> Pamiętaj o rozróżnieniu: **IoC (Inversion of Control)** to ogólna koncepcja oddania kontroli nad cyklem życia obiektów kontenerowi/frameworkowi. **DIP** to zasada projektowa z SOLID, a **DI** to konkretny sposób jej realizacji.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Przy **SRP** użyj precyzyjnego sformułowania Roberta C. Martina: *"Jeden powód do zmiany (jeden aktor), a nie 'klasa robi jedną rzecz' – to częsta pułapka, która kończy się rozbiciem prostej logiki na dziesięć mikro-klas."*
* Przy **OCP** dodaj dawkę pragmatyzmu: *"Nie tworzę abstrakcji na zapas (YAGNI). Pierwszy raz piszę prostego `if`-a, a wzorzec Strategy/OCP wprowadzam dopiero przy drugim-trzecim przypadku, gdy widzę, że to miejsce faktycznie będzie się rozszerzać."*
