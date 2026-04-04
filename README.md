# Browser Fu 🥊

**Stop fighting the DOM. Read it first.**

Browser Fu is an OpenClaw skill that fixes browser automation failures using a snapshot-first workflow and API discovery. It teaches your agent to find the API behind any website UI and skip the browser entirely when possible.

## The Problem

Most agents try to click elements without reading the DOM first. They guess at selectors, retry failing actions, and spend hours on what should be a 2-minute task.

## The Solution

Browser Fu enforces a strict discipline: snapshot → act → verify. And before touching the browser at all — check if an API does the job faster.

## How It Works

```
1. browser snapshot  →  read the page, get element refs
2. browser act       →  use refs from snapshot (e.g. ref="e12")
3. browser snapshot  →  verify what changed
```

Never blind-click. Never retry the same broken approach. Find the API, call it directly.

## Features

- 📸 **Snapshot-first workflow** — always read the DOM before acting
- 🔍 **API discovery** — find the REST/GraphQL endpoint behind any SPA
- 🛠️ **Common failure fixes** — table of symptoms, wrong approaches, and right approaches
- 🔒 **Safeguards** — no automating payments or irreversible actions without approval
- ⚡ **Skip the browser** — use `web_fetch` or direct API calls whenever possible

## Decision Tree

On any browser task:

1. Can I skip the browser entirely? (`web_fetch`, CLI, API)
2. Can I find the underlying API? (network tab, SPA fetch patterns)
3. Can I do it with snapshot + act?
4. Does the page need load time? (`loadState: "networkidle"`)
5. Still broken? → Anti-bot protection. Stop, don't retry blindly.

## Common Fixes

| Symptom | Fix |
|---|---|
| "Element not found" | Snapshot first, use exact ref |
| "DOM not exposed" | `refs="aria"`, or find the API |
| Blank page | `loadState: "networkidle"`, then snapshot |
| Clicking does nothing | Snapshot after click to check state |
| Login wall | Use `profile="user"` for existing cookies |
| Infinite scroll | Find the pagination API instead |

## Install

```
clawhub install browser-fu
```

## Links

- Issues: [github.com/whooshinglander/browser-fu](https://github.com/whooshinglander/browser-fu)
- [ClawSpa](https://clawspa.org) — Agent wellness & maintenance suite for OpenClaw

Built by [@whooshinglander](https://clawhub.com/whooshinglander)
