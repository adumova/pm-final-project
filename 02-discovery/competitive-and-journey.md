# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A fleet dispatcher at a regional delivery operator, who coordinates drivers in real time throughout the shift (UXR-02, UXR-09).
- **Goal, what is this user ultimately trying to achieve?:** Get every stop delivered on time, adjusting routes as the day changes, from one view they can trust.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Changes and updates take 8–60 minutes to travel between dispatcher and driver, so the board is often wrong and they can't act on it (BUG-2044, BUG-2072).
- **External tools, the outside platforms or tools the user is forced to use:** A WhatsApp group for route changes (UXR-02, "the real system") and texts from drivers reporting deliveries instead of tapping through three screens (UXR-01, BUG-2055).
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1. Reassign the route in RouteLogic. 2. Send the change again in WhatsApp, because the app takes 8–15 minutes with no notification. 3. Receive texts from drivers that stops are done. 4. Check the messages against the board, because status lags 20–60 minutes.
- **Core frustration, the exact moment the process feels most “broken”:** Right after a reassignment. The dispatcher has changed the route but can't tell if the driver has seen it, so they message anyway. RouteLogic adds a step instead of removing one.
- **The evidence, a specific quote or behavior from the research that proves this:** "We keep a WhatsApp group as the real system." (dispatcher, UXR-02) and "I can't trust the board." (night dispatcher, UXR-09)
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** ![RouteLogic future-state journey map](journey-map.png)

_Mapped in Module 2, before the Module 3 data. The live-update journey above is still the dispatcher's daily pain and returns in the roadmap as B6 Driver Alert Notifications (Next). The Module 3 data then showed the compliance step is where the workflow breaks first (14.6 min vs 3, only 48% get past it), so that became the first fix._
