---
tags:
  - testing
  - dotnet
  - interview
created: 2026-12-31
aliases:
  - Testowanie Mikroserwisów w .NET
  - "Testowanie-Docker-i-CICD"
---

# Testowanie w .NET: testy jednostkowe i integracyjne

> **TL;DR:** Testy jednostkowe sprawdzają izolowaną logikę według wzorca **AAA** (*Arrange–Act–Assert*), a integracyjne weryfikują współpracę z realnymi zależnościami, np. przez **Testcontainers** lub `WebApplicationFactory`.

## 1. Testy jednostkowe vs Testy integracyjne

| Kryterium | Testy jednostkowe (*Unit Tests*) | Testy integracyjne (*Integration Tests*) |
| :--- | :--- | :--- |
| **Zakres** | Pojedyncza klasa/metoda w izolacji (zależności zastąpione mockami/stubami). | Współpraca wielu warstw (API + middleware + baza danych / broker / cache). |
| **Szybkość** | Bardzo szybkie (milisekundy). | Wolniejsze (sekundy, wymagają uruchomienia DB/kontenerów). |
| **Zalety** | Natychmiastowy feedback, wymuszają dobry design (DI, SRP), tanie w utrzymaniu. | Dają wysoką pewność, że cały przepływ działa na produkcji (łapią błędy SQL, konfiguracji, DI). |
| **Wady** | Nie łapią błędów integracji (złe zapytanie SQL, brak rejestracji w DI). | Wolniejsze, trudniejsze w utrzymaniu przy dużej liczbie. |

### Wzorzec AAA (*Arrange – Act – Assert*)
```csharp
[Fact]
public void ApplyDiscount_ShouldReduceTotal_WhenCustomerIsVip()
{
    // Arrange – przygotowanie danych i obiektów
    var order = new Order(total: 100m);

    // Act – wykonanie testowanej operacji
    order.ApplyDiscount(new VipDiscountStrategy());

    // Assert – weryfikacja wyniku
    order.Total.Should().Be(90m);
}
```

## Testy integracyjne z realnymi zależnościami

* `WebApplicationFactory<T>` uruchamia aplikację ASP.NET Core w testowym hoście i pozwala sprawdzać endpointy oraz konfigurację pipeline'u bez osobnego wdrożenia.
* **Testcontainers** uruchamia tymczasowe instancje prawdziwej bazy, brokera lub cache'u. To pozwala testować zachowanie konkretnego silnika zamiast polegać na providerze EF Core InMemory, który nie odtwarza semantyki relacyjnej bazy.
* Testy integracyjne są wolniejsze od jednostkowych; uruchamiaj je jako osobną warstwę w pipeline i dbaj o izolację oraz sprzątanie zasobów.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
* Przy testach wspomnij o **Testcontainers** – to nowoczesny standard w .NET do testów integracyjnych, bo uruchamia prawdziwego MS SQL / PostgreSQL / RabbitMQ / Redis w tymczasowym kontenerze Dockera na czas testów.
