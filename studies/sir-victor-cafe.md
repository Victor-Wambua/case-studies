# Sir Victor Cafe

**Status:** version 0.8.0, pre-launch · the owner dashboard is deployed; the Windows apps are built and tested in CI, with testing on the café's PCs next · **Built with:** C# and .NET 10, WPF, ASP.NET Core, SQLite, Postgres (Neon), Render, GitHub Actions

[← All case studies](../README.md) · [Try the demo](https://victor-wambua.github.io/victor-portfolio/demos/sir-victor-cafe.html) (made-up data, runs in the browser)

## The problem

Café software is sold per PC, every year, and most of it assumes the owner sits at the counter. This cybercafe in Nairobi needed three things it does not give together: customer PCs that cannot be used without paying, a record of every shilling that an attendant cannot quietly change, and the café in the owner's pocket when they are away.

## What it does

- **Customer PCs** stay on a lock screen until a session starts: **prepaid** (counts down, warns at 5 and 1 minutes) or **open** (counts up, billed at the end). A power cut or a changed Windows clock does not lose or add time.
- **The counter app** starts, extends, pauses and ends sessions on any PC over the café network, and records cash and M-Pesa payments. M-Pesa codes are checked, and each can be used only once.
- **If the counter is down**, attendants start sessions at the PC with their own PIN. Each PC keeps its records and hands them over when the counter is back.
- **Money to the owner**: attendants record what they send the owner; the owner marks each amount received or not on the dashboard, and the counter shows the answer.
- **The owner dashboard** shows takings by day, PC and attendant, cash versus M-Pesa, what each attendant still owes, and alerts worth asking about: old unpaid sessions, PIN sessions, clock changes, a lock screen being closed.
- **Live control from a phone**: every PC right now, and everything an attendant can do: start, extend and end sessions, record payments and expenses, send a message to a screen.
- **PC tools and remote desktop**: health of each PC, maintenance mode, restart, and a remote desktop through MeshCentral that is **switched off while a customer is using the PC**.
- **Corrections, not edits**: a wrong payment is cancelled with a reason and a name; nothing is deleted, and every correction is an alert.
- **Clean-up after each session**: the customer is signed out and their files and website logins are deleted.

![The owner's Live page on made-up data](../images/sir-victor-cafe-live.webp)
*The Live page: today's money and every PC, refreshed every few seconds.*

![The counter app on made-up data](../images/sir-victor-cafe-counter.webp)
*The counter: PC tiles and the selected PC's session.*

![PC tools: health, maintenance mode, restarts and remote desktop](../images/sir-victor-cafe-tools.webp)
*Tools for one PC: health and remote help.*

![The weekly report](../images/sir-victor-cafe-report.webp)
*The report: a week of takings, cash expected from the attendant and what customers owe.*

![The lock screen with the attendant PIN panel](../images/sir-victor-cafe-lock.webp)
*The lock screen. If the counter is down, an attendant starts a session here with a PIN.*

## How it is built

```mermaid
flowchart LR
  PC["Customer PCs<br/>Windows service + lock screen"] -- "authenticated LAN link<br/>status, commands, records" --> C["Counter PC<br/>attendant app (SQLite)"]
  C -- "records every 10 min<br/>live state every 3 s" --> D["Owner dashboard<br/>ASP.NET Core on Render"]
  D --> DB[("Postgres<br/>Neon")]
  O["Owner's phone"] --> D
  GH["GitHub releases<br/>signed"] --> D
  D -- "approved update" --> C -- "update, pilot PC first" --> PC
```

- **One language end to end:** C# and .NET 10 for the PC service, lock screen, counter app, updater and dashboard.
- **Local first:** every machine stores its own records in SQLite and passes them up when it can; each record has a version, so sending twice is harmless. The café runs a full day with no internet.
- **The café network link** is authenticated with a café key (challenge-response, then every message signed and numbered), so a laptop on the Wi-Fi cannot control a PC or replay a command. Nothing secret crosses it: PINs travel only as salted hashes.
- **The live view** keeps the café's state in the dashboard's memory, never in the database, so the free database plan is not woken every few seconds. Each instruction from the owner's phone runs at most once and expires after 60 seconds, so a PC never unlocks long after it was sent.
- **Automatic updates** are signed (ECDSA P-256). Nothing reaches the café until the owner releases it; a pilot PC goes first, at night, and a version that does not start rolls itself back.
- **Tests:** 203 automated tests, including a real counter and real PC talking over TCP, uploads surviving an internet outage, and the dashboard against Postgres in CI.

## How it is kept safe

- Customers use a standard Windows account with shortcuts, Task Manager, recovery options and unknown programs blocked; the lock screen comes back within seconds if closed.
- Money rules are written down before they are coded. Every payment, expense and correction carries the name of whoever recorded it.
- Attendants each have a PIN; admin actions (prices, corrections, maintenance) show on the owner's dashboard.
- Remote desktop is reachable only from the café network and the owner's devices over Tailscale, needs two-step sign-in, records every session, and is off during customer sessions.
- Guides ship with it: an attendant guide with pictures, an owner guide, a technical guide with recovery steps, and a Windows test plan.

## Where it stands

Version 0.8.0, November 2026. The dashboard is live; the PC and counter apps are complete and pass their tests, and are next tested on the café's own Windows PCs before going live.
