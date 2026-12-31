---
tags:
  - distributed-systems
  - resilience
  - messaging
  - dotnet
  - interview
created: 2026-12-22
aliases:
  - Polly (Resilience), Message Brokery (RabbitMQ vs Kafka vs Service Bus) i Microsoft Orleans
---

> **TL;DR:** Odporność wywołań, wybór brokera i model aktorów to osobne decyzje architektoniczne. Szczegóły Polly, porównania RabbitMQ/Kafka/Service Bus i Microsoft Orleans znajdują się w dedykowanych notatkach.

## Tematy

- [[Polly - Resilience in .NET]] – retry, timeout, circuit breaker, fallback i limity współbieżności.
- [[Brokerzy-Orleans-CPU-vs-IO-i-System-Design]] – porównanie brokerów, semantyki dostawy, Orleans, CPU vs I/O oraz scenariusze System Design.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

Rozdzielaj mechanizmy odporności od wyboru transportu i modelu obliczeń. Najpierw ustal wymagania dotyczące przepustowości, replay, opóźnień i tolerancji na duplikaty, a następnie dobierz broker oraz polityki odporności do konkretnej zależności.
