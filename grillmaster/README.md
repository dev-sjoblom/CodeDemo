# 🔥 GrillMaster

A mobile-friendly grilling assistant. Pick what's on the grill and get:

- **Recommended grill times** — per side, or total for things you turn as they cook
- **Target internal temperatures** (°F / °C) so you know exactly when to pull it
- **A built-in flip timer** with audio + vibration alerts: it counts down Side 1, tells you to **flip**, then runs Side 2 and reminds you to check the temp

It's a single, self-contained `index.html` — no build step, no server, no dependencies, no tracking, no network requests. Open it in any browser (including your phone) and it just works.

## Try it

Open `index.html` in a browser. On a phone, save it to your home screen for one-tap access.

## Foods covered

Steak · Burger · Chicken breast · Chicken thigh · Pork chop · Salmon · Shrimp · Hot dog · Bratwurst · Corn · Grilled veggies · Portobello

Steak, burger and pork chop include doneness levels; each one maps to its own time and target temperature.

## Features

- **Light & dark themes** — follows your device, with a manual toggle (remembered between visits)
- **Two-phase timer** — automatic flip alert at the halfway point for anything you cook per side
- **Accessible** — keyboard-operable, `aria` labels, respects reduced-motion and safe-area insets
- **Warm, fire-driven design** built for one-handed use at the grill

## A note on food safety

The times are starting points — grills, cut thickness, and weather all change things. Always confirm doneness with an instant-read thermometer. Minimum safe internal temperatures follow [USDA guidance](https://www.fsis.usda.gov/food-safety/safe-food-handling-and-preparation/food-safety-basics/safe-temperature-chart).

## Roadmap ideas

- Custom timers and food entries
- Charcoal vs. gas time adjustments
- "Resting" timer after the cook
- Save favorite cuts
- Installable PWA with offline support

## License

MIT — see [LICENSE](LICENSE).
