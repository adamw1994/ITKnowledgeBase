---
tags:
  - azure
  - logic-apps
  - serverless
  - integration
  - interview
created: 2026-12-27
---

> **TL;DR:** **Azure Logic Apps** to usługa low-code do integracji systemów za pomocą konektorów i kroków sterowanych zdarzeniami. Sprawdza się w orkiestracji i integracji SaaS; własna logika biznesowa i testowanie kodu zwykle lepiej pasują do Azure Functions.

## Model workflow

Logic Apps udostępnia graficzny edytor workflow oraz konektory do usług takich jak Teams, Outlook, SQL, SharePoint i SAP. Workflow może reagować na zdarzenie, wywoływać konektory i kierować wynik do kolejnych akcji.

Przykład: pojawienie się nowego pliku w Blob Storage może uruchomić workflow, który powiadomi kanał Teams i wyśle wiadomość przez Outlook.

## Wybór planu

Plany Consumption i Standard różnią się sposobem hostingu i możliwościami sieciowymi. Przed wyborem porównaj częstotliwość uruchomień, potrzebne konektory, granice integracji i wymagania operacyjne.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Odróżnij Logic Apps (orkiestracja workflow przez konektory) od Functions (własny kod). Wybierz usługę, która utrzyma kroki integracji obserwowalne i łatwe w utrzymaniu, nie przenosząc reguł domenowych do wizualnego workflow.
