---
title: JWT
tags: [sso, jwt, security, dotnet, angular, interview]
aliases: [JSON Web Token, bearer token]
---
# JWT (JSON Web Token)

> [!abstract] Definition (brief)
> A JWT is a compact, URL-safe string `header.payload.signature` that carries **claims** (facts such as user id, roles, expiry) and is **signed** so a server can verify it was not changed. It is **encoded, not encrypted**: anyone can read the payload, so never put secrets in it.

## Structure

```
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9 . eyJzdWIiOiIxMjMiLCJyb2xlIjoiYWRtaW4iLCJleHAiOjE3MzAwMDAwMDB9 . <signature>
        header (alg, typ, kid)                     payload (claims)                                  HMAC / RSA / ECDSA signature
```

| Claim | Meaning |
|---|---|
| `iss` | Issuer |
| `sub` | Subject (user id) |
| `aud` | Audience (which API the token is for) |
| `exp` / `nbf` / `iat` | Expiry / not before / issued at (Unix time) |
| `jti` | Unique token id |
| custom | `roles`, `scope`, `email`… |

## Signing algorithms
- **HS256**: one shared secret signs and verifies. Simple, fine for a single service.
- **RS256 / ES256**: private key signs, **public key** verifies. Preferred with an IdP: APIs fetch public keys from the **JWKS** endpoint and never hold a secret.

## Validate on the API (ASP.NET Core)

```csharp
builder.Services
  .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
  .AddJwtBearer(o =>
  {
      o.Authority = "https://login.example.com";   // keys come from discovery / JWKS
      o.Audience  = "wallet-api";
      o.TokenValidationParameters = new TokenValidationParameters
      {
          ValidateIssuer = true, ValidateAudience = true,
          ValidateLifetime = true, ClockSkew = TimeSpan.FromMinutes(1),
      };
  });
builder.Services.AddAuthorization();

app.UseAuthentication();
app.UseAuthorization();

[Authorize(Roles = "admin")]
[HttpPost("withdrawals/{id}/approve")]
public IActionResult Approve(int id) => Ok();
```

## Issuing your own token (HS256 example)

```csharp
var key   = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(secret));   // ≥ 32 random bytes from config/Key Vault
var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);
var jwt   = new JwtSecurityToken(
    issuer, audience,
    claims: new[] { new Claim(JwtRegisteredClaimNames.Sub, user.Id), new Claim(ClaimTypes.Role, "admin") },
    expires: DateTime.UtcNow.AddMinutes(15),
    signingCredentials: creds);
return new JwtSecurityTokenHandler().WriteToken(jwt);
```

## Sending it from Angular

```ts
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).accessToken();
  return next(token ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }) : req);
};
// app.config.ts
provideHttpClient(withInterceptors([authInterceptor]))
```

## Access token + refresh token
- **Access token**: short-lived (5–15 min), sent on every API call.
- **Refresh token**: long-lived, used only against the token endpoint to get a new access token; **rotate** it on use and revoke on logout.

## Where to store it (browser)

| Option | Risk |
|---|---|
| `localStorage` | Readable by any injected script (XSS) |
| In-memory variable | Safe from persistence, lost on refresh |
| `HttpOnly; Secure; SameSite` cookie | Not readable by JS; needs CSRF protection; common in a BFF pattern |

## Pitfalls
- Accepting `alg: none` or not pinning the expected algorithm.
- Weak or hard-coded HS256 secrets.
- Not checking `aud` and `iss`.
- Long-lived tokens (they can't be revoked easily; use short expiry + refresh).
- Sensitive data in the payload.

## Interview Q&A

> [!question]- Is a JWT encrypted?
> No. It is signed (JWS). Anyone can base64-decode the payload. Use JWE if you need encryption, or keep sensitive data out.

> [!question]- Session cookie vs JWT?
> A session cookie is an opaque id looked up on the server (easy to revoke, needs shared session store when scaled out). A JWT is self-contained and stateless (scales easily, harder to revoke).

> [!question]- How do you revoke a JWT?
> Keep lifetimes short, rotate refresh tokens, maintain a deny-list of `jti` for emergencies, or use opaque reference tokens with introspection.

> [!question]- HS256 vs RS256?
> HS256 shares one secret between signer and verifier. RS256 uses a private key to sign and a public key to verify, so many APIs can verify without being able to mint tokens.

> [!question]- What does the API validate?
> Signature, issuer, audience, expiry (with small clock skew), and then roles/scopes for authorization.

Related: [[OAuth 2 and OIDC]] · [[SSO Concepts]] · [[Middleware Filters Cross-cutting]] · [[AJAX in React]]
