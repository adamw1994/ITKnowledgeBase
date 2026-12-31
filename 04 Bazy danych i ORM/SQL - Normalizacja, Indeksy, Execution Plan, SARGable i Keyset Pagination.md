---
tags:
  - sql
  - bazy-danych
  - wydajnosc
  - indeksy
  - rekrutacja
created: 2026-12-22
aliases:
  - SQL - Normalizacja, Indeksy, Execution Plan, SARGable i Keyset Pagination
  - SQL-Modelowanie-Indeksy-i-Optymalizacja
---

> **TL;DR:** **Normalizacja (1NF–3NF)** eliminuje redundancję w systemach OLTP, a **denormalizacja** celowo ją wprowadza dla szybkości odczytów. **Indeksy (B-Tree)** przyspieszają `SELECT`/`WHERE`/`JOIN`/`ORDER BY` kosztem wolniejszego zapisu. Optymalizacja polega na czytaniu **Execution Plan**, pisaniu zapytań **SARGable**, usuwaniu **Key Lookup** przez *Covering Index (`INCLUDE`)* oraz zastępowaniu `OFFSET/FETCH` przez **Keyset Pagination**.

---

## 1. Normalizacja (1NF–3NF) vs Denormalizacja

* **1NF (Pierwsza postać normalna):** Wartości atomowe w komórkach – brak list po przecinku i zagnieżdżonych struktur.
* **2NF (Druga postać normalna):** Spełnia 1NF + każda kolumna niekluczowa zależy od **całego** klucza głównego (istotne przy kluczach złożonych).
* **3NF (Trzecia postać normalna):** Spełnia 2NF + brak zależności przechodnich (kolumna niekluczowa nie może zależeć od innej kolumny niekluczowej, np. `Miasto` od `KodPocztowy` → osobna tabela).
* **Denormalizacja:** Celowe złamanie 3NF i wprowadzenie kontrolowanej redundancji (np. zapis `TotalAmount` bezpośrednio w `Orders` zamiast ciągłego `SUM()`), żeby przyspieszyć krytyczne ścieżki odczytu lub hurtownie danych (*OLAP / Data Warehouse*).

## Typy `JOIN`

| Typ | Co zwraca |
| :--- | :--- |
| **`INNER JOIN`** | Tylko wiersze z dopasowaniem po obu stronach. |
| **`LEFT JOIN`** | Wszystkie wiersze z lewej tabeli oraz pasujące z prawej; brak dopasowania daje `NULL`. |
| **`RIGHT JOIN`** | Wszystkie wiersze z prawej tabeli oraz pasujące z lewej. |
| **`FULL OUTER JOIN`** | Wszystkie wiersze z obu tabel; brakujące dopasowania są `NULL`. |
| **`CROSS JOIN`** | Iloczyn kartezjański wierszy obu tabel. |

---

## 2. Jak przechowywane są dane i rodzaje indeksów

W bazach relacyjnych (np. MS SQL) dane leżą na dysku w **Stronach (*Pages*, 8 KB)**, grupowanych w **Ekstenty (*Extents*, 8 stron)**. Zmiany trafiają najpierw sekwencyjnie do **logu transakcyjnego (WAL / LDF)**.

| Rodzaj indeksu | Jak działa? | Ile na tabelę? | Zalety / Wady |
| :--- | :--- | :--- | :--- |
| **Clustered Index** *(klastrowy)* | Determinuje **fizyczny porządek wierszy** na dysku (najczęściej `PRIMARY KEY`). | **Tylko 1** | Najszybszy odczyt pełnego wiersza. |
| **Non-Clustered Index** *(nieklastrowy)* | Osobne B-Tree (skorowidz) zawierające kolumnę indeksowaną + wskaźnik na klucz klastrowy. | **Wiele** | Przyspiesza `WHERE`/`JOIN`, ale przy braku kolumn wymusza **Key Lookup**. |
| **Composite Index** *(złożony)* | Indeks na wielu kolumnach; kolejność jest istotna przez regułę lewego prefiksu. | Wiele | Indeks `(A, B, C)` obsłuży warunki po `A` i `(A, B)`, ale nie samodzielny warunek po `B`. |
| **Unique Index** *(unikalny)* | Wymusza unikalność klucza. | Wiele | Przydatny np. dla adresu e-mail lub klucza idempotentności. |
| **Covering Index** *(pokrywający)* | Non-Clustered z klauzulą **`INCLUDE (ColA, ColB)`**. | Wiele | Eliminuje kosztowny **Key Lookup** – baza czyta wszystko prosto z indeksu. |
| **Filtered Index** | Indeks z warunkiem `WHERE` (np. `WHERE IsDeleted = 0`). | Wiele | Mniejszy rozmiar, szybsza aktualizacja (idealny pod *soft delete*). |

* **Koszt indeksów:** Każdy `INSERT`, `UPDATE`, `DELETE` musi zaktualizować drzewa wszystkich indeksów na tabeli + dodatkowe miejsce na dysku.

```sql
CREATE NONCLUSTERED INDEX IX_Orders_CustomerId_Status
ON Orders (CustomerId, Status)
INCLUDE (TotalAmount, CreatedAt);
```

---

## 3. Execution Plan i diagnostyka wolnych zapytań

Gdy zapytanie trwa za długo, włącz **Actual Execution Plan** i szukaj:
1. **`Table Scan` / `Index Scan`** zamiast **`Index Seek`** (baza czyta całą tabelę zamiast skoczyć prosto do wierszy).
2. **`Key Lookup` / `RID Lookup`** (brakuje kolumn w indeksie → dodaj je przez `INCLUDE`).
3. **Grubych strzałek** (przepychanie milionów wierszy między operatorami).
4. **Nieaktualnych statystyk** lub silnej fragmentacji indeksów.

---

## 4. Zapytania *SARGable* (Search Argument Able)

Baza użyje indeksu (`Index Seek`) tylko wtedy, gdy **nie owijasz indeksowanej kolumny funkcją** ani nie zaczynasz `LIKE` od `%`.

```sql
-- ŹLE (Index Scan - funkcja na kolumnie niszczy użycie indeksu)
SELECT * FROM Orders WHERE YEAR(CreatedAt) = 2026;
SELECT * FROM Users  WHERE LastName LIKE '%Kowalski';

-- DOBRZE (Index Seek - SARGable)
SELECT * FROM Orders WHERE CreatedAt >= '2026-01-01' AND CreatedAt < '2027-01-01';
SELECT * FROM Users  WHERE LastName LIKE 'Kowalski%';
```

---

## 5. Keyset Pagination zamiast `OFFSET / FETCH`

```sql
-- ŹLE na dalekich stronach: baza musi przeczytać i odrzucić 99 900 wierszy
SELECT * FROM Orders ORDER BY CreatedAt DESC
OFFSET 99900 ROWS FETCH NEXT 100 ROWS ONLY;

-- DOBRZE (Keyset / Cursor Pagination): stały, błyskawiczny czas O(log N)
SELECT TOP 100 * FROM Orders
WHERE Id < @LastSeenId
ORDER BY Id DESC;
```

---

## 6. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„W systemach OLTP trzymam się 3NF, a denormalizuję świadomie tylko tam, gdzie pomiary wykazują wąskie gardło na odczytach. Przy optymalizacji zaczynam od Actual Execution Plan: zamieniam Scany na Seeki (zapytania SARGable bez funkcji na kolumnach w WHERE), usuwam Key Lookupy przez indeksy pokrywające z INCLUDE, a na dużych listach przechodzę z OFFSET/FETCH na Keyset Pagination.”*
