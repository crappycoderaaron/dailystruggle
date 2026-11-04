---
name: sweep
description: List who fills my Gmail with newsletters and promotions, into accounts/inventory.csv, so I can unsubscribe in one pass. Use when I say "sweep", "clean my inbox" or "who is mailing me".
---
The Gmail connector reaches only the one inbox connected in claude.ai. Say which address it is at the start.

1. Search Gmail with `category:promotions OR category:updates newer_than:90d`, view `THREAD_VIEW_METADATA_ONLY`, 50 per page, at most 10 pages. If a result is saved to a file, count senders from it with a short script.
2. Group by sender domain. Keep the 30 busiest.
3. Read `accounts/inventory.csv` (columns: service, address, sender, mails_90d, verdict, date_done). Add a row for each domain not already in it, verdict blank. Never write passwords, codes or account numbers.
4. Commit with `sweep: YYYY-MM-DD`.
5. Reply with the ten busiest senders, then the Gmail route to clear them: Gmail on the web, More in the left menu, Manage subscriptions.
6. When I give verdicts ("keep naukri, drop the rest"), write them into the verdict column. Move mail to Trash only if I ask, sender by sender, after I confirm the sender and the number of threads. Trash only, never permanent deletion.
