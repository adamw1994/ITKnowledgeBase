---
tags:
  - aspnetcore
  - cors
  - web-api
  - security
  - interview
created: 2026-12-22
---

> **TL;DR:** **CORS** to polityka egzekwowana przez przeglądarkę, która pozwala serwerowi określić, z jakich originów klient JavaScript może wywoływać API. Nie zastępuje uwierzytelniania ani autoryzacji; żądania złożone mogą wymagać wcześniejszego `OPTIONS` (*preflight*).

## Jak działa CORS

Origin składa się z protokołu, domeny i portu. Przeglądarka domyślnie ogranicza żądania JavaScript do innego originu, a serwer odpowiada nagłówkami `Access-Control-Allow-*`, określając dozwolone źródła, metody i nagłówki. Postman i `curl` nie egzekwują tej samej polityki przeglądarki.

Żądania złożone, np. z nagłówkiem `Authorization` lub metodą `PUT`/`DELETE`, mogą poprzedzać żądanie `OPTIONS` (*preflight*).

## Konfiguracja w ASP.NET Core

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
        policy.WithOrigins("https://moja-apka.pl")
              .AllowAnyHeader()
              .AllowAnyMethod());
});

app.UseRouting();
app.UseCors("AllowFrontend");
app.UseAuthentication();
app.UseAuthorization();
```

Wybieraj jawne originy; nie łącz wildcardu z poświadczeniami. Umieść `UseCors` po `UseRouting` i przed uwierzytelnianiem oraz autoryzacją, aby preflight otrzymał właściwe nagłówki.

## Rozmowa rekrutacyjna: Jak mówić o tym jak Senior?

* Zaznacz, że CORS jest polityką przeglądarki, a nie mechanizmem ochrony API przed klientami spoza przeglądarki. Rozróżnij preflight `OPTIONS` od właściwego żądania i wskaż poprawną kolejność middleware.
