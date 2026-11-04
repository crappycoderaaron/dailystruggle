---
title: Gap-Closing Plan
tags: [helm, plan, vue, postgresql]
aliases: [7-day plan, Vessel Voyage Tracker]
---
# Gap-Closing Plan: Vue 3 + .NET 8 + PostgreSQL in 7 days

> [!abstract] Definition (brief)
> A one-week build of a small **"Vessel Voyage Tracker"** (vessels, voyages, status) using the exact stack in the job: **Vue 3 + TypeScript front end, .NET 8 Web API, PostgreSQL**. Goal: honestly add it to your resume and answer "have you used Vue / Postgres?" with a link to code.

## Scope (keep it small)
- Entities: `Vessel` (name, type, IMO number), `Voyage` (vessel, origin, destination, departure, status).
- API: CRUD, filter by status and vessel, pagination.
- UI: vessel list, voyage list with filters, create/edit form, simple status badges.
- Tests: a few xUnit and Vitest tests. Docker Compose to run it all.

## Day by day

### Day 1: Backend and database
- [ ] `dotnet new webapi -n Voyage.Api` (.NET 8), add EF Core + Npgsql (`dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL`)
- [ ] PostgreSQL in Docker: `docker run -e POSTGRES_PASSWORD=dev -p 5432:5432 postgres:16`
- [ ] Entities, `DbContext`, first migration, `UseNpgsql(...)`
- [ ] Read [[PostgreSQL for SQL Server Developers]]

### Day 2: API and query tuning
- [ ] CRUD endpoints, DTOs, validation
- [ ] Filtering and keyset or offset pagination
- [ ] Run `EXPLAIN (ANALYZE, BUFFERS)` on the list query, add a composite index, compare
- [ ] Use `snake_case` naming (`EFCore.NamingConventions`) and `timestamptz` correctly

### Day 3: Vue 3 foundations
- [ ] `npm create vue@latest` (TypeScript, Router, Pinia, Vitest, ESLint)
- [ ] Learn `<script setup>`, `ref`, `computed`, `watch`, props and emits ([[Vue for Angular Developers]])
- [ ] Vessel list page calling the API (`fetch` or axios)

### Day 4: Forms and state
- [ ] Create/edit form with `v-model` and validation
- [ ] Pinia store for vessels and voyages (loading, error, cache)
- [ ] Filters as query params in Vue Router

### Day 5: Tests
- [ ] xUnit: service rules (e.g. cannot depart in the past) and an integration test with `WebApplicationFactory`
- [ ] Vitest + Vue Test Utils: one component and one store test

### Day 6: Ship it
- [ ] `docker-compose.yml` (db, api, web); README with run steps and a screenshot
- [ ] CORS or dev proxy configured ([[Reverse Proxy]])
- [ ] Push to GitHub (`crappycoderaaron`)

### Day 7: Resume and pitch
- [ ] Add the project to your resume (see line below)
- [ ] Update the cover letter and outreach ([[Outreach Message]])
- [ ] Rehearse the 60-second story: *what I built, what surprised me coming from Angular and SQL Server, what I'd improve*

## Resume line (use after it's pushed)
> **Voyage Tracker – Vue 3, .NET 8, PostgreSQL** | github.com/crappycoderaaron/voyage-tracker
> Built a full-stack vessel and voyage tracker: Vue 3 (TypeScript, Pinia) front end, .NET 8 Web API with EF Core, PostgreSQL with indexed, paginated queries; tests with xUnit and Vitest; run via Docker Compose.

## Be ready to explain
- Why Vue's reactivity and `ref` map onto what you did with Angular signals or React state.
- One thing you found different in PostgreSQL (e.g. `RETURNING`, `jsonb`, `EXPLAIN ANALYZE`).
- A trade-off you made (pagination style, Pinia vs component state).

Related: [[JD Analysis]] · [[Vue for Angular Developers]] · [[PostgreSQL for SQL Server Developers]] · [[Interview Questions]]
