# Problem Hook & Value Proposition: RouteLogic

> **Module 1 · ★ Deliverable 1.** Repo file `01-product-thinking/problem-hook.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 2 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Problem, Value & Hypothesis** slide of your Module 6 final deck. (Your Module 1 · Exercise 1 discovery map lands in `strategic-map.md`.)

## 1. Chosen scenario

**Path:** RouteLogic Velocity (B2B)

I know delivery and logistics operations, so I can judge the user problem and the trade-offs critically.

## 2. The strategic crisis

> If we do nothing for 12 months, the company will risk losing its largest enterprise account, and others, to leaner rivals, and RouteLogic will be seen as an admin system instead of a fast tool for daily delivery work.

## 3. The moment of misery

> The user is currently forced to work around RouteLogic, using WhatsApp, texts, calls and paper to coordinate time-sensitive deliveries, because the product is too slow to trust.

**Evidence:**
- A dispatcher's team uses WhatsApp as "the real system" because reassignments take 8–15 minutes to reach drivers (UXR-02, BUG-2044).
- A driver texts the dispatcher rather than tap through three screens to mark a stop delivered (UXR-01, BUG-2055).
- Five of seven drivers keep a paper manifest in case the app fails (UXR-12).

**Who:** coordinators and drivers are one loop. A slow driver app makes the coordinator's board wrong (UXR-09, BUG-2072).

## 4. Problem hook

> We must stop enterprise accounts leaving for leaner rivals by removing the daily friction that pushes frontline coordination out of RouteLogic.

## 5. Value proposition

> For **frontline fleet coordinators**, we will **make seeing and acting on a live delivery update as quick as a group text, with enterprise features kept out of the way** because **today they leave RouteLogic for WhatsApp to get that speed, and our largest enterprise account is already trialling a leaner competitor**.

**Vision:** RouteLogic is where live delivery work happens, so frontline teams no longer need a backup channel.

**Strategy for the next 12 weeks (updated after the Module 3 data):**

| Decision | What | Why |
|---|---|---|
| **Do first** | Faster compliance logging | The biggest time sink: 14.6 min vs a 3-min benchmark, only 48% of coordinators get past it, and Compliance CSAT is 2.2 (Module 3) |
| **Do next** | Faster live updates (BUG-2044, BUG-2072) and core actions (BUG-2055, BUG-2079). Targets: changes reach drivers in under 1 min, the board updates in under 2 | Strong interview evidence (WhatsApp as "the real system", UXR-02), but not measured in the Module 3 data |
| **Fix first, separate track** | Crashes and offline (BUG-2031, BUG-2050) | Stability, not complexity. But a fast app that loses the route is not fast |
| **Keep, but hide** | Enterprise reporting | It is why customers buy (UXR-10), but only 8% of coordinators use it |
| **Validate next** | Routing quality (BUG-2068) | The competitor is known for routing (UXR-04), but only one driver reports it (UXR-05) and it is Medium. Ask the evaluating account what drew them to the competitor. If routing ranks first, it moves into scope |
| **Not now** | New features | All seven drivers want speed over new features (UXR-12), and the headline AI ETAs reach only 23% of coordinators |

**How we'll know** (full table in `03-analytics/hypothesis-and-metrics.md`):
- **Leading:** workflow completion past the compliance step, 48% → 60%
- **Lagging:** coordinator NPS, from −12 back above 0
- **Guardrail:** no rise in compliance errors, and no drop in managers' satisfaction with reporting

## 6. Cold-read self-review

| Question | Your answer |
|---|---|
| Is the business risk high-stakes enough to justify a new initiative? | Yes. Our largest account is trialling a competitor, another renewal is at risk (UXR-10), coordinator NPS fell from +18 to −12, and 4 of 5 churned accounts cite complexity (Module 3). |
| Is the moment of misery systemic, or just an edge case? | Systemic. The same workarounds appear across roles: WhatsApp (UXR-02), texting instead of tapping (UXR-01) and paper backups (UXR-12). |
| Does the value proposition actually remove the obstacle? | Partly. Speed is what users ask for (UXR-12), but the Module 3 data shows the biggest delay is compliance logging, so the hypothesis below targets that first. Stability is still a risk: until crashes and offline are fixed, users will keep their backups. |

## 7. Finalized hypothesis _(completed in Module 3)_

> Based on interviews showing frontline teams work around RouteLogic because it is too slow (UXR-02, UXR-12), and data showing compliance checks take 14.6 minutes vs a 3-minute benchmark with only 48% of coordinators getting past that step, I believe that cutting the time and steps needed to log compliance checks for fleet dispatchers will result in more coordinators completing their daily workflow inside RouteLogic, as measured by a 25% increase in workflow completion past the compliance step (48% to 60%). I will protect compliance record accuracy and managers' satisfaction with compliance and reporting, and will make a go/no-go decision after a 6-week pilot.

## Link to full artifact

_[link to your Problem Hook Builder export]_
