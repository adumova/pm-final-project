# Problem Hook & Value Proposition: RouteLogic

> **Module 1 · ★ Deliverable 1.** Repo file `01-product-thinking/problem-hook.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 2 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Problem, Value & Hypothesis** slide of your Module 6 final deck. (Your Module 1 · Exercise 1 discovery map lands in `strategic-map.md`.)

## 1. Chosen scenario

**Path:** RouteLogic Velocity (B2B)

I know delivery and logistics operations, so I can judge the user problem and the trade-offs critically.

## 2. The strategic crisis

> If we do nothing for 12 months, the company will risk losing its largest enterprise account and others to leaner rivals, and RouteLogic will be seen as an administrative system rather than a fast tool for daily operations.

## 3. The moment of misery

> The user is currently forced to work around RouteLogic, relying on WhatsApp groups, texts, phone calls and paper manifests to coordinate time-sensitive deliveries, because the product slows them down.

**Evidence:** a dispatcher's team uses a WhatsApp group as "the real system" because reassignments take 8–15 minutes to reach drivers (UXR-02, BUG-2044). A driver texts the dispatcher instead of tapping through three screens to mark a stop delivered (UXR-01, BUG-2055). Five of seven drivers in a focus group keep a paper manifest in case the app fails (UXR-12).

**Who:** coordinators and drivers are two ends of the same loop. When the driver app is slow, the coordinator's board goes stale (UXR-09, BUG-2072), so fixing frontline speed means fixing both sides.

## 4. Problem hook

> We must stop enterprise accounts moving to leaner rivals by removing the daily friction that slows frontline coordinators and pushes live coordination outside RouteLogic.

## 5. Value proposition

> For **frontline fleet coordinators**, we will **make seeing and acting on a live delivery update as quick as a group text, with enterprise features kept out of the way** because **our largest enterprise account is already trialling a leaner competitor**.

**Scope decision:** Velocity covers live updates (BUG-2044, BUG-2072) and the speed of core actions (BUG-2055, BUG-2079), because these are what push work into group texts. Crashes and offline failures (BUG-2031, BUG-2050) are stability problems, not complexity problems, so they are a precondition fixed in a separate track. Velocity cannot succeed without them: a fast app that loses the route is not fast.

**Vision:** RouteLogic becomes the place where live delivery work actually happens, so frontline teams no longer need a backup channel.

**What we're saying no to:** no new features for 12 weeks. Enterprise reporting stays, because it is why customers buy (UXR-10), but it moves out of the frontline screens. We hide it, we don't remove it. Routing quality (BUG-2068, UXR-05) is a real gap, and the competitor is known for routing (UXR-04), but it is Medium severity and the customer's main complaint is not finding the few functions they use. We fix speed first and review routing after 12 weeks.

**How we'll know (set properly in Module 3):** fewer off-platform workarounds, and less time between a dispatcher's change and the driver seeing it.

## 6. Cold-read self-review

| Question | Your answer |
|---|---|
| Is the business risk high-stakes enough to justify a new initiative? | Yes. Our largest enterprise account is trialling a leaner competitor, another renewal is at risk (UXR-10), and frontline usage is falling. It is more than a minor inconvenience. |
| Is the moment of misery systemic, or just an edge case? | Systemic. The same workaround appears across roles and accounts: a dispatcher's WhatsApp group (UXR-02), a driver texting instead of tapping (UXR-01), and five of seven drivers on paper (UXR-12). |
| Does the value proposition actually remove the obstacle? | It targets the cause users name: all seven focus-group drivers ranked speed of core actions above any new feature (UXR-12). The risk is stability: if crashes and offline failures stay, users will keep their backups. |

## 7. Finalized hypothesis _(complete in Module 3)_

> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

## Link to full artifact

_[link to your Problem Hook Builder export]_
