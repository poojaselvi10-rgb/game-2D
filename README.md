# Volcanic Beam Quest

Volcanic Beam Quest is a lightweight 2D HTML5 Canvas puzzle adventure built with vanilla HTML, CSS, and JavaScript. It contains 23 playable phases across two master phases.

## Run

Open `index.html` directly in a modern browser, or serve the project folder with any static HTTP server.

## Controls

- **Click / mouse:** activate generators, interact with mechanisms, select polarity blocks, and drag blocks.
- **Arrow keys:** adjust the Level 1 beam.
- **`[ / ]`:** narrow or widen the Level 1 beam opening.
- **I / K:** adjust the upper advanced lane.
- **J / L:** adjust the lower advanced lane.
- **W / A / S / D:** move the advanced-level player.
- **`{ / }`:** narrow or widen advanced lane openings.
- **Space:** activate the primary action or the selected generator.
- **Esc:** pause or resume.
- **R:** restart the current phase.
- **Phase selector:** replay unlocked phases.

## Master Phase 1: Phases 1-13

Learn generator activation, parallel rays, beam steering, collimator control, beam narrowing, aperture alignment, basalt collision, cycling vents, timed puzzles, and introductory magnetic polarity.

1. Welcome Chamber
2. Beam Activation
3. Parallel Rays
4. Beam Movement
5. Collimator Basics
6. Beam Narrowing
7. Aperture Alignment
8. Precision Control
9. Basalt Obstacles
10. Vent Warning
11. Timed Alignment
12. Master Phase 1 Final Challenge
13. Advanced Volcanic Chamber

## Master Phase 2: Phases 14-23

Control independent upper and lower lanes, multiple polarity blocks, stable bridges, lava gaps, advanced vents, and two target apertures.

14. Split-Lane Particle Beams
15. Dual Particle Beam Activation
16. Magnetic Polarity Blocks
17. Opposite-Polarity Pairing
18. Stable Magnetic Bridge Formation
19. Volcanic Lava Tubes
20. Dual-Target Aperture Alignment
21. Advanced Cycling Basalt Vents
22. Dual-Target Time Attack
23. Final Volcanic Master Challenge

## Mechanics

- Particle beams use delta-time particle motion and reusable ray geometry.
- Collimators limit beam width and independently control advanced lane openings.
- Obstacles stop rays and display collision feedback.
- Polarity blocks use proximity pairing: blue `+` blocks connect only with red `-` blocks.
- Stable bridges require paired blocks to lock into bridge anchor positions.
- Lava gaps prevent player movement unless the corresponding bridge is stable.
- Vents use delta-time cycles with safe, warning, and active states.
- Two targets activate independently and require both lanes to complete advanced objectives.
- Paused and restarted challenges preserve previously unlocked save progress.

## Progress and Scoring

Completed phases unlock subsequent phases and remain replayable. Progress and score are stored in `localStorage` under `volcanicBeamQuestSave`. Precision alignment, remaining time, and completed objectives contribute to score and star ratings.

## Project Structure

- `index.html` — complete Canvas game, styles, state management, mechanics, and HUD
- `README.md` — controls and phase documentation

## Known Limitations

- The game is a single-screen HTML5 Canvas experience.
- Level 1 uses the legacy single-lane beam controls.
- Master Phase 2 advanced lane controls are keyboard/mouse assisted; it does not use an external game engine or assets.
