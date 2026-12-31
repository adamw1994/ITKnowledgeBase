---
tags:
  - dotnet
  - ef-core
  - dapper
  - orm
  - bazy-danych
  - wydajnosc
  - rekrutacja
created: 2026-12-22
aliases:
  - EF Core - Optymalizacja i Wnętrze
---

> **TL;DR:** **Entity Framework Core** to pełny ORM z *Change Trackingiem*, migracjami i tłumaczeniem LINQ na SQL – świetny dla skomplikowanej logiki zapisu (*Command*). **Dapper** to lekki mikro-ORM mapujący surowy SQL na obiekty C# bez śledzenia zmian – idealny dla szybkich odczytów (*Query*) i raportów. **Problem N+1** (np. przez *Lazy Loading*) rozwiązujemy przez **`.Include()`** (*Eager Loading*) lub projekcję **`.Select()`**.

---

## 1. EF Core vs Dapper – kiedy co wybrać?

| Cecha | Entity Framework Core (EF Core) | Dapper (Mikro-ORM) |
| :--- | :--- | :--- |
| **Typ narzędzia** | Pełnoprawny ORM. | Lekki mikro-ORM (rozszerzenia na `IDbConnection`). |
| **Zapytania** | LINQ → *Expression Trees* → SQL (generowany automatycznie). | **Surowy SQL** pisany ręcznie. |
| **Change Tracking** | **Tak** (domyślnie śledzi encje w pamięci; do wyłączenia przez `.AsNoTracking()`). | **Nie.** |
| **Optymistyczna współbieżność** | Wspiera tokeny współbieżności, np. `RowVersion` w SQL Server. | Wymaga jawnej obsługi warunku wersji w SQL. |
| **Migracje / Code-First** | **Tak** (zarządzanie schematem bazy z kodu C#). | **Nie** (skrypty SQL / DbUp / Flyway / migracje z EF). |
| **Wydajność i narzut RAM** | Nieco większy narzut (ale nowoczesny EF Core jest bardzo szybki). | Maksymalna wydajność, minimalne alokacje. |
| **Kiedy używać?** | Logika zapisu (**Command** w CQRS), bogaty model domenowy, szybki *time-to-market*. | Ścieżki odczytu (**Query** w CQRS), złożone raporty, pełna kontrola nad SQL. |

> [!tip] Najczęstszy wzorzec produkcyjny
> W jednym projekcie bez problemu używa się **obu narzędzi naraz**: EF Core zarządza migracjami i zapisem agregatów (gwarancja spójności), a Dapper obsługuje wydajne zapytania odczytowe i analityczne na tym samym połączeniu / bazie.

---

## 2. Podejście *Code-First* w EF Core

W **Code-First** źródłem prawdy są Twoje klasy C# i konfiguracja `DbContext` (najlepiej przez `IEntityTypeConfiguration<T>` / Fluent API):
1. Modelujesz encje w C#.
2. Tworzysz migrację: `dotnet ef migrations add AddOrdersTable`.
3. Aplikujesz zmiany na bazie: `dotnet ef database update` (w produkcji często przez wygenerowany skrypt SQL lub *migration bundle* w CI/CD).

W środowisku produkcyjnym nie uruchamiaj `Database.Migrate()` równolegle przy starcie każdej repliki API. Migracje wdrażaj kontrolowanym krokiem pipeline'u, np. przez wygenerowany i przejrzany skrypt SQL albo *migration bundle*.

---

## 3. Problem N+1 (*N+1 Query Problem*)

Jeden z najczęstszych błędów wydajnościowych przy pracy z ORM-em i *Lazy Loadingiem*.

* **Na czym polega?** Najpierw wysyłasz **1 zapytanie** o listę $N$ postów. Potem w pętli `foreach` odwołujesz się do `post.Comments` – ORM wysyła osobne zapytanie SQL dla **każdego** posta. Zamiast 1 zapytania baza dostaje **$1 + N$** (np. 101 zapytań dla 100 postów!).
* **Jak to naprawić?**
  1. **Projekcja `.Select(...)` (najlepsza do odczytów!):** Pobierasz dokładnie te kolumny, których potrzebujesz (EF wygeneruje `JOIN` i automatycznie nie używa *Change Trackera*).
     ```csharp
     var posts = await dbContext.Posts
         .Select(p => new PostDto(p.Id, p.Title, p.Comments.Count))
         .ToListAsync(ct);
     ```
  2. **Eager Loading (`.Include(...)`):** Gdy faktycznie potrzebujesz całych encji (np. do modyfikacji). Przy wielu `.Include()` na kolekcjach uważaj na *Cartesian Explosion* – wtedy rozważ **`.AsSplitQuery()`**.
  3. **`.AsNoTracking()`:** Dla wszystkich odczytów, których nie zamierzasz zapisywać – oszczędza pamięć i CPU.

---

## 4. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Nie traktuję EF Core i Dappera jako konkurencji – w architekturze CQRS świetnie się uzupełniają: EF Core biorę do zapisu (transakcje, relacje, migracje Code-First), a Dappera do szybkich odczytów i skomplikowanego SQL-a. W EF Core domyślnie wyłączam śledzenie przez `AsNoTracking()` na odczytach, a przed problemem N+1 chronię się projekcjami `.Select()` lub `.Include()` (z `AsSplitQuery()` przy ryzyku eksplozji kartezjańskiej).”*
