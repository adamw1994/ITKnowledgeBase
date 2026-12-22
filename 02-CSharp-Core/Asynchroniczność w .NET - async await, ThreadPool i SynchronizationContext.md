---
tags:
  - csharp
  - dotnet
  - async
  - wielowatkowosc
  - wydajnosc
  - rekrutacja
created: 2026-12-22
---

> **TL;DR:** **`async`/`await`** to cukier składniowy generujący **maszynę stanów (`IAsyncStateMachine`)** dla operacji **I/O-bound** – zwalnia wątek do **ThreadPool**, zamiast go blokować. **Nigdy nie używaj `async void`** (poza *event handlerami* UI), bo nie ma `Taska`, do którego mógłby trafić wyjątek.

---

## 1. Asynchroniczność vs Wielowątkowość vs Równoległość

| Pojęcie | Co robi? | Kiedy stosować? | Przykład w .NET |
| :--- | :--- | :--- | :--- |
| **Asynchroniczność (*Async*)** | **Nie blokuje wątku**, gdy czekasz na odpowiedź z zewnątrz (zwalnia go do puli). | **I/O-bound** (baza danych, HTTP API, dysk, Redis). | `async/await`, `Task`, `IAsyncEnumerable<T>` |
| **Wielowątkowość (*Multithreading*)** | Wykorzystuje wiele wątków (przełączanych lub na osobnych rdzeniach). | Gdy trzeba odciążyć główny wątek (UI) lub robić zadania w tle. | `Thread`, `ThreadPool`, `Task.Run` |
| **Równoległość (*Parallelism*)** | Wykonuje wiele obliczeń **fizycznie w tej samej chwili** na różnych rdzeniach CPU. | **CPU-bound** (kompresja, obróbka wideo/obrazu, ciężka matematyka). | `Parallel.ForEach`, `PLINQ` |

> [!tip] Klasyk z rozmów: 16 zablokowanych wątków na serwerze
> Jeśli 16 wątków stoi i czeka synchronicznie na odpowiedź z SQL Servera, serwer nie może obsłużyć 17. żądania mimo że CPU ma 5% użycia (*thread pool starvation*). Przejście na `async/await` zwalnia wątki na czas oczekiwania na I/O i pozwala tym samym 16 wątkom obsłużyć tysiące równoległych żądań HTTP.

---

## 2. Jak działa `async/await` pod spodem?

1. Kompilator zamienia metodę `async` w **maszynę stanów** (strukturę implementującą `IAsyncStateMachine`).
2. Gdy kod trafia na `await`:
   * Jeśli `Task` jest już zakończony (*hot path* / synchroniczny) – metoda leci dalej bez żadnego przełączania wątków.
   * Jeśli `Task` jeszcze trwa – stan zmiennych lokalnych jest zapisywany w maszynie stanów, rejestrowana jest kontynuacja (`TaskAwaiter`), a **bieżący wątek wraca do `ThreadPool`**.
3. Gdy operacja I/O się zakończy, wolny wątek z puli wznawia maszynę stanów dokładnie od miejsca, w którym się zatrzymała.

---

## 3. Dlaczego NIE używamy `async void`?

W metodzie `async Task` każdy wyjątek jest **przechwytywany i zapisywany wewnątrz obiektu `Task`** – zostanie rzucony dopiero w momencie `await`.

W **`async void` nie istnieje obiekt `Task`**:
* Nie możesz na nią zrobić `await` (nie wiesz, kiedy się skończy).
* **Nie możesz złapać wyjątku** przez `try { FooAsync(); } catch { }`.
* Nieobsłużony wyjątek leci prosto na `SynchronizationContext` / `ThreadPool` i **ubija cały proces aplikacji**.

**Jedyny dozwolony wyjątek:** *event handlery* w UI (np. `private async void Button_Click(object sender, EventArgs e)`).

---

## 4. `ThreadPool` – jak działa?

Tworzenie fizycznego wątku OS jest drogie (czas CPU + ~1 MB pamięci na stos). **`ThreadPool`** trzyma pulę gotowych, wielokrotnie używanych wątków roboczych:
* Zadania (`Task.Run`, kontynuacje `await`) trafiają do kolejek zadań.
* Wolny wątek pobiera zadanie, wykonuje je i **wraca do puli** (nie umiera).
* Algorytm *Hill Climbing* dynamicznie dostosowuje liczbę wątków w zależności od obciążenia CPU.
* **Antywzorzec:** Blokowanie wątków z puli przez `.Result` lub `.Wait()` (*sync-over-async*), co prowadzi do **głodu puli wątków (*thread pool starvation*)** i drastycznych skoków latencji na produkcji.

---

## 5. `SynchronizationContext` i `ConfigureAwait(false)`

* **`SynchronizationContext`** decyduje, **na jaki wątek ma wrócić kontynuacja po `await`** (np. w WPF/WinForms musi wrócić na główny wątek UI, żeby móc zaktualizować kontrolkę).
* **`ConfigureAwait(false)`** mówi: *„nie musisz wracać do pierwotnego kontekstu – dokończ na dowolnym wolnym wątku z puli”*.

**Kiedy używać?**
* W **bibliotekach / pakietach NuGet** – zawsze dobra praktyka: unika *deadlocków* (gdy konsument np. w WPF zrobi `.Result`) i oszczędza przełączanie kontekstu.
* W **ASP.NET Core** domyślnie **nie ma `SynchronizationContext`**, więc ryzyko klasycznego deadlocka z tego powodu nie istnieje, ale samo `.Result` / `.Wait()` nadal jest zabronione przez *thread pool starvation*.

---

## 6. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„`async/await` buduje maszynę stanów (`IAsyncStateMachine`), która dla operacji I/O-bound zwalnia wątek z `ThreadPool`, zwiększając skalowalność serwera. Unikam `async void`, bo wyjątki nie mają się do czego przypisać i crashują proces, oraz unikam sync-over-async (`.Result`/`.Wait()`), bo prowadzi do starvation. W bibliotekach używam `ConfigureAwait(false)`, żeby uniknąć deadlocków na aplikacjach z `SynchronizationContext`, choć w samym ASP.NET Core domyślnego kontekstu już nie ma.”*
