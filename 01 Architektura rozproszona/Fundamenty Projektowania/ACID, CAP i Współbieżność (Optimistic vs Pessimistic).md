---
tags:
  - bazy-danych
  - sql
  - architektura
  - system-design
  - transakcje
  - wspolbieznosc
  - dotnet
  - rekrutacja
source: "[[Eric Tech - System Design w 16 min]]"
url: https://www.youtube.com/watch?v=v3yiCJl77U8
created: 2026-12-22
---

> **TL;DR:** **ACID** opisuje gwarancje pojedynczej transakcji w bazie danych, **CAP** wymusza kompromis między spójnością a dostępnością podczas awarii sieci w systemie rozproszonym, a **Optimistic vs Pessimistic Concurrency** określa, czy przed modyfikacją danych zakładamy konflikt z góry (blokada), czy wykrywamy go dopiero przy zapisie (wersjonowanie).

---

## 1. ACID (Gwarancje transakcji w bazie)

| Litera | Nazwa | Co oznacza w praktyce? |
| :--- | :--- | :--- |
| **A** | **Atomicity** *(Atomowość)* | **Wszystko albo nic.** Jeśli 1 z 3 zapytań w transakcji padnie, całość jest wycofywana (`ROLLBACK`). |
| **C** | **Consistency** *(Spójność)* | Dane zawsze spełniają reguły bazy (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`, np. saldo $\ge 0$). |
| **I** | **Isolation** *(Izolacja)* | Równoległe transakcje nie widzą swoich niezatwierdzonych zmian i nie psują sobie wyników (kontrolowane przez poziomy izolacji, np. *Read Committed*, *Repeatable Read*, *Serializable*). |
| **D** | **Durability** *(Trwałość)* | Po `COMMIT` dane są bezpiecznie utrwalone (m.in. dzięki **WAL – Write-Ahead Log**), nawet przy nagłym restarcie serwera. |

> [!tip] Powiązanie z Sagą
> W mikroserwisach [[Saga pattern]] daje **ACD**, ale celowo rezygnuje z **I** (*Isolation*), bo lokalne transakcje zatwierdzają się od razu. Brak izolacji łagodzi się m.in. przez *Semantic Lock* i optymistyczną współbieżność.

---

## 2. CAP Theorem (Systemy rozproszone)

W systemie rozproszonym podczas **awarii komunikacji między węzłami (*Partition Tolerance – P*)** musisz wybrać jedną z dwóch rzeczy:

* **CP (Consistency + Partition Tolerance):** System woli **zwrócić błąd lub timeout**, niż oddać niespójne/nieaktualne dane.
  * *Kiedy:* systemy finansowe, płatności, rezerwacje biletów, stany magazynowe.
* **AP (Availability + Partition Tolerance):** System **zawsze odpowiada**, nawet jeśli przez chwilę zwróci lekko nieaktualne dane (spójność osiągana później jako [[Eventual Consistency]]).
  * *Kiedy:* feedy w social mediach, liczniki wyświetleń, katalogi produktów, cache.

---

## 3. Optimistic vs Pessimistic Concurrency

| Cecha | Optimistic Concurrency | Pessimistic Concurrency |
| :--- | :--- | :--- |
| **Założenie** | Konflikty zdarzają się rzadko. | Konflikty zdarzają się często. |
| **Blokada przy odczycie** | **Brak blokady.** | **Tak** (np. `SELECT ... FOR UPDATE`). |
| **Jak wykrywa konflikt?** | Przy zapisie przez kolumnę wersji/czasu (`WHERE id = @Id AND version = @OldVersion`). | Inny proces musi poczekać, aż pierwszy zwolni blokadę (`COMMIT`/`ROLLBACK`). |
| **Ryzyko / koszt** | Trzeba obsłużyć wyjątek i zrobić *retry* (np. `DbUpdateConcurrencyException`). | Wolniejsze działanie, ryzyko **deadlocków** i kolejkowania połączeń. |
| **Kiedy w .NET?** | Domyślny wybór dla API, EF Core (`[Timestamp]` / `RowVersion` / `xmin`), Sag (MassTransit, Wolverine). | Krytyczne operacje o bardzo dużym współbieżnym ruchu na tym samym wierszu (np. ostatnia sztuka produktu, wypłaty). |

---

## 4. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* **ACID vs CAP:** *„ACID dotyczy gwarancji pojedynczej transakcji wewnątrz bazy danych, natomiast CAP opisuje zachowanie systemu rozproszonego w trakcie awarii sieci (Partition). W praktyce zawsze mamy P, więc świadomie wybieramy między CP (spójność kosztem dostępności, np. płatności) a AP (dostępność i Eventual Consistency, np. aktywność w feedzie).”*
* **Optimistic vs Pessimistic:** *„W aplikacjach webowych i mikroserwisach domyślnie stosuję Optimistic Concurrency (wersjonowanie wiersza), bo nie trzyma blokad na bazie podczas logiki biznesowej czy wywołań sieciowych. Pessimistic locking zostawiam wyłącznie na krótkie, krytyczne transakcje z bardzo dużą liczbą kolizji na jednym rekordzie.”*

---

## Powiązane notatki
* [[Saga pattern]]
* [[Saga - Izolacja, Semantic Lock i Pivot Transaction]]
* [[Eventual Consistency]]
