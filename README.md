# BioSort — Biomedical Waste Training Simulator

An interactive, browser-based training game that walks through the full biomedical waste
pipeline — **Source → Segregation → Treatment → Disposal** — as four playable levels.

Built as a portfolio project by [Dhakshatha M K](https://github.com/DhakshathaMylsamy),
based on coursework in Biomedical Waste Management.

## Play it

Open `index.html` in any browser, or visit the live GitHub Pages link (add it here once deployed):

```
https://dhakshathamylsamy.github.io/BioSort-v3/
```

## What it covers

| Level | Skill tested |
|---|---|
| 01 · Source | Which hospital area generates a given waste item (OT, ward, lab, pharmacy) |
| 02 · Segregation | Colour-coded bin sorting (yellow / red / white / blue) per BMW Rules 2016 (amended 2019) |
| 03 · Treatment | Matching each category to its treatment process (incineration, autoclaving, shredding, disinfection) |
| 04 · Disposal | Final disposal route for treated waste (ash disposal, CBWTF transport, secure landfill, recycler handoff) |

## Features

- Drag-and-drop **or** tap-to-select interaction (mobile and desktop friendly)
- **Gesture control (v3)** — point at one of the 4 on-screen targets and hold for ~1s to place the current item, tracked via a live webcam using MediaPipe Hand Landmarker (runs entirely client-side, no server)
- **Voice control (v3)** — say a target's name out loud to place the current item, via the browser's Web Speech API
- Timed rounds with a live countdown per item
- **Three difficulty tiers** — Easy (clear-cut items, more time, more lives), Medium, and Hard (trickier edge cases, less time, fewer lives) — each with its own scoring rate
- **Spaced repetition** — items you get wrong are requeued later in the same round
- **Reference chart** — auto-shown intro before each level, reopenable anytime (score cost scales with difficulty)
- **Review screen** — end-of-level breakdown of exactly what you missed, why, and what you chose instead
- **Streak bonus** — every 3 correct answers in a row earns extra points
- **Badge system** — Perfect Run, Speed Sorter, Hard Mode Hero, and Full Cycle badges, tracked across the session
- Session dashboard tracking completion and best accuracy per level
- Expanded 20-item waste bank with deeper "why" reasoning tied to the underlying property (material, contamination, puncture risk) rather than just the category name

### A note on gesture/voice mode

This needs a real device with a webcam/microphone to test and tune — dwell time (currently ~0.9s), the 4-zone
mapping, and voice keyword matching are first-pass values and will likely need adjusting once you try it on
your own hardware and lighting. Both modes are additive: the original drag/tap controls still work exactly
as before, gesture and voice are opt-in via the 🖐 and 🎙 buttons in the level HUD.

## Tech

Single-file vanilla HTML/CSS/JS — no build step, no dependencies beyond Google Fonts.
Easy to fork, extend, or drop straight into GitHub Pages.

## Roadmap

- Persistent progress (currently session-only)
- Pre/post accuracy comparison across replays
- Additional item banks and harder difficulty tiers

## References

- [CPCB — Bio-Medical Waste Rules, 2016 overview](https://cpcb.nic.in/bio-medical-waste/)
- [Full text of the BMW Rules, 2016 (as amended)](https://clip.cpcb.gov.in/index.php/rule/bio-medical-waste-management-rules-2016/)
- [WHO fact sheet — Health-care waste](https://www.who.int/news-room/fact-sheets/detail/health-care-waste)
- [WHO handbook — Safe Management of Wastes from Health-care Activities](https://www.who.int/publications/b/31319)

## License

MIT — feel free to fork and adapt for your own coursework or training use.
