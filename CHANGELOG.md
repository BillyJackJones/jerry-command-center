# Dashboard Changelog

## v1.0 — 2026-03-15

**Clean rebuild.** Previous 885-line file was torn down and rebuilt from scratch.

### What's new
- 7-section nav: Today, Tasks, Alloy, Premier PT, Meridian CRM, Finance, Ideas
- All data-driven from `data.json` — no hardcoded values
- Today view: KPI tiles (Alloy members, revenue, overdue tasks, pipeline value) + milestone tracker
- Tasks view: bucketed by overdue / today / upcoming with project badges
- Alloy view: member progress bar, onboarding table, Meta Ads summary
- Premier PT view: client roster with session tracking, payment method, monthly revenue
- Meridian CRM: kanban pipeline (New → Contacted → Warm → Proposal → Client) with contact cards
- Finance view: revenue by source, goal progress bar, Finance Hub link
- Ideas view: tag-filtered card grid
- Clean empty states everywhere — no blank cards
- Mobile-responsive layout
- Vanilla JS only, zero external dependencies

### data.json additions
- `tasks` — seeded with current real Todoist tasks
- `premier_clients` — placeholder roster (5 clients)
- `meta` — alloy_members, alloy_target, finance_hub_url

### Known gaps (v1.1 backlog)
- Premier PT tab in Finance Hub not yet wired to live data (needs Stripe + direct payment logger)
- No live Todoist sync (tasks are static in data.json — manual update for now)
- Mobile sidebar hidden (hamburger menu not yet built)
- No drag-and-drop on Meridian kanban
