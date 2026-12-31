---
tags:
  - azure
  - cloud
  - devops
  - interview
created: 2026-12-31
aliases:
  - "MS-Azure-Uslugi-i-Chmura"
---

# MS Azure: Modele Chmury i Kluczowe Usługi

> **TL;DR:** Modele chmury różnią się poziomem zarządzania: **IaaS** (zarządzasz systemem i aplikacją), **PaaS** (zarządzasz tylko aplikacją i danymi – np. App Service, Azure SQL) oraz **SaaS** (gotowy produkt dla użytkownika). W Azure warto dobrze znać różnice między **App Service**, **Azure Functions**, **Container Apps**, **Table Storage** oraz **Application Insights**.

## 1. Modele chmury: IaaS vs PaaS vs SaaS

| Model | Czym zarządzasz Ty | Przykłady w Azure / świecie |
| :--- | :--- | :--- |
| **IaaS** (*Infrastructure as a Service*) | System operacyjny, runtime, aktualizacje, sieć, aplikacja, dane. | Azure Virtual Machines (VM). |
| **PaaS** (*Platform as a Service*) | Tylko kod aplikacji i dane (chmura dba o OS, patche, skalowanie). | **Azure App Service**, Azure Functions, Azure SQL Database. |
| **SaaS** (*Software as a Service*) | Tylko konfiguracja i użytkownicy. | Microsoft 365, Azure DevOps, GitHub, Salesforce. |

## 2. Azure App Service

Zarządzana platforma PaaS do hostowania Web API i aplikacji webowych.
* **App Settings:** konfiguracja i zmienne środowiskowe (nadpisują `appsettings.json`, mogą odwoływać się bezpośrednio do **Key Vault**).
* **Deployment Slots i Swap:** pozwalają wdrożyć nową wersję aplikacji na slot `staging`, rozgrzać ją i przetestować, a potem wykonać **Swap** z slotem `production` (**zero-downtime deployment** i błyskawiczny rollback).
* **Scale up (*vertical*):** zmiana rozmiaru maszyny (więcej RAM/CPU) – wyższy tier `App Service Plan`.
* **Scale out (*horizontal*):** dodanie kolejnych instancji aplikacji (z automatycznym *load balancingiem* i regułami *autoscalingu*, np. przy CPU > 70%).

## 3. Application Insights

Usługa APM (*Application Performance Monitoring*) zbierająca logi, metryki, wyjątki, czasy odpowiedzi i zależności (SQL, HTTP, kolejki).
* **Application Map:** automatycznie rysuje graf połączeń między mikroserwisami, bazami i zewnętrznymi API, pokazując od razu, gdzie są opóźnienia i błędy (`5xx`).

## 4. Azure Functions (Serverless)

Platforma do uruchamiania krótkich, zdarzeniowych kawałków kodu bez zarządzania serwerami.
* **Triggery:** `HTTP`, `Timer` (CRON), `Service Bus Queue/Topic`, `Blob Storage`, `Event Grid`.
* **Cold Start:** opóźnienie pierwszego uruchomienia po okresie bezczynności w planie *Consumption* (spada instancja do 0).
* **Jak wyeliminować Cold Start?** Przejście na **Premium Plan** (*pre-warmed instances*) lub **Flex Consumption** (*Always Ready*).
* **Isolated worker model:** nowoczesny, zalecany model uruchomieniowy w .NET (kod aplikacji działa w osobnym procesie od hosta Functions – pełna kontrola nad wersją .NET, DI i middleware). Wspiera też **Native AOT** dla minimalnego czasu startu.

## 5. Azure Container Apps, Table Storage i Service Fabric

* **Azure Container Apps (ACA):** zarządzana platforma serwerless do uruchamiania kontenerów (oparta na Kubernetes i **KEDA** – autoskalowanie nawet do 0 na podstawie ruchu HTTP lub długości kolejki Service Bus/RabbitMQ). Prostsza alternatywa dla pełnego AKS.
* **Azure Table Storage:** bardzo tanie i szybkie nierelacyjne repozytorium NoSQL typu *key-value / wide-column*. Każda encja jest identyfikowana parą:
  * **`PartitionKey`** – określa partycję fizyczną (dobry klucz zapobiega *hot partition*).
  * **`RowKey`** – unikalny identyfikator w obrębie partycji.
* **Azure Service Fabric:** starsza platforma orkiestracji mikroserwisów i aplikacji rozproszonych od Microsoftu. Wspiera usługi:
  * **`Stateless`** – brak trwałego stanu w węźle (jak klasyczne API).
  * **`Stateful`** – stan replikowany między węzłami (*Reliable Collections*).
  * **`Reliable Actors`** – implementacja modelu aktorów (poprzednik/kuzyn Microsoft Orleans).

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Przy wyborze **hostingu w Azure** pokaż świadomość kosztów i złożoności: *"Do standardowego Web API biorę App Service albo Container Apps (jeśli chcę spójność z Dockerem i skalowanie KEDA). Pełne AKS wdrażam dopiero wtedy, gdy organizacja realnie potrzebuje pełnej kontroli nad klastrem Kubernetes – w przeciwnym razie to niepotrzebny koszt operacyjny."*
* Przy **Azure Functions** zawsze podkreślaj użycie **Isolated worker model** zamiast przestarzałego *in-process*.
