---
title: OAuth 2 and OIDC
tags: [sso, oauth, oidc, security, interview]
aliases: [OAuth 2.0, OAuth2, OpenID Connect, PKCE]
---
# OAuth 2.0 and OpenID Connect

> [!abstract] Definition (brief)
> **OAuth 2.0** is a framework that lets an app obtain a limited **access token** to call an API on a user's behalf **without handling the user's password**. It is about **authorization** (delegated access). **OpenID Connect (OIDC)** adds an **identity layer** on top: an **ID token** (a JWT) and a standard `userinfo` endpoint, which is what makes it suitable for **login and SSO**.

## Roles
- **Resource Owner**: the user.
- **Client**: the app (web, SPA, mobile, service).
- **Authorization Server**: issues tokens (the IdP).
- **Resource Server**: the API that accepts access tokens.

## Grant types

| Grant | Use for | Notes |
|---|---|---|
| **Authorization Code + PKCE** | Web apps, SPAs, mobile | The recommended default |
| **Client Credentials** | Service-to-service, daemons | No user; the client is the identity |
| **Device Code** | TVs, CLIs, limited input | User approves on another device |
| **Refresh Token** | Get new access tokens | Not a standalone flow |
| ~~Implicit~~ | Old SPAs | Deprecated; tokens in URL fragment |
| ~~Resource Owner Password~~ | Legacy | Deprecated; app sees the password |

## Authorization Code + PKCE

```mermaid
sequenceDiagram
    participant C as Client (SPA / app)
    participant B as Browser
    participant AS as Authorization Server
    participant API as Resource Server
    C->>C: Create code_verifier, code_challenge = S256(verifier), state, nonce
    C->>B: Redirect to /authorize (client_id, redirect_uri, scope, code_challenge, state)
    B->>AS: User signs in and consents
    AS->>B: Redirect to redirect_uri?code=…&state=…
    B->>C: code
    C->>AS: POST /token (code, code_verifier, client_id)
    AS->>C: access_token, id_token, refresh_token
    C->>API: Authorization: Bearer access_token
```
**PKCE** (Proof Key for Code Exchange) binds the code to the client that started the flow, so a stolen code is useless. It is required for public clients and recommended everywhere (OAuth 2.1 makes it mandatory).

## Key parameters
- `scope`: what access is requested (`openid profile email wallet.read`). `openid` turns OAuth into OIDC.
- `state`: random value that prevents CSRF on the redirect.
- `nonce`: ties the ID token to the request (replay protection).
- `redirect_uri`: must **exactly** match a registered value.

## Tokens

| Token | Audience | Purpose |
|---|---|---|
| Access token | The API | Authorizes calls; opaque or JWT |
| ID token (OIDC) | The client | Proves who signed in (JWT) |
| Refresh token | The auth server | Gets new access tokens |

OIDC discovery: `GET {authority}/.well-known/openid-configuration` returns endpoints and the JWKS URL.

## ASP.NET Core as an OIDC client

```csharp
builder.Services.AddAuthentication(o =>
{
    o.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    o.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
})
.AddCookie()
.AddOpenIdConnect(o =>
{
    o.Authority = "https://sso.example.com";
    o.ClientId = "wallet-web";
    o.ClientSecret = builder.Configuration["Oidc:Secret"];   // confidential server-side client
    o.ResponseType = "code";
    o.UsePkce = true;
    o.SaveTokens = true;
    o.Scope.Add("openid"); o.Scope.Add("profile");
});
```
For an Angular SPA use a library such as `angular-oauth2-oidc` or `oidc-client-ts` with Authorization Code + PKCE.

## Interview Q&A

> [!question]- OAuth 2.0 vs OIDC?
> OAuth 2.0 authorizes API access with access tokens. OIDC builds on it to authenticate users and return an ID token. "Login with X" is OIDC.

> [!question]- Why PKCE?
> Public clients can't keep a secret. PKCE proves the app exchanging the code is the one that started the flow, which blocks authorization-code interception.

> [!question]- Why is the Implicit flow discouraged?
> Tokens are exposed in the URL and browser history and can't be protected by PKCE; code + PKCE replaced it.

> [!question]- Access token vs ID token?
> The access token is for calling the API. The ID token is for the client to learn who the user is. Don't send the ID token to APIs.

> [!question]- Client credentials, when?
> Machine-to-machine calls (e.g. a background service calling an API) with no user involved.

> [!question]- Scopes vs roles?
> Scopes describe what the client may do on the user's behalf. Roles or claims describe what the user is allowed to do in the app. APIs often check both.

Related: [[JWT]] · [[SSO Concepts]] · [[PingID]] · [[Middleware Filters Cross-cutting]]
