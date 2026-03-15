# Command Center v1 — Definition of Done (DoD)

Use this as the hard release gate before calling dashboard v1 complete.

## 1) Scope Lock
- [ ] v1 scope is explicitly listed (what is included)
- [ ] out-of-scope items moved to v1.1 backlog
- [ ] no net-new features added mid-release without explicit approval

## 2) Sonnet → Codex Handoff Integrity
- [ ] `UI_SPEC.md` exists and is approved
- [ ] visual/layout implementation matches spec
- [ ] any implementation deviations are documented with reason

## 3) Functional Verification
- [ ] dashboard loads cleanly with no broken sections
- [ ] `dashboard/data.json` powers all live blocks without crashes
- [ ] key flows verified:
  - [ ] Meridian pipeline render + counts
  - [ ] Today Follow-Ups logic
  - [ ] Alloy onboarding table + counters
  - [ ] Idea capture render
  - [ ] vault search basic query

## 4) Quality Gate
- [ ] no critical console errors in browser
- [ ] layout stable on desktop + mobile widths
- [ ] dark-mode styling consistent (readability, contrast, spacing)
- [ ] links and file targets open correctly

## 5) Release & Recovery
- [ ] snapshot current `dashboard/` as v1 baseline
- [ ] create `dashboard/CHANGELOG.md` entry for v1
- [ ] mark v1 timestamp + owner
- [ ] rollback path documented (which snapshot to restore)

## 6) Final Acceptance
- [ ] Billy Jack review pass completed
- [ ] any requested fixes applied
- [ ] Jerry confirms: "v1 complete and frozen"
