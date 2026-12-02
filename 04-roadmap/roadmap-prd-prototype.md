# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

![RouteLogic Velocity Now / Next / Later roadmap](roadmap.png)

**Scored against my primary metric:** workflow completion past the compliance step, 48% → 60%. **Guardrail:** compliance record accuracy and manager CSAT for reporting (4.5).

| Lane | Features | Why |
|---|---|---|
| **Now** · 4-week pilot, 3 accounts | B1 One-Click Compliance Checklist · B9 Audit Trail Export | B1 is the only feature aimed at the 14.6-min step where 52% drop out. B9 protects the guardrail |
| **Next** · general release, weeks 5–8 | B6 Driver Alert Notifications | Fixes the dispatcher's top workaround (UXR-02, BUG-2044), kept out of the pilot so the result stays clean |
| **Later** | B3 Handoff · B2 Report auto-fill · B4 Mobile dashboard · B5 Progress indicator · B10 Training | B3 is the next leak (48% → 31%); the rest don't move the metric |
| **Cut** | B7 AI ETA · B8 Manager analytics | Legacy noise (11% adoption) and a Sales request for a persona we're not serving |

**Key decisions:**
- **No true quick wins:** only B1 touches the moment of misery, so Now stays small.
- **One change in the pilot:** with B1 alone changing the workflow, a move from 48% to 60% is clearly caused by B1.
- **Where I overrode the AI:** B6 value 1 → 3 (it's the dispatcher's pain, not just the driver's), B5 Now → Later (it would muddy the pilot), B9 → Now (guardrail).
- **Fix first, separate track:** crashes and offline failures (BUG-2031, BUG-2050).

## PRD snippets

_The key elements of your simplified PRD._ _(added after Lab 2)_

## Wireframes / prototype

_[screenshot or link to your prototype]_ _(added after Lab 2)_
