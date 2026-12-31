---
tags:
  - azure
  - aks
  - kubernetes
  - containers
  - interview
created: 2026-12-27
---

> **TL;DR:** **Azure Kubernetes Service (AKS)** to zarządzany Kubernetes dla obciążeń wymagających orkiestracji i kontroli nad klastrem. Daje więcej elastyczności niż App Service lub Container Apps, ale zwiększa odpowiedzialność operacyjną.

## Możliwości i kompromisy

AKS obsługuje obciążenia Kubernetes i mechanizmy skalowania takie jak HPA, KEDA i Cluster Autoscaler. Może być właściwy, gdy zespoły potrzebują niestandardowej sieci lub polityk, wspólnej platformy Kubernetes albo przenośności.

Zarządzany control plane nie zwalnia z odpowiedzialności za konfigurację klastra, bezpieczeństwo workloadów, aktualizacje, pojemność i codzienną obsługę. Dla standardowego API App Service lub Container Apps mogą spełnić wymagania przy mniejszym narzucie operacyjnym.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Wybierz AKS, gdy potrzeba kontroli nad Kubernetesem, możliwości platformy lub standardów zespołu przeważa nad kosztem utrzymania klastra. Wyjaśnij, czego nie zapewni prostszy PaaS.
