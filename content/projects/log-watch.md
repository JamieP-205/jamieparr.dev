---
title: "log-watch"
short: "log-watch"
summary: "An always-on monitor for my six live sites that reads every request, groups attacks into incidents ranked by urgency, and notifies me only when something needs action."
links:
  - { label: "Source code", url: "https://github.com/JamieP-205/log-watch", primary: true }
  - { label: "NetWatch code", url: "https://github.com/JamieP-205/netwatch" }
access: "It runs on my laptop and only I can open its pages. The screenshot is demo mode, where every IP and network is made up; the repo shows how to run it."
image: "/uploads/projects/log-watch-overview.webp"
imageAlt: "The log-watch Overview in demo mode: one item needs attention, a table of six sites with 24-hour traffic charts, and a list of visitors"
tech: ["Python", "Flask", "SQLAlchemy", "pytest", "Cloudflare Workers"]
proof:
  - "Watches six Cloudflare Workers around the clock, including coastinternetradio.com and this site"
  - "A scan of 300 paths is one incident, not 300 alerts"
  - "163 tests run in GitHub Actions"
context: "Python security monitor, December 2026"
featured: false
order: 4.5
---
I decide what log-watch should do and review and test the results. I use Claude Code to help plan, build, test and review the project.

## Why I built it

The demo apps on this site have per-visitor rate limiting, which stops abuse while it is happening. I wanted the other side: going back through what actually reached my sites and picking out the attacks. The first version streamed every alert with no sense of which mattered, and almost all of them were bots asking for WordPress on sites that don't run it. This version watches everything and does the sorting for me.

## How it sorts what it sees

Every request gets a label first: an ordinary visitor, traffic I expect (my uptime checks, verified crawlers, radio players), a probe for files like `/.env`, an injection attempt, a known scanner, or a server error. Requests are then grouped into incidents, one visitor on one site, so a scan of 300 paths is one incident rather than 300 alerts.

Each incident lands in one of four tiers. **Act now** is a probe that got a real answer, password guessing, or a site failing, and only these notify me. **Worth a look** waits on the Incidents page, **background noise** is bots my sites already turned away, and expected traffic never becomes an incident. Each incident explains in plain English what happened, whether it is a problem and what to do.

## Keeping it running

It starts when I log in, reads each site's requests live over Cloudflare's API, reconnects on its own after sleep or a Wi-Fi change, and keeps 30 days of requests in SQLite. A watchdog restarts it if it stops. Notifications are limited so a busy night arrives as one summary, and quiet hours hold them until morning.

## Alongside NetWatch

log-watch covers my websites. Its partner, NetWatch, covers my own network: it watches the devices on my home network, blocked connection attempts at the firewall, Wi-Fi security changes and which of the laptop's protections are switched on, and raises the same kind of plain-English alerts. Between them I can see attacks on what I host and on the network I use. [NetWatch's code](https://github.com/JamieP-205/netwatch) is public, with a demo mode that uses made-up devices and addresses.
