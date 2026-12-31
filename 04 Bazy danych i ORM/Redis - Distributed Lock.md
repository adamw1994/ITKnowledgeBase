---
tags:
  - redis
  - distributed-systems
  - concurrency
  - interview
created: 2026-12-31
---

> **TL;DR:** Rozproszony lock w Redisie można założyć atomowym `SET key token NX PX ttl` i zwolnić wyłącznie wtedy, gdy token nadal wskazuje właściciela. TTL ogranicza skutki awarii klienta, ale lock sam w sobie nie zastępuje transakcji ani gwarancji spójności w bazie.

## Założenie i zwalnianie blokady

Lock jest potrzebny, gdy kilka instancji aplikacji może równolegle rozpocząć pracę nad tym samym zasobem. Lokalny `lock` w C# chroni tylko jeden proces.

1. Wygeneruj unikalny token właściciela.
2. Załóż blokadę atomowo z TTL:
   ```text
   SET lock:order:123 <unikalny_token> NX PX 30000
   ```
   `NX` ustawia klucz tylko wtedy, gdy jeszcze nie istnieje; TTL pozwala mu wygasnąć po awarii klienta.
3. Przy zwalnianiu atomowo sprawdź token i usuń klucz tylko wtedy, gdy nadal należy do tego klienta (np. skryptem Lua). Zwykłe `DEL` może usunąć lock przejęty już przez inny proces.
4. Dla długiej operacji watchdog może odnawiać TTL, dopóki właściciel działa.

## Ograniczenia i Redlock

Redlock próbuje uzyskać blokadę na większości niezależnych instancji Redis (co najmniej `N/2 + 1`) w czasie krótszym niż TTL. Nie usuwa jednak ograniczeń wynikających z opóźnień sieci, pauz GC ani awarii. Lock nie daje sam z siebie gwarancji spójności danych; przy krytycznych operacjach użyj także fencing tokenów, unikalnych ograniczeń lub transakcji w bazie.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Opisz token właściciela, zapis atomowy, TTL i warunkowe zwalnianie. Zaznacz, że distributed lock jest mechanizmem koordynacji, a poprawność krytycznego zapisu nadal musi być egzekwowana przez bazę lub fencing token.
