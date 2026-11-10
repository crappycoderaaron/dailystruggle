---
title: Payments Backend Stories
tags: [payments, backend, chargebee, interview, stories]
aliases: [narrations, idempotency, idempotency key, webhooks, retries and backoff, backpressure, multi-tenant, tenant isolation, reconciliation, ledger, observability, dunning, payment flow]
---
# Payments Backend Stories (written to be listened to)

> [!abstract] Definition (brief)
> Eight short stories that explain the backend ideas a payments team asks about. Each follows one person, **Priya**, and one **₹500 payment**, so the idea arrives as something that happens rather than a definition. They are written for the ear: read them aloud, play them through a read-aloud tool, or ask Claude to "narrate idempotency from my book".

> [!warning] These are explanations, not your experience
> Priya's shop is an illustration. Nothing here is a claim about your work. Each story ends with a prompt that points to your own story in [[My Stories]].

## How a card payment moves

> [!abstract] In one line
> Authorization holds the money, capture confirms it, settlement moves it; refunds and disputes send it back.

Priya opens a shopping app and taps Pay on a ₹500 order. The app's server never talks to her bank. Her card details go to a **payment service provider**, the PSP, the company that connects merchants to the card world. The PSP passes the request to the **acquirer**, which is the merchant's bank. The acquirer sends it across the **card network**, Visa or Mastercard, to the **issuer**, which is Priya's bank. The issuer checks the card and the balance and answers yes or no.

That answer is the **authorization**. On a yes, ₹500 is held on Priya's card, but no money has moved. When the merchant confirms the order it **captures** the payment. The money itself moves later, in batches, and that step is **settlement**.

Two things can send money backwards. A **refund** is the merchant returning it. A **dispute**, also called a chargeback, is Priya telling her bank she does not recognise the charge: the bank pulls the money back from the merchant, who can answer with evidence.

A subscription business runs this whole trip every billing cycle. When a renewal fails, the system tries again on a schedule and emails the customer. That is **dunning**, and it is one of the things Chargebee sells.

> [!tip] Say it in a minute
> "Walk me through what happens between a customer tapping Pay and the merchant getting the money."

## Idempotency

> [!abstract] In one line
> An operation is idempotent when doing it twice leaves the same result as doing it once; a client-made key lets the server recognise the second attempt.

Priya taps Pay. Her request reaches the server, the server charges her ₹500, and then the network drops before the answer gets back. Her phone sees only a timeout. So the app does the sensible thing and tries again. Now the server holds two requests that look identical. Without protection, Priya pays twice.

The fix starts on her phone. Before the first attempt, the app makes up a unique **key** for this one purchase and sends it in a header with every attempt. On the server, the first thing the handler does is try to **insert that key into a table with a unique constraint**. If the insert succeeds, this is the first time: do the charge, then store the response next to the key. If the insert fails because the key is already there, this is a retry: do no work, and send back the stored response.

Two edge cases complete it. The same key with a different amount is a client bug, so reject it. And a key whose first attempt is still running gets "try again shortly", never a second run.

The database constraint is what makes this safe. "Check whether it exists, then insert" in application code can be beaten by two requests arriving in the same instant.

"Set the balance to 500" is idempotent by nature. "Add 500" is not, and that is the kind that needs a key. Chargebee's own API takes one in a `chargebee-idempotency-key` header.

> [!tip] Say it in a minute
> "A client times out on a charge request and retries. What does your server do?" Then your own: story 1 in [[My Stories]] asks how you protected deposits and withdrawals from a double submit.

## Webhooks

> [!abstract] In one line
> A webhook is the other system calling your URL when something happens; treat every delivery as unverified, repeated and out of order until you have checked.

Priya's payment was still pending when she closed the app. Ten minutes later her bank approves it. Nobody is waiting on the line, so the PSP sends an HTTP POST to a URL the merchant registered: "payment succeeded". That call is a **webhook**. Think of a courier knocking at your door.

**Anyone can knock.** The URL is public. So the PSP signs each message: an HMAC of the raw body, made with a secret you both hold, sent in a header. You recompute it over the exact bytes you received and compare. A signed timestamp lets you refuse an old message someone is replaying.

**The courier is impatient.** If you do not answer with a 2xx quickly, it assumes you were out and comes back later. So verify, save the event, answer 200, and do the real work afterwards from a queue.

**The courier may deliver the same parcel twice.** Store each event id under a unique constraint and skip the ones you have seen.

**Parcels arrive out of order.** "Refunded" can land before "succeeded". Trust the event's own timestamp, or fetch the current state from the API, never the arrival order.

**Sometimes the courier never comes.** So now and then you ask the API for recent events and catch what you missed.

Chargebee's docs say exactly this about their events: retried for up to two days, sometimes duplicated, sometimes out of order.

> [!tip] Say it in a minute
> "How do you make a webhook receiver safe against forged, duplicate and out-of-order events?"

## Retries, timeouts and backoff

> [!abstract] In one line
> Put a timeout on every outbound call, retry only failures that could be temporary and only operations that are safe to repeat, and spread the retries out.

A PSP has a bad minute and starts answering slowly. Priya's payment request waits. So do a thousand others. Every waiting request holds a connection, the merchant's own service fills up, and now it is slow too. The first rule: **every outbound call has a timeout**.

The call fails. Try again? Only if the failure could be temporary: a timeout, a dropped connection, a 500, a 429. A 400 saying "invalid card" will be invalid every time. And only if the operation is **safe to repeat**, because a timeout does not tell you whether the charge happened. This is why retries and idempotency keys travel together.

Now picture those thousand clients all retrying at the same second. They hit the recovering PSP together and knock it down again. So each client waits longer after each failure, which is **exponential backoff**, up to a cap, and adds a random amount to its wait, which is **jitter**, so the crowd spreads out.

Stop after a few attempts and park the work in a queue or tell the user. Retry in one layer only: if the app, the service and the database client each retry three times, one tap becomes twenty-seven calls. And when a dependency keeps failing, a **circuit breaker** stops calling it for a while.

> [!tip] Say it in a minute
> "Which errors do you retry, which do you not, and how do you stop retries from making an outage worse?" Then your own: story 4 in [[My Stories]] asks what your notification service did when a send failed.

## Queues and backpressure

> [!abstract] In one line
> A queue lets you answer now and work later, but a job may run twice, a bad job must not block the rest, and a growing queue has to push back.

Priya asks for a refund. The API does not call the PSP while she waits. It writes a **job** to a queue and answers "accepted". A **worker** picks the job up and does the slow part.

The worker crashes halfway. The queue never hears "done", so after a while it hands the job to another worker. That is **at-least-once delivery**, and it means a job can run twice. The handler has to be idempotent, just like the API.

One job is broken and fails every time. Left alone it would be retried forever and hold up the line. After a few attempts it is moved to a **dead-letter queue**, where a person can look at it.

Month end arrives. Renewal jobs come in faster than the workers finish them. The queue grows, and every job waits longer. **Backpressure** is the system pushing back instead of drowning: cap the queue's size, slow or refuse new work with a 429, add workers, serve urgent work first, and move one noisy tenant's flood into its own queue.

Two numbers tell you how it is going: how many jobs are waiting, and how old the oldest one is. And order is only kept within one key or partition, which is why Kafka messages for the same customer share a key.

> [!tip] Say it in a minute
> "Your queue is growing faster than it drains. What do you look at and what are your options?"

## Multi-tenant isolation

> [!abstract] In one line
> Many customers share one system; isolation is the guarantee that one tenant never sees or slows another.

One Chargebee system serves thousands of merchants. Each merchant is a **tenant**. Priya's shop is one; a rival shop is another. The promise is that neither ever sees the other's customers or invoices.

There are three ways to keep the data apart. A **database per tenant** is the strongest wall and the most expensive to run. A **schema per tenant** sits in the middle. **Shared tables with a `tenant_id` column** is the cheapest and scales to the most tenants, and its wall is only as good as your queries.

In the shared model, one forgotten `WHERE tenant_id = ...` is a data leak. So nobody relies on remembering. The tenant comes from the signed-in token, never from the request body. The filter lives in one place that every query passes through. Or the database enforces it: PostgreSQL **row-level security** attaches a policy to the table that compares each row's tenant with a setting on the connection. One trap: the table's owner bypasses those policies unless you force them.

The second problem is the **noisy neighbour**. One tenant's huge import slows everyone. Per-tenant rate limits and per-tenant queues keep it contained.

And there are tests that sign in as one tenant and try to read another.

> [!tip] Say it in a minute
> "How do you guarantee tenant A never reads tenant B's rows, and what stops one tenant from slowing the rest?"

## Ledger and reconciliation

> [!abstract] In one line
> A balance is the sum of entries nobody edits; reconciliation compares those entries with what the bank or provider says happened.

Priya's wallet balance is not a number someone overwrites. It is the sum of a list of **entries** that are never edited. She tops up ₹500: one entry adds 500 to her wallet and a matching entry takes 500 from the funding source. That is **double entry**. Every movement is written on both sides, so the whole book always sums to zero.

A mistake is never fixed by editing. A reversing entry is added. The history can explain every balance at any moment, which is what an auditor, or an on-call engineer, needs.

Each day the PSP sends a settlement report listing what it actually processed. **Reconciliation** is laying that report next to your ledger, line by line. Three kinds of mismatch turn up. They have a payment you do not: a webhook was lost. You have one they do not: you recorded a charge that never completed. Or the amounts differ: a fee, a currency conversion, a partial refund.

Each mismatch is investigated and corrected with a new entry. Reconciliation is the net under everything else in these stories. Retries, keys and webhooks reduce errors. Reconciliation finds the ones that got through.

> [!tip] Say it in a minute
> "Your records say a payment succeeded and the provider's report does not list it. What happened and what do you do?"

## Observability

> [!abstract] In one line
> Metrics say something is wrong, logs say what happened, traces say where; a shared request id ties them together.

Two in the morning. An alert: payment success rate is falling.

There are three kinds of evidence. **Metrics** are numbers over time: they say that something is wrong and since when. **Logs** are single events with context: they say what happened. **Traces** follow one request across services with the time spent in each: they say where. The four numbers worth watching on any service are latency, traffic, errors and saturation.

First question: **what changed?** A deploy, a config flag, a provider. Second: **how wide is it?** All merchants or one. All providers or one. The dashboard says one PSP.

So take a single failing payment and follow it: API, queue, worker, the call to the PSP. That only works if every log line along the way carries the same **request id**, including the lines written by the worker and by the webhook handler. And the logs need to be structured, key and value, so they can be searched.

The worker's log shows the PSP call timing out. The trace shows the time is all spent there. Now it is a decision: fail over, slow down, tell the merchants.

Good alerts fire on what customers feel, such as failed payments, not on a busy CPU.

> [!tip] Say it in a minute
> "Payments are failing for some customers and you are on call. What do you look at first, and in what order?" Then your own: story 2 in [[My Stories]] asks how you found the redundant calls and queries.

Related: [[Chargebee Gap-Closing Plan]] · [[Chargebee Interview Questions]] · [[Chargebee JD Analysis]] · [[Async TPL PLINQ]] · [[ORM and EF Core]] · [[Database Scaling]] · [[Home]]
