---
title: SSO Concepts
tags: [sso, security, auth, interview]
aliases: [Single Sign-On, SSO, federation, SAML vs OIDC]
---
# SSO Concepts

> [!abstract] Definition (brief)
> **Single Sign-On** lets a user authenticate **once** with a central **Identity Provider (IdP)** and then access many applications (**Service Providers / Relying Parties**) without logging in again. Apps trust a signed **token or assertion** from the IdP instead of handling passwords themselves. Common protocols: **OpenID Connect (OIDC)**, **SAML 2.0**, and in Windows networks **Kerberos / Integrated Windows Authentication**.

## Vocabulary

| Term | Meaning |
|---|---|
| IdP | The system that authenticates users and issues tokens (PingFederate, Entra ID, Okta…) |
| SP / RP / Client | The app that relies on the IdP |
| Authentication vs authorization | Who you are vs what you may do |
| Federation | Trust between organizations or domains so identities work across them |
| Claims | Facts about the user in a token (`sub`, `email`, `roles`) |
| MFA | Second factor (push, OTP, FIDO2) enforced at the IdP |
| Session | IdP session (cookie at the IdP) **and** an app session (cookie in each app) |

## Flow (OIDC authorization code)

```mermaid
sequenceDiagram
    participant U as User (browser)
    participant A as App (client)
    participant I as IdP
    U->>A: Open app
    A->>U: Redirect to IdP /authorize
    U->>I: Sign in (+ MFA)
    I->>U: Redirect back with code
    U->>A: Deliver code
    A->>I: Exchange code for tokens (back channel)
    I->>A: ID token + access token
    A->>U: App session cookie
```
The second app the user opens skips the sign-in step: the IdP session cookie is still valid, so it redirects straight back with a code.

## SAML vs OIDC

| | SAML 2.0 | OIDC (on OAuth 2.0) |
|---|---|---|
| Format | XML assertion, signed | JSON, JWT ID token |
| Era / fit | Enterprise web apps, older | Modern web, SPA, mobile, APIs |
| Transport | Browser redirects / POST | Redirects + back-channel token endpoint |
| API access | Not designed for it | Access tokens built in |
| Config | Metadata XML exchange | JSON discovery document |

## Security checklist
- Validate the token: signature, `iss`, `aud`, `exp`, `nonce`.
- Exact-match **redirect URIs**; use `state` (CSRF) and **PKCE**.
- Keep access tokens short-lived; protect refresh tokens.
- Plan **logout**: local logout ≠ IdP logout; true single logout is hard (front-/back-channel logout).
- Enforce MFA at the IdP, not in each app.

## Interview Q&A

> [!question]- What is SSO and why use it?
> One login for many apps. Fewer passwords, central policy and MFA, easier onboarding and offboarding, and apps never see credentials.

> [!question]- Authentication vs authorization?
> Authentication proves identity (OIDC ID token). Authorization decides access (OAuth access token, roles, policies).

> [!question]- SAML or OIDC for a new app?
> OIDC for new web, SPA and mobile apps and APIs. SAML when the enterprise IdP or a SaaS vendor only supports it.

> [!question]- How does the second app know the user is signed in?
> The IdP's session cookie. The app redirects to the IdP, which sees the session and issues a new code or assertion without prompting.

> [!question]- What breaks SSO most often?
> Redirect URI mismatches, clock skew on token validation, rotated signing certificates or keys, and missing claims.

> [!todo] Your story
> Your resume doesn't mention SSO. If you worked with login, tokens or an identity provider at NAF or TNW, write 3 lines here (what, which IdP, what you did). If you didn't, say "I understand the flow and have integrated token-based auth in principle", and don't claim hands-on Ping experience.

Related: [[JWT]] · [[OAuth 2 and OIDC]] · [[PingID]] · [[Reverse Proxy]]
