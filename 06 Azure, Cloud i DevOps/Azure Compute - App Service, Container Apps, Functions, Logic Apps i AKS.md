---
tags:
  - azure
  - compute
  - app-service
  - container-apps
  - azure-functions
  - logic-apps
  - aks
  - keda
  - dapr
  - rekrutacja
created: 2026-12-27
---

> **TL;DR:** Usługi **Azure Compute** dzielą się na **klasyczny hosting PaaS** (*App Service*), **kontenery bez zarządzania klastrem** (*ACI*, *Azure Container Apps*), **pełną orkiestrację** (*AKS*) oraz **serverless event-driven** (*Azure Functions* w kodzie C# i *Logic Apps* w klockach no-code). Dla nowoczesnych mikroserwisów .NET złotym środkiem jest **Azure Container Apps (ACA)** z wbudowanym **KEDA** i **Dapr**.

---

## 1. Mapa decyzji: Kiedy wybrać którą usługę Compute?

| Usługa | Model | Skalowanie | Kiedy wybrać? |
| :--- | :--- | :--- | :--- |
| **Azure App Service** | **PaaS** (kod lub pojedynczy kontener) | *Scale Up* (większy tier) i *Scale Out* (więcej instancji) | Klasyczne Web API w ASP.NET Core, monolit, aplikacja webowa z **Deployment Slots** (*Zero Downtime Swap*). |
| **Azure Container Apps (ACA)** | **Serverless Containers** (ukryty Kubernetes) | **KEDA** (po ruchu HTTP, CPU lub długości kolejki Service Bus) + **scale to zero** | **Mikroserwisy .NET w Dockerze**, API + background workery, systemy *event-driven*. |
| **Azure Container Instances (ACI)** | Najprostszy hosting **pojedynczego kontenera** | Brak wbudowanego autoskalowania | Jednorazowe zadania (*burst jobs*), szybkie testy, tymczasowe środowiska. |
| **Azure Kubernetes Service (AKS)** | Zarządzany **Kubernetes** | Pełna kontrola (HPA, KEDA, Cluster Autoscaler) | Bardzo duże systemy, pełna kontrola nad siecią/politykami, *multi-cloud*, dedykowany zespół DevOps. |
| **Azure Functions** | **Serverless (Code-First)** | Automatyczne, **scale to zero** (*Consumption Plan*) | Krótkie metody C# wyzwalane *Triggerem* (HTTP, Timer, Service Bus, Event Grid, Blob). |
| **Azure Logic Apps** | **Serverless (Low-Code / No-Code)** | Automatyczne (plan *Consumption* / *Standard*) | Wyklikane workflow z gotowych konektorów (Teams, Outlook, SQL, SharePoint, SAP). |
| **Azure Static Web Apps** | Hosting **statycznego frontendu** | Globalne CDN + opcjonalne małe API (Azure Functions) | SPA (React, Angular, Blazor WASM), dokumentacja, lekkie aplikacje frontendowe. |

---

## 2. Szczegóły usług

* [[Azure App Service]] – App Service Plan, skalowanie, Deployment Slots i obrazy kontenerów.
* [[Azure Container Apps]] – KEDA, scale to zero, Dapr, rewizje oraz cold start.
* [[Azure Functions]] – triggery, bindings, model isolated worker i plany hostingu.
* [[Azure Logic Apps]] – workflow integracyjne i gotowe konektory.
* [[Azure Kubernetes Service (AKS)]] – orkiestracja Kubernetes i kompromisy operacyjne.

**Azure Container Instances (ACI)** to prosty hosting pojedynczego kontenera bez wbudowanego autoskalowania, przydatny do zadań jednorazowych, testów i środowisk tymczasowych. **Azure Static Web Apps** hostuje statyczne SPA i dokumentację przez globalne CDN, z opcjonalnymi Azure Functions.

> [!warning] Zimny start
> Functions na planie Consumption i ACA z `minReplicas = 0` mogą wolniej obsłużyć pierwsze żądanie po bezczynności. Dla krytycznego API rozważ ACA z minimalną repliką lub plan Premium dla Functions.

---

## 3. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Dobór usługi Compute w Azure zawsze opieram na złożoności systemu i koszcie utrzymania. Pod pojedyncze API lub monolit wybieram **Azure App Service** (PaaS, Deployment Slots). Pod krótką logikę sterowaną zdarzeniami biorę **Azure Functions**, a pod proste integracje z systemami typu Teams czy Outlook – **Logic Apps**. Dla nowoczesnych mikroserwisów w Dockerze moim domyślnym wyborem jest **Azure Container Apps (ACA)** – dostaję skalowanie po kolejkach z **KEDA**, rewizje pod Canary/Blue-Green oraz integrację z **Dapr**, bez narzutu operacyjnego pełnego klastra **AKS**.”*
