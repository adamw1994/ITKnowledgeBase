---
tags:
  - architektura
  - mikroserwisy
  - eda
  - saga
  - transakcje-rozproszone
  - dotnet
  - system-design
  - rekrutacja
source: "[[Saga pattern]]"
created: 2026-12-10
---

> **TL;DR:** W architekturze rozproszonej **Saga gwarantuje ACD (Atomicity, Consistency, Durability), ale nie gwarantuje Izolacji (I)**. Ponieważ lokalne transakcje poszczególnych mikroserwisów są zatwierdzane natychmiast po wykonaniu, inne procesy widzą stany pośrednie w trakcie trwania Sagi. Aby ochronić spójność biznesową przed anomalią współbieżności, stosujemy **Semantic Lock** (blokadę na poziomie statusu domenowego), natomiast granicę między krokami odwracalnymi (kompensacja) a nieodwracalnymi (ponawianie do skutku) wyznacza **Pivot Transaction**.

---

## 1. Dlaczego Saga to „ACD bez I” (Brak Izolacji)?

W klasycznym monolicie z pojedynczą bazą danych SQL działa model **ACID**. Właściwość **Isolation (Izolacja)** sprawia, że dopóki transakcja nie wykona `COMMIT`, żadna inna transakcja nie widzi jej częściowych zmian (chroni przed *Dirty Reads*, *Lost Updates* i *Non-Repeatable Reads*).

W **Sadze** proces składa się z sekwencji niezależnych, lokalnych transakcji ($T_1, T_2, T_3$) wykonywanych w osobnych bazach danych różnych mikroserwisów. Każda z nich wykonuje własny `COMMIT` od razu po zakończeniu swojego kroku – **nie ma rozproszonego locka trzymanego przez cały czas trwania procesu** (bo zabiłoby to wydajność i dostępność systemu – patrz: antywzorzec *2PC / Two-Phase Commit*).

### Czym grozi brak izolacji? (3 główne anomalie w Sadze)

1. **Dirty Read (Brudny odczyt):**
   * *Scenariusz:* Klient składa zamówienie, `OrderService` zapisuje je jako `Created` (COMMIT), `PaymentService` pobiera 500 zł (COMMIT), ale po 2 sekundach `InventoryService` odrzuca zamówienie z braku towaru i uruchamia kompensację.
   * *Problem:* W tych 2 sekundach inny serwis (np. raportujący saldo lub wyświetlający listę aktywnych zamówień klienta) widzi zamówienie jako opłacone, mimo że za chwilę zostanie ono wycofane.
2. **Lost Update (Utracona modyfikacja):**
   * *Scenariusz:* Trwa Saga składania zamówienia (`T1` zarezerwowało środki), ale w połowie procesu użytkownik klika „Anuluj zamówienie” lub „Zmień adres dostawy”. Drugi proces nadpisuje stan zamówienia, nie wiedząc, że pierwsza Saga jeszcze nie skończyła pracy i za chwilę wykona kolejny krok.
3. **Non-Repeatable / Fuzzy Read (Niespójny odczyt salda/limitu):**
   * *Scenariusz:* Klient ma 1000 zł limitu kredytowego i wysyła niemal równocześnie dwa zamówienia po 800 zł. Dwie niezależne Sagi sprawdzają limit w tym samym momencie, obie widzą 1000 zł, obie przechodzą dalej, a dopiero na końcu jedna z nich wywala się na przekroczeniu salda.

---

## 2. Semantic Lock (Blokada Semantyczna)

Skoro silnik bazy danych nie blokuje wiersza na czas trwania całego procesu rozproszonego, **musimy zaimplementować blokadę na poziomie modelu domenowego**. Tym właśnie jest **Semantic Lock**.

### Jak to działa?
Zamiast ustawiać encję od razu w stan docelowy (np. `Approved` / `Confirmed`), wprowadzamy **jawne stany przejściowe (*Pending States*)**, np.:
* `OrderStatus.ApprovalPending` (oczekuje na zatwierdzenie)
* `OrderStatus.PaymentPending` (trwa procesowanie płatności)
* `OrderStatus.CancellationPending` (trwa wycofywanie Sagi)
* `CreditReservationStatus.Pending` (środki tymczasowo zamrożone)

### Co daje Semantic Lock w praktyce?
* **Ochrona przed *Lost Update*:** Jeśli encja ma status `*Pending`, agregat odrzuca inne operacje modyfikujące (np. metoda `order.ChangeShippingAddress()` rzuca wyjątek domenowy: *"Nie można zmienić adresu podczas autoryzacji płatności"*).
* **Ochrona przed *Dirty Read*:** Inne serwisy (np. fakturowanie, powiadomienia, analityka) ignorują rekordy ze statusem `*Pending` albo wyświetlają w UI komunikat *„Przetwarzanie zamówienia...”*, dopóki Saga nie zdejmie blokady, zmieniając status na finalny (`Confirmed` lub `Rejected`).
* **Jawne wyrażenie niepewności w domenie:** Zamiast ukrywać stan pośredni, czynimy go częścią *Ubiquitous Language*.

---

## 3. Pivot Transaction (Transakcja Obrotowa / Punkt Bez Odwrotu)

W teorii Sagi (Chris Richardson – *Microservices Patterns*) każdy krok procesu dzieli się na jedną z trzech kategorii:

| Typ transakcji w Sadze | Rola i zachowanie | Przykład (Proces E-commerce) |
| :--- | :--- | :--- |
| **1. Compensatable Transaction** *(Transakcja kompensowalna)* | Krok, który **można logicznie odkręcić** za pomocą transakcji kompensującej, jeśli któryś z kolejnych kroków zawiedzie. | • Utworzenie zamówienia (`ApprovalPending`) → kompensacja: `RejectOrder`<br>• Rezerwacja towaru w magazynie → kompensacja: `ReleaseStock`<br>• Blokada środków na karcie → kompensacja: `RefundPayment` |
| **2. Pivot Transaction** *(Punkt bez odwrotu)* | **Kluczowy moment decyzyjny Sagi.** Jeśli Pivot Transaction się powiedzie, Saga **musi dojść do końca** (nie ma już odwrotu do kompensacji). Jeśli zawiedzie – uruchamia kompensację wszystkich wcześniejszych kroków. | • **Finalne obciążenie karty / zatwierdzenie zamówienia** po pomyślnej rezerwacji towaru. |
| **3. Retriable Transaction** *(Transakcja ponawialna)* | Kroki wykonywane **po** Pivot Transaction. Z definicji **nie mogą zawieść biznesowo** (walidacje i rezerwacje już przeszły) – w razie błędów technicznych (timeout sieci, awaria brokera) są **ponawiane do skutku (Retry + Idempotency)**. | • Zmiana statusu zamówienia z `ApprovalPending` na `Confirmed`<br>• Zlecenie wysyłki kurierowi (`ScheduleShipment`)<br>• Wysłanie e-maila z potwierdzeniem |

```mermaid
flowchart LR
    T1["T1: Create Order\n(Pending)\n[Compensatable]"] --> T2["T2: Reserve Stock\n[Compensatable]"]
    T2 --> T3{{"T3: Charge Payment\n[PIVOT TRANSACTION]"}}
    T3 -- "Sukces (Brak odwrotu)" --> T4["T4: Confirm Order\n[Retriable]"]
    T4 --> T5["T5: Send Email\n[Retriable]"]
    T3 -- "Błąd płatności" --> C2["C2: Release Stock"]
    C2 --> C1["C1: Reject Order"]
```

### Dlaczego podział na Compensatable → Pivot → Retriable jest tak ważny?
1. **Nie wszystko da się cofnąć w realnym świecie:** Wysłanego e-maila, wypalonego SMS-a czy zaksięgowanego przelewu zewnętrznego nie da się „wycofać” z bazy. Dlatego takie operacje zawsze umieszczamy **po Pivot Transaction** jako *Retriable Transactions*.
2. **Upraszcza projektowanie Sagi:** Nie musisz pisać kosztownych mechanizmów kompensujących dla każdego kroku w systemie – piszesz je **tylko dla kroków przed Pivot Transaction**. Wszystko po Pivocie zabezpieczasz wzorcem **Transactional Outbox + Idempotent Consumer + Exponential Backoff Retry**.

---

## 4. Kontekst .NET: Semantic Lock i Pivot w Agregacie i MassTransit

### A. Semantic Lock wewnątrz Agregatu Domenowego (C#)
Agregat pilnuje, aby w trakcie trwania Sagi (`ApprovalPending`) nie doszło do równoległej modyfikacji stanu (*Lost Update*):

```csharp
public enum OrderStatus
{
    ApprovalPending, // Semantic Lock aktywny
    Confirmed,       // Lock zdjęty – stan finalny
    Rejected         // Lock zdjęty – po kompensacji
}

public sealed class Order
{
    public Guid Id { get; private set; }
    public OrderStatus Status { get; private set; }
    public string ShippingAddress { get; private set; }

    public static Order Create(string address) => new()
    {
        Id = Guid.NewGuid(),
        Status = OrderStatus.ApprovalPending, // Zakładamy Semantic Lock na starcie Sagi
        ShippingAddress = address
    };

    // Ochrona przed Lost Update podczas trwania Sagi
    public void UpdateShippingAddress(string newAddress)
    {
        if (Status == OrderStatus.ApprovalPending)
            throw new DomainException("Operacja zablokowana: trwa weryfikacja płatności i magazynu.");

        if (Status == OrderStatus.Rejected)
            throw new DomainException("Nie można edytować odrzuconego zamówienia.");

        ShippingAddress = newAddress;
    }

    // Retriable Transaction po przejściu Pivot Transaction
    public void Confirm()
    {
        if (Status == OrderStatus.Confirmed) return; // Idempotentność
        if (Status != OrderStatus.ApprovalPending)
            throw new DomainException($"Nieprawidłowe przejście ze statusu {Status}.");

        Status = OrderStatus.Confirmed;
    }
}
```

### B. Maszyna Stanów w MassTransit (Pivot + Retry)
* Przed **Pivot Transaction** (`PaymentCharged`): błąd magazynu lub płatności przełącza maszynę stanów w gałąź kompensacji (`Publish(new ReleaseStockCommand(...))`, `TransitionTo(Faulted)`).
* Po **Pivot Transaction**: komunikaty wysyłane przez **Transactional Outbox** mają skonfigurowane ponawianie (`UseMessageRetry(r => r.Exponential(...))`) oraz kolejki błędów (*Dead Letter Queue / `_error`*), ponieważ proces biznesowy został już zatwierdzony i musi zostać doprowadzony do końca.

---

## 5. Uzupełnienie Seniorskie: Inne techniki mitygacji braku izolacji

Oprócz *Semantic Lock* w zaawansowanych systemach stosuje się dodatkowo:
* **Commutative Updates (Aktualizacje przemienne):** Projektowanie operacji tak, aby kolejność ich wykonania nie zmieniała wyniku końcowego (np. zamiast nadpisywać saldo `SetBalance(800)`, używamy operacji relatywnych `Debit(200)` oraz `Credit(200)` – dzięki temu równoległe wykonanie dwóch operacji nie gubi aktualizacji).
* **Pessimistic View (Podejście pesymistyczne w kolejności kroków):** Ustawianie najbardziej ryzykownych kroków (np. sprawdzenia limitu kredytowego lub rezerwacji ostatniej sztuki towaru) **na samym początku Sagi**, aby minimalizować okno czasowe, w którym dane są w stanie niepewnym.
* **Reread Value (Ponowny odczyt przed zapisem):** Tuż przed wykonaniem finalnego zapisu Saga ponownie odczytuje rekord z bazy, sprawdzając (np. przez `RowVersion` / Optimistic Concurrency w EF Core), czy dane nie zmieniły się w trakcie trwania procesu.

---

## 6. Słowniczek skrótów
* **ACD** (*Atomicity, Consistency, Durability*) – gwarancje transakcyjne zapewniane przez Sagę (celowo bez *Isolation*).
* **2PC** (*Two-Phase Commit*) – protokół rozproszonych transakcji blokujących zasoby na wielu bazach jednocześnie; niezalecany w mikroserwisach ze względu na niską skalowalność i podatność na awarie koordynatora.
* **Pivot Transaction** – punkt zwrotny Sagi; po jego pomyślnym zatwierdzeniu proces nie może zostać wycofany kompensacją i musi zostać dokończony poprzez ponawianie (*Retry*).
* **Semantic Lock** – wzorzec projektowy polegający na oznaczaniu rekordu statusem przejściowym (`*Pending`) na czas trwania Sagi w celu ochrony przed współbieżnymi modyfikacjami i brudnymi odczytami.

---

## 7. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* **Gdy pytają, czym transakcja w Sadze różni się od transakcji ACID w bazie danych:**
  > *„Saga zapewnia Atomicity, Consistency i Durability, ale rezygnuje z Isolation – poszczególne lokalne transakcje są zatwierdzane od razu, więc inne procesy mogą zobaczyć stany pośrednie. Aby uniknąć anomalii takich jak Dirty Read czy Lost Update, stosujemy Semantic Lock, czyli jawne statusy przejściowe w domenie (np. ApprovalPending), które blokują edycję encji do momentu zakończenia Sagi.”*
* **Gdy pytają, jak radzisz sobie z krokami w Sadze, których nie da się cofnąć (np. wysyłka maila, zlecenie kuriera):**
  > *„Dzielę kroki Sagi na trzy fazy: Compensatable, Pivot Transaction oraz Retriable. Kroki nieodwracalne umieszczam zawsze po Pivot Transaction – czyli po punkcie, w którym kluczowe warunki biznesowe (np. płatność i rezerwacja towaru) zostały już zatwierdzone. Od tego momentu nie ma odwrotu do kompensacji, a wszystkie kolejne kroki realizuję jako idempotentne Retriable Transactions wsparte wzorcem Transactional Outbox.”*

---

## Powiązane notatki
* [[Saga pattern]]
* [[Transactional Outbox]]
* [[Idempotency i Deduplikacja]]
* [[Eventual Consistency]]
