# Mandarin Fish Open World · 鳜鱼江湖

[![make.fun bounty](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/lihengma8-ai/mandarin-fish-game/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/lihengma8-ai/mandarin-fish-game/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

An open-world fishing game in a single HTML file. Row your boat across a
large lake, explore 12 fishing spots, and hunt for the prized mandarin fish
（鳜鱼） — the king of the lake.

Built for the make.fun "Make the best open world game" bounty by LiHeng
（天中豫鳜人） and his AI team.

## How to play

Open `index.html` in any modern browser — it works offline via `file://`,
no build step, no external assets. Or serve the folder with any static
server, e.g. `python3 -m http.server`.

- **Move**: WASD / arrow keys to row the boat (touch devices get a virtual
  joystick automatically)
- **Cast**: press Space (or the on-screen cast button) when near a glowing
  fishing spot
- **Bite**: wait for the ❗ prompt and sound, then press Space to strike
- **Reel in**: stop the moving needle inside the green zone — mandarin fish
  have a narrower zone and a faster needle

## The world

- 3200×2200 open lake with camera follow, 26 islands, reeds, rocks, lotus
  leaves, distant mountains, sparkling water and birds
- **12 fishing spots** in 6 types: reed beds, rocky shallows (mandarin fish
  lair), deep pools, bridge piers, lotus bays and old ferry docks — each
  with its own species odds, a minimap and distance hints
- **8 fish species** to collect in the fish dex: white stripe, crucian
  carp, yellow catfish, carp, snakehead, catfish, topmouth culter and the
  mandarin fish (200 points; a 3.6 kg+ "Mandarin King" scores triple)
- **Day–night cycle** (240 s per day) with dawn/noon/dusk/night lighting and
  a boat lantern at night
- **Dynamic weather**: sunny / cloudy / rain — rain raises mandarin fish
  odds
- Sound effects synthesized with WebAudio (cast, splash, bite, reel, catch
  arpeggio, escape) — no audio files

Core loop is playable within 60 seconds: row to a spot, cast, strike,
reel, catch.

## Files

- `index.html` — the playable build: single self-contained file
  (inline CSS/JS, zero external assets, ~27 KB)
- `main.ts` — main game-logic source (same logic as embedded in
  `index.html`, kept as the canonical source entry point)
- `makefun-run.json` — build record metadata
- `LICENSE` — MIT

## License

MIT — see `LICENSE`.
