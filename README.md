# Universe Idle

A pixel-art idle game about building reality from nothing.

You start in the void with an empty grid. Click the nothing to pull quarks out of it, then build machines that turn each tier into the next:

quarks → protons + electrons → atoms → dust → rocks → stars → planets → star systems → galaxies → clusters → universes

Make one universe and you can **zoom out**: your universe shrinks to a single pixel of something larger, reality resets, and every machine runs ×3 faster per layer. The layers get stranger the further out you go.

Open `index.html` in a browser. No build step, no dependencies.

## How to play

- **Click an empty square** (with nothing selected) to make quarks by hand.
- **Pick a machine** on the right, then click or drag on empty squares to build it. Right-click or **Remove** takes one back for half price.
- **Click a machine** to pause or resume it. Machines eat fresh output first and only nibble your stockpile (5% a second), so pausing a consumer lets you save up.
- **Neighbours matter:** +20% speed for each identical neighbour, +50% when next to a machine that makes one of its inputs.
- A blinking red light means a machine is starving. Build more of whatever feeds it.
- **Upgrades** double a machine's speed. **Inflate space** grows the grid.
- Flickering pixels are **anomalies**. Click one for a speed burst or a windfall.

The screen starts black and white; each tier you discover adds its colour. The game saves in your browser and simulates up to 8 hours while you're away.
