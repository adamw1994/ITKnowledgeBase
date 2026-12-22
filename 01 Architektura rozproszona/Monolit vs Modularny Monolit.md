---
tags:
  - architektura
  - modular-monolith
  - ddd
  - dotnet
  - mikroserwisy
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** Zarówno klasyczny, jak i modularny monolit wdraża się jako **jedną jednostkę wdrożeniową (*single deployment unit*)**. Różnica polega na tym, że **Modularny Monolit** **twardo wymusza granice** między modułami (*Bounded Contexts*): osobne projekty/assembly, komunikacja wyłącznie przez jawne **Public API** (interfejs lub zdarzenia) oraz izolacja danych na poziomie **schematów w bazie danych** [00:00:53], [00:07:14], [00:09:16].

---

## 1. Czym jest moduł i po co nam Modularny Monolit?

* **Moduł** to niezależny, samowystarczalny komponent systemu (np. *Users*, *Payments*, *Bookings*, *Notifications*), który odpowiada jednemu *Bounded Context* [00:00:23].
* Wewnątrz każdego modułu możesz użyć innej architektury (np. *Clean Architecture*, *Vertical Slices*) – to wyłącznie detal implementacyjny modułu [00:02:25].
* **Główna korzyść:** Zyskujesz elastyczność zbliżoną do mikroserwisów (łatwe wydzielenie modułu do osobnego serwisu, własne skalowanie, wersjonowanie czy dedykowana baza danych), bez przedwczesnego płacenia kosztu złożoności systemów rozproszonych [00:01:08], [00:01:58].
* **Koszt (trade-off):** Wymaga więcej pracy z góry (*upfront work*) oraz wprowadzenia dyscypliny i reguł w kodzie [00:01:29].

---

## 2. Jak w zwykłym monolicie po cichu psują się granice?

Na przykładzie aplikacji *RunTracker* w *Clean Architecture* z dwoma obszarami (`Users` oraz `Training`) [00:02:58]:
* **W warstwie `Domain`** łatwo zachować porządek folderami (np. `Workout` przechowuje tylko `UserId`, zamiast całej encji `User`) [00:03:58].
* **W warstwie `Application`** granice zaczynają się rozmywać – *Command Handlery* z kontekstu `Training` zaczynają bezpośrednio importować i używać typu `User` z kontekstu `Users` [00:04:43]. Z czasem pojawia się ukryty *coupling* i efekty uboczne (zmiana w `Users` nieświadomie psuje `Training`) [00:05:46].
* **Na poziomie bazy danych** nic nie powstrzymuje przed zrobieniem `JOIN` prosto do tabeli `Users` z innego kontekstu – ten typ sprzężenia jest najtrudniejszy do późniejszego rozplątania [00:06:04].

---

## 3. Jak Modularny Monolit wymusza granice? (3 filary)

| Filar | Klasyczny Monolit | Modularny Monolit |
| :--- | :--- | :--- |
| **Struktura kodu** | Foldery w jednym wspólnym projekcie (`Domain`, `Application`). | Folder `Modules/`, gdzie **każdy moduł ma własne projekty/assembly** (np. osobne `Users.Domain`, `Training.Domain`). Kompilator blokuje nielegalne referencje między encjami [00:06:54], [00:07:14]. |
| **Komunikacja** | Bezpośrednie referencje do encji i serwisów innych kontekstów. | Dedykowany projekt **`Public API`** (np. `Users.Api`), wystawiający wyłącznie wąski **interfejs** (komunikacja synchroniczna) lub **zdarzenia / eventy** (asynchroniczna) i zwracający lekki snapshot DTO zamiast całej encji [00:07:46], [00:08:48]. |
| **Baza danych** | Wspólny `DbContext` i tabele w jednym schemacie (`dbo`). | **Osobny `DbContext`** i **osobny schemat SQL** dla każdego modułu (np. `users.*`, `training.*`). Daje to izolację logiczną i możliwość ustawienia osobnych uprawnień dostępu per schemat [00:09:08]. |

* **Composition Root (Web API):** Główny projekt API jawnie rejestruje zależności każdego modułu osobno (np. `AddUsersModule()`, `AddTrainingModule()`) [00:09:43].

---

## 4. Wydzielenie modułu do mikroserwisu

Gdy zajdzie taka potrzeba, przenosisz projekty jednego modułu do osobnego serwisu i podmieniasz lokalne wywołania *in-memory* na komunikację sieciową (HTTP/gRPC lub broker wiadomości) [00:10:03].

> [!note] Czy zwykły monolit może być modularny?
> Tak [00:10:27]! *Modularny Monolit* to po prostu nazwa na podejście, w którym granice między modułami są **rygorystycznie wymuszane** przez osobne assembly, jawne kontrakty API i izolację w bazie danych – dlatego stosują go nawet globalne firmy jak **Shopify** [00:10:40], [00:11:01].

---

## 5. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Zwykły podział na foldery w monolicie nie chroni przed narastaniem couplingu – szczególnie w warstwie Application i przez wspólne JOIN-y w bazie. W modularnym monolicie nadal wdrażam jedną aplikację, ale fizycznie wymuszam granice Bounded Contextów: osobne assembly per moduł, komunikacja wyłącznie przez Public API (interfejs z DTO lub eventy) oraz osobny `DbContext` i schemat w bazie danych. Dzięki temu unikam przedwczesnego kosztu mikroserwisów, zachowując gotowość do ich późniejszego wydzielenia.”*
