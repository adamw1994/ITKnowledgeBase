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
- [ ] **Milan Jovanović – `The Inbox Pattern in .NET (The Outbox's Missing Half)`** – jak zapewnić idempotentność po stronie konsumenta w C# → do notatki [[Idempotency]]
- [ ] **Milan Jovanović – `How to Implement the Saga Pattern in .NET`** – maszyna stanów Sagi w praktyce w C#
- [ ] **Milan Jovanović – `I Built the Same App as a Monolith and a Modular Monolith`** oraz **`The Strangler Fig Pattern Explained With .NET 10`** – strategie migracji i rozbijania monolitu krok po kroku

---

## Etap 3: Chmura Microsoft Azure pod Mikroserwisy (John Savill & Microsoft)
*Cel: Wiedzieć, jakie usługi Azure dobrać do architektury mikroserwisowej w .NET i jak je zabezpieczyć (można przeplatać z Etapem 2).*

- [ ] **John Savill – `Azure Messaging: Service Bus vs Event Grid vs Event Hubs`** – dobór narzędzia: **Azure Service Bus** (kolejki/topiki biznesowe), **Event Grid** (zdarzenia reaktywne), **Event Hubs** (streaming jak Kafka) → do notatki [[Azure Service Bus]]
- [ ] **Microsoft Reactor / John Savill – `Kubernetes-Free Microservices: The Azure Container Apps Advantage`** – uruchamianie kontenerów .NET w chmurze, autoskalowanie **KEDA** pod kolejki Service Bus i rola **Dapr** → do notatki [[Azure Container Apps (ACA)]]
- [ ] **John Savill – `Managed Identity & Azure Key Vault`** (oraz *App Registrations / Service Principals*) – eliminacja haseł z `appsettings.json`, łączenie się do Azure SQL i Service Busa przez `DefaultAzureCredential` → do notatki [[Managed Identity & Azure Key Vault]]

---

## Etap 4: .NET Senior Internals & Wydajność (Nick Chapsas)
*Cel: Głębsze wnętrze CLR/C#, alokacje pamięci i nowoczesne testowanie.*

- [ ] **Nick Chapsas – `What is Span in C# and why you should be using it`** – zarządzanie pamięcią, unikanie alokacji na stercie (*Heap*) i odciążanie Garbage Collectora → do notatki [[Nowoczesna Optymalizacja Alokacji]]
- [ ] **Nick Chapsas – `Integration testing in .NET with Testcontainers`** – uruchamianie prawdziwych baz SQL/PostgreSQL i brokerów w Dockerze na czas testów → do notatki [[Testowanie Mikroserwisów w .NET]]
- [ ] **Nick Chapsas / Milan Jovanović – `EF Core Performance`** – *Change Tracker* (`AsNoTracking`), problem `N+1`, *Split Queries* vs *Single Query*, *Compiled Queries* → do notatki [[EF Core - Optymalizacja i Wnętrze]]

---

## Lektura uzupełniająca (równolegle wieczorami)
- [ ] **Sam Newman – *Building Microservices*** (poziom strategiczny: dekompozycja, wdrożenia Blue-Green/Canary, bezpieczeństwo, prawo Conwaya)