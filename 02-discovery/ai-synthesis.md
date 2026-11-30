# AI Synthesis — Product Health & Insights Summary

> **Module 2 · Lab 1.** Repo file `02-discovery/ai-synthesis.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 1 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Research & Competitive Analysis** slide of your Module 6 final deck, alongside `competitive-and-journey.md`.

## Responses

- **Moment of misery / red flag #1:** Route reassignments take 8–15 minutes to reach drivers with no notification, so they act on stale routes and the team uses WhatsApp as the real system (BUG-2044, Critical; UXR-02).
- **Moment of misery / red flag #2:** Marking a stop delivered takes three taps across three screens, so a driver has started texting the dispatcher instead (BUG-2055, High; UXR-01).
- **Moment of misery / red flag #3:** Completed stops can show "in progress" for 20–60 minutes, so dispatchers can't trust the dashboard (BUG-2072, Medium; UXR-09).
- **Product Health & Insights Summary (Claude's output):** See the full summary below.
- **Did the AI catch the specific moment of misery / pain point you found in Step 1?:** Yes, all three, with the bug log's severities. It also noted that Medium may understate the status lag, because a dispatcher says they can't trust the board.
- **Did it smooth over a critical frustration into a generic bullet point?:** Yes. The human context is gone: a driver doing three taps in the rain, at a doorstep, with a package in one hand. "Nobody can onboard on this in a day" also became general text about discovery and onboarding.
- **Did the AI try to suggest features or a roadmap despite the constraints?:** No. There is no roadmap or recommendations section. It did add its own severity judgements (marked †) and said two logged ratings may be too low. I checked these against the data: they are reasonable, but they are its opinion, not logged severities, and logic leak #1 shows it can overreach.
- **Logic leak / hallucination #1:** It links the competitor threat to our open routing defect. The ops manager's complaint is that frontline staff can't find the few functions they use. Nothing says our routing bug is why they are evaluating a competitor.
- **Logic leak / hallucination #2:** It says repeated research complaints show the buried-actions rating may be low, and cites UXR-11 and UXR-12. UXR-12 is about paper manifests and speed, and says nothing about buried menus.

## My conclusion

- **The real problem is trust in live data, not missing features.** When updates arrive late or take too long to enter, people move the work to WhatsApp, texts and paper.
- **There are two separate causes.** Stability (crashes, offline) and speed (slow reassignments, three taps, status lag, buried actions). They need different fixes.
- **The AI got the themes right but overreached** on causes and severity. I corrected those in the two logic leaks above.

## Product Health & Insights Summary (Claude's output)

30 Nov 2026

### Executive Summary

Product health is at risk, with two Critical defects (mid-route crashes and delayed dispatch reassignments) undermining the core task of keeping drivers on a complete, current route. These stability and synchronisation failures compound slow, buried workflows, pushing drivers and dispatchers toward texts, WhatsApp, phone calls, screenshots and paper manifests as substitutes or backups. Powerful admin reporting has won at least one account, but the frontline experience now threatens adoption, with a renewal reported at risk and an enterprise operations manager evaluating a leaner competitor.

### Thematic Synthesis

The most severe issues cluster around reliability, synchronisation and commercial exposure. Evidence comes from 12 research entries (including a seven-driver focus group) and 10 bug reports. Severity follows the bug log; † marks a rating assessed from research alone.

#### Technical Stability & Offline Resilience

Route data and delivery evidence are not reliably retained, particularly mid-route or on weak connections. Because crash recovery depends on a server reload, a crash without signal could leave a driver with no route.

- Critical: On Android 12/13, routes above roughly 40 stops crash the app and lose the remaining stops until reloaded; one driver reported losing 20 minutes to a mid-route crash (BUG-2031, UXR-03).
- High: The stop list is not cached offline, leaving a blank route and blocking rural work (BUG-2050, UXR-06).
- High: About 35% of proof-of-delivery uploads fail silently on weak signal, with no retry queue or confirmation; drivers retake photos repeatedly (BUG-2061, UXR-07).

#### Platform Sync & Dispatch Visibility

Delays run in both directions, so dispatchers and drivers can act on different versions of the same route. One fleet treats a WhatsApp group as its real system.

- Critical: Reassignments take 8–15 minutes to reach drivers, with no push notification, so drivers follow stale routes (BUG-2044, UXR-02).
- Medium: Status changes lag 20–60 minutes and completed stops show as “in progress”. A dispatcher's loss of trust in the board suggests the logged rating understates impact (BUG-2072, UXR-09).

#### Core Workflow & Discovery (UX)

Product breadth has become frontline friction, with frequent actions displaced as features accumulate. All seven focus-group drivers ranked speed of core actions above any new feature.

- High: Marking a stop delivered takes three taps across three screens; this top frontline complaint drives off-platform workarounds (BUG-2055, UXR-01).
- High†: Feature overload and nested menus hinder discovery and onboarding, including finding how to report a failed delivery (UXR-04, UXR-08, UXR-11).
- Medium: Start Route and Mark Delivered sit two to three levels deep, with no configurable home screen. Repeated research complaints suggest this rating may be low (BUG-2079, UXR-11, UXR-12).

#### Routing Intelligence

Optimisation does not reflect conditions drivers know first-hand, and their corrections cannot be retained.

- Medium: Routing ignores road closures and access constraints such as loading docks and one-way streets, with no saved local overrides. One driver also reports no traffic awareness and overrides routes daily (BUG-2068, UXR-05).

#### Adoption & Commercial Risk

Value recognised by administrators is not carrying through to daily users. The competitor under evaluation is valued for focused routing, an area where this product also has an open defect.

- Critical†: Weak driver experience is dragging down adoption and putting a renewal at risk (UXR-10).
- High†: An enterprise account is evaluating a leaner competitor because frontline staff cannot find the few functions they use (UXR-04).
- High†: Users maintain parallel processes through texts, WhatsApp, phone calls, screenshots and paper; five of seven focus-group drivers carry a paper manifest (UXR-01, 02, 03, 06, 12).

**Minor Technical Debt:** GPS drift of up to 200 m in dense urban areas triggers false arrival detection (BUG-2085), and the onboarding tutorial cannot be reopened, with no in-app help for reporting a failed delivery (BUG-2090).
