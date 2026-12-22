# clockmakers-last-night

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/sunnerzon/clockmakers-last-night/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/sunnerzon/clockmakers-last-night/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

**The Clockmaker's Last Night** — a point-and-click escape room across a
candlelit workshop and Mara's observatory alcove, built for make.fun's
“Make the best escape room game” bounty.

Old Elias Thorne locked his workshop every night for fifty years — and tonight
you are locked *inside* it. Dawn is coming, and his way out hides behind
**four chained locks**:

1. **The keypad drawer** — the desk lamp has a second, ultraviolet mode, and
   the star chart above the desk is not as plain as it looks.
2. **The grandfather clock & the safe** — a brass key, a missing gear, the
   one minute Elias never forgot, and a safe whose dials want his dearest dates.
3. **Mara's music box** — the clock's chord releases the observatory alcove,
   where a letter preserves a five-note lullaby and five porcelain bells
   guard the projector's star lens.
4. **The star projector** — a humming crystal and lens together, three
   star-rings to align, and a projected sky that writes the door code itself.

Everything is one self-contained `game/index.html`: hand-drawn animated SVG
rooms (turning gears, a swinging pendulum, candlelight, a telescope under a
glass dome, drifting dust, a sleeping cat), synthesized WebAudio sound
(ambient tick-tock, music-box bells, mechanisms — no audio files), tiered
hints, an inventory, a timer with an S/A/B/C/D escape rating, and autosave.
Zero external requests; it plays fully offline in any modern browser. Click
objects to examine and use them — every clue you need is in the rooms.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or simply open `game/index.html` in a browser. The entrypoint the grader runs
is `main.ts` (Node 22), which copies `game/` and `screenshots/` to the output
and writes `dossier.json` with the vendored make.fun library in
`vendor/makefun-game.ts`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>
