---
title: MSC Technology Gap-Closing Plan
tags: [msc-technology, plan, angular, testing, sass]
aliases: [MSC prep plan, Angular unit testing plan, Sass gap plan]
---
# MSC Technology Gap-Closing Plan

> [!abstract] Definition (brief)
> Three things from the listing that your files do not show: **front-end unit testing**, **Sass with Bootstrap**, and a clear account of **security** and **design patterns** in your own work. You attempt first, then check. Nothing here is a claim about your experience.

## Gap 1: Angular unit testing

**Honest position until you have done it:** "I haven't written front-end unit tests in production. I know the approach: `TestBed`, spies for services, `HttpTestingController` for HTTP, and I'm practising it."

| Step | What to do | Done when |
|---|---|---|
| 1 | In an Angular CLI project, open a generated `*.spec.ts` and read it. | You can explain `describe`, `it`, `beforeEach` and `TestBed`. |
| 2 | Write a test for a service that calls `HttpClient`, using `HttpTestingController`. | The test fails first, then passes. |
| 3 | Write a test for a component with an `@Input` and a button click, using a spy. | You typed it yourself. |
| 4 | Answer the testing question in [[MSC Technology Interview Questions]] aloud. | About a minute. |

Only after steps 2 and 3 can the CV mention testing, and only if you confirm.

## Gap 2: Sass and Bootstrap

**Honest position:** "I haven't used Sass in production. I know CSS and can pick up Sass quickly."

| Step | What to do | Done when |
|---|---|---|
| 1 | Add `sass` to an Angular CLI project and rename one stylesheet to `.scss`. | It compiles. |
| 2 | Use a variable, nesting, a partial and a mixin for a button style. | You can say what each does. |
| 3 | Add Bootstrap and build one responsive grid layout. | It works at phone width and desktop. |

## Gap 3: say your real security and pattern work

Not learning from zero: decide which true examples to tell.

1. Write down, in your own words, what made the wallet deposit and withdrawal flows secure (Story 1 in [[My Stories]]). Use only what you did.
2. Pick one or two patterns you actually used and one sentence each on why. If none, say you know them and have used DI and layering.
3. Revise [[Design Patterns]], [[SOLID]], [[JWT]] and [[OAuth 2 and OIDC]].

## Seniority

Four years against a Senior title. Prepare two examples of owning something end to end (Stories 1 and 4) and one of helping a junior (Story 5). Fill those in [[My Stories]] with your own words.

Next: [[MSC Technology JD Analysis]] · [[MSC Technology Interview Questions]] · [[Home]]
