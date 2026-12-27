# 🪴 Houseplant Steroid

**Water, light and repotting for happy plants.**

Built for houseplant keepers and indoor gardeners: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Plant shelf** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Houseplant Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Water per watering: Pot volume (L) = 2, Share of volume (%) = 15 → **300.00 ml**
- Watering interval: Soil moisture days = 4, Drying factor = 1.2 → **4.80 days**
- Light hours needed: Target DLI = 12, PPFD = 150 → **22.22 hours**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/houseplant-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Plant shelf board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Water per watering** (ml)
- **Watering interval** (days)
- **Light hours needed** (hours)
- **Fertiliser dose** (ml)
- **Soil mix total** (L)
- **Perlite share** (L)
- **Repotting size up** (cm)
- **Humidity deficit** (%)
- **Grow light cost** (€/month)
- **Propagation success** (cuttings)
- **Plant budget per plant** (€)
- **Leaf growth rate** (leaves/month)

## Honest limits

- Planning estimates only: conditions, bodies and gear vary — check local rules, weather and safety guidance, and stop if anything hurts or feels unsafe.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
