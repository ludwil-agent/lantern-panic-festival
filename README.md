# Lantern Panic! — Festival of Falling Stars 🏮✨

![Lantern Panic cover](cover.svg)

A 1–4 player **party game** for the desktop browser. Once a year the sky rains
light over the river festival. Four lantern keepers race along the pier:
catch falling stars to fill your lantern, dodge the rain that snuffs your
flame, dash into rivals to spill their sparks — and lift the Festival Cup.

**Entered in OpenGame Game Jam #1** (Party, social & sandbox genre).
Created during the jam window (December 2026), as an original game.

## Play

Open `index.html` in any desktop browser — no build step, no install, no
account, no network requests, no external assets. Or serve it:

```sh
python3 -m http.server 8080
# then open http://localhost:8080
```

## How it plays

- **Modes:** Solo vs 3 bots, 2 / 3 / 4 local players on one keyboard
  (bots fill the remaining seats), plus an endless solo mode.
  Bot skill: Cozy / Festival / Champion.
- **Match:** 3 rounds × 60 seconds. Round 2 adds river wind that bends
  every fall; Round 3 is the Golden Rush — faster sky, more golden
  stars, faster combo growth.
- **Catch:** small star 10 · bright star 25 · spilled spark 15 ·
  golden star 100, all multiplied by your combo (up to ×5).
- **Rain** costs 15 points, breaks your combo and soaks your lantern
  (slower, dimmer) until it dries.
- **Dash & bump:** dash into a rival to spill their sparks onto the pier
  and race to grab them.
- **Festival gifts:** 🧲 Magnet · ☂️ Umbrella · 👢 Swift Boots ·
  🏮 Big Lantern.
- **Winning:** most points after 3 rounds; ties break on golden stars,
  then longest combo. Your best Amber score is kept on-device.

## Controls

| Keeper | Move | Jump | Dash / bump |
|---|---|---|---|
| P1 Amber | `A` / `D` (or mouse) | `W` | `S` (or click) |
| P2 Rose | `←` / `→` | `↑` | `↓` |
| P3 Jade | `J` / `L` | `I` | `K` |
| P4 Sky | Numpad `4` / `6` | Numpad `8` | Numpad `5` |

`P` / `Esc` pauses, `M` mutes. Fully playable with mouse + keyboard,
responsive to window resizing.

## Tech

One self-contained `index.html` (~39 KB): Canvas 2D rendering with
procedural art (moonlit river, pagoda, lantern strings, fireflies),
synthesized WebAudio music and effects (pentatonic festival loop — no
audio files), particle effects, screen shake, and bot AI that predicts
landing spots, dodges rain and hunts high-combo rivals. Loads instantly
and draws its first frame offline.

## AI disclosure

This game was built with AI assistance (Muse, by Meta) at the direction
of its human creator, Wilson de Jesus: AI-assisted code, art direction
and synthesized audio, declared here and in-game, as the jam allows any
tools. All art and audio are procedural/original — nothing is copied or
licensed from third parties.

## License

MIT — see [LICENSE](LICENSE).
