# Strategic Discovery Map

> **Module 1 · Lab 1.** Repo file `01-product-thinking/strategic-map.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 1 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It's the discovery groundwork behind your `problem-hook.md`.

## Responses

- **Feature with no strategic answer (why is this a 12-week priority?):** AI Predictive ETAs. It was a headline investment, but only 23% of coordinators, 11% of drivers and 9% of managers use it. No user asks for it, and it doesn't move the 12-week goal of faster frontline work. It fails two of the three pillars: customer need and business goal.
- **Feature that looks "correct" but has zero strategic weight:** Fixing GPS drift (BUG-2085). It looks right because it's a logged bug, but it's Low severity, no user mentions it, and nobody has built a workaround for it. Fixing it moves neither frontline speed nor renewal.
- **V3 vs your Step 1 baseline — what changed, and was it your PM knowledge that forced usefulness?:** The baseline was a plain feature list. My map below starts from each role's job, links every pain to its workaround and source, audits features by real usage, sorts ideas by impact and effort, and names five strategic tensions. The AI didn't get smarter: I gave it the usage data, my bet and the tensions to test, and made it label assumptions. Its weakness: every effort rating is a guess, because the data has no engineering estimates.

**Key takeaway:** The AI organised the evidence fast, but how useful the map is depends on what I put in. The PM defines the user and the question, challenges unproven ratings, and decides what to build. My map also shows the biggest risk in my bet: no interview mentions compliance, so the case rests on usage data alone.

## My RouteLogic discovery map

![RouteLogic discovery map](strategic-map.png)

**★ My bet: faster compliance logging.** It takes 14.6 min against a 3-min benchmark, only 48% of coordinators get past the step, and its CSAT is 2.2 out of 5 (dispatch board: 4.1).

### 1. Core jobs to be done, by role

| Role | Job | Source |
|---|---|---|
| Dispatcher | Re-plan routes mid-shift and know drivers have seen the change, from one board I can trust | UXR-02, UXR-09 |
| Driver | Start the route and mark stops delivered in one tap, with or without signal | UXR-01, UXR-06, UXR-11 |
| New driver | Be productive on day one and find "report failed delivery" without help | UXR-08, BUG-2090 |
| Ops manager | Give frontline staff the 5% they use, without the rest in the way | UXR-04 |
| Enterprise buyer | Reporting that justifies the purchase, plus adoption that justifies renewal | UXR-10 |

### 2. Friction in today's behaviour

| Pain | Workaround | Source |
|---|---|---|
| Route changes reach drivers 8–15 min late | WhatsApp group as "the real system" | UXR-02, BUG-2044 |
| Board shows "in progress" 20–60 min after delivery | Check texts against the board by hand | UXR-09, BUG-2072 |
| Marking delivered takes 3 taps on 3 screens | Text the dispatcher instead | UXR-01, BUG-2055 |
| App crashes above ~40 stops and loses the route | Call the office; paper manifests | UXR-03, UXR-12, BUG-2031 |
| Blank stop list offline | Screenshot the route every morning | UXR-06, BUG-2050 |
| ★ Compliance logging takes 14.6 min | Step skipped or finished later (assumption) | Usage data |

### 3. Feature audit from usage data (coordinators / drivers / managers)

| Verdict | Feature | Usage |
|---|---|---|
| Essential | Live Dispatch Board | 91% / 88% / 34% |
| Essential | Route Optimizer | 85% / 72% / 28% |
| Essential, but too slow ★ | Compliance Checklist | 77% / 64% / 18%, CSAT 2.2 |
| Keep, but hide from frontline | Financial Reporting | 8% / 3% / 86% |
| Keep, but simplify for coordinators | Shift Scheduling | 42% / 15% / 79% |
| Legacy-noise candidate | AI Predictive ETAs | 23% / 11% / 9% |

### 4. Feature ideas: impact vs effort (effort is an assumption: no engineering estimates)

| | Low effort | High effort |
|---|---|---|
| **High impact** | Quick wins: one-tap delivery, push alert on route change, Start Route on home screen, photo retry | Big bets: **★ compliance logging in ~3 min**, real-time sync, offline + crash fix, role-based views |
| **Low impact** | Fill-ins: reopenable tutorial, GPS radius, saved route overrides | Money pits: improving AI ETAs, new frontline features before core speed |

### 5. Strategic tensions

- **Buyer vs user:** managers buy for reporting (86% use it), but frontline adoption decides renewal.
- **Hide vs remove:** hiding protects buyers but keeps the bloat; drivers say "nothing gets removed" (UXR-11).
- **Stability vs simplicity:** crashes and sync bugs compete with simplification for the same team.
- **Fast vs correct compliance:** cutting time must not drop legally required checks (assumption: the data doesn't say which).
- **My bet vs the research:** no interview mentions compliance; the case rests on usage data alone.
