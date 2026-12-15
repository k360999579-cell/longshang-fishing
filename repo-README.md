# Longshang Fishing 《陇上垂钓》

A complete, original, offline fishing game set on the loess riverbanks of Gansu, China — cave dwellings (窑洞), cliff-top villages, dead trees and reed marshes, in the world of the 《陇上纪实》 documentary series.

## Play
Open `game/index.html` in any desktop or mobile browser. Single file, no build step, no network, no external assets — every scene is drawn in canvas code and every sound is synthesized with WebAudio.

## The game
Three sessions, 8 casts each, scored by total catch weight:
1. **Morning Riverbank** — mist over the Yellow River
2. **Afternoon Reed Marsh** — deep in the reed flowers
3. **Dusk Reservoir** — sunset gold and fireflies

Core loop, three skill systems:
- **Casting** — the rod angle sweeps on its own; hold to lock the angle and charge power (the meter oscillates), release to cast, with a dotted landing prediction. Longer casts raise the odds of big fish.
- **Bite reading** — the float gives tentative false taps; a hard sink with "!" is the real bite. Strike inside the window: too early scares the fish, too late loses it.
- **Tension fighting** — hold to reel, release to bleed tension. The fish periodically surges and leaps clear of the water; you must give line then, or the tension maxes out and the line snaps.

Seven catches, from a worn straw shoe to the Golden-Scale Carp King, each with its own weight and rarity. After three sessions you earn a title, from Riverbank Novice to Longshang Fishing King.

Controls: mouse / touch hold-and-release, Space works too; R restarts, M mutes. Mobile portrait layout with no horizontal scrolling.

## Screenshots
`screenshots/shot1–3.png` — title screen, tension fight, catch settlement. All real renders captured by driving the game in headless Chrome.
