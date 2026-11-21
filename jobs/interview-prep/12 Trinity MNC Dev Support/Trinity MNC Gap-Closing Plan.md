---
title: Trinity MNC Gap-Closing Plan
tags: [trinity, plan, postman, rest, support]
aliases: [Trinity prep plan, Postman plan, production support plan]
---
# Trinity MNC Gap-Closing Plan

> [!abstract] Definition (brief)
> Three things from the listing that your files do not show: **Postman**, **Web API and REST endpoints by name**, and **production support**. You attempt first, then check. Nothing here is a claim about your experience; confirm real experience first, because you may have done more than your files record.

## Gap 1: Postman

**Honest position until you have done it:** "I haven't used Postman in production. I've tested APIs through other means and I'm picking up Postman now." Say the second half only if true.

| Step | What to do | Done when |
|---|---|---|
| 1 | Install Postman and send a GET to any public API. Read status, headers and body. | You can explain each. |
| 2 | Create a collection with a POST, a variable for the base URL, and a test that checks the status code. | The collection runs. |
| 3 | Call a small ASP.NET Core Web API you run locally and send a bad request on purpose. | You see the 400 and can say why. |

Only after you have done it can the CV mention Postman, and only if you confirm.

## Gap 2: Web API and REST endpoints

**Honest position:** "My API work was removing redundant calls and integrating services. I haven't owned REST controllers" (change this if you confirm otherwise).

| Step | What to do | Done when |
|---|---|---|
| 1 | Create `dotnet new webapi` and add a controller with GET, POST, PUT, DELETE for one resource. | All four work in Postman. |
| 2 | Return correct status codes (201 with location, 404, 400) and one global exception handler. | You can explain the codes. |
| 3 | Read the Microsoft Learn page on controller-based Web API and the one on error handling. | You can say it in 30 seconds. |

## Gap 3: Production support

**Honest position:** "I fixed defects and owned features I shipped. I haven't worked a formal support rota" (confirm which is true).

| Step | What to do | Done when |
|---|---|---|
| 1 | Pick one real bug you fixed at NAF or TNW and write its story in your own words: report, cause, fix, check. | It fits 90 seconds aloud. |
| 2 | Read about structured logging and log levels, and say how you would trace one request. | You can say it in 30 seconds. |
| 3 | Write how you would handle a hotfix: branch, review, deploy, verify, tell the reporter. | You can say it without notes. |

Add the bug story to [[My Stories]] in your own words. Do not let anyone else write it.

Next: [[Trinity MNC JD Analysis]] · [[Trinity MNC Interview Questions]] · [[Home]]
