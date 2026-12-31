---
tags:
  - azure
  - container-apps
  - keda
  - dapr
  - microservices
  - interview
created: 2026-12-27
aliases:
  - Azure Container Apps (ACA)
---

> **TL;DR:** **Azure Container Apps (ACA)** hostuje usługi kontenerowe bez konieczności zarządzania węzłami Kubernetes i control plane. **KEDA** skaluje repliki na podstawie HTTP lub zdarzeń, a rewizje pozwalają kontrolować podział ruchu.

## Platforma i skalowanie

* ACA bazuje na Kubernetesie i Envoy, ale ukrywa zarządzanie węzłami i control plane; dla typowych obciążeń nie wymaga utrzymywania pełnych manifestów Kubernetes.
* **KEDA** skaluje repliki na podstawie ruchu HTTP, CPU lub głębokości kolejki i może zejść do zera, gdy nie ma pracy.
* Dla API wrażliwego na opóźnienia ustaw minimalną liczbę replik większą od zera, aby ograniczyć wpływ zimnego startu.

## Rewizje i Dapr

* Każde wdrożenie tworzy niezmienną **rewizję**. Rewizje mogą dzielić ruch, np. 90% do v1 i 10% do v2, co wspiera wdrożenia canary i blue/green.
* **Dapr** jest opcjonalnym sidecarem udostępniającym mechanizmy wywołań między usługami, pub/sub, magazyn stanu i magazyn sekretów.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Przedstaw ACA jako zarządzaną opcję dla kontenerowych API i workerów, gdy nie jest potrzebna kontrola na poziomie Kubernetes. Porównaj skalowanie KEDA i rewizje z slotami App Service oraz większą kontrolą operacyjną AKS.
