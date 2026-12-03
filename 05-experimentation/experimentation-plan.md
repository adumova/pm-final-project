# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

A 4-week controlled pilot of B1 One-Click Compliance Checklist in 3 accounts, behind a feature flag. Coordinators are split 50/50: half keep today's compliance step (control), half get B1 (variant). Only the compliance step differs. The pilot runs for 6 weeks in total: 1 week baseline, 4 weeks test, 1 week analysis.

**Why this design:** 3 accounts are far too few to compare account against account, so the test randomises coordinators within the accounts and counts daily compliance checks.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | I believe that the One-Click Compliance Checklist for fleet coordinators will result in more coordinators completing their daily workflow inside RouteLogic, as measured by a 12-percentage-point (25%) increase in completion past the compliance step within 4 weeks. We will protect compliance record accuracy throughout the test. |
| Experiment design (A/B, etc.) | A/B test: 50/50 split by coordinator within the 3 pilot accounts, behind a feature flag. 4 weeks (4 weekly cycles) after a 1-week baseline |
| Primary metric | Share of daily compliance checks completed (completion past the compliance step). Baseline 48%; minimum detectable effect 12 percentage points (48% → 60%) |
| Guardrail metric | 1. Compliance record error rate: investigate if the variant is more than 1 percentage point above control. Any blocked item being cleared stops the test immediately. 2. Manager CSAT for compliance (3.9) and reporting (4.5): no drop, surveyed in the pilot accounts at baseline and at the end of week 4 |
| Decision rule (ship / kill / pivot) | **Ship** if completion improves by at least 12 points (48% → 60%) at p < 0.05 the error rate is no more than 1 point above control and manager CSAT doesn't drop, after 4 weeks. **Iterate** if the direction is positive but the lift is below 12 points. **Kill** if completion shows no improvement or falls. The read date is fixed at the end of week 4; no results are reviewed before then |

## Control and variant

| | What the coordinator gets |
|---|---|
| **Control (A)** | Today's compliance step: driver, vehicle and route data re-entered field by field. It takes 14.6 minutes against a 3-minute benchmark, and only 48% of coordinators get past it (Module 3 workflow data) |
| **Variant (B)** | B1 as in the PRD: fields with one trusted source are pre-filled; only changed, stale or empty fields are shown; everything unchanged is confirmed in one action; an expired licence, overdue inspection or missing permit blocks confirmation; the record keeps today's format |

**What stays the same in both groups:** app version and all screens outside the compliance step, the same 3 accounts and time period, checklist questions and compliance rules, record format, notifications (driver alerts, B6, are not shipped), no progress indicator (B5), the same CS briefing, and the audit export (B9) for both groups.

## Sample size

About **270 daily checks per arm** are needed to detect 48% → 60% (80% power, 5% significance, two-sided). With about 30 coordinators across the 3 accounts, 15 per arm × 20 workdays gives about 300 checks per arm, so 4 weeks is enough.

**Assumption to confirm in week 1:** the number of coordinators. If there are fewer, the test runs longer or accepts a larger minimum detectable effect.

**Known limitation:** the same coordinator does a check every day, so their checks are not independent. The real sample is closer to 15 coordinators per arm than 300 checks, which makes the test less sensitive than the 270 suggests. If the result is borderline at week 4, the test is extended rather than called.

## Findings & decision _(after running it)_

Not run yet. The result will be read at the end of week 4 against the decision rule above, and the decision (ship, iterate or kill) recorded here.
