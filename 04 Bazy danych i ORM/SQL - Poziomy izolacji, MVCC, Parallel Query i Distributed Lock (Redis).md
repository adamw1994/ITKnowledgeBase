---
tags:
  - sql
  - bazy-danych
  - transakcje
  - redis
  - architektura
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **ACID** w RDBMS zapewniają **WAL** (Atomowość i Trwałość) oraz **blokady lub MVCC** (Izolacja). Wybór poziomu izolacji (*Read Committed*, *Repeatable Read*, *Serializable*, *Snapshot*) to kompromis między spójnością a wydajnością. Przy współbieżności między **mikroserwisami** (gdy nie ma jednej bazy) stosujemy **Distributed Lock w Redisie** (`SET key token NX PX ttl`).

---

## 1. Poziomy izolacji transakcji (i anomalie, przed którymi chronią)

| Poziom izolacji | Dirty Read *(brudny odczyt)* | Non-Repeatable Read *(niepowtarzalny)* | Phantom Read *(odczyt widmo)* | Koszt / Zastosowanie |
| :--- | :---: | :---: | :---: | :--- |
| **Read Uncommitted** | Możliwy | Możliwy | Możliwy | Najszybszy, niebezpieczny (rzadko używany). |
| **Read Committed** *(domyślny)* | **Nie** | Możliwy | Możliwy | Standard dla większości operacji OLTP. |
| **Repeatable Read** | **Nie** | **Nie** | Możliwy | Gdy musisz wielokrotnie czytać ten sam wiersz w jednej transakcji bez zmian. |
| **Serializable** | **Nie** | **Nie** | **Nie** | Najwolniejszy (blokady na zakresy, ryzyko deadlocków); krytyczne rozliczenia. |
| **Snapshot (MVCC)** | **Nie** | **Nie** | **Nie** | Brak blokowania czytelników przez piszących (wersjonowanie wierszy). |

---

## 2. Jak RDBMS implementują ACID pod spodem?

* **A i D (Atomowość i Trwałość):** **Write-Ahead Logging (WAL / Transaction Log)**. Zanim baza zmieni właściwe strony danych (8 KB), sekwencyjnie zapisuje zmianę w logu na dysku. Po awarii prądu silnik odtwarza spójny stan z logu.
* **I (Izolacja):**
  * **Pesymistyczny Locking** (klasyczny MS SQL): blokady wierszy/stron (`S-lock`, `X-lock`).
  * **MVCC (*Multi-Version Concurrency Control*)** (PostgreSQL, Oracle, Snapshot w MS SQL): przy edycji wiersza powstaje jego nowa wersja; czytający dostają spójną migawkę i **nie blokują piszących** (koszt: sprzątanie starych wersji, np. `VACUUM` w PostgreSQL).

---

## 3. Problemy równoległych zapytań (*Parallel Query*) w SQL Server

* Gdy jedno ciężkie zapytanie (np. bez indeksu) zrównolegla się na wiele rdzeni (`MAXDOP`), szybkie wątki czekają na najwolniejszy – objawia się to oczekiwaniem **`CXPACKET` / `CXCONSUMER`**.
* **Rozwiązanie:** Poprawa indeksów (żeby zapytanie było tanie), dostrojenie *Cost Threshold for Parallelism* albo w ostateczności `OPTION (MAXDOP 1)` dla konkretnego problematycznego zapytania.

---

## 4. Distributed Lock w Redisie (np. wzorzec *Redlock*)

Gdy wiele instancji mikroserwisu walczy o ten sam zasób (np. uruchomienie tego samego zadania w tle lub rezerwacja ostatniej sztuki), lokalny `lock` w C# nie wystarczy. Używamy **Redisa** (działanie w RAM, atomowe komendy).

**Zasady bezpiecznej implementacji:**
1. Generujesz unikalny **token (`Guid`)** dla właściciela blokady.
2. Zakładasz blokadę atomową komendą z **TTL** (ochrona przed deadlockiem, jeśli serwis padnie!):
   `SET lock:order:123 <guid-token> NX PX 15000`
3. Przy zwalnianiu blokady **sprawdzasz token** (skryptem Lua) – usuwasz klucz tylko wtedy, jeśli nadal należy do Ciebie (żeby wolny serwis nie usunął blokady innemu, który zdążył ją przejąć po wygaśnięciu TTL).
4. Dla długich operacji stosuje się **watchdog** (cykliczne odnawianie TTL).

---

## 5. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Na co dzień pracuję na Read Committed, a w PostgreSQL czy trybie Snapshot w MS SQL korzystam z MVCC, żeby odczyty nie blokowały zapisów. Wiem, że ACID opiera się na WAL (trwałość/atomowość) oraz blokadach lub wersjonowaniu wierszy (izolacja). Gdy muszę zsynchronizować wiele instancji aplikacji, sięgam po Distributed Lock w Redisie z unikalnym tokenem właściciela i obowiązkowym TTL, a zwalniam go atomowo skryptem Lua.”*
