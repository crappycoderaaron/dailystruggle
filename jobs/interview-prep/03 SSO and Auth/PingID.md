---
title: PingID
tags: [sso, ping, security, interview]
aliases: [Ping Identity, PingFederate, PingOne, PingAccess, Ping ID]
---
# PingID and the Ping Identity platform

> [!abstract] Definition (brief)
> **Ping Identity** sells enterprise identity products. **PingID** is its **multi-factor authentication (MFA)** service (mobile push, biometrics, OTP, FIDO2 and security keys). **PingFederate** is the **federation / SSO server** that acts as the IdP and speaks SAML 2.0, OAuth 2.0 and OIDC. Together they are what people usually mean by "Ping SSO".

## The products (know what each does)

| Product | Role |
|---|---|
| **PingFederate** | SSO and federation server: IdP/SP for SAML, OIDC, OAuth 2.0, WS-Federation; token issuance and attribute mapping |
| **PingID** | MFA: push notification, biometrics, OTP, YubiKey / FIDO2; plugs into PingFederate as an adapter |
| **PingOne** | Cloud identity platform (SSO, MFA, directory, risk) |
| **PingAccess** | Gateway / agents that enforce access policy in front of web apps and APIs |
| **PingDirectory** | LDAP-compatible user store |

## How an app integrates (OIDC with PingFederate)

1. **Register the app** as an OAuth/OIDC client: `client_id`, allowed **redirect URIs**, grant types (authorization code), scopes (`openid profile email`), and PKCE or client secret.
2. **Choose the token type**: JWT access tokens (self-contained, validated via JWKS) or reference tokens (opaque; validated by calling the **introspection** endpoint).
3. **Map attributes**: configure which user attributes appear as claims in the ID token and access token (attribute contract).
4. **Authentication policy**: sign-in with a form adapter plus the PingID adapter, so MFA happens at the IdP.
5. **App configuration**: point the app's OIDC middleware at the issuer / discovery document.

```csharp
.AddOpenIdConnect(o =>
{
    o.Authority = "https://sso.company.com";   // PingFederate base URL → /.well-known/openid-configuration
    o.ClientId = "app-client-id";
    o.ResponseType = "code";
    o.UsePkce = true;
    o.Scope.Add("openid"); o.Scope.Add("profile"); o.Scope.Add("email");
    o.SaveTokens = true;
});
```
Typical PingFederate paths (confirm in the discovery document): `/as/authorization.oauth2`, `/as/token.oauth2`, `/as/introspect.oauth2`, `/pf/JWKS`, `/idp/userinfo.openid`.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `redirect_uri` error at the IdP | URI not registered exactly (scheme, host, port, trailing slash) |
| Signature or issuer validation fails | Wrong authority, signing key rotated, clock skew |
| Claims missing in the token | Attribute contract / OIDC policy doesn't include them |
| `invalid_grant` on token call | Code reused or expired, wrong `code_verifier`, redirect URI mismatch |
| MFA not prompting | Authentication policy doesn't include the PingID adapter |

## Interview Q&A

> [!question]- What is the difference between PingID and PingFederate?
> PingFederate is the SSO server (it issues SAML assertions and OIDC/OAuth tokens). PingID is the MFA service that PingFederate calls to verify the second factor.

> [!question]- How would you secure a .NET API with Ping?
> Register the API as a resource, accept JWT bearer tokens from PingFederate, validate issuer, audience and signature via the JWKS endpoint, and authorize on scopes and role claims. For opaque tokens, call the introspection endpoint.

> [!question]- How would an Angular SPA sign in through Ping?
> Authorization Code + PKCE with an OIDC library, tokens kept in memory (or a BFF with cookies), and an interceptor adding the access token to API calls.

> [!question]- Where is MFA enforced?
> At the IdP, once. Every app behind SSO benefits without implementing it.

> [!todo] Your story
> Ping is not on your resume. Only describe hands-on Ping work if you actually did it. Otherwise say: "I know how Ping fits in (PingFederate for SSO, PingID for MFA) and I've worked with token-based auth", and then explain the OIDC flow confidently using [[OAuth 2 and OIDC]].

Related: [[SSO Concepts]] · [[OAuth 2 and OIDC]] · [[JWT]]
