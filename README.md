# Tycho orrery

A 3D brass orrery of Tycho Brahe's geo-heliocentric system (1588), in one HTML file with Three.js.

**Live page:** https://jtompuri.github.io/tycho-orrery/

See also the [brass orrery](https://jtompuri.github.io/brass-orrery/), a classic heliocentric orrery made the same way.

All the orreries, including two newer versions built with more tools and several rounds of feedback, are collected at [jtompuri.github.io/orreries](https://jtompuri.github.io/orreries/).

The Earth sits still at the centre. A carrier arm turns the Sun around the Earth once a year, and the planets circle the Sun on arms driven through gear trains on the carrier. Glowing trails show each planet's path as seen from Earth, including its backward loops.

## Controls

- Drag to orbit the view, scroll or pinch to zoom.
- Play/pause, reverse, speed and trail length are in the brass panel.
- Drag the crank knob to turn the mechanism by hand.
- Click a planet to highlight its whole gear chain and path. Click the Sun for the carrier. Click empty space to clear.

## How it was made

The page was written by Inkling 2 Mini, a local language model, from the written specification in [SPEC.md](SPEC.md), using the Pi coding agent. Small fixes were then made by hand with Claude:

- the gear trains no longer start dimmed when nothing is selected,
- dimmed parts render cleanly when a planet is selected (no missing gear faces, no flicker),
- trackpad pinch zoom is faster.

Three.js r160 is loaded from jsDelivr, so the page needs an internet connection.
