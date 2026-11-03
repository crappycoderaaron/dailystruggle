---
title: CDN
tags: [devops, cdn, performance, interview]
aliases: [Content Delivery Network, edge caching]
---
# CDN (Content Delivery Network)

> [!abstract] Definition (brief)
> A **CDN** is a network of distributed **edge servers** across many regions that **cache and serve static content** (JS, CSS, images, fonts, downloads, sometimes cached API responses) from a location **close to the user**. Result: lower latency, less load on your origin, better resilience and traffic spikes handled.

## How it works
1. User requests `https://cdn.example.com/main.4f3a1c.js`.
2. DNS routes them to the **nearest edge**.
3. **Cache hit**: the edge returns the file immediately. **Cache miss**: the edge fetches from the **origin**, stores it per the cache rules, and returns it.
4. Later users in that region get the cached copy until it expires or is purged.

## Cache control that actually matters

| Content | Header | Why |
|---|---|---|
| Hashed assets (`main.4f3a1c.js`, from the Angular build) | `Cache-Control: public, max-age=31536000, immutable` | The filename changes when content changes, so cache "forever" |
| `index.html` | `Cache-Control: no-cache` (or short max-age) | Must always point at the newest hashed files |
| Public GET API data | Short `max-age` / `s-maxage`, `Vary` as needed | Safe only if identical for all users |
| Personalized or authenticated data | `private` / `no-store` | Never cache shared |

Angular's production build adds content hashes to filenames (`outputHashing`), which is what makes long caching safe. See [[Angular Performance]].

## Invalidating
- **Versioned filenames** (best: no purge needed).
- **Purge** by URL or path after a deploy when you can't version.
- **TTL** expiry.

## What you can put behind a CDN
Static SPA build (Angular/React), images and video, downloads, fonts, public marketing pages, and cacheable GET API responses. Also gives DDoS absorption and TLS at the edge.

## Providers
Azure Front Door / Azure CDN, Cloudflare, AWS CloudFront, Akamai, Fastly.

## CDN vs reverse proxy

| | CDN | Reverse proxy |
|---|---|---|
| Location | Global edge | At/near your origin |
| Main purpose | Cache near users | Route, terminate TLS, shield, balance |
| Content | Mostly static, cacheable | Everything, including dynamic APIs |

## Questions by level (from your earlier notes)

| Level | Question | What they expect |
|---|---|---|
| 🟢 Basic | What is a CDN? | Definition and faster load time |
| 🟢 Basic | Why use a CDN? | Speed, scalability, reliability |
| 🟡 Intermediate | How does a CDN work? | Edge servers, caching, routing |
| 🟡 Intermediate | What content does it deliver? | Static files; sometimes cached GET APIs |
| 🟡 Intermediate | How does it help SEO or Core Web Vitals? | Faster load → better experience and ranking |
| 🟠 Advanced | CDN vs reverse proxy? | CDN caches globally; reverse proxy fronts the origin |
| 🟠 Advanced | Can a CDN cache dynamic API responses? | Yes with rules, typically GET only |

## Interview Q&A

> [!question]- What is a CDN?
> A distributed network of servers that caches static content close to users to cut latency and offload the origin.

> [!question]- How do you deploy a new Angular version without users seeing stale files?
> Hashed filenames for assets, `no-cache` on `index.html`, and purge `index.html` if the CDN cached it.

> [!question]- What shouldn't you cache on a CDN?
> User-specific or sensitive responses, anything with auth cookies unless the cache key varies correctly, and non-idempotent requests.

> [!question]- How can a CDN improve security?
> Hides the origin, absorbs volumetric attacks, offers WAF and TLS at the edge.

Related: [[Reverse Proxy]] · [[Load Balancing]] · [[Angular Performance]]
