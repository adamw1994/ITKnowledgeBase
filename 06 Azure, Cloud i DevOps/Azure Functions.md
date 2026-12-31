---
tags:
  - azure
  - functions
  - serverless
  - dotnet
  - interview
created: 2026-12-27
---

> **TL;DR:** **Azure Functions** uruchamia kod wyzwalany zdarzeniami bez zarządzania serwerami. Triggery inicjują wykonanie, bindings łączą wejścia i wyjścia, a plan hostingu określa skalowanie, koszt i zachowanie przy zimnym starcie.

## Triggery i bindings

Funkcje mogą używać triggerów HTTP, Timer, Service Bus, Event Grid i Blob Storage. Opcjonalne bindings łączą typowe wejścia i wyjścia bez konieczności obsługi każdego szczegółu integracji w kodzie aplikacji.

## Hosting i zimne starty

* Plan Consumption może skalować do zera, przez co pierwsze wywołanie po okresie bezczynności może być wolniejsze.
* Plan Premium oferuje rozgrzane instancje; dobieraj plan do wymagań dotyczących opóźnień, skalowania i kosztu.
* Functions sprawdza się przy krótkich obciążeniach .NET i obsłudze zdarzeń. Do graficznej integracji systemów SaaS rozważ Logic Apps.

## Model workera .NET

W nowoczesnych Functions dla .NET preferuj **isolated worker model**: kod aplikacji działa w osobnym procesie niż host Functions, co daje kontrolę nad wersją .NET, DI i middleware.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Przed wyborem planu omów trigger, czas wykonania, idempotentność i przewidywany ruch. Zimny start przedstaw jako kompromis między opóźnieniem a kosztem, a nie automatyczny argument za utrzymywaniem ciepłych instancji.
