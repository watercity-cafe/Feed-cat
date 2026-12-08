# Feed-cat

A lightweight, single-file interactive cat-feeding web toy designed for mobile touchscreens and desktop browsers. Drag treats onto the cat or tap to feed, pet the cat's head, and discover hidden reactions as fullness changes.

## Features

- **Touch & Click Feeding:** Drag food items (`🥣` Kibble, `🍗` Freeze-Dried Chicken, `🥢` Creamy Treat, `🐟` Dried Fish) directly onto the cat or tap to feed.
- **Dynamic Fullness States:** Visual expressions and dialogue shift across hunger levels—from teary-eyed and hungry (`0–20`) to happy purring (`61–99`), stuffed pancake mode (`100`), and annoyed swatting if overfed repeatedly.
- **Zero External Assets:** Built with inline SVG artwork and Web Audio API synthesized sound effects (chewing, meowing, and swatting) with a mute toggle.
- **Hidden Easter Eggs:**
  - **Overfeeding Reaction:** Continuing to feed past full capacity triggers playful pushback.
  - **Gift Certificate:** Every 8th feeding unlocks a random "cat gift" certificate modal.
  - **Night Mode:** Automatically switches to a cozy night theme with a sleeping cap between `23:00` and `05:00`.

## Quick Start

1. Download or clone `index.html`.
2. Open `index.html` directly in any mobile or desktop browser—no build step or server required.
3. Host for free via **GitHub Pages** by enabling Pages on the `main` branch in repository settings.

## Tech Stack

- HTML5, CSS3, Vanilla JavaScript
- Inline SVG & Web Audio API
