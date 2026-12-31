---
tags:
  - azure
  - app-service
  - paas
  - dotnet
  - interview
created: 2026-12-27
---

> **TL;DR:** **Azure App Service** to zarządzany hosting PaaS dla API ASP.NET Core i aplikacji webowych. **App Service Plan** określa zasoby i koszt, a **Deployment Slots** umożliwiają test wdrożenia i ograniczają przestój przy podmianie wersji.

## Plan App Service i skalowanie

* **App Service Plan** określa CPU, pamięć, poziom cenowy i instancje robocze współdzielone przez aplikacje w planie.
* **Scale up** zmienia poziom planu, aby uzyskać więcej zasobów; **scale out** dodaje instancje i rozkłada między nimi żądania.
* Plan dobieraj do wymaganych zasobów i izolacji, a nie wyłącznie do liczby hostowanych aplikacji.

## Deployment Slots

Nową wersję wdrażaj na slot `Staging`, wykonaj testy dymne, a następnie zamień go ze slotem produkcyjnym przez **Swap**. Sloty ograniczają przestój i ułatwiają rollback; przed podmianą sprawdź ustawienia specyficzne dla slotu oraz rozgrzanie aplikacji.

## Sposoby hostowania

App Service może uruchamiać aplikację na zarządzanym runtime .NET albo hostować własny obraz kontenera. Dla prostego Web API wybierz runtime zarządzany przez platformę; kontener ma sens, gdy potrzebujesz kontroli nad pakowaniem lub środowiskiem uruchomieniowym.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Dla standardowego API lub monolitu wyjaśnij, dlaczego zarządzany PaaS i sloty spełniają wymagania operacyjne. Zaznacz, że AKS zwiększa odpowiedzialność za klaster i wymaga uzasadnienia potrzebą kontroli nad Kubernetesem lub wspólną platformą.
