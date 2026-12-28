---
tags:
  - azure
  - security
  - entra-id
  - managed-identity
  - service-principal
  - rbac
  - rekrutacja
created: 2026-12-27
---

> **TL;DR:** **Microsoft Entra ID** *(dawniej Azure AD)* to centralny *Identity Provider* w chmurze Azure. Zamiast używać kont użytkowników lub trzymać hasła (`ClientSecret`) w kodzie, aplikacje działające w Azure korzystają z **Managed Identity** — specjalnego rodzaju *Service Principal*, w którym Azure samo zarządza tożsamością, certyfikatami i tokenami bez żadnych sekretów.

---

## 1. Fundamenty: Microsoft Entra ID

* **Dlaczego tożsamość jest kluczowa?** W chmurze nie ma jednej fizycznej sieci za firewallem — **tożsamość jest nowym perymetrem bezpieczeństwa** (*identity is the new security perimeter*).
* **Zasada najmniejszych uprawnień (*Least Privilege* / *Just Enough*):** Każda osoba, aplikacja czy skrypt dostaje **osobną tożsamość** (nigdy współdzielonego konta!) i **tylko minimalny zestaw ról** na możliwie najwęższym zakresie (*Scope*: Subscription → Resource Group → Resource). Umożliwia to precyzyjny audyt (*kto, co i kiedy zrobił*).
* **Entra ID ≠ Active Directory:** Stare on-premowe AD używało Kerberosa/NTLM/LDAP i hierarchii OU. **Entra ID** jest zbudowane pod chmurę — ma płaską strukturę i mówi protokołami HTTP/HTTPS (**OAuth 2.0**, **OpenID Connect**, **SAML**, **Microsoft Graph REST API**).
* **Tenant (Directory):** Każda organizacja ma swój dedykowany *tenant* (`firma.onmicrosoft.com` + własna domena). Subskrypcja Azure **ufa konkretnemu tenantowi** — zmiana tenanta na działającej subskrypcji zrywa wszystkie przypisania ról RBAC i Managed Identity.

---

## 2. Tożsamości dla aplikacji (Workload Identities)

Automatyzacje i aplikacje **nigdy nie powinny używać kont ludzi** (bo wymuszane jest na nich MFA i utrudnia to kontrolę). Zamiast tego używamy:

| Pojęcie | Co to jest? | Kiedy używać? |
| :--- | :--- | :--- |
| **App Registration** | Globalny **szablon / definicja** aplikacji w Entra ID (konfiguracja OAuth 2.0, redirect URI, uprawnienia). | Gdy rejestrujesz aplikację pod logowanie użytkowników lub API. |
| **Service Principal** | Konkretna **instancja (tożsamość)** aplikacji w danym tenancie (powstaje z App Registration; *Enterprise App*). Wymaga `ClientSecret`, certyfikatu lub *Federated Credential*. | Gdy aplikacja/CI-CD działa **poza Azure** (np. na własnym serwerze, w GitHub Actions). |
| **Managed Identity** | Specjalny rodzaj **Service Principal**, w pełni **zarządzany przez Azure**. ZERO `ClientSecret`, zero rotacji kluczy po Twojej stronie. | Gdy aplikacja **już działa w Azure** (App Service, ACA, Functions, VM) i gada z innymi usługami Azure (Key Vault, SQL, Service Bus). |

> [!tip] Federated Credentials (bonus dla CI/CD)
> Jeśli np. **GitHub Actions** ma robić deploy do Azure, zamiast zapisywać `ClientSecret` w GitHub Secrets, konfigurujesz **Federated Credential** — GitHub daje token ze swojego IDP, a Entra ID wymienia go na token dostępowy do Azure bez żadnego stałego hasła.

---

## 3. Managed Identity – jak to działa pod spodem?

1. Twoja aplikacja w Azure prosi o token (w .NET przez `DefaultAzureCredential`).
2. SDK wysyła lokalne żądanie HTTP do wewnętrznego, niedostępnego z internetu endpointu platformy Azure (**IMDS** – *Instance Metadata Service* / `IDENTITY_ENDPOINT`).
3. Płaszczyzna kontrolna Azure wie, w którym zasobie uruchomił się kod, potwierdza tożsamość w **Entra ID** i zwraca krótkotrwały token **JWT** (*Access Token*).
4. Aplikacja wysyła token w nagłówku do docelowej usługi (np. Key Vault, SQL Database, Service Bus), która sprawdza jej uprawnienia w **Azure RBAC**.

### System-assigned vs User-assigned

| Cecha | System-assigned Managed Identity | User-assigned Managed Identity |
| :--- | :--- | :--- |
| **Tworzenie** | Przełącznik bezpośrednio na zasobie (relacja 1:1). | Tworzona jako **osobny, niezależny zasób** w Azure. |
| **Cykl życia** | Usunięcie App Service / VM **automatycznie usuwa** tożsamość. | **Niezależna** – usunięcie zasobu nie usuwa tożsamości. |
| **Współdzielenie** | Nie (tylko jeden zasób). | Tak – jedną tożsamość można przypisać do **wielu** zasobów/mikroserwisów. |
| **Typowy przypadek** | Pojedyncza aplikacja, proste scenariusze. | Wiele instancji/kontenerów współdzielących identyczne uprawnienia RBAC. |

---

## 4. Authentication vs Authorization (przypominajka)
* **Authentication (Uwierzytelnianie):** *„Kim jesteś?”* — udowodnienie, że masz prawo używać danej tożsamości (hasło, certyfikat, token, klucz prywatny).
* **Authorization (Autoryzacja):** *„Co wolno Ci zrobić?”* — jakie role i uprawnienia na jakim zakresie (*Scope*) ma ta tożsamość.

---

## 5. Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?
> *„W Azure unikam haseł i `ClientSecret` w kodzie. Do komunikacji między zasobami w chmurze używam **Managed Identity** — pod spodem to zarządzany przez Azure *Service Principal*, który przez lokalny endpoint IMDS pobiera krótkotrwałe tokeny z **Microsoft Entra ID**. Jeśli tożsamość jest ściśle przypisana do jednego serwisu, biorę **System-assigned**; gdy wiele mikroserwisów współdzieli te same uprawnienia RBAC, stosuję **User-assigned**. Klasycznego **Service Principal** (lub jeszcze lepiej: **Federated Credentials**) używam tylko dla rzeczy działających poza Azure, np. w pipeline'ach CI/CD.”*
