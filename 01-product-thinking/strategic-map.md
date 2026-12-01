[strategic-map (1).html](https://github.com/user-attachments/files/35681962/strategic-map.1.html)# Strategic Discovery Map

> **Module 1 · Lab 1.** Repo file `01-product-thinking/strategic-map.md` — part of your submission.
> Do the lab in the **Module 1 · Exercise 1 Guide** (linked from the Module 1 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It's the discovery groundwork behind your `problem-hook.md`.

## Responses

- **Feature with no strategic answer (why is this a 12-week priority?):** AI Predictive ETAs. It was a headline investment, but only 23% of coordinators, 11% of drivers and 9% of managers use it. No user asks for it, and it doesn't move the 12-week goal of faster frontline work. It fails two of the three pillars: customer need and business goal.
- **Feature that looks "correct" but has zero strategic weight:** Fixing GPS drift (BUG-2085). It looks right because it's a logged bug, but it's Low severity, no user mentions it, and nobody has built a workaround for it. Fixing it moves neither frontline speed nor renewal.
- **V3 vs your Step 1 baseline — what changed, and was it your PM knowledge that forced usefulness?:** The baseline was a plain feature list. My map below starts from each role's job, links every pain to its workaround and source, audits features by real usage, sorts ideas by impact and effort, and names five strategic tensions. The AI didn't get smarter: I gave it the usage data, my bet and the tensions to test, and made it label assumptions. Its weakness: every effort rating is a guess, because the data has no engineering estimates.

**Key takeaway:** The AI organised the evidence fast, but how useful the map is depends on what I put in. The PM defines the user and the question, challenges unproven ratings, and decides what to build. My map also shows the biggest risk in my bet: no interview mentions compliance, so the case rests on usage data alone.

## My RouteLogic discovery map

[Uploading strategic-m<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>RouteLogic Velocity · Strategic discovery map</title>
<style>
  :root{
    --ink:#1c1c1e; --muted:#5b5b62; --line:#d9d6cf; --paper:#ffffff; --bg:#f4f2ec;
    --b1:#0f766e; --b2:#b45309; --b3:#1d4ed8; --b4:#6d28d9; --b5:#334155;
    --pink:#db2777; --pinkbg:#fdeaf3; --gold:#a16207; --goldbg:#fef3c7;
  }
  *{box-sizing:border-box}
  html,body{margin:0;background:var(--bg);color:var(--ink);
    font:12px/1.38 "Inter","Segoe UI",system-ui,-apple-system,sans-serif}
  .viewport{overflow:hidden}
  .stage{position:relative;width:1680px;padding:18px 20px 22px;transform-origin:top left}
  svg#wires{position:absolute;inset:0;width:100%;height:100%;pointer-events:none;z-index:0}

  header{display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:14px;position:relative;z-index:1}
  header h1{font-size:20px;margin:0;letter-spacing:-.01em}
  header .sub{color:var(--muted);font-size:11.5px;margin-top:2px}
  .legend{display:flex;gap:10px;align-items:center;font-size:11px;color:var(--muted)}

  .grid{display:grid;grid-template-columns:540px 500px 540px;gap:30px;position:relative;z-index:1}
  .col{display:flex;flex-direction:column;gap:22px}

  .card{background:var(--paper);border:1px solid var(--line);border-top:4px solid var(--c);
    border-radius:10px;padding:11px 13px 12px;box-shadow:0 1px 2px rgba(0,0,0,.04)}
  .card h2{margin:0 0 2px;font-size:13.5px;color:var(--c);display:flex;align-items:center;gap:7px}
  .num{display:inline-grid;place-items:center;width:19px;height:19px;border-radius:50%;
    background:var(--c);color:#fff;font-size:11px;font-weight:700}
  .card .note{color:var(--muted);font-size:10.8px;margin:0 0 8px}

  /* chips */
  .src{font:600 9.6px/1 ui-monospace,"SF Mono",Menlo,monospace;color:#44403c;background:#efece6;
    border-radius:4px;padding:2px 4px;white-space:nowrap;display:inline-block;margin:1px 2px 1px 0}
  .asm{font:700 8.8px/1 system-ui,sans-serif;letter-spacing:.05em;color:#57534e;border:1px dashed #a8a29e;
    border-radius:4px;padding:2px 4px;white-space:nowrap;display:inline-block;vertical-align:1px}
  .tz{font:700 9.6px/1 system-ui,sans-serif;color:var(--pink);background:var(--pinkbg);border:1px solid #f5b5d3;
    border-radius:999px;padding:2px 6px;white-space:nowrap;display:inline-block;margin:1px 2px 1px 0}
  .tz::before{content:"⚡ "}

  /* 1 jobs */
  .jobs{display:grid;grid-template-columns:1fr 1fr;gap:7px}
  .job{border:1px solid #e6e2da;border-radius:7px;padding:6px 8px}
  .job b{display:block;font-size:11.5px;color:var(--b1)}
  .job p{margin:2px 0 3px;font-size:11.2px}

  /* 2 friction */
  .fr{display:grid;grid-template-columns:1.25fr 1fr auto;gap:4px 8px;align-items:start}
  .fr .h{font-size:9.6px;font-weight:700;letter-spacing:.05em;color:var(--muted);text-transform:uppercase;padding-bottom:3px;border-bottom:1px solid var(--line)}
  .fr .p{font-weight:600;font-size:11.2px;padding:4px 0;border-bottom:1px solid #f0ede7}
  .fr .w{font-size:11px;color:#3f3f46;padding:4px 0;border-bottom:1px solid #f0ede7}
  .fr .w::before{content:"↳ ";color:var(--b2);font-weight:700}
  .fr .s{padding:4px 0;border-bottom:1px solid #f0ede7;text-align:right;max-width:118px}
  .fr .bet{background:var(--goldbg)}

  /* 3 audit */
  .tier{margin-top:8px}
  .tier > .lab{font-size:10px;font-weight:800;letter-spacing:.05em;text-transform:uppercase;margin-bottom:4px;display:flex;gap:6px;align-items:center}
  .feat{border:1px solid #e6e2da;border-radius:7px;padding:6px 8px;margin-bottom:5px}
  .feat .top{display:flex;justify-content:space-between;align-items:baseline;gap:6px}
  .feat .top b{font-size:11.6px}
  .bars{display:grid;grid-template-columns:72px 1fr 30px;gap:2px 6px;align-items:center;margin-top:4px;font-size:10px;color:var(--muted)}
  .bar{height:7px;background:#eef0f6;border-radius:4px;overflow:hidden}
  .bar i{display:block;height:100%;background:var(--b3);border-radius:4px}
  .bars .v{font-variant-numeric:tabular-nums;color:var(--ink);font-weight:600;text-align:right}
  .feat.betf{border-color:#e9c46a;background:#fffbeb}
  .feat .why{font-size:10.6px;color:#3f3f46;margin-top:4px}

  /* centre */
  .centre{position:relative;background:#111827;color:#fff;border-radius:16px;padding:16px 18px 16px;
    box-shadow:0 6px 22px rgba(17,24,39,.22);text-align:center}
  .centre .t{font-size:24px;font-weight:800;letter-spacing:-.02em}
  .centre .k{font-size:10.5px;color:#cbd5e1;letter-spacing:.08em;text-transform:uppercase;margin-top:2px}
  .betbox{margin-top:12px;background:var(--goldbg);color:#422006;border-radius:11px;padding:10px 12px 11px;text-align:left;border:2px solid #f59e0b}
  .betbox .lab{font-size:10px;font-weight:800;letter-spacing:.08em;color:var(--gold);text-transform:uppercase}
  .betbox .hl{font-size:15px;font-weight:800;margin:2px 0 6px}
  .stats{display:grid;grid-template-columns:repeat(3,1fr);gap:6px}
  .stat{background:#fff;border-radius:7px;padding:5px 7px}
  .stat .n{font-size:17px;font-weight:800;line-height:1.1}
  .stat .d{font-size:10px;color:#57534e}
  .gauge{margin-top:7px;font-size:10.2px;color:#57534e}
  .gtrack{position:relative;height:9px;background:#fde68a;border-radius:5px;margin:3px 0 2px}
  .gtrack i{position:absolute;left:0;top:0;bottom:0;width:20.5%;background:#16a34a;border-radius:5px}
  .gtrack em{position:absolute;left:0;top:0;bottom:0;width:100%;border-radius:5px;outline:2px solid #b45309;outline-offset:-2px}

  /* 4 ideas */
  .matrix{display:grid;grid-template-columns:18px 1fr 1fr;grid-template-rows:1fr 1fr 16px;gap:5px}
  .axis-y{grid-row:1/3;writing-mode:vertical-rl;transform:rotate(180deg);font-size:9.6px;color:var(--muted);text-align:center;font-weight:700;letter-spacing:.06em}
  .axis-x{grid-column:2/4;font-size:9.6px;color:var(--muted);text-align:center;font-weight:700;letter-spacing:.06em}
  .q{border-radius:8px;padding:6px 8px;border:1px solid}
  .q h3{margin:0 0 3px;font-size:11.4px}
  .q ul{margin:0;padding-left:13px}
  .q li{font-size:10.7px;margin-bottom:2px}
  .q.qw{background:#ecfdf5;border-color:#a7f3d0} .q.qw h3{color:#047857}
  .q.bb{background:#f5f3ff;border-color:#ddd6fe} .q.bb h3{color:var(--b4)}
  .q.fi{background:#f8fafc;border-color:#e2e8f0} .q.fi h3{color:#475569}
  .q.mp{background:#fff1f2;border-color:#fecdd3} .q.mp h3{color:#be123c}
  .q li.mybet{font-weight:700;background:var(--goldbg);border-radius:4px;padding:0 3px;list-style-position:inside;margin-left:-13px}

  /* tensions */
  .tens{--c:var(--pink);background:var(--pinkbg);border-color:#f5b5d3}
  .tens h2{color:var(--pink)}
  .ten{background:#fff;border:1px solid #f5b5d3;border-left:4px solid var(--pink);border-radius:7px;padding:6px 9px;margin-bottom:6px}
  .ten b{color:#9d174d;font-size:11.6px}
  .ten p{margin:2px 0 0;font-size:10.9px}

  /* 5 retention */
  .rt{display:grid;grid-template-columns:1fr 1fr;gap:0 10px}
  .rt .h{font-size:9.6px;font-weight:700;letter-spacing:.05em;color:var(--muted);text-transform:uppercase;padding-bottom:3px;border-bottom:1px solid var(--line);display:flex;gap:5px;align-items:center}
  .rt .r,.rt .a{font-size:11px;padding:5px 0;border-bottom:1px solid #f0ede7}
  .rt .r b{display:block;font-size:11.3px}
  .rt .a::before{content:"→ ";color:var(--b5);font-weight:700}
  .sev{font:800 8.8px/1 system-ui;letter-spacing:.04em;padding:2px 4px;border-radius:3px;color:#fff;vertical-align:1px}
  .sev.sc{background:#7f1d1d} .sev.sh{background:#b45309} .sev.sm{background:#64748b}

  footer{margin-top:12px;color:var(--muted);font-size:10.4px;position:relative;z-index:1}

  @page{size:A3 landscape;margin:7mm}
  @media print{
    html,body{background:#fff}
    .viewport{height:auto!important;overflow:visible}
    .stage{transform:scale(.9)!important}
    .card,.centre{box-shadow:none}
    *{-webkit-print-color-adjust:exact;print-color-adjust:exact}
  }
</style>
</head>
<body>
<div class="viewport" id="vp">
<div class="stage" id="stage">
  <svg id="wires"></svg>

  <header>
    <div>
      <h1>RouteLogic Velocity · Strategic discovery map</h1>
      <div class="sub">Evidence: user research UXR-01 to UXR-12 · bug reports BUG-2031 to BUG-2090 · feature usage data (share of coordinators / drivers / managers using each feature) · 1 Dec 2026</div>
    </div>
    <div class="legend">
      <span class="src">UXR-02</span> source in data
      <span class="asm">ASSUMPTION</span> not from the data
      <span class="tz">tension</span> strategic tension
      <span class="src" style="background:var(--goldbg);color:var(--gold)">★</span> my bet
    </div>
  </header>

  <div class="grid">
    <!-- LEFT -->
    <div class="col">
      <section class="card" id="b1" style="--c:var(--b1)">
        <h2><span class="num">1</span>Core jobs to be done, by role</h2>
        <p class="note">“When I… I want to… so I can…”, written from the research quotes.</p>
        <div class="jobs">
          <div class="job"><b>Dispatcher</b><p>Re-plan routes mid-shift and know drivers have seen the change, from one board I can trust.</p><span class="src">UXR-02</span><span class="src">UXR-09</span></div>
          <div class="job"><b>Driver</b><p>Start the route and mark stops delivered in one tap, one-handed, with or without signal.</p><span class="src">UXR-01</span><span class="src">UXR-06</span><span class="src">UXR-11</span><span class="src">UXR-12</span></div>
          <div class="job"><b>New driver</b><p>Be productive on day one and find “report failed delivery” without asking anyone.</p><span class="src">UXR-08</span><span class="src">BUG-2090</span></div>
          <div class="job"><b>Warehouse lead</b><p>Know proof of delivery landed the first time, so drivers stop retaking photos.</p><span class="src">UXR-07</span><span class="src">BUG-2061</span></div>
          <div class="job"><b>Ops manager</b><p>Give frontline staff the 5% they use, without the other 95% in the way.</p><span class="src">UXR-04</span></div>
          <div class="job"><b>Enterprise buyer</b><p>Get admin reporting that justifies the purchase, plus daily adoption that justifies renewal.</p><span class="src">UXR-10</span> <span class="asm">ASSUMPTION</span> <span style="font-size:10px;color:var(--muted)">buyer = the regional manager in UXR-10</span></div>
        </div>
      </section>

      <section class="card" id="b2" style="--c:var(--b2)">
        <h2><span class="num">2</span>Friction in today’s behaviour</h2>
        <p class="note">Pain → what people do instead → source. Every workaround moves work off-platform, where the buyer can’t see it.</p>
        <div class="fr">
          <div class="h">Pain</div><div class="h">Workaround</div><div class="h" style="text-align:right">Source</div>

          <div class="p">Route changes reach the driver 8–15 min late, with no push alert</div>
          <div class="w">WhatsApp group kept as “the real system”</div>
          <div class="s"><span class="src">UXR-02</span><span class="src">BUG-2044</span></div>

          <div class="p">Board shows stops “in progress” 20–60 min after delivery</div>
          <div class="w">Check drivers’ texts against the board by hand</div>
          <div class="s"><span class="src">UXR-09</span><span class="src">BUG-2072</span></div>

          <div class="p">“Mark delivered” = 3 taps across 3 screens</div>
          <div class="w">Text the dispatcher instead</div>
          <div class="s"><span class="src">UXR-01</span><span class="src">BUG-2055</span></div>

          <div class="p">App crashes mid-route above ~40 stops (Android 12/13) and loses the route</div>
          <div class="w">Call the office to read stops aloud; 5 of 7 drivers carry a paper manifest</div>
          <div class="s"><span class="src">UXR-03</span><span class="src">UXR-12</span><span class="src">BUG-2031</span></div>

          <div class="p">Offline mode shows a blank stop list</div>
          <div class="w">Screenshot the route every morning</div>
          <div class="s"><span class="src">UXR-06</span><span class="src">BUG-2050</span></div>

          <div class="p">Proof-of-delivery photos fail silently (~35% on weak signal)</div>
          <div class="w">Retake the photo up to three times</div>
          <div class="s"><span class="src">UXR-07</span><span class="src">BUG-2061</span></div>

          <div class="p">Optimizer ignores closures, loading docks, one-way streets</div>
          <div class="w">Override the route manually every day</div>
          <div class="s"><span class="src">UXR-05</span><span class="src">BUG-2068</span></div>

          <div class="p">Start Route / Mark Delivered buried 2–3 levels deep</div>
          <div class="w">Hunt through menus <span style="color:var(--muted)">(no workaround recorded)</span></div>
          <div class="s"><span class="src">UXR-11</span><span class="src">BUG-2079</span></div>

          <div class="p">Can’t onboard in a day; tutorial can’t be reopened</div>
          <div class="w">None recorded; still can’t find “report failed delivery”</div>
          <div class="s"><span class="src">UXR-08</span><span class="src">BUG-2090</span></div>

          <div class="p">GPS drifts up to 200 m, so “arrived” fires at the wrong stop</div>
          <div class="w">None recorded</div>
          <div class="s"><span class="src">BUG-2085</span></div>

          <div class="p bet">★ Compliance checklist takes 14.6 min; only 48% of coordinators get past it; CSAT 2.2</div>
          <div class="w bet">Step skipped or finished later <span class="asm">ASSUMPTION</span></div>
          <div class="s bet"><span class="src">USAGE</span></div>
        </div>
      </section>
    </div>

    <!-- MIDDLE -->
    <div class="col">
      <section class="card" id="b4" style="--c:var(--b4)">
        <h2><span class="num">4</span>Feature ideas · impact vs effort</h2>
        <p class="note">Impact comes from bug severity, research and usage. <span class="asm">ASSUMPTION</span> All effort ratings: there are no engineering estimates in the data.</p>
        <div class="matrix">
          <div class="axis-y">IMPACT ↑</div>
          <div class="q qw"><h3>Quick wins</h3><ul>
            <li>One-tap “Mark delivered” <span class="src">BUG-2055</span></li>
            <li>Push alert on route change <span class="src">BUG-2044</span></li>
            <li>Pin Start Route to the home screen <span class="src">BUG-2079</span></li>
            <li>Photo retry queue + “uploaded ✓” <span class="src">BUG-2061</span></li>
          </ul></div>
          <div class="q bb"><h3>Big bets</h3><ul>
            <li class="mybet">★ Compliance logging in ~3 min</li>
            <li>Real-time driver ↔ board sync <span class="src">BUG-2044</span><span class="src">BUG-2072</span></li>
            <li>Offline-first stop list + crash fix <span class="src">BUG-2050</span><span class="src">BUG-2031</span></li>
            <li>Role-based lean views <span class="src">UXR-04</span></li>
          </ul></div>
          <div class="q fi"><h3>Fill-ins</h3><ul>
            <li>Reopenable tutorial + help for failed delivery <span class="src">BUG-2090</span></li>
            <li>Tighter GPS arrival radius <span class="src">BUG-2085</span></li>
            <li>Saved local route overrides <span class="src">BUG-2068</span></li>
          </ul></div>
          <div class="q mp"><h3>Money pits</h3><ul>
            <li>Improving AI Predictive ETAs (9–23% use)</li>
            <li>Any new frontline feature before core speed <span class="src">UXR-12</span></li>
            <li>Rebuilding Financial Reporting for coordinators (8% use)</li>
          </ul></div>
          <div></div><div class="axis-x" style="grid-column:2/4">EFFORT →</div>
        </div>
      </section>

      <section class="centre" id="centre">
        <div class="k">Product</div>
        <div class="t">RouteLogic Velocity</div>
        <div class="betbox">
          <div class="lab">★ My bet</div>
          <div class="hl">Faster compliance logging</div>
          <div class="stats">
            <div class="stat"><div class="n">14.6 min</div><div class="d">to log today, against a 3-min benchmark</div></div>
            <div class="stat"><div class="n">48%</div><div class="d">of coordinators get past the step</div></div>
            <div class="stat"><div class="n">2.2</div><div class="d">CSAT out of 5, against 4.1 for the dispatch board</div></div>
          </div>
          <div class="gauge">
            Benchmark (green) as a share of today’s time: 3 ÷ 14.6 ≈ 21%
            <div class="gtrack"><em></em><i></i></div>
            Used by 77% of coordinators, 64% of drivers and 18% of managers, so it is core work, not an edge case.
          </div>
        </div>
      </section>

      <section class="card tens" id="tens">
        <h2><span class="num" style="background:var(--pink)">!</span>Strategic tensions</h2>
        <p class="note">Trade-offs to decide on purpose. Each one is also tagged in pink where it shows up on the map.</p>
        <div class="ten"><b>Buyer vs user</b><p>Financial Reporting is used by 86% of managers but 3% of drivers. Buyers chose RouteLogic for reporting (UXR-10), while frontline adoption is what puts renewal at risk.</p></div>
        <div class="ten"><b>Hide vs remove</b><p>Hiding keeps buyer value but leaves the bloat in the code; removing is what drivers ask for (“nothing gets removed”, UXR-11). Whether any contract depends on AI ETAs <span class="asm">ASSUMPTION</span> is unknown.</p></div>
        <div class="ten"><b>Stability vs simplicity</b><p>Crashes, offline gaps and sync lag (BUG-2031/2044/2050) compete with UI simplification for the same team. Changing the UI while the app is unstable may hurt trust further <span class="asm">ASSUMPTION</span>.</p></div>
        <div class="ten"><b>Fast compliance vs correct compliance</b><p>Cutting 14.6 min to 3 min could drop checks needed for audits or regulation <span class="asm">ASSUMPTION</span>. The data doesn’t say which fields are legally required.</p></div>
        <div class="ten"><b>My bet vs the research</b><p>None of UXR-01–12 or the bugs mentions compliance. The research’s top pains are sync, taps and crashes. The case for the bet rests on usage data alone.</p></div>
        <div class="ten"><b>Cut AI ETAs vs a board people can trust</b><p>ETAs are legacy noise by usage (9–23%), but dispatchers’ core job is a trustworthy view of arrivals (UXR-09).</p></div>
      </section>
    </div>

    <!-- RIGHT -->
    <div class="col">
      <section class="card" id="b3" style="--c:var(--b3)">
        <h2><span class="num">3</span>Feature audit from usage data</h2>
        <p class="note">Bars show the share of each role using the feature: coordinators / drivers / managers.</p>

        <div class="tier"><div class="lab" style="color:#047857">● Essential</div>
          <div class="feat"><div class="top"><b>Live Dispatch Board</b></div>
            <div class="bars"><span>Coordinators</span><div class="bar"><i style="width:91%"></i></div><span class="v">91%</span><span>Drivers</span><div class="bar"><i style="width:88%"></i></div><span class="v">88%</span><span>Managers</span><div class="bar"><i style="width:34%"></i></div><span class="v">34%</span></div>
            <div class="why">Most-used feature, yet its status lags 20–60 min (BUG-2072).</div></div>
          <div class="feat"><div class="top"><b>Route Optimizer</b></div>
            <div class="bars"><span>Coordinators</span><div class="bar"><i style="width:85%"></i></div><span class="v">85%</span><span>Drivers</span><div class="bar"><i style="width:72%"></i></div><span class="v">72%</span><span>Managers</span><div class="bar"><i style="width:28%"></i></div><span class="v">28%</span></div>
            <div class="why">The competitor’s strength; drivers override it daily (BUG-2068).</div></div>
        </div>

        <div class="tier"><div class="lab" style="color:#b45309">● Essential but too slow</div>
          <div class="feat betf"><div class="top"><b>★ Compliance Checklist</b><span class="src" style="background:#fff">CSAT 2.2</span></div>
            <div class="bars"><span>Coordinators</span><div class="bar"><i style="width:77%"></i></div><span class="v">77%</span><span>Drivers</span><div class="bar"><i style="width:64%"></i></div><span class="v">64%</span><span>Managers</span><div class="bar"><i style="width:18%"></i></div><span class="v">18%</span></div>
            <div class="why"><span class="tz">fast vs correct</span></div></div>
        </div>

        <div class="tier"><div class="lab" style="color:#6d28d9">● Keep but hide</div>
          <div class="feat"><div class="top"><b>Financial Reporting</b></div>
            <div class="bars"><span>Coordinators</span><div class="bar"><i style="width:8%"></i></div><span class="v">8%</span><span>Drivers</span><div class="bar"><i style="width:3%"></i></div><span class="v">3%</span><span>Managers</span><div class="bar"><i style="width:86%"></i></div><span class="v">86%</span></div>
            <div class="why"><span class="tz">buyer vs user</span><span class="tz">hide vs remove</span></div></div>
        </div>

        <div class="tier"><div class="lab" style="color:#0f766e">● Keep but simplify for coordinators</div>
          <div class="feat"><div class="top"><b>Shift Scheduling</b></div>
            <div class="bars"><span>Coordinators</span><div class="bar"><i style="width:42%"></i></div><span class="v">42%</span><span>Drivers</span><div class="bar"><i style="width:15%"></i></div><span class="v">15%</span><span>Managers</span><div class="bar"><i style="width:79%"></i></div><span class="v">79%</span></div>
            <div class="why">A manager tool; coordinators need a light version. <span class="tz">stability vs simplicity</span></div></div>
        </div>

        <div class="tier"><div class="lab" style="color:#64748b">● Legacy-noise candidate</div>
          <div class="feat"><div class="top"><b>AI Predictive ETAs</b></div>
            <div class="bars"><span>Coordinators</span><div class="bar"><i style="width:23%"></i></div><span class="v">23%</span><span>Drivers</span><div class="bar"><i style="width:11%"></i></div><span class="v">11%</span><span>Managers</span><div class="bar"><i style="width:9%"></i></div><span class="v">9%</span></div>
            <div class="why">Low use by every role. <span class="tz">hide vs remove</span></div></div>
        </div>
      </section>

      <section class="card" id="b5" style="--c:var(--b5)">
        <h2><span class="num">5</span>Retention risks and responses</h2>
        <p class="note">Risks come from the data. Responses are proposals, so the whole right-hand column is an assumption.</p>
        <div class="rt">
          <div class="h">Risk</div><div class="h">Response <span class="asm">ASSUMPTION</span></div>

          <div class="r"><b><span class="sev sc">CRIT</span> Renewal at risk</b>Driver experience is dragging adoption down <span class="src">UXR-10</span></div>
          <div class="a">Fix critical bugs first; show adoption numbers to the buyer before the renewal talk</div>

          <div class="r"><b><span class="sev sh">HIGH</span> Leaner competitor on trial</b>Frontline uses 5% and can’t find it <span class="src">UXR-04</span></div>
          <div class="a">Role-based lean views: dispatch board, route and compliance up front, the rest hidden</div>

          <div class="r"><b><span class="sev sh">HIGH</span> Work moving off-platform</b>WhatsApp, texts, calls, screenshots, paper <span class="src">UXR-01</span><span class="src">02</span><span class="src">06</span><span class="src">12</span></div>
          <div class="a">Make in-app updates faster than a text; activity outside the app is invisible value</div>

          <div class="r"><b><span class="sev sh">HIGH</span> ★ Compliance drop-off</b>Only 48% of coordinators get past the checklist <span class="src">USAGE</span></div>
          <div class="a">The bet: get logging close to 3 min while keeping the required fields</div>

          <div class="r"><b><span class="sev sh">HIGH</span> Trust erosion</b>Crashes and blank offline routes <span class="src">BUG-2031</span><span class="src">BUG-2050</span></div>
          <div class="a">Stability sprint before any visible redesign <span class="tz">stability vs simplicity</span></div>

          <div class="r"><b><span class="sev sm">MED</span> Feature bloat</b>“Every update adds a button” <span class="src">UXR-11</span></div>
          <div class="a">Hide/retire rule: under 15% use across all roles → hide, then review <span class="tz">hide vs remove</span></div>
        </div>
      </section>
    </div>
  </div>

  <footer>
    Usage percentages, the 14.6-min logging time, the 3-min benchmark, the 48% pass-through and CSAT 2.2 come from the feature usage data. Pains, workarounds and quotes come from UXR-01–12 and BUG-2031–2090. Anything tagged <span class="asm">ASSUMPTION</span> is a judgement call to test, not a finding.
  </footer>
</div>
</div>

<script>
(function(){
  var stage=document.getElementById('stage'), vp=document.getElementById('vp'), svg=document.getElementById('wires');
  function off(el){var x=0,y=0;while(el&&el!==stage){x+=el.offsetLeft;y+=el.offsetTop;el=el.offsetParent;}return{x:x,y:y};}
  function box(id){var e=document.getElementById(id),o=off(e);return{l:o.x,t:o.y,r:o.x+e.offsetWidth,b:o.y+e.offsetHeight,cx:o.x+e.offsetWidth/2,cy:o.y+e.offsetHeight/2};}
  function draw(){
    svg.setAttribute('viewBox','0 0 '+stage.offsetWidth+' '+stage.offsetHeight);
    var c=box('centre'), css=getComputedStyle(document.documentElement), p=[];
    function col(v){return css.getPropertyValue(v).trim();}
    function curveH(x1,y1,x2,y2,clr){var m=(x1+x2)/2;p.push('<path d="M'+x1+','+y1+' C'+m+','+y1+' '+m+','+y2+' '+x2+','+y2+'" stroke="'+clr+'" stroke-width="3" fill="none" stroke-linecap="round" opacity=".55"/>');}
    function curveV(x1,y1,x2,y2,clr){var m=(y1+y2)/2;p.push('<path d="M'+x1+','+y1+' C'+x1+','+m+' '+x2+','+m+' '+x2+','+y2+'" stroke="'+clr+'" stroke-width="3" fill="none" stroke-linecap="round" opacity=".55"/>');}
    var b1=box('b1'),b2=box('b2'),b3=box('b3'),b4=box('b4'),b5=box('b5'),t=box('tens');
    curveH(c.l,c.cy-30,b1.r,b1.cy,col('--b1'));
    curveH(c.l,c.cy+30,b2.r,Math.min(b2.cy,b2.t+160),col('--b2'));
    curveH(c.r,c.cy-30,b3.r-b3.r+b3.l,b3.cy,col('--b3'));
    curveH(c.r,c.cy+30,b5.l,b5.cy,col('--b5'));
    curveV(c.cx,c.t,b4.cx,b4.b,col('--b4'));
    curveV(c.cx,c.b,t.cx,t.t,col('--pink'));
    svg.innerHTML=p.join('');
  }
  function fit(){
    var s=Math.min(1,(window.innerWidth)/stage.offsetWidth);
    stage.style.transform='scale('+s+')';
    vp.style.height=(stage.offsetHeight*s)+'px';
  }
  function all(){draw();fit();}
  window.addEventListener('resize',fit);
  window.addEventListener('load',all);
  all();
})();
</script>
</body>
</html>
ap (1).html…]()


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
