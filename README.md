# Salary & Bill Reminders: System Design for 1M Users

A design for a product that reminds people to pay monthly staff salaries (cook, cleaner, driver, dog-walker) and household bills (rent, electricity), sized for **1 million users**.

## What's here

| File | What it is |
|---|---|
| [problem-statement.md](problem-statement.md) | The original brief |
| [SOLUTION.md](SOLUTION.md) | The full written solution: data model and SQL schema, APIs, services, scheduling, validation and error handling, capacity, cost, and trade-offs. Diagrams are Mermaid and render on GitHub. |
| [visual-solution/solution-explainer.html](visual-solution/solution-explainer.html) | An interactive walkthrough of the same design: a decision explorer, a clickable architecture diagram, a CRUD sandbox, a send-time calculator, a peak-load calculator, a live validator, and failure simulations |

`SOLUTION.md` is the source of truth. The interactive page uses the same numbers and decisions.

## Viewing the interactive page

GitHub shows `.html` files as source code. To use the page, download `visual-solution/solution-explainer.html` and open it in a browser. It is one self-contained file and needs no build step or server.

## The design in one paragraph

Postgres (Aurora) stores each salary or bill as an **obligation**, each month as an **occurrence**, and each reminder as a row with an exact send time. A daily job writes each month about 35 days ahead. A poller claims due reminders every 30 seconds with `FOR UPDATE SKIP LOCKED` and puts one message per user on SQS. Workers check the month is still unpaid, then send by push, WhatsApp or SMS, in that order. A fixed 0–30 minute offset per user, plus one combined message per user, turns roughly 3M reminders at 9 AM on the 1st into about 330 sends per second.
