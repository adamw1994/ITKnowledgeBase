---
tags:
  - mssql
  - postgresql
  - transactions
  - acid
  - interview
created: 2026-12-31
aliases:
  - SQL - Poziomy izolacji, MVCC, Parallel Query i Distributed Lock (Redis)
  - "MS-SQL-Internals-Izolacja-i-ACID"
---

# Transakcje, Poziomy Izolacji, MS SQL Internals i Parallel Query

> **TL;DR:** RDBMS gwarantują ACID dzięki dziennikowi transakcji (**WAL/LDF** – *Write-Ahead Logging*) oraz mechanizmom blokad (klasyczny MS SQL) lub wielowersyjności (**MVCC** – PostgreSQL / MS SQL `RCSI`). W MS SQL dane mieszkają na stronach **8 KB** ładowanych do **Buffer Pool**, a problemy z równoległymi zapytaniami (`CXPACKET`) diagnozuje się przez `MAXDOP` i `Cost Threshold for Parallelism`.

## 1. Poziomy izolacji transakcji (ANSI SQL)

| Poziom izolacji | Dirty Read (brudny odczyt) | Non-Repeatable Read | Phantom Read | Uwagi |
| :--- | :---: | :---: | :---: | :--- |
| **`Read Uncommitted`** | Tak | Tak | Tak | Odpowiednik `WITH (NOLOCK)` – ryzyko czytania niezatwierdzonych danych i duplikatów. |
| **`Read Committed`** | **Nie** | Tak | Tak | Domyślny w MS SQL i PostgreSQL. |
| **`Repeatable Read`** | **Nie** | **Nie** | Tak | Trzyma blokadę odczytu do końca transakcji. |
| **`Serializable`** | **Nie** | **Nie** | **Nie** | Najwyższa izolacja, najwięcej blokad / ryzyko deadlocków. |
| **`Snapshot` / `MVCC`** | **Nie** | **Nie** | **Nie** | Czytający nie blokują piszących (czytają spójną wersję z przeszłości). |

## 2. Jak RDBMS implementuje ACID? (MS SQL vs PostgreSQL)

* **WAL (*Write-Ahead Logging*):** zanim jakakolwiek zmiana trafi do docelowego pliku danych, jest sekwencyjnie zapisywana do dziennika transakcji (**LDF** w MS SQL / WAL w PostgreSQL). Zapewnia to **Durability** (trwałość po awarii zasilania) i **Atomicity** (możliwość rollbacku).
* **Pesymistyczne blokowanie (klasyczny MS SQL):** domyślnie w `Read Committed` odczyty zakładają krótkie blokady współdzielone (`S`), a zapisy blokady wyłączne (`X`) – czytający mogą blokować piszących i odwrotnie.
* **MVCC (*Multi-Version Concurrency Control* – PostgreSQL, a w MS SQL jako `RCSI`/`Snapshot`):** każda modyfikacja tworzy nową wersję wiersza (stara trafia do *version store* w `TempDB` w MS SQL lub leży jako *dead tuple* w PostgreSQL). Czytający **nie blokują** piszących. W PostgreSQL stare wersje sprząta w tle proces **`VACUUM`**.

## 3. Przechowywanie danych w MS SQL Server

* **`Page` (Strona):** najmniejsza jednostka I/O w MS SQL – ma zawsze **8 KB** (8192 bajty).
* **`Extent` (Ekstent):** grupa **8 ciągłych stron** (64 KB), podstawowa jednostka alokacji miejsca.
* **`Buffer Pool`:** pamięć RAM, do której MS SQL ładuje strony z dysku przed odczytem/modyfikacją. Jeśli strona jest już w RAM, mamy *logical read* (szybko); jeśli trzeba ją doczytać z dysku – *physical read* (wolno).
* **Pliki bazy danych:**
  * **`.mdf`** – główny plik danych (*Primary Data File*).
  * **`.ndf`** – dodatkowe pliki danych (*Secondary Data Files*, opcjonalne).
  * **`.ldf`** – dziennik transakcji (*Transaction Log File*).

## 4. Równoległe zapytania (*Parallel Query*) w MS SQL

Gdy koszt zapytania przekroczy próg **`Cost Threshold for Parallelism`** (domyślnie przestarzałe `5` – na produkcji zwykle podnosi się do `30–50`), silnik rozbija je na wiele wątków (ograniczonych przez **`MAXDOP`** – *Maximum Degree of Parallelism*).

* **`CXPACKET` / `CXCONSUMER`:** to **wait types** oznaczające, że wątki równoległe czekają na siebie nawzajem (np. jeden wątek dostał nierówny kawałek danych – *skew*).
* **Jak reagować?** Same w sobie `CXPACKET`/`CXCONSUMER` nie zawsze są błędem. Jeśli dominują i obciążają CPU, sprawdza się:
  1. Brakujące indeksy (żeby zapytanie było tańsze i nie wchodziło w niepotrzebną równoległość).
  2. Ustawienie **`Cost Threshold for Parallelism`** na rozsądną wartość (np. `50`).
  3. Dostosowanie **`MAXDOP`** do liczby rdzeni w węźle NUMA (często `4` lub `8`).

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Przy **poziomach izolacji** zawsze wskaż różnicę między klasycznym `Read Committed` (blokady) a **`RCSI` / `MVCC`** (*Read Committed Snapshot Isolation*), podkreślając, że w aplikacjach OLTP `RCSI` dramatycznie redukuje blokowanie bez ryzyka brudnych odczytów (`NOLOCK`).
* Przy **`NOLOCK`** stanowczo zaznacz: *"Nie używam `NOLOCK` w logice biznesowej ani finansowej – to nie tylko ryzyko brudnego odczytu, ale też pominięcia wierszy lub przeczytania ich dwa razy w trakcie podziału strony indeksu (*page split*)."*
