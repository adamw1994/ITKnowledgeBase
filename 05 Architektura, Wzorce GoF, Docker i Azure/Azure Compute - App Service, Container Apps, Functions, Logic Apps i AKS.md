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

## 2. Kluczowe szczegóły techniczne (pod rozmowę rekrutacyjną)

### Azure App Service
* Działa na bazie **App Service Plan** – to on określa zasoby (CPU, RAM), cenę oraz to, ile aplikacji może współdzielić te same maszyny.
* **Deployment Slots:** Wdrażasz nową wersję na slot `Staging`, robisz *smoke test*, a potem błyskawiczny **`Swap`** z produkcją (**Zero Downtime Deployment** i łatwy *rollback*).
* **Managed Runtime vs Custom Container:** Możesz wrzucić bezpośrednio skompilowany kod .NET albo własny obraz Dockera.

### Azure Container Apps (ACA)
* Zbudowane na otwartych standardach (Kubernetes + Envoy), ale **nie zarządzasz node'ami, control plane ani złożonymi manifestami YAML**.
* **KEDA (*Kubernetes Event-driven Autoscaling*):** Skaluje repliki kontenerów na podstawie zdarzeń (np. głębokości kolejki w [[Polly (Resilience), Message Brokery (RabbitMQ vs Kafka vs Service Bus) i Microsoft Orleans|Azure Service Bus]] lub ruchu HTTP). Może zejść do **0 replik** przy braku pracy.
* **Dapr (*Distributed Application Runtime*):** Opcjonalny *sidecar* upraszczający komunikację między mikroserwisami (*service invocation*, *pub/sub*, *state store*, *secret store*).
* **Revisions (Rewizje):** Każde wdrożenie tworzy nową niezmienną wersję aplikacji – pozwala to dzielić ruch (np. **90% na v1 / 10% na v2**) pod **Blue/Green** i **Canary Releases**.

### Azure Functions vs Logic Apps
* **Azure Functions:** Normalny projekt .NET w Gicie, testy jednostkowe, debugowanie, logika biznesowa w C#. Wyzwalane przez *Trigger* + opcjonalne *Bindings* (wejście/wyjście).
* **Azure Logic Apps:** Graficzny edytor workflow w przeglądarce z setkami gotowych konektorów – idealne do spięcia zewnętrznych systemów (np. *nowy plik w Blobie → powiadomienie na Teamsach → mail w Outlooku*).

> [!warning] Uwaga na Cold Start!
> Jeśli w **Azure Functions** (*Consumption Plan*) lub w **ACA** (`minReplicas = 0`) aplikacja uśpi się z braku ruchu, pierwsze żądanie po przerwie będzie wolniejsze (*Cold Start*). Dla krytycznych API ustaw w ACA **`minReplicas = 1`**, a w Functions rozważ **Premium Plan** (*pre-warmed instances*).

> [!tip] Nie idź w AKS bez powodu
> Na rozmowach Senior .NET architekci bardzo cenią świadomość kosztów utrzymania. **AKS** wybierasz dopiero wtedy, gdy potrzebujesz pełnej kontroli nad siecią, niestandardowych polityk Kubernetesa lub przenośności między chmurami.

---

## 3. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Dobór usługi Compute w Azure zawsze opieram na złożoności systemu i koszcie utrzymania. Pod pojedyncze API lub monolit wybieram **Azure App Service** (PaaS, Deployment Slots). Pod krótką logikę sterowaną zdarzeniami biorę **Azure Functions**, a pod proste integracje z systemami typu Teams czy Outlook – **Logic Apps**. Dla nowoczesnych mikroserwisów w Dockerze moim domyślnym wyborem jest **Azure Container Apps (ACA)** – dostaję skalowanie po kolejkach z **KEDA**, rewizje pod Canary/Blue-Green oraz integrację z **Dapr**, bez narzutu operacyjnego pełnego klastra **AKS**.”*
