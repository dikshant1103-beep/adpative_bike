# AMMES — Adaptive Multi-Family Motorcycle Ergonomics System

A concept study for one motorcycle that reconfigures itself across all eight
major riding families — sport, naked, ADV, touring, cruiser, sport-touring,
off-road, commuter — by moving the three contact points that define a bike's
ergonomic triangle: seat, handlebar and footpegs.

**This is a design study, not a built machine.** Nothing here has been
fabricated. What it contains is the engineering case: the geometry, the
actuator architecture, the safety analysis, the part-level CAD plan, a costed
build sequence, and an honest account of why it might not be worth doing.

| | |
|---|---|
| Riding families | 8 |
| Actuators | 7 |
| Transform time | < 4 s |
| Peak power draw | 195 W |
| Added mass | +13.8 kg |

That last number is the problem, and the study says so rather than hiding it.

## The two documents

Both are self-contained HTML — no build step, no dependencies. Open either
file directly in a browser.

**[`designer.html`](designer.html) — interactive designer and engineering spec**

- Live ergonomics designer: adjust the triangle and watch the geometry respond
- Frame geometry equations behind the transformations
- The 7-actuator architecture, actuator by actuator
- Safety interlocks and risk register — including a real-time interlock status
  panel, with a stricter speed limit on the rake actuator than the others
- Prototype roadmap in phases

**[`index.html`](index.html) — concept dossier**

- Market analysis: global motorcycle segment forecast, India two-wheeler
  market, addressable market, adaptive-tech premium
- Ergonomic triangle comparison across all eight families
- SolidWorks part plan: parametric baseline frame, eccentric bearing head
  tube, worm-gear motor mount, ballscrew handlebar actuator, 3-axis footpeg
  assembly, scissor-lift seat actuator, ECU box and CAN bus routing, top-level
  assembly with clearance sweep
- FEA plan — static and fatigue
- Costed build: ~₹22,300 for 13 custom parts, ~₹28,400 actuators and motors
- SWOT, stated plainly: strong IP novelty on one side, +13.8 kg and a complex
  7-actuator/ECU system on the other

## Why one repo

These were built a day apart in March 2026 and lived in two separate
repositories, one of them misspelled. They aren't drafts of each other — they
share almost no markup and cover different ground. The designer is the
engineering half; the dossier is the commercial and manufacturing half. Read
together they're a complete concept submission, so they now sit together.

## Status

Concept only. The next real step would be the static mock-up in the roadmap:
actuators on a modified donor frame, no engine, validating the eight mode
positions against the target triangle within ±5 mm.
