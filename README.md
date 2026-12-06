# Universe Idle

A pixel-art idle game about building a cosmos, in the spirit of grid builders like Reactor Idle, Factory Idle and City Idle.

Open `index.html` in a browser. No build step, no dependencies.

## How to play

- **Stars** make energy and heat, then burn out. Stars next to each other *resonate*: each neighbouring star adds +40% energy but +60% heat.
- **Heat** flows into neighbouring nebulae. With none next door it goes into open space. If cosmic heat overflows, every star goes supernova.
- **Condense** stored energy into **matter**, the currency for building and upgrades. Accretion Forges do it automatically.
- **Planets** beside stars grow life, which makes **knowledge** for research. Yellow stars are the most habitable.
- **Filaments** spread heat between nebulae. **Pulsars** vent heat out of their neighbours and then out of open space.
- **Big Crunch**: once a universe has made 1B matter, collapse it for dark matter (+5% energy and knowledge each, forever) and unlock Black Holes.

Controls: click or drag to build, right-click or **Remove** to take tiles back, `Space` to condense, `R` to radiate heat, `Esc` to deselect.

The game saves to your browser every 10 seconds and simulates up to 4 hours of offline progress.
