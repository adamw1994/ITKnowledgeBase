---
tags:
  - auth
  - jwt
  - oauth2
  - oidc
  - keycloak
  - dotnet
  - security
  - rekrutacja
created: 2026-12-27
---

> **TL;DR:** **Authentication (`401`)** odpowiada na pytanie *„Kim jesteś?”*, a **Authorization (`403`)** – *„Co wolno Ci zrobić?”*. W nowoczesnych API tożsamość przekazuje się w bezstanowym tokenie **JWT** (nagłówek `Authorization: Bearer <token>`). W małym systemie API może wystawiać tokeny samo (symetryczne `HS256`), ale w architekturze mikroserwisów / Azure robi to dedykowany **Identity Provider** (np. **Keycloak**, **Microsoft Entra ID**) przez protokoły **OAuth 2.0** i **OpenID Connect (OIDC)** (asymetryczne `RS256`).

---

## 1. Fundamenty: Authentication vs Authorization

| Pojęcie | Pytanie | Kod HTTP przy błędzie | Co dzieje się w ASP.NET Core? |
| :--- | :--- | :--- | :--- |
| **Authentication** (Uwierzytelnianie) | *„Kim jesteś?”* | **`401 Unauthorized`** *(brak tokena, zły podpis, wygasł)* | Middleware `UseAuthentication()` czyta nagłówek `Authorization`, waliduje token i ustawia `HttpContext.User`. |
| **Authorization** (Autoryzacja) | *„Czy masz prawo tu wejść?”* | **`403 Forbidden`** *(jesteś zalogowany, ale brakuje Ci roli/uprawnienia)* | Middleware `UseAuthorization()` sprawdza `[Authorize]`, role, claims i polityki (*Policies*). |

> [!important] Kolejność w `Program.cs` (klasyczne pytanie na rekrutacji!)
> ```csharp
> app.UseAuthentication(); // 1. Najpierw ustal KIM jest użytkownik
> app.UseAuthorization();  // 2. Potem sprawdź CO wolno mu zrobić
> ```
> Jeśli zamienisz kolejność, `HttpContext.User` będzie pusty i autoryzacja zawsze zwróci błąd.

---

## 2. Anatomia tokena JWT (JSON Web Token)

JWT to po prostu długi ciąg znaków składający się z **3 części oddzielonych kropkami**:
`Header.Payload.Signature`

1. **Header (Nagłówek)** – *Base64Url*:
   Informuje, jaki to typ tokena (`JWT`) i jakim algorytmem go podpisano (`HS256` lub `RS256`).
2. **Payload (Dane / Claims)** – *Base64Url*:
   Zawiera informacje o użytkowniku i tokenie (tzw. **claims**):
   * `sub` (*Subject*) – unikalne ID użytkownika.
   * `email`, `name` – dane profilowe.
   * `role` / `scope` – uprawnienia.
   * `iss` (*Issuer*) – kto wystawił token (np. `https://keycloak.local/realms/my-app`).
   * `aud` (*Audience*) – dla jakiego API ten token jest przeznaczony.
   * `exp` (*Expiration*) – czas wygaśnięcia (Unix timestamp).
   > [!warning] Najważniejsza pułapka!
   > Payload JWT **nie jest zaszyfrowany** — jest tylko zakodowany w **Base64Url**. Każdy może go wkleić na `jwt.io` i przeczytać zawartość. **Nigdy nie wkładaj do JWT haseł ani tajnych danych!**
3. **Signature (Podpis)** – *kryptografia*:
   Tworzony przez zahashowanie `Header + "." + Payload` za pomocą klucza. Gwarantuje **integralność** — jeśli ktoś zmieni w Payloadzie np. `"role": "user"` na `"role": "admin"`, podpis przestanie się zgadzać i Twoje API odrzuci token (`401`).

---

## 3. Jak podpisuje się i weryfikuje JWT? (`HS256` vs `RS256`)

| Algorytm | Typ szyfrowania | Jak działa? | Kiedy używać? |
| :--- | :--- | :--- | :--- |
| **HS256** (HMAC + SHA256) | **Symetryczny** (jeden wspólny sekret) | Ten sam ciąg znaków (`SecretKey`) służy do podpisania i weryfikacji tokena. | Prosty monolit / własny `TokenProvider` w jednej aplikacji. |
| **RS256** (RSA + SHA256) | **Asymetryczny** (para kluczy: prywatny + publiczny) | **Identity Provider (Keycloak / Entra ID)** podpisuje token **kluczem prywatnym**. Twoje mikroserwisy weryfikują go **kluczem publicznym** (pobieranym automatycznie z endpointu JWKS). | **Standard produkcyjny**, mikroserwisy, Azure, SPA. |

---

## 4. Access Token vs Refresh Token

* **Access Token (JWT):**
  * **Krótkotrwały** (np. 5–60 minut).
  * Wysyłany w każdym zapytaniu do API w nagłówku: `Authorization: Bearer <token>`.
  * Jest **stateless** — Twoje API nie musi przy każdym requeście pytać bazy danych o sesję użytkownika; sprawdza tylko podpis i datę `exp`.
* **Refresh Token:**
  * **Długotrwały** (np. dni/tygodnie).
  * Służy **wyłącznie** do poproszenia serwera autoryzacji o nowy Access Token, gdy stary wygaśnie (żeby użytkownik nie musiał ciągle wpisywać hasła).
  * Trzymany bezpiecznie (np. w ciasteczku `HttpOnly; Secure`). W razie kradzieży lub wylogowania można go **unieważnić (revoke)** po stronie serwera.

---

## 5. OAuth 2.0, OpenID Connect (OIDC) i Keycloak

* **OAuth 2.0** to protokół **autoryzacji** (wydawanie **Access Tokenów**, żeby aplikacja mogła dostać się do API).
* **OpenID Connect (OIDC)** to warstwa **uwierzytelniania** zbudowana na OAuth 2.0 (dodaje **ID Token**, który mówi aplikacji klienckiej, kim jest zalogowany użytkownik, oraz standardowy endpoint odkrywania konfiguracji `/.well-known/openid-configuration`).
* **Keycloak** (podobnie jak **Microsoft Entra ID** w Azure czy **Auth0**) to gotowy **Identity Provider (IdP)** — nie piszesz już ręcznie rejestracji, logowania, hashowania haseł, resetowania hasła i generowania JWT w swoim API.

### Dwa najważniejsze przepływy (*OAuth 2.0 Flows*):

#### A. Authorization Code Flow + PKCE (loguje się człowiek: SPA / Web / Mobile)
1. Użytkownik klika *„Zaloguj się”* w Twojej aplikacji (np. React / Angular).
2. Przeglądarka przekierowuje go do **Keycloak / Entra ID** (tam wpisuje login i hasło — Twoja aplikacja nigdy nie widzi hasła!).
3. Aplikacja wysyła też losowy skrót **`code_challenge` (PKCE)**, który zabezpiecza przed przechwyceniem kodu.
4. Po udanym logowaniu IdP odsyła użytkownika z powrotem do aplikacji z krótkim, jednorazowym kodem (`code`).
5. Aplikacja wymienia ten `code` + `code_verifier` (PKCE) na **Access Token**, **ID Token** i **Refresh Token**.
6. Od tej pory przy każdym zapytaniu do Twojego API .NET wysyła `Authorization: Bearer <access_token>`.

#### B. Client Credentials Flow (komunikacja serwis → serwis, bez człowieka)
* Np. Worker/Mikroserwis A chce wywołać API B.
* Wysyła swój `ClientId` + `ClientSecret` (lub w Azure token z **Managed Identity**) prosto do IdP.
* Dostaje **Access Token** i wysyła go do API B.

---

## 6. Implementacja w ASP.NET Core (.NET)

### Wariant 1: Własny JWT (jak u Milana w 15-min tutorialu)
Używasz paczki `Microsoft.AspNetCore.Authentication.JwtBearer`.

```csharp
// Program.cs – konfiguracja walidacji tokena
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.RequireHttpsMetadata = false; // tylko na local dev!
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Secret"]!)),
            ClockSkew = TimeSpan.Zero // domyślnie .NET toleruje 5 min po wygaśnięciu!
        };
    });

builder.Services.AddAuthorization();
```

### Wariant 2: Zewnętrzny Identity Provider – Keycloak / Entra ID (standard produkcyjny!)
Zamiast ręcznie podawać `Secret` i `ValidIssuer`, podajesz tylko adres **Authority** — ASP.NET Core sam pobiera klucz publiczny i konfigurację z `/.well-known/openid-configuration` (OIDC Discovery):

```csharp
// Program.cs – podpięcie Keycloaka
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.RequireHttpsMetadata = false; // tylko na local dev (HTTP)
        options.Authority = builder.Configuration["Keycloak:Authority"]; 
        // np. "http://localhost:8080/realms/my-realm"
        options.Audience = builder.Configuration["Keycloak:Audience"];
    });

builder.Services.AddAuthorization();
```

### Zabezpieczanie endpointów
```csharp
app.MapGet("/public", () => "Dostępne dla każdego");

app.MapGet("/private", (ClaimsPrincipal user) =>
{
    var userId = user.FindFirstValue(ClaimTypes.NameIdentifier);
    return $"Zalogowany jako: {userId}";
}).RequireAuthorization();

app.MapGet("/admin", () => "Tylko dla admina")
   .RequireAuthorization(policy => policy.RequireRole("admin"));
```

---

## 7. Najczęstsze błędy do debugowania (`401` / `403`)
* **`401 Unauthorized`:**
  * Brak nagłówka `Authorization: Bearer ...` (częsty błąd w Swaggerze: brak skonfigurowanego przycisku *Authorize*).
  * Różny `Issuer` (`iss`) lub `Audience` (`aud`) w tokenie względem ustawień w `Program.cs`.
  * Token wygasł (`exp`).
  * Podpis nie pasuje (np. inny sekret lub nieprawidłowy adres `Authority`).
* **`403 Forbidden`:**
  * Token jest w 100% poprawny (przeszedł `UseAuthentication`), **ale** brakuje w nim wymaganego claimu, roli (`Roles = "Admin"`) lub scope'u.

---

## 8. Ściągawka na rozmowę rekrutacyjną (jak odpowiedzieć w 30 sekund?)
> *„Rozróżniam **Authentication (`401`)** od **Authorization (`403`)** i pilnuję kolejności middleware'ów `UseAuthentication()` → `UseAuthorization()`. Token **JWT** składa się z nagłówka, nieszyfrowanego payloadu (Base64Url – nigdy nie trzymam tam haseł) oraz podpisu. W produkcji zamiast ręcznie generować tokeny kluczem symetrycznym (`HS256`), deleguję to do zewnętrznego **Identity Providera** (np. **Keycloak** lub **Microsoft Entra ID**), który podpisuje tokeny asymetrycznie (`RS256`). Użytkownik loguje się przez **Authorization Code Flow + PKCE**, a komunikację serwis-do-serwis realizuję przez **Client Credentials Flow** (lub **Managed Identity** w Azure). Moje API .NET pobiera klucze publiczne automatycznie przez `Authority` (`/.well-known/openid-configuration`).”*

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Wyjaśnij różnicę między uwierzytelnieniem i autoryzacją, dobierz flow do typu klienta i nie traktuj payloadu JWT jako sekretu. Dla systemu produkcyjnego pokaż granice zaufania: IdP wystawia token, API waliduje issuer, audience, czas życia i podpis, a uprawnienia wynikają z jawnych ról lub scope'ów.
