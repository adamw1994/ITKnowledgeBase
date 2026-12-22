---
tags:
  - plan-nauki
  - roadmap
  - dotnet
  - azure
  - mikroserwisy
  - rekrutacja
created: 2026-12-03
---


> **Cel:** Ustrukturyzowana ścieżka uzupełnienia wiedzy teoretycznej i architektonicznej (Mikroserwisy, EDA, DDD, Azure, .NET Internals) pod rekrutacje na stanowisko Senior .NET Developera.

---

## Etap 0: Przygotowanie „Story” z własnego doświadczenia (Priorytet pod HR & Screening)
- [ ] **Opis architektury z poprzedniego projektu:** Spisanie w punktach, jak działał system (komunikacja asynchroniczna, brokerzy wiadomości, przetwarzanie w tle, bazy danych) i przetłumaczenie tego na język architekta (*EDA, Point-to-Point vs Pub/Sub, spójność danych*).
- [ ] **Trening Feynmana (na głos):** 60-sekundowe wyjaśnienie własnymi słowami bez patrzenia w notatki: *Command vs Event*, *Saga (Orchestration vs Choreography)* oraz *Transactional Outbox*.

---

## Etap 1: Domknięcie fundamentów EDA i DDD (JavaSenior)
*Cel: Zrozumieć spójność danych, transakcyjność i granice kontekstów.*

- [x] **JavaSenior – `Outbox Pattern (Wzorzec Outbox)`** (10 min) – rozwiązanie problemu *Dual Write* → zapisane w [[Transactional Outbox]]
- [x] **JavaSenior – `Eventual Consistency: Jak rozwiązać problem odczytu nieaktualnych danych?`** (13 min) – projektowanie UI i API przy opóźnionej spójności → do notatki [[Eventual Consistency]]
- [x] **JavaSenior – `Domain-Driven Design (DDD) Strategiczne w 15 min!`** (16 min) – *Bounded Contexts* i *Context Mapping* → do notatki [[Domain-Driven Design (DDD) Strategiczne]]
- [x] **JavaSenior – `Kohezja i Coupling`** (26 min) – fundament dzielenia systemu na moduły (pomost do książki Sama Newmana)
- [x] **JavaSenior – `Mylone Pojęcia IT: Orchestration vs Choreography (Saga Pattern)`** (7 min) – szybka powtórka utrwalająca do [[Saga pattern]]

---

## Etap 2: Przełożenie wzorców na .NET i C# (CodeOpinion & Milan Jovanović)
*Cel: Zobaczyć te same wzorce w ekosystemie .NET (MassTransit, Wolverine, EF Core) i nauczyć się unikać „rozproszonego monolitu”.*

- [x] **CodeOpinion – `Event Sourcing vs Event Driven Architecture`** – kluczowe rozróżnienie (jedno z najczęstszych pytań na rekrutacjach) → do notatki [[Event Sourcing]]
- [x] **CodeOpinion – `Microservices gets it WRONG defining Service Boundaries`** – jak poprawnie wyznaczać granice serwisów, żeby nie skończyć z rozproszonym monolitem
- [x] **Milan Jovanović – `Implementing the Transactional Outbox Pattern from Scratch`** – praktyczna implementacja Outboxa w .NET + EF Core + `BackgroundService`
- [x] **Milan Jovanović – `The Inbox Pattern in .NET (The Outbox's Missing Half)`** – jak zapewnić idempotentność po stronie konsumenta w C# → do notatki [[Idempotency]]
- [x] **Milan Jovanović – `How to Implement the Saga Pattern in .NET`** – maszyna stanów Sagi w praktyce w C#
- [x] **Milan Jovanović – `I Built the Same App as a Monolith and a Modular Monolith`** oraz **`The Strangler Fig Pattern Explained With .NET 10`** – strategie migracji i rozbijania monolitu krok po kroku

---

## Etap 3: Chmura Microsoft Azure pod Mikroserwisy (od podstaw do Seniora)
*Cel: Wiedzieć, jakie usługi Azure dobrać do architektury mikroserwisowej w .NET i jak je zabezpieczyć.*

- [ ] **Azure Messaging: Service Bus vs Event Grid vs Event Hubs** → do notatki [[Azure Service Bus]]
  - [ ] Milan Jovanović – [Build Async Messaging in .NET with Azure Service Bus (Step-by-Step)](http://www.youtube.com/watch?v=mDnd1RlmXMA) (21 min) – praktyczne kolejki, topiki, subskrypcje, dead-letter queue i `Azure.Messaging.ServiceBus` w .NET
  - [ ] Nick Chapsas – [What is Azure Service Bus? (and why you might need it)](http://www.youtube.com/watch?v=HrK1UlPBkEY) (13 min) – developerskie spojrzenie na to, jak Service Bus spina mikroserwisy
  - [ ] Adam Marczak – [Azure Event Grid Tutorial](http://www.youtube.com/watch?v=TujzkSxJzIA) (21 min) – reaktywne zdarzenia (built-in i custom events)
  - [ ] Adam Marczak – [Azure Event Hub Tutorial | Big data message streaming service](http://www.youtube.com/watch?v=Dc3P27BsK3E) (32 min) – streaming danych, partycje, consumer groups i .NET SDK (odpowiednik Kafki w Azure)
- [ ] **Azure Container Apps (ACA) i hosting kontenerów .NET** → do notatki [[Azure Container Apps (ACA)]]
  - [ ] Microsoft DevRadio – [The ONLY Azure Container Apps video you need in 2024](http://www.youtube.com/watch?v=0HwQfsa03K8) (5 min) – szybki konkret, czym jest ACA i jak działa (KEDA, Dapr)
  - [ ] John Savill – [Azure Master Class v2 - Module 8 - App Services](http://www.youtube.com/watch?v=bMlkYLX4ZfQ) *(wybrane rozdziały, np. od `1:23:40`)* – różnice między App Service, Functions, ACI, AKS i Container Apps
- [ ] **Bezpieczeństwo: Managed Identity & Azure Key Vault** → do notatki [[Managed Identity & Azure Key Vault]]
  - [ ] John Savill – [Microsoft Azure Managed Identity Deep Dive](http://www.youtube.com/watch?v=rC1TV0_sIrM) (48 min) – eliminacja haseł z `appsettings.json`, *System-assigned* vs *User-assigned*, działanie pod spodem
  - [ ] John Savill – [Azure Key Vault Deep Dive (AZ-500)](http://www.youtube.com/watch?v=kP7KpfToMkg) *(wybrane sekcje)* – Secrets/keys/certificates, Soft delete & purge protection, RBAC vs Access Policy, Key rotation


---

## Etap 4: .NET Senior Internals & Wydajność (Nick Chapsas)
*Cel: Głębsze wnętrze CLR/C#, alokacje pamięci i nowoczesne testowanie.*

- [ ] **Nick Chapsas – `What is Span in C# and why you should be using it`** – zarządzanie pamięcią, unikanie alokacji na stercie (*Heap*) i odciążanie Garbage Collectora → do notatki [[Nowoczesna Optymalizacja Alokacji]]
- [ ] **Nick Chapsas – `Integration testing in .NET with Testcontainers`** – uruchamianie prawdziwych baz SQL/PostgreSQL i brokerów w Dockerze na czas testów → do notatki [[Testowanie Mikroserwisów w .NET]]
- [ ] **Nick Chapsas / Milan Jovanović – `EF Core Performance`** – *Change Tracker* (`AsNoTracking`), problem `N+1`, *Split Queries* vs *Single Query*, *Compiled Queries* → do notatki [[EF Core - Optymalizacja i Wnętrze]]


## Etap 3: Chmura Microsoft Azure pod Mikroserwisy (od podstaw do Seniora)
*Cel: Wiedzieć, jakie usługi Azure dobrać do architektury mikroserwisowej w .NET i jak je zabezpieczyć.*

- [ ] **Azure Messaging: Service Bus vs Event Grid vs Event Hubs** → do notatki [[Azure Service Bus]]
  - [ ] Sri Gunnala – [Compare Azure Messaging Services | How to Chose | Azure Service Bus vs Event Hub vs Event Grid](http://www.youtube.com/watch?v=PpXP5-NhbSA) (12 min) – różnica między *Commands* (Service Bus), *Discrete Facts* (Event Grid) i *Time Series Facts / Streaming* (Event Hubs)
  - [ ] Azure Counsel – [Azure Messaging Patterns: Choosing Between Event Grid, Hubs, and Service Bus](http://www.youtube.com/watch?v=MQrDqIj2GXY) (5 min) – szybka powtórka z drzewem decyzyjnym przed rozmową
  - [ ] Nick Chapsas – [What is Azure Service Bus? (and why you might need it)](http://www.youtube.com/watch?v=HrK1UlPBkEY) (13 min) – developerskie spojrzenie na kolejki i topiki w .NET
- [ ] **Azure Container Apps (ACA) i hosting kontenerów .NET** → do notatki [[Azure Container Apps (ACA)]]
  - [ ] Microsoft DevRadio – [The ONLY Azure Container Apps video you need in 2024](http://www.youtube.com/watch?v=0HwQfsa03K8) (5 min) – czym jest ACA i jak działa (KEDA, Dapr)
  - [ ] John Savill – [Azure Master Class v2 - Module 8 - App Services](http://www.youtube.com/watch?v=bMlkYLX4ZfQ) *(wybrane rozdziały, np. od `1:23:40`)* – różnice między App Service, Functions, ACI, AKS i Container Apps
- [ ] **Bezpieczeństwo: Managed Identity & Azure Key Vault** → do notatki [[Managed Identity & Azure Key Vault]]
  - [ ] John Savill – [Microsoft Azure Managed Identity Deep Dive](http://www.youtube.com/watch?v=rC1TV0_sIrM) (48 min) – eliminacja haseł z `appsettings.json`, *System-assigned* vs *User-assigned*, działanie pod spodem
  - [ ] John Savill – [Azure Key Vault Deep Dive (AZ-500)](http://www.youtube.com/watch?v=kP7KpfToMkg) *(wybrane sekcje)* – Secrets/keys/certificates, Soft delete & purge protection, RBAC vs Access Policy, Key rotation

## Etap 4: .NET Senior Internals & Wydajność
*Cel: Głębsze wnętrze CLR/C#, alokacje pamięci i nowoczesne testowanie.*

- [ ] **Pamięć i unikanie alokacji: `Span<T>`** → do notatki [[Nowoczesna Optymalizacja Alokacji]]
  - [ ] Nick Chapsas – [What is Span in C# and why you should be using it](http://www.youtube.com/watch?v=FM5dpxJMULY) (15 min) – odciążanie GC i unikanie alokacji na stercie
  - [ ] Nick Chapsas – [You Completely Misunderstand Span in .NET | Code Cop #025](http://www.youtube.com/watch?v=yddjim_LuvQ) (8 min) – pułapki i popularne mity wokół `Span<T>`
- [ ] **Testowanie integracyjne z Testcontainers** → do notatki [[Testowanie Mikroserwisów w .NET]]
  - [ ] Nick Chapsas – [The cleanest way to use Docker for testing in .NET](http://www.youtube.com/watch?v=8IRNC7qZBmk) (13 min) – stawianie kontenerów Dockera (baza, broker) w cyklu życia testów
  - [ ] Nick Chapsas – [Testing Entity Framework Core Correctly in .NET](http://www.youtube.com/watch?v=m7r2qyUabTs) (8 min) – dlaczego *EF Core InMemory provider* to pułapka
- [ ] **Wydajność Entity Framework Core** → do notatki [[EF Core - Optymalizacja i Wnętrze]] (lub rozbudowa [[EF Core vs Dapper, Problem N+1 i Code-First]])
  - [ ] Nick Chapsas – [Making Entity Framework Core As Fast As Dapper](http://www.youtube.com/watch?v=OxqAUIYemMs) (13 min) – *Compiled Queries* w praktyce
  - [ ] Nick Chapsas – [Entity Framework Core vs Dapper Performance](http://www.youtube.com/watch?v=Q4LtKa_HTHU) (14 min) – porównanie szybkości i alokacji pamięci

> [!tip] Opcjonalne rozszerzenia (jeśli zostanie czas)
> - **Etap 3:** Observability / OpenTelemetry + Azure Application Insights (distributed tracing, correlation ID między mikroserwisami).
> - **Etap 4:** `ArrayPool<T>` / `Memory<T>` (w kontekście `async/await`), `WebApplicationFactory<T>` w parze z Testcontainers oraz **BenchmarkDotNet**.


---

## Lektura uzupełniająca (równolegle wieczorami)
- [ ] **Sam Newman – *Building Microservices*** (poziom strategiczny: dekompozycja, wdrożenia Blue-Green/Canary, bezpieczeństwo, prawo Conwaya)