# CHANGELOG

All notable changes to ChoirBooks are documented here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-05-30

- Hotfix for the Planning Center sync breaking when a choir had more than one active season — apparently this is common and I did not account for it (#1337)
- Fixed a edge case in the 1099 workflow where section leaders who were also listed as accompanists got duplicate filings queued. Sorry to anyone who caught that late
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Added bulk ASCAP/BMI royalty calculation across multiple services — you can now select a date range and get a per-title breakdown without doing it one by one (#892)
- Rehearsal room booking now respects blackout dates set in the admin panel; previously it was ignoring them entirely which, yeah, was a problem
- Improved the dues collection reconciliation view so it actually lines up with what Breeze exports (the column ordering was off and driving people insane, including me)
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched an issue where the "send dues reminder" email was going out with the wrong section leader name in the footer if the member had transferred sections mid-year (#441)
- Breeze webhook handling is more resilient now — it was silently dropping payloads over a certain size which explained a lot of the sync complaints I've been getting

---

## [2.3.0] - 2025-09-18

- First pass at the 1099-NEC filing workflow for section leaders; covers the basic generation and export, e-file integration is still on the roadmap
- Sheet music license tracking now supports BMI in addition to ASCAP — the data model needed some rework here but it should be mostly transparent from the UI side
- Added a simple audit log so admins can see who changed what in the dues ledger. Overdue feature honestly
- Bunch of dependency updates and some cleanup in the booking module I'd been putting off