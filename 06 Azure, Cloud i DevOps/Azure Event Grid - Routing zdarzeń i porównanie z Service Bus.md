---
tags:
  - azure
  - event-grid
  - event-driven
  - mikroserwisy
  - serverless
  - rekrutacja
created: 2026-12-27
---

> **TL;DR:** **Azure Event Grid** to w pełni zarządzany, serverlessowy **router zdarzeń (*event routing service*)** działający w modelu **Push** (natychmiast wypycha zdarzenie do odbiorcy). W przeciwieństwie do [[Polly (Resilience), Message Brokery (RabbitMQ vs Kafka vs Service Bus) i Microsoft Orleans|Azure Service Bus]], nie służy do przekazywania ciężkich komend biznesowych ani niezawodnego kolejkowania kroków transakcji – jego zadaniem jest **błyskawiczne powiadomienie wielu subskrybentów, że „coś się właśnie wydarzyło”** (np. wgrano plik do Blob Storage albo utworzono zasób w Azure).

---

## 1. Zdarzenie (*Event*) vs Wiadomość (*Message*) – klucz do zrozumienia

Żeby nie mylić Event Grid z Service Bus, trzeba rozróżnić dwie rzeczy:

* **Zdarzenie (Event – domena Event Grid):**
  * To lekka informacja o **fakcie z przeszłości** (*„wrzucono plik `foto.jpg` do kontenera”*).
  * Nadawca **nie wie i nie obchodzi go**, kto ani czy w ogóle ktoś na to zareaguje.
  * Brak ciężkiego ładunku biznesowego – zwykle tylko metadane (typ, źródło, temat, URL do pliku).
* **Wiadomość / Komenda (Message – domena Service Bus):**
  * To **zlecenie lub dane biznesowe**, na których nadawcy zależy (*„przetwórz zamówienie nr 123 i obciąż kartę”*).
  * Nadawca oczekuje, że odbiorca na pewno odbierze wiadomość, przetworzy ją w bezpieczny sposób (np. z zachowaniem kolejności FIFO) i potwierdzi wykonanie (`ACK`).

---

## 2. Porównanie: Event Grid vs Service Bus (Topic) vs Event Hubs

| Cecha | Azure Event Grid | Azure Service Bus (Topic / Queue) | Azure Event Hubs |
| :--- | :--- | :--- | :--- |
| **Główna rola** | **Routing lekkich zdarzeń** (reakcja na zmiany w Azure i własne eventy) | **Niezawodne kolejkowanie** komend i transakcji biznesowych | **Strumieniowanie ogromnych danych** (telemetria, logi, IoT) |
| **Model dostawy** | **Push** (Event Grid aktywnie woła endpoint odbiorcy) | **Pull** (konsument sam pobiera wiadomość z kolejki/subskrypcji) | **Pull** (konsumenci czytają z offsetem jak w Kafce) |
| **Co się dzieje ze zdarzeniem?** | Jest wypychane natychmiast; po 24h nieudanych prób trafia do Dead-Letter | Czeka w kolejce/subskrypcji aż konsument je pobierze i zrobi `Complete` | Zostaje w logu przez określony czas (retencja) – można je odtwarzać (*replay*) |
| **Wbudowane zdarzenia Azure** | **Tak** (Blob Storage, Resource Groups, IoT Hub itp.) | Nie (tylko to, co sam wyślesz z kodu) | Nie (tylko strumień danych) |
| **Zaawansowane funkcje** | Filtrowanie po `Subject` / `EventType`, fan-out, bardzo niski koszt | **Sessions (FIFO)**, transakcje, harmonogramowanie, deduplikacja | Partycjonowanie pod miliony zdarzeń/s |
| **Kiedy wybrać?** | Reakcja na nowy plik w Blobie, automatyzacja operacji w Azure, lekkie powiadomienia | Płatności, zamówienia, orkiestracja Saga, procesy, gdzie nic nie może zginąć | Telemetria z czujników, clickstream, logi analityczne |

> [!tip] Częsty wzorzec w praktyce: łączenie obu usług!
> Event Grid **nie wyklucza** kolejek. Bardzo popularny schemat to:
> 1. Ktoś wrzuca plik do Azure Blob Storage.
> 2. **Event Grid** błyskawicznie wypycha zdarzenie do **Service Bus Queue** albo **Storage Queue**.
> 3. Twoje mikroserwisy lub Azure Functions pobierają zadania z kolejki swoim tempem (buforowanie obciążenia).

---

## 3. Pięć podstawowych pojęć w Event Grid

1. **Event** – opis tego, co się wydarzyło (w JSON-ie zawiera m.in. `id`, `subject`, `eventType`, `data`).
2. **Event Source** – miejsce, w którym zdarzenie powstało (np. *Blob Storage*, *Resource Group*, *Subskrypcja Azure* albo Twoja aplikacja).
3. **Topic (Temat)** – endpoint (URL REST API), do którego wysyłasz **własne (*custom*) zdarzenia** z aplikacji. Dla wbudowanych usług Azure (*System Topics*) nie musisz go ręcznie tworzyć – działa sam.
4. **Event Subscription** – zasada określająca: *„które zdarzenia z danego tematu i dokąd mają zostać wysłane”*. Tu ustawiasz **filtry** (np. prefiks ścieżki, typ zdarzenia).
5. **Event Handler** – usługa, która faktycznie odbiera i obsługuje zdarzenie: **Azure Functions**, **Logic Apps**, **Webhooks** (dowolne własne API), **Storage Queue**, **Service Bus Queue**, **Event Hubs**.

---

## 4. Kluczowe cechy techniczne (i pułapki)

* **Fan-out bez wysiłku:** Na jeden *Topic* możesz podpiąć wiele niezależnych *Subscriptions* (np. jednocześnie wysłać ten sam event do Webhooka i do Storage Queue).
* **Niezawodność (Retry):** Jeśli Twój endpoint odbiorczy nie odpowiada lub zwraca błąd, Event Grid automatycznie ponawia próbę dostarczenia przez **24 godziny** z narastającym opóźnieniem (*exponential backoff*).
* **Koszt i skala:** Model *pay-per-event* (brak opłaty za bezczynność), przepustowość do milionów zdarzeń na sekundę.
* **Wymaganie w Azure:** W nowej subskrypcji dostawca zasobów `Microsoft.EventGrid` musi być zarejestrowany w *Resource Providers* (jednorazowo).

> [!warning] Najgroźniejsza pułapka: nieskończona pętla i spalenie budżetu!
> Jeśli subskrybujesz zdarzenie `BlobCreated` na całym koncie *Storage Account* (np. bez filtra), to każde wgranie pliku do **dowolnego** kontenera wyzwoli Twoją funkcję / Logic App. Jeśli ta funkcja zapisuje wynikowy plik (np. miniaturkę zdjęcia) **z powrotem na to samo konto**, wyzwoli kolejne zdarzenie → nieskończona pętla!
> **Zawsze ustawiaj `Prefix Filter` / `Suffix Filter`** w subskrypcji (np. tylko dla konkretnego kontenera).

---

## 5. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„Event Grid i Service Bus to nie konkurenci, tylko inne narzędzia. Event Grid to lekki, serverlessowy router w modelu Push – używam go, gdy chcę błyskawicznie zareagować na zdarzenie (np. nowy plik w Blob Storage, zmiana zasobu w Azure) albo zrobić prosty fan-out na webhooki i Azure Functions. Jeśli natomiast muszę przekazać krytyczną komendę biznesową z gwarancją kolejności (Sessions/FIFO), transakcjami i pełną kontrolą po stronie konsumenta w modelu Pull, sięgam po Service Bus. Często też łączę je ze sobą – Event Grid łapie zdarzenie i wrzuca je do kolejki jako bufor.”*
