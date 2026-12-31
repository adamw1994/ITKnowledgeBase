---
tags:
  - cicd
  - azure-devops
  - deployment
  - dotnet
  - interview
created: 2026-12-31
---

> **TL;DR:** CI automatyzuje restore, build, testy i kontrolę jakości przy zmianie kodu; CD publikuje zweryfikowany artefakt i wdraża go na kolejne środowiska. Pipeline powinien zatrzymywać wdrożenie przy błędach testów lub walidacji.

## Continuous Integration

Typowy etap CI uruchamiany po pushu lub Pull Requeście:

1. `dotnet restore` i `dotnet build`.
2. Testy automatyczne oraz analiza statyczna i coverage.
3. Budowa obrazu kontenera i publikacja do Azure Container Registry (ACR), jeśli aplikacja jest konteneryzowana.

## Continuous Delivery / Deployment

CD promuje artefakt między środowiskami (Dev → Staging → Prod). Dla App Service można wdrożyć do slotu staging, wykonać smoke test i zamienić sloty; dla AKS aktualizuje się wdrażany obraz lub konfigurację workloadu. Pipeline powinien zapewnić kontrolę dostępu, audyt i możliwość rollbacku.

## Azure DevOps

* **Azure Boards** – zadania i planowanie pracy.
* **Azure Repos** – repozytoria Git, Pull Requesty i branch policies.
* **Azure Pipelines** – definicje pipeline'ów, często jako YAML w repozytorium.
* **Azure Container Registry (ACR)** – prywatny rejestr obrazów kontenerowych.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Opisz, jak pipeline promuje ten sam, zweryfikowany artefakt między środowiskami, gdzie przebiegają bramki jakości i jak ograniczasz ryzyko wdrożenia (sloty, smoke tests, rollback).
