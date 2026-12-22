---
tags:
  - docker
  - azure
  - devops
  - cicd
  - opentelemetry
  - architektura
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **Docker** rozwiązuje problem *„u mnie działa”* dzięki konteneryzacji, a **Multi-Stage Builds** minimalizują rozmiar obrazu produkcyjnego (SDK tylko do budowania, lekki Runtime do uruchamiania). W **Azure** fundamentem pod .NET są usługi **PaaS** (*App Service + Deployment Slots*, *Azure Functions*, *Key Vault*, *Application Insights*). Do debugowania mikroserwisów używamy **Distributed Tracing (OpenTelemetry + `TraceId`)**.

---

## 1. Docker i Multi-Stage Builds

**Jaki problem rozwiązuje Docker?** Pakuje aplikację wraz z zależnościami i środowiskiem uruchomieniowym w spójny obraz kontenera – działa tak samo lokalnie, na testach i na produkcji. Szybszy i lżejszy od maszyn wirtualnych (współdzieli jądro systemu hosta).

**Multi-Stage Build (wzorzec produkcyjny dla .NET):**
```dockerfile
# Etap 1: Ciężki obraz SDK tylko do kompilacji i publikacji
FROM [mcr.microsoft.com/dotnet/sdk:8.0](https://mcr.microsoft.com/dotnet/sdk:8.0) AS build
WORKDIR /src
COPY ["MyApi.csproj", "./"]
RUN dotnet restore
COPY . .
RUN dotnet publish "MyApi.csproj" -c Release -o /app/publish

# Etap 2: Lekki obraz Runtime (bez kompilatorów i źródeł!)
FROM [mcr.microsoft.com/dotnet/aspnet:8.0](https://mcr.microsoft.com/dotnet/aspnet:8.0) AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "MyApi.dll"]
```
* **Zalety:** Obraz jest kilkukrotnie mniejszy (szybszy *deploy* i *pull*), a brak kompilatorów i kodu źródłowego na produkcji zmniejsza powierzchnię ataku.

---

## 2. Modele chmury: IaaS vs PaaS vs SaaS

| Model | Kto zarządza czym? | Przykład w Azure |
| :--- | :--- | :--- |
| **IaaS** *(Infrastructure)* | Dostawca: sprzęt, sieć, dyski. Ty: OS, aktualizacje, runtime, kod. | Azure Virtual Machines |
| **PaaS** *(Platform)* | Dostawca: OS, łaty, runtime. **Ty: tylko swój kod i konfiguracja.** | **Azure App Service**, Azure SQL, Azure Functions |
| **SaaS** *(Software)* | Dostawca: wszystko. Ty: tylko logujesz się i korzystasz. | Microsoft 365, Jira, Gmail |

---

## 3. Kluczowe usługi MS Azure pod .NET

* **Azure App Service (PaaS dla Web API):**
  * **Deployment Slots (*Zero Downtime*):** Wdrażasz nową wersję na slot `Staging`, testujesz, a potem robisz błyskawiczny **`Swap`** z produkcją.
  * **Scale Up** (mocniejsza maszyna: więcej RAM/CPU) vs **Scale Out** (więcej równoległych instancji aplikacji).
* **Azure Functions (Serverless):**
  * Krótki kod wyzwalany przez *Trigger* (HTTP, Timer, Service Bus, Blob).
  * **Cold Start (Zimny start):** W planie *Consumption* nieaktywna funkcja jest usypiana i startuje w 4–10 s. Rozwiązania: **Premium Plan** (*pre-warmed instances*), **Isolated Worker + Native AOT** (.NET 8/9) albo sztuczne pingowanie (*keep-alive* na timerze).
* **Azure Key Vault:** Bezpieczne przechowywanie haseł, kluczy API i connection stringów na produkcji (zastępuje lokalne `dotnet user-secrets`).
* **Application Insights:** Telemetria, logi, wyjątki oraz **Application Map** (wizualizacja wąskich gardeł między API, bazą i innymi serwisami).

---

## 4. Proces CI/CD (np. Azure DevOps)

1. **CI (*Continuous Integration*):** Wyzwalany po *push / Pull Request* → `dotnet restore` → `dotnet build` → `dotnet test` (zatrzymuje pipeline przy błędzie!) → analiza *Code Coverage* → budowa obrazu Dockera (Multi-Stage) → wypchnięcie do **Azure Container Registry (ACR)**.
2. **CD (*Continuous Deployment*):** Wdrożenie obrazu na **App Service** (najpierw slot `Staging`, potem `Swap`) lub aktualizacja tagu obrazu w **AKS (Kubernetes)**.

---

## 5. Debugowanie mikroserwisów: *Distributed Tracing*

Gdy jedno kliknięcie użytkownika przechodzi przez 6 mikroserwisów, nie szukasz błędu ręcznie w 6 plikach logów:
* Stosujesz **OpenTelemetry** (oraz np. Jaeger / Zipkin / Application Insights).
* Na wejściu (API Gateway) nadawany jest unikalny **`TraceId` / `CorrelationId`**, który przepływa przez **każde** wywołanie HTTP/gRPC oraz nagłówki wiadomości na RabbitMQ/Service Bus.
* Wklejasz jeden `TraceId` w narzędziu do logów i widzisz całą ścieżkę żądania oraz czasy każdego kroku na osi czasu.

---

## 6. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Obrazy .NET buduję wyłącznie jako Multi-Stage (SDK w etapie build, lekki Runtime/Alpine w finalnym). Na produkcji stawiam na PaaS (App Service z Deployment Slots do Zero Downtime Deployment), sekrety trzymam w Azure Key Vault, a przy mikroserwisach nie wyobrażam sobie pracy bez OpenTelemetry i propagacji `TraceId` przez HTTP i kolejki.”*
