---
tags:
  - bazy-danych
  - sql
  - nosql
  - architektura
  - system-design
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **SQL (RDBMS)** oferuje sztywny schemat, relacje, `JOIN`-y i pełne **ACID** – domyślny wybór dla systemów biznesowych i finansowych. **NoSQL** rezygnuje z części relacyjnych gwarancji na rzecz **elastycznego schematu** i łatwego **skalowania horyzontalnego**. W nowoczesnych systemach stosuje się *Polyglot Persistence* – dobierasz bazę do wzorca dostępu do danych.

---

## 1. Przegląd rodzajów baz danych

| Typ bazy | Przykłady | Model danych | Kiedy stosować? |
| :--- | :--- | :--- | :--- |
| **Relacyjna (SQL / RDBMS)** | PostgreSQL, SQL Server, MySQL, Oracle | Tabele, wiersze, klucze obce, sztywny schemat. | Transakcje finansowe, ERP/CRM, złożone relacje i raporty, domyślny wybór w 80% projektów. |
| **Dokumentowa (NoSQL)** | MongoDB, Azure Cosmos DB | Dokumenty JSON/BSON bez sztywnego schematu. | Katalogi produktów e-commerce, CMS, agregaty DDD odczytywane w całości po ID. |
| **Klucz–Wartość (Key-Value)** | Redis, DynamoDB, Azure Table Storage | Gigantyczny słownik `klucz -> wartość` ($O(1)$). | **Cache**, sesje, *rate limiting*, *distributed locks*, kolejki/leaderboardy. |
| **Kolumnowa (Wide-Column)** | Cassandra, ScyllaDB, ClickHouse | Zorientowana na kolumny i partycjonowanie. | Gigantyczne wolumeny zapisu (feed postów, logi, analityka OLAP). |
| **Szeregów czasowych (Time-Series)** | InfluxDB, TimescaleDB | Dane z sygnaturą czasu. | IoT, metryki, telemetria, monitoring serwerów. |
| **Grafowa (Graph)** | Neo4j | Węzły i krawędzie (relacje jako obywatele 1. kategorii). | Sieci społecznościowe, systemy rekomendacji, wykrywanie fraudów. |

---

## 2. Azure Table Storage – cechy i ograniczenia (z rozmów MS Azure)

* Bardzo tania baza Key-Value NoSQL w chmurze Azure.
* **Brak SQL i brak `JOIN`-ów** – dane denormalizuje się przed zapisem.
* **Tylko dwa indeksy:** **`PartitionKey`** oraz **`RowKey`**. Zapytania po dowolnej innej kolumnie kończą się pełnym *Table Scanem* po partycjach – dlatego klucz partycji musi być zaprojektowany dokładnie pod wzorzec odczytu.

---

## 3. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Domyślnie startuję od relacyjnej bazy (np. PostgreSQL lub SQL Server), bo daje ACID, dojrzały ekosystem i świetnie radzi sobie z większością obciążeń – w dodatku Postgres świetnie wspiera też `JSONB`. Po NoSQL sięgam świadomie, gdy mam konkretny powód: Redis pod cache/locking/sesje, dokumentówkę przy niezależnych agregatach bez JOIN-ów albo bazę szeregów czasowych pod metryki i IoT.”*
