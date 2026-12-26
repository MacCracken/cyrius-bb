# cyrius-bb

> *Break-breaker* — 2.5D brick-breaker in Cyrius. 50-year homage to *Breakout* (Atari, 1976).
> A **LIGHT\*OCEAN\*STUDIOS** production.

---

## What this is

`cyrius-bb` (*break-breaker*) is a 2.5D brick-breaker game reimplemented from observation, in Cyrius. 50-year anniversary homage to [*Breakout*](https://en.wikipedia.org/wiki/Breakout_(video_game)) — Atari, 1976 — the seminal title in the genre.

Same shape as [cyrius-doom](https://github.com/MacCracken/cyrius-doom), [cyrius-nba-jam](https://github.com/MacCracken/cyrius-nba-jam), [encom-hits](https://github.com/MacCracken/encom-hits), and [cyrius-braid](https://github.com/MacCracken/cyrius-braid) — retro-game-port-in-Cyrius, proving the Cyrius game stack carries accessible arcade titles. Deliberately the simplest technical bet in the retro-port series: no time-rewind buffer, no novel engineering gate. Ship in a week.

## What this isn't

- **Not a direct port of Atari Breakout.** Original source + assets aren't public; this is structural fidelity to the documented mechanics, not byte-equivalence.
- **Not using Atari-era assets.** All art, sound, and level design original per ADR 0002. No ripping, no "inspired-by" substitutes pretending to be the original.
- **Not a raycaster pseudo-3D.** The "2.5D" here means orthogonal 2D with depth layering (parallax background, slight brick-destruction perspective) — not a full 3D engine. Scope kept deliberately modest.

## Dependencies

**The Cyrius toolchain and nothing to fetch.** Per [ADR 0003](docs/adr/0003-self-rolled-primitives.md), cyrius-bb tools its own primitives (fixed-point math, collision, game loop, framebuffer, input, sound synthesis) rather than depending on the heavier game stack, following the proven cyrius-doom pattern. An Atari-scope brick-breaker doesn't need an ECS engine or a rigid-body physics crate.

Three first-party libraries are used where rolling our own would be wrong:

| Crate | Purpose | How it gets here |
|-------|---------|------------------|
| [sankoch](https://github.com/MacCracken/sankoch) | High-score file compression (zlib) | Toolchain snapshot, `[deps].stdlib` |
| [sigil](https://github.com/MacCracken/sigil) | High-score integrity hash (HMAC-SHA256) | Toolchain snapshot, `[deps].stdlib` |
| [vani](https://github.com/MacCracken/vani) | ALSA playback, by direct ioctl | One committed file, [`vendor/`](vendor/README.md) |

Deferred to later, more in-depth projects (not this one): [mabda](https://github.com/MacCracken/mabda) (GPU), [kiran](https://github.com/MacCracken/kiran) (engine), [impetus](https://github.com/MacCracken/impetus) (physics).

No C. No FFI. Cyrius stdlib end to end.

## Build

```sh
cyrius deps
cyrius build src/main.cyr build/cyrius-bb
cyrius test tests/cyrius-bb.tcyr        # 404 assertions, headless
./build/cyrius-bb 90                    # headless smoke: step 90 ticks, dump a PPM, print score
./build/cyrius-bb                       # interactive (Linux text console)
```

## Status

**Milestones M0–M6 have shipped; v1.0 waits on a full playtest on a real Linux console.** The game has five original levels, a title menu, pause, square-wave sound effects with a mute key, a depth-layered renderer and a tamper-evident high-score table. It draws to `/dev/fb0`, so it plays on a Linux text console, not in a desktop terminal window. `a` / `d` or the arrows move, `p` pauses, `m` mutes and `q` quits. The simulation is deterministic and runs headless.

Current version, sizes and what is still unverified: [`docs/development/state.md`](docs/development/state.md). What comes next: [`docs/development/roadmap.md`](docs/development/roadmap.md).

## License

GPL-3.0-only.

---

*Part of [AGNOS](https://github.com/MacCracken/agnosticos). See also: [cyrius-doom](https://github.com/MacCracken/cyrius-doom), [cyrius-nba-jam](https://github.com/MacCracken/cyrius-nba-jam), [cyrius-braid](https://github.com/MacCracken/cyrius-braid), [encom-hits](https://github.com/MacCracken/encom-hits).*
