---
tags:
  - dotnet
  - blazor
  - maui
  - avalonia
  - interview
created: 2026-12-31
aliases:
  - "Inne-Frameworki-DotNet-UI"
---

# Inne Frameworki UI w Ekosystemie .NET (Blazor, Avalonia, MAUI)

> **TL;DR:** Choć na backendzie króluje ASP.NET Core, ekosystem .NET pozwala budować również interfejsy webowe (**Blazor Server** / **WebAssembly**) oraz aplikacje desktopowe i mobilne (**Avalonia UI**, **.NET MAUI**).

## Krótkie porównanie

| Framework | Przeznaczenie | Jak działa i kluczowe cechy |
| :--- | :--- | :--- |
| **Blazor Server** | Aplikacje webowe (C# zamiast JS) | Logika i stan działają na **serwerze**. Zmiany DOM są wysyłane do przeglądarki przez stałe połączenie **SignalR** (WebSockets). Szybkie ładowanie, wymaga stałego połączenia z serwerem. |
| **Blazor WebAssembly (WASM)** | Aplikacje webowe (SPA w C#) | Runtime .NET i DLL-ki pobierają się do **przeglądarki** i działają po stronie klienta. Większy początkowy rozmiar paczki, ale może działać offline i nie obciąża serwera stanem UI. |
| **Avalonia UI** | Aplikacje desktopowe (*cross-platform*) | Open-source'owy framework (duchowy następca WPF) działający na **Windows, macOS i Linux**. Własny silnik renderowania – identyczny wygląd na każdym OS. |
| **.NET MAUI** | Aplikacje mobilne i desktopowe | *Multi-platform App UI* – następca Xamarin.Forms od Microsoftu. Jeden kod C#/XAML dla **Android, iOS, Windows i macOS**, wykorzystuje natywne kontrolki platformy. |

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Jako backendowiec nie musisz znać detali XAML-a – wystarczy świadomość *trade-offów* (np. **Blazor Server** = mały payload, ale stan na serwerze i zależność od stabilnego SignalR; **Blazor WASM** = cięższy start, ale pełne odciążenie serwera; **od .NET 8** Blazor pozwala łączyć oba tryby w jednej aplikacji jako *Interactive Auto*).
