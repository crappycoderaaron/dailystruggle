---
title: Reverse Proxy
tags: [devops, nginx, networking, interview]
aliases: [reverse proxy, Nginx, YARP, proxy.conf.json, CORS proxy]
---
# Reverse Proxy

> [!abstract] Definition (brief)
> A **reverse proxy** is a server that sits **in front of your backend servers**, receives client requests, forwards them to the right backend, and returns the response. Clients talk only to the proxy. (A **forward** proxy sits in front of *clients* to reach the internet; a reverse proxy sits in front of *servers*.)

## What it gives you

| Capability | Why it matters |
|---|---|
| TLS termination | Certificates managed in one place; backend speaks plain HTTP on a private network |
| Routing | `/api` → .NET API, `/` → Angular build, many apps on one host |
| Load balancing | Spread traffic over several instances ([[Load Balancing]]) |
| Static files, compression, caching | Offload work from Kestrel |
| Security | Hide backend addresses, rate-limit, block bad requests |
| Buffering | Protect the app from slow clients |

Common tools: **Nginx**, HAProxy, Caddy, Traefik, IIS ARR, **YARP** (Microsoft's .NET reverse proxy library), Azure Application Gateway / Front Door.

## Nginx in front of Kestrel

```nginx
map $http_upgrade $connection_upgrade { default upgrade; '' close; }

server {
    listen 443 ssl;
    server_name app.example.com;
    ssl_certificate     /etc/ssl/app.crt;
    ssl_certificate_key /etc/ssl/app.key;

    location /api/ {
        proxy_pass         http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_set_header   Upgrade           $http_upgrade;       # WebSockets / SignalR
        proxy_set_header   Connection        $connection_upgrade;
    }

    location / {                      # Angular build
        root /var/www/app/browser;
        try_files $uri $uri/ /index.html;    # SPA fallback for client-side routes
    }
}
```

## ASP.NET Core must trust the forwarded headers
Behind a proxy, the app sees the proxy's IP and `http`. Tell it to read the `X-Forwarded-*` headers:

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    // By default only loopback proxies are trusted; add KnownProxies/KnownNetworks otherwise
});
app.UseForwardedHeaders();     // first in the pipeline
```
Without it you get wrong client IPs, `http://` redirect URLs and broken OIDC redirect URIs ([[OAuth 2 and OIDC]]).

## The Angular dev-server proxy (and the CORS error)
Angular on `localhost:4200` calling .NET on `localhost:5000` are **different origins**, so the browser blocks the call:

```
Access to fetch at 'http://localhost:5000/api/products' from origin 'http://localhost:4200' has been blocked by CORS policy
```
Fix in development with a proxy so the browser only talks to `4200`:

```json
// proxy.conf.json
{ "/api": { "target": "http://localhost:5000", "secure": false, "changeOrigin": true } }
```
```bash
ng serve --proxy-config proxy.conf.json
```
In production the same job is done by Nginx / IIS / a gateway: `https://myapp.com` serves Angular and `https://myapp.com/api` routes to .NET, so there's no CORS at all.

## Reverse proxy vs CDN vs load balancer

| | Reverse proxy | CDN | Load balancer |
|---|---|---|---|
| Position | In front of your origin | Globally distributed edge in front of the proxy/origin | In front of several backends |
| Main job | Route, terminate TLS, shield | Cache content near users | Spread load, health-check |
| Overlap | Often also load-balances | Often also proxies | Often is a reverse proxy |

## Interview Q&A

> [!question]- What is a reverse proxy and why use one?
> A server in front of your app that routes requests and handles TLS, compression, caching and load balancing, so backends stay simple, hidden and replaceable.

> [!question]- Reverse proxy vs forward proxy?
> Forward proxy acts for clients (egress, filtering). Reverse proxy acts for servers (ingress).

> [!question]- Why do you get CORS errors with Angular + .NET locally, and how do you fix them?
> Different ports mean different origins. Use the Angular dev proxy (`proxy.conf.json`) or enable CORS on the API for the dev origin. In production, serve both under one origin via the reverse proxy.

> [!question]- Why does your app generate `http` URLs behind Nginx?
> It doesn't see the original scheme. Send `X-Forwarded-Proto` and enable `UseForwardedHeaders`.

> [!question]- Reverse proxy vs CDN?
> A CDN caches content at global edge locations. A reverse proxy sits at your origin and routes requests. They are often combined.

Related: [[Load Balancing]] · [[CDN]] · [[IIS vs Kestrel]] · [[Linux Build and Deploy]]
