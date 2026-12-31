---
tags:
  - azure
  - security
  - key-vault
  - managed-identity
  - app-configuration
  - rbac
  - dotnet
  - rekrutacja
created: 2026-12-27
---

> **TL;DR:** **Azure Key Vault** to centralny, zarządzany sejf na wrażliwe dane (**Secrets**, **Keys**, **Certificates**), który pozwala całkowicie usunąć hasła i *connection stringi* z `appsettings.json`. Do zwykłej, niesekretnej konfiguracji (*key-value*, *feature flagi*) służy osobna usługa **Azure App Configuration**.

---

## 1. Co przechowuje Azure Key Vault? (3 typy obiektów)

Nazwa „Key Vault” oznacza **„Sejf na klucze”**, a nie *key-value*. W środku masz 3 typy obiektów:

| Typ obiektu | Co to jest? | Przykłady użycia |
| :--- | :--- | :--- |
| **Secrets** | Dowolne tajne wartości tekstowe (do 25 KB), pobierane przez aplikację jako jawny tekst. | *Connection stringi* do SQL/Service Bus, hasła, klucze API, tokeny. |
| **Keys** | Klucze kryptograficzne (RSA, EC) — klucz prywatny **nigdy nie opuszcza sejfu** (w tierze *Premium* wspierane przez HSM). | Szyfrowanie baz danych (TDE), dysków, podpisywanie cyfrowe. |
| **Certificates** | Certyfikaty X.509 (SSL/TLS) wraz z zarządzaniem cyklem życia i odnawianiem. | HTTPS dla API, mTLS między serwisami. |

* **Wersjonowanie:** Nadpisanie wartości sekretu nie kasuje starej — tworzy **nową wersję**. Domyślnie SDK zawsze pobiera najnowszą aktywną wersję (można też ustawić datę aktywacji i wygaśnięcia).
* **Region i Tier:** Wybierasz *Standard* (klucze software'owe) lub *Premium* (sprzętowe HSM dla Keys). Nazwa Key Vaulta musi być globalnie unikalna (tworzy adres `https://<nazwa>.vault.azure.net/`).

---

## 2. Ochrona danych i kontrola dostępu

### Soft Delete i Purge Protection
* **Soft Delete (domyślnie włączony, np. 90 dni):** Usunięty sekret lub cały Key Vault trafia do „kosza” na okres retencji — można go odzyskać.
* **Purge Protection:** Zabezpieczenie przed trwałym usunięciem (*hard delete / purge*) przed upływem czasu retencji. **Obowiązkowe na produkcji**, chroni przed nieodwracalnym skasowaniem danych.

### RBAC vs Vault Access Policy
* **Azure RBAC (zalecane):** Nowoczesny model uprawnień w IAM — można nadawać role na cały Key Vault lub konkretny sekret.
* **Vault Access Policy (legacy):** Starszy model, działa tylko na poziomie całego Key Vaulta.

Najważniejsze role **RBAC** dla .NET:
* `Key Vault Reader` – pozwala listować obiekty w Key Vault (same metadane, bez wartości).
* `Key Vault Secrets User` – pozwala **odczytywać** wartości sekretów (rola dla Twojej aplikacji .NET).
* `Key Vault Secrets Officer` – pozwala **tworzyć, edytować i usuwać** sekrety (dla dewelopera / CI/CD).

---

## 3. Key Vault vs Azure App Configuration (gdzie trzymać *key-value*?)

| Cecha | Azure Key Vault | Azure App Configuration |
| :--- | :--- | :--- |
| **Do czego służy?** | Wyłącznie **tajne dane** (hasła, klucze, certyfikaty). | Zwykła, **niesekretna konfiguracja** (*key-value*), *feature flagi*. |
| **Środowiska (Labels)** | Brak wbudowanych etykiet (`Dev`/`Prod` = osobne vaulty). | Wbudowane **Labels** (`Development`, `Staging`, `Production`). |
| **Dynamiczne odświeżanie** | Niezoptymalizowane pod częste odpytywanie. | Wspiera *Sentinel Key* (odświeżanie w locie bez restartu). |
| **Współpraca** | Żródło prawdy dla sekretów. | Może przechowywać **Key Vault References** (wskaźniki do sekretów w Key Vault). |

---

## 4. Integracja z ASP.NET Core (.NET)

### Wymagane paczki NuGet
* `Azure.Identity` (klasa `DefaultAzureCredential`)
* `Azure.Security.KeyVault.Secrets` (klasa `SecretClient`)
* `Azure.Extensions.AspNetCore.Configuration.Secrets` (podpięcie pod `IConfiguration` i `IOptions<T>`)

### Konfiguracja w `appsettings.json` (zero haseł!)
```json
{
  "KeyVault": {
    "VaultUri": "https://<twoja-nazwa>.vault.azure.net/"
  }
}
```

### Podejście 1: Ręczne pobranie przez `SecretClient`
```csharp
var vaultUri = builder.Configuration["KeyVault:VaultUri"]!;
var client = new SecretClient(new Uri(vaultUri), new DefaultAzureCredential());

KeyVaultSecret secret = await client.GetSecretAsync("TestSecret");
string value = secret.Value;
```

### Podejście 2: Podpięcie pod system konfiguracji `Program.cs` (zalecane)
```csharp
var vaultUri = builder.Configuration["KeyVault:VaultUri"]!;

builder.Configuration.AddAzureKeyVault(
    new Uri(vaultUri),
    new DefaultAzureCredential());

// Działa standardowo z IConfiguration i GetConnectionString
var sbConnectionString = builder.Configuration.GetConnectionString("AzureServiceBus");

// Działa też z Options Pattern (IOptions<T>)
builder.Services.Configure<ConnectionStrings>(
    builder.Configuration.GetSection("ConnectionStrings"));
```

> [!tip] Dwukropek (`:`) vs podwójny myślnik (`--`)
> Azure Key Vault **nie pozwala na dwukropki (`:`)** w nazwie sekretu. Żeby `IConfiguration` i `IOptions<T>` poprawnie zmapowały sekcję, używasz **podwójnego myślnika (`--`)**:
> * W `appsettings.json`: `"ConnectionStrings": { "AzureServiceBus": "..." }`
> * Nazwa sekretu w Azure Key Vault: **`ConnectionStrings--AzureServiceBus`**

*Lokalnie (dev)* klasa `DefaultAzureCredential` automatycznie używa Twojego logowania z Azure CLI (`az login`).

## Sekrety w aplikacjach .NET

* Lokalnie używaj `dotnet user-secrets`, które przechowuje wartości poza repozytorium.
* Na produkcji pobieraj sekrety z Key Vault przy użyciu Managed Identity; zmienne środowiskowe lub sekrety orkiestratora mogą przekazywać konfigurację zależnie od środowiska.
* Nie commituj haseł, kluczy API ani connection stringów do `appsettings.json`.

---

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„W produkcji nie trzymam sekretów w `appsettings.json` ani w zmiennych środowiskowych. Używam **Azure Key Vault** z włączonym **Soft Delete**, **Purge Protection** i kontrolą dostępu przez **Azure RBAC** (zasada najmniejszych uprawnień – aplikacja dostaje rolę `Key Vault Secrets User`). Całość wpinam w `Program.cs` przez `AddAzureKeyVault` i `DefaultAzureCredential`, pamiętając o zamianie `:` na `--` w nazwach sekretów. Natomiast niesekretne ustawienia key-value i feature flagi wydzielam do **Azure App Configuration**.”*

Źródło: [Milan Jovanović – Stop Storing Secrets in appsettings.json! Use Azure Key Vault Instead](https://www.youtube.com/watch?v=tfWdGrykfo0)
