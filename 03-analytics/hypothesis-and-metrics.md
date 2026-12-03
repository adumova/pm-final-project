# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

Based on interviews showing frontline teams work around RouteLogic because it is too slow (UXR-02, UXR-12), and data showing compliance checks take 14.6 minutes vs a 3-minute benchmark with only 48% of coordinators getting past that step, I believe that cutting the time and steps needed to log compliance checks for fleet coordinators will result in more coordinators completing their daily workflow inside RouteLogic, as measured by a 25% increase in workflow completion past the compliance step (48% to 60%). I will protect compliance record accuracy and managers' satisfaction with compliance and reporting, and will make a go/no-go decision after a 6-week pilot.

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Coordinator NPS | North-star (output, lagging) | From −12 back above 0 | It fell 30 points in two years, and 4 of 5 churned accounts cite complexity |
| Workflow completion past the compliance step | Leading indicator (input) | 48% → 60% in the 6-week pilot | It is where the daily workflow breaks, and the build can move it directly. 71% of coordinators assign routes; 60% closes about half the gap to that step |
| Compliance logging time | Leading indicator (input) | 14.6 → under 5 min in the pilot, on the way to the 3-min benchmark | The biggest time gap (+11.6 min vs benchmark), over a third of the 31 minutes lost per day |
| Compliance record accuracy | Guardrail | No rise in errors | Faster must not mean wrong: compliance records have to stay correct |
| Manager CSAT for compliance (3.9) and reporting (4.5) | Guardrail | No drop | Managers are the buyers; simplifying for the frontline must not cost their value |

## How the data changed my hypothesis

| Snapshot | What it showed | Effect on my hypothesis |
|---|---|---|
| Feature adoption by role | Coordinators use 3 core features; financial reporting 8%, AI ETAs 23% | Confirmed: they carry tools they don't use |
| Daily workflow completion | Compliance checks take 14.6 min vs 3; only 48% get past that step | Pivot: the biggest leak is compliance, not live updates |
| Account health & CSAT | NPS +18 → −12; Core Dispatch 4.1 but Compliance 2.2 | Confirmed the urgency; showed dispatch itself is not the main pain |

**Key learning:** my hook was right about the crisis, complexity drives churn, but wrong about where the leak is. Interviews pointed to live updates; the data shows compliance checks are the biggest time sink.

**Decision rule (made precise in Module 5, `05-experimentation/experimentation-plan.md`):** **ship** if completion past the compliance step rises by at least 12 points (48% → 60%) at p < 0.05, compliance errors stay within 1 point of control and manager CSAT doesn't drop. **Iterate** if the direction is positive but the lift is below 12 points, for example logging gets faster but completion barely moves. **Kill** if completion doesn't improve or falls; any blocked item being cleared stops the test at once.
