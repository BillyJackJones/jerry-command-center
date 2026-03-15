# Command Center v1 — UI Spec

Owner: Cody  
Requested by: Billy Jack  
Status: Draft locked for implementation  
Date: 2026-03-11

## 1) Product Goal
A serious daily operator cockpit for Billy Jack to run Alloy, Premier, Meridian, and Jerry ops from one screen.

Design intent:
- ultra-dark, high-contrast
- premium and dense (not cluttered)
- fast to scan, fast to act
- utility-first over decorative fluff

## 2) Information Architecture (Left Nav)
Primary navigation (persistent left rail):
1. Today
2. Calendar
3. Tasks
4. Inbox
5. KPIs
6. Finance
7. Jerry Ops
8. Vault

### Why this IA
- Starts with immediate decisions (Today)
- Then time + execution surfaces (Calendar/Tasks/Inbox)
- Then business state (KPIs/Finance)
- Then systems/admin (Jerry Ops/Vault)

## 3) Global Layout
- Left rail: fixed, icon + label, compact width
- Top bar: page title, global search (v1 placeholder), manual refresh, last-sync stamp
- Main content: responsive content grid per page
- Right utility panel: optional in v1 only on Today (quick actions + alerts)

## 4) Design System
### Color tokens
- `--bg-0`: page background (near-black)
- `--bg-1`: panel/card
- `--bg-2`: elevated panel
- `--line`: borders/dividers
- `--text-strong`, `--text`, `--text-dim`
- Semantic accents:
  - success (green), warning (amber), danger (red), info (blue), focus (teal)

### Typography
- H1: page title
- H2: section title
- H3: card heading
- Body: 14px default
- Meta: 11–12px dim

### Spacing scale
8 / 12 / 16 / 24 / 32

### Components
- AppShell
- NavItem
- PageHeader
- Card
- KPIChip
- DataTable
- TimelineRow
- StatusBadge
- ActionButton (primary/secondary/ghost/danger)

## 5) v1 Page Specs

## Today (default landing)
Purpose: single-screen daily command.

Sections:
1. Priority strip (top): top 3 priorities + blockers + due-now count
2. Day snapshot cards:
   - cashflow progress
   - Alloy members vs goal
   - follow-ups due today
   - unread triaged inbox count
3. Action queue:
   - overdue tasks
   - follow-ups due today
   - urgent emails
4. Calendar highlights:
   - next 3 events
5. Quick actions:
   - add manual task
   - add follow-up
   - refresh all

## Calendar (week view)
- Monday-first week grid
- all-day row + timed events list
- mini list: next 14 days
- event source badges by calendar/account

## Tasks
- Combined board/list:
  - Todoist (synced)
  - Manual tasks (local)
- Status: Today / Upcoming / Waiting / Done
- Filters: owner/source/project/tag
- Add/edit manual task inline

## Inbox (trainable)
- Full inbox list (scoped feed for dashboard)
- Row actions per message:
  - Hide sender
  - Hide subject pattern
  - Always show
- Triage tags:
  - urgent / reply / FYI / ignore
- Rule center:
  - list existing hide/show rules
  - toggle/disable/remove
- Goal: progressively improve dashboard signal quality

## KPIs
- Alloy + Meridian KPI cards
- Trend mini charts (weekly/monthly)
- Pipeline snapshot:
  - stage counts
  - due follow-ups
  - stale leads alert
- Data confidence tag on each widget: high/medium/manual

## Finance
- Manual finance controls:
  - editable revenue/expense entries
  - account buckets (Alloy/Premier/Meridian/Personal)
- File upload zone:
  - CSV uploads for Monarch/Cash App statements
- Stripe panel (Premier):
  - gross volume
  - refunds
  - net
  - recent payouts
- Clear note: CSV-first parsing in v1; PDF parsing deferred

## Jerry Ops
- Cron/status snapshot
- system health widgets
- open runbooks/scripts links
- last automations run timestamps

## Vault
- Existing idea vault + doc quick-open
- search + filter by tag/date/source

## 6) Interaction Rules
- Manual refresh default for all external sources in v1
- optimistic UI only for local/manual edits
- fail-safe empty states everywhere (never blank or broken)
- no modal spam; prefer inline panels/drawers

## 7) Responsiveness
- v1 priority: desktop-first usability (>=1280)
- tablet fallback acceptable
- mobile: stacked read mode, limited editing

## 8) Data/Integration Notes (v1)
- Keep current `dashboard/data.json` compatibility where possible
- Add structured stores for:
  - inbox rules
  - manual tasks
  - manual finance entries
  - upload metadata
- Stripe integration read-only for Premier in v1

## 9) v1 vs v1.1 Boundary
### In v1
- complete shell + left nav
- all listed pages with working baseline interactions
- trainable inbox controls
- Monday week calendar
- mixed tasks
- finance manual + CSV uploads + Stripe read-only panel

### v1.1 backlog
- PDF finance parsing
- advanced global search
- natural-language command palette
- auto-refresh scheduler with per-source cadence
- richer analytics/charts and anomaly detection

## 10) Acceptance Criteria Summary
- Loads fast, no broken sections
- Feels premium and coherent
- Daily decision workflow is obvious in <30s
- Inbox signal quality improves via training controls
- Finance and tasks are actually usable for daily operations
