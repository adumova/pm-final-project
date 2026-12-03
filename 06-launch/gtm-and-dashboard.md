# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

**Launching:** B1 One-Click Compliance Checklist, **only if the pilot meets its ship criteria** (completion past the compliance step up at least 12 points, from 48% to 60%, at p < 0.05, with compliance errors within 1 point of control and no drop in manager CSAT). The pilot is designed but hasn't run yet; if it lands below that, we iterate instead of launching.

| Element | Plan |
|---|---|
| Goal | **Engagement.** B1 lives inside the existing product, so success means coordinators use the new checklist every day and stop abandoning the step |
| Audience | Fleet coordinators at existing accounts, starting with our largest enterprise account (trialling a competitor) and the accounts that cite complexity. Secondary: their operations managers, who must trust that faster compliance is still correct |
| Launch tier | **M (targeted).** Existing customers, not a new market. It protects renewals (4 of 5 churned accounts cite complexity). Silence would risk coordinators keeping old habits and managers distrusting a "one-click" compliance step |
| Launch or release | A launch: it changes a compliance process managers and auditors care about, so customers need to know what changed and what didn't (same rules, same record format) |
| Channels | 1. **Owned, in-app:** first-time walkthrough on the compliance step and a "what's new" banner. 2. **Owned, CS-led rollout:** the CS lead and account managers show operations managers the pilot results. 3. **Earned, customer story:** a pilot account's results in the customer newsletter and in Sales conversations. No paid channels |
| Enablement | CS one-pager (what changed, what didn't), 2-minute demo video, support FAQ (wrong pre-filled values, stale-data banner), compliance fact sheet for managers and auditors (linked to the audit trail export, B9), Sales battlecard against the leaner competitor |
| Ownership | **PM (me):** plan, go/no-go and metrics. **Engineering lead:** feature-flag ramp and guardrail alerts. **Designer:** walkthrough and banner. **CS lead:** rollout calls and support FAQ. **Account manager, largest account:** their rollout before renewal |
| Budget & gaps | No paid media; the main cost is CS time. No product marketer on the team, so I write the assets myself and the demo video stays a simple screen recording |

**Timeline**
- **Phase 1 · Beta (weeks 1–6):** the pilot in 3 accounts: 1 week baseline, 4 weeks A/B test, 1 week analysis.
- **Phase 2 · Launch (weeks 7–8, only if ship criteria are met):** feature-flag ramp 25% → 50% → 100% of accounts, pausing if a guardrail moves; CS calls; walkthrough live; largest account first.
- **Next on the roadmap (weeks 7–10, whatever the pilot shows):** B6 Driver Alert Notifications ships once the pilot has been read, so it can't affect the result. It fixes the dispatcher's WhatsApp workaround (UXR-02, BUG-2044).
- **Phase 3 · Post-launch (weeks 9–16):** weekly metrics review, customer story published, then decide on the next leak (shift handoff, B3).

**Bad signals to watch:** high adoption with rising errors means rubber-stamping of pre-filled values. Low adoption in one account usually means poor source data there. Completion high in the pilot but flat at scale means the pilot result came from extra CS attention, not the feature.

**Most likely decision: iterate.** Some accounts will likely have messier source data than the pilot accounts, so the first fix is better source mapping. **Double down** (move to the handoff step, B3) once completion stays at 60%+ with flat error rates across all accounts for 4 weeks.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Adoption: coordinators using the new checklist each week | 0% (new feature) | 80% of coordinators in launched accounts | Weekly, first 4 weeks after launch |
| Completion past the compliance step | 48% | 60% or higher, held at full scale | Weekly, weeks 9–16 |
| Median compliance logging time | 14.6 min | Under 5 min | Weekly, weeks 9–16 |
| Guardrail: compliance record error rate | Pre-pilot baseline (week 1) | No rise | Weekly, from launch onwards |
| Guardrail: manager CSAT, compliance and reporting | 3.9 and 4.5 | No drop | Monthly, from launch onwards |
| Coordinator NPS (lagging) | −12 | Back above 0 | Quarterly |
