---
tags:
  - docker
  - containers
  - dotnet
  - security
  - interview
created: 2026-12-22
---

> **TL;DR:** Docker pakuje aplikację i jej zależności w przenośny obraz. W .NET **Multi-Stage Build** używa SDK do kompilacji, a w obrazie końcowym pozostawia tylko opublikowaną aplikację i runtime; uruchamiaj kontener jako użytkownik nie-root.

## Multi-Stage Build dla .NET

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["MyApi.csproj", "./"]
RUN dotnet restore
COPY . .
RUN dotnet publish "MyApi.csproj" -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
USER app
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

Etap build używa SDK i narzędzi kompilacji, natomiast finalny obraz nie zawiera źródeł ani kompilatora. Ogranicza to rozmiar obrazu i powierzchnię ataku; dobierz obraz bazowy do wymagań kompatybilności i diagnostyki.

## Uruchamianie kontenerów

Kontener współdzieli kernel hosta i jest lżejszy od VM, ale nie powinien być traktowany jako trwały magazyn danych. Dane stanowe wymagają wolumenów lub zewnętrznej usługi. Na produkcji ustaw nie-root user, minimalny zestaw narzędzi i bezpieczne źródło sekretów.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Wyjaśnij różnicę między etapem SDK i runtime, uzasadnij obraz bazowy wymaganiami aplikacji i pamiętaj o użytkowniku nie-root oraz zarządzaniu sekretami poza obrazem.
