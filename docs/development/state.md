# cyrius-bb — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures (durable); this file is **state** (volatile).

## Version

**0.9.3** — toolchain `6.7.18 → 6.7.24`, vani-core `1.2.10 → 1.3.2`, and the release binary falls from 1,165,272 to **165,168 B**. No gameplay, picture, sound or save-format change. On aarch64 the framebuffer blit now seeks (it wrote every row wherever the last one ended). 404 assertions green; lint + fmt clean. (Prior: 0.9.2 — code audit sweep and repair ([report](../audit/2026-11-08-audit.md)): no CRITICAL or HIGH findings, 3 MEDIUM + 12 LOW, all fixed; brick side hits flip `vx` (**a gameplay change: a bot's clears ran about a third longer; playtest pending**); 0.9.1 — toolchain `6.7.9 → 6.7.18` (sankoch 2.8.9, sigil 3.13.15, bayan 1.11.1); 0.9.0 — toolchain `6.6.20 → 6.7.9` + vani-core `1.2.9 → 1.2.10`; 0.8.4 — the sound fix (below) + toolchain `6.6.6 → 6.6.20` + vani-core `1.2.5 → 1.2.9`; 0.8.3 — toolchain `6.6.2 → 6.6.6` + vani-core `0.9.9 → 1.2.5`; 0.8.2 — toolchain `6.3.5 → 6.6.2`; 0.8.1 — vani-core 0.9.6 → 0.9.9; 0.8.0 — audio moves to ALSA via vani, toolchain `6.2.2 → 6.3.5`; 0.7.2 — game-loop review; 0.7.1 — console-input fix; 0.7.0 — M6 polish; 0.6.0 — M5 scores; 0.5.0 — M4 audio; 0.4.0 — M3 depth; 0.3.0 — M2 levels; 0.2.0 — M1 loop; 0.1.0 — scaffold.)

**Sound actually plays** (fixed 2026-09-26, shipped in 0.8.4). A hardware probe showed the in-game audio had been silent since the 0.8.0 ALSA port: card 1's ALC897 refused the synth's 11025 Hz 8-bit mono with `-EINVAL`, and the return went unchecked. `src/audio.cyr` now renders 48 kHz S16_LE stereo. `src/sound.cyr` opens an explicit 32768-frame ring with silence-filled sw params, re-prepares on XRUN, and stays closed (silent) if the device refuses the format. The device path was verified with zeroed PCM on card 1, which was the ALC897's number then; **the listening test is still pending (Next item 1).** Detail in CHANGELOG `[0.8.4]`.

- **DCE binary**: **165,168 B** (x86_64, static, stripped), down from 1,165,272 B at 0.9.2. The move to 6.7.24 alone gives 586,032 B: `CYRIUS_DCE=1` now drops globals that no surviving code names. Calling sankoch's `zlib_*` directly gives the rest, since its `compress` / `decompress` dispatchers keep every codec alive. The save file's libraries are 82,000 B of it ([note 002](../architecture/002-save-deps-binary-size.md)). The plain build is 1,536,464 B (2,586,584 B at 0.9.2). The `large static data` advisory is gone. (For history: 1,156,752 B at 0.9.1, 1,019,000 B at 0.9.0, 999,864 B at 0.8.3, 832,152 B at 0.8.2 on 6.6.2, 1,366,808 B at 0.8.0 on 6.3.5; M1–M4 were ~100 KB of bare stdlib.)
- **Tests**: **404** assertions at 0.9.3 (+22: the framebuffer blit against a regular file, frame pacing, the save directory, the encoder's output cap); 382 at 0.9.2 (+129 from the audit, plus a real fuzz harness over the save and input decoders, in CI); 222 at 0.8.3, 253 from 0.8.4 (+31 for the audio fix: the 48 kHz S16 synth, plus the sound shell's retry policy and ring sizing), 0 failed. (222 was 199 — +23 for the 0.7.2 game-loop pass: rebound speed-conservation across the english range, the per-level speed curve, and the `input_hold_step` latch). Lint + fmt clean against 6.7.24. (The raw-tty *device* path + the *feel* of the latch/rebound are still device/playtest-only — the suite covers the pure cores.)
- **Deps**: stdlib + sankoch 2.10.2 + sigil 3.14.9, all from the 6.7.24 toolchain snapshot, with no git fetch. Both include what they need themselves, so `[deps].stdlib` no longer lists `thread_local`, `random`, `sys`, `ct` or `keccak`, and the entry points no longer include `lib/thread_local.cyr`. **bayan is gone**: sigil has not needed it since 3.14.0. `bench` is in the `[test]` scope. Plus the vendored **vani-core** 1.3.2 ALSA shim (`vendor/vani-core.cyr`, a committed single-file snapshot, not a git dep; 1.3.2 is what 6.7.24 folds as `lib/vani.cyr`). The build has no warnings. shravan stays deferred (ADR 0003; a `dist/` bundle exists at 2.12.7, but nothing here needs it).
- **Caveat**: the whole interactive flow (menu → play → pause → game-over → high-score entry) + `/dev/fb0` present (now resolution-probing) + audible ALSA (`/dev/snd`, via vani-core; the device path was hardware-probed on 2026-09-26, but nobody has listened yet) + the *feel* of depth/audio/speed are build/lint + headless-smoke + frame/WAV-dump-verified only (no console/framebuffer in dev/CI). Headless logic is gated by 404 assertions + the `<frames>` smoke; the save engine by an out-of-band disk round-trip. **First real-VT run (0.7.1) confirmed the framebuffer present works and fixed the blocking-input bug; a full end-to-end console playthrough remains the open pre-v1.0 gate.** Known remaining console gap: no `KDSETMODE`/`KD_GRAPHICS` VT switch, so `fbcon` text + cursor can fight the blit.

## Toolchain

- **Cyrius pin**: `6.7.24` (in `cyrius.cyml [package].cyrius`), bumped from `6.7.18` on 2026-12-24. `lib/` was re-vendored with `cyrius deps` from an empty folder (56 modules, byte-identical to the snapshot). New: `lib/alloc_scope.cyr`, `lib/sakshi.cyr` (sigil includes it) and `lib/bench.cyr`. Gone: `lib/bayan.cyr`, `lib/math.cyr` and `lib/unicode/`. 404 assertions green, lint + fmt clean. (History: `6.7.9 → 6.7.18` 2026-11-08; `6.6.20 → 6.7.9` 2026-11-08; `6.6.6 → 6.6.20` 2026-11-08, when `cyrius.lock` gained real entries and CI's `deps --verify` started running; `6.6.2 → 6.6.6` 2026-09-26, a mandatory re-vendor at the 6.6.5 boundary because the aarch64 syscall peer moved `SYS_UNLINKAT`; `6.3.5 → 6.6.2` 2026-09-11; `6.2.2 → 6.3.5` 2026-06-29; `6.0.1 → 6.2.2` 2026-06-13; `5.7.11 → 6.0.1` 2026-05-25.)

## Milestones

See [`roadmap.md`](roadmap.md). Immediate sequence:

- M0 — scaffold (✅ 2026-04-24)
- M1 — ball + paddle + bricks, collision, render loop, HUD, input (✅ 0.2.0, 2026-05-25)
- M2 — level system (5 levels, increasing speed / brick count) (✅ 0.3.0, 2026-05-26)
- M3 — 2.5D depth pass (parallax background, brick extrusion, debris + collapse) (✅ 0.4.0, 2026-05-26)
- M4 — audio pass (self-rolled square-wave SFX + mute; music deferred) (✅ 0.5.0, 2026-05-26; OSS sink → ALSA via vani-core at 0.8.0)
- M5 — high-score file (sankoch-compressed, sigil-HMAC-hashed, tamper-rejecting) (✅ 0.6.0, 2026-05-26)
- M6 — polish (menu, pause, framebuffer scaling, beveled art, accessibility) (✅ 0.7.0, 2026-05-26)
- v1.0 — end-to-end playable, polish complete ← next (after the console playtest gate; target 2026-06-13)

## Source

M6 complete — full game shell. Self-rolled on bare stdlib through M4 ([ADR 0003](../adr/0003-self-rolled-primitives.md)); M5 added the shared crates (sankoch + sigil); M6 is presentation polish over the existing systems.

Present (M1 loop + M2 levels + M3 depth + M4 audio + M5 scores + M6 polish — 404 assertions green):
- `src/main.cyr` — title menu (play / high scores / quit, `menu_loop`/`menu_move`) → `play_game` (real-time loop: tick → input → step → spawn-fx → SFX → render → fx → present, level advance, pause, mute) → high-score entry/table; headless `<frames>` smoke
- `src/fixed.cyr` — 16.16 fixed-point math (deterministic, integer-only)
- `src/geom.cyr` — AABB collision, axis-aligned reflection, paddle english + speed-conserving `paddle_rebound_vx/vy` (discrete angle zones, ADR 0001), `hit_is_side` (which face of a brick was struck)
- `src/ball.cyr` — ball entity + velocity integration
- `src/paddle.cyr` — paddle entity + bounded horizontal motion + `paddle_set_x`
- `src/bricks.cyr` — brick grid + destruction + scoring; per-cell *tier* (0=empty, 1..9), `bricks_from_cells`, `brick_tier`, `tier * value` scoring
- `src/world.cyr` — `world_step()` tick + `world_serve` + `world_set_bricks` (level swap) + `world_speed`/`world_set_speed` (per-level target, paddle bounce re-asserts |v|) + `world_last_hit`/`world_last_tier` (debris hook) + `world_events` (SFX hook)
- `src/level.cyr` — 5 original ASCII layouts, plain-text parser, auto-fit geometry, `level_speed` per-level target (5.0 → 7.0) + serve curve, `level_make_bricks` + `level_load` (advance, score/lives carry)
- `src/framebuf.cyr` — offscreen RGB surface + clipped `fb_fill_rect` + PPM dump (self-rolled)
- `src/render.cyr` — `render_world()` over a parallax `render_bg()`; tier-coloured (`tier_rgb`) beveled bricks (`draw_brick`), rounded highlighted ball (`draw_ball`), lit-edge paddle (`draw_paddle`)
- `src/fx.cyr` — particle pool: debris shards + brick-collapse on destroy (gravity, life-shrink/dim); `fx_step`/`fx_render`
- `src/audio.cyr` — square-wave SFX synthesis (`synth_tone`, 6 SFX pre-rendered into a ~255 KB heap cache) in the device's own format, **48 kHz S16_LE stereo** (L == R; 11025 Hz U8 mono until 0.8.4) + WAV dump + mute; the tested, device-free core
- `src/sound.cyr` — best-effort ALSA SFX sink via vani-core, to `/dev/snd/pcmC{card}D{device}p` (fixed at card 1 device 0, the `SoundDev` constants; not every machine has its analog output there). `sound_open` sets `audio_set_params_fmt` S16_LE on an explicit 1024 × 32 = 32768-frame ring with silence-filled sw params (`sound_set_sw_silence`), falls back to a kernel-chosen ring, and closes a device that refuses the format (silent). `sound_play` calls `audio_write` and re-prepares + retries on XRUN (`sound_write_recoverable`); `sound_close` drains and closes. It replaced the OSS `/dev/dsp` sink at 0.8.0. The ioctl path is device-only; the retry policy and ring sizing are unit-tested
- `src/save.cyr` — high-score table: insert/qualify/serialize + `hs_encode`/`hs_decode` (sankoch zlib + sigil HMAC-SHA256, tamper-rejecting) + `initials_apply` + atomic `hs_save`/`hs_save_in`/`hs_load` (`~/.cyrius-bb/scores.cyb`). Engine is buffer-pure + tested
- `src/hud.cyr` — score + lives overlay; 3×5 digit + A-Z font (`hud_draw_letter`/`hud_draw_char`/`hud_draw_text`)
- `src/input.cyr` — raw-tty input: one stateful decoder `input_feed` (arrows, reads split mid-sequence) behind `input_poll`, `input_nav` (menu) and `input_read_key` (initials); `bb_key_action` (a/d/arrows/space/q/m/p/Ctrl-C); `input_hold_dir` (decaying key-held latch so hold-to-move glides across key-repeat gaps; the opposite key drops it); `input_settle_step` (post-game screens wait for held keys to stop)
- `src/tick.cyr` — ~60 fps frame pacing
- `src/present.cyr` — best-effort `/dev/fb0` blit, probes geometry + integer-scales + centres, honours the pan offset, refuses a mode it can't draw (geometry helpers unit-tested, and the blit against a regular file; opening the device is on-console only)
- `programs/demo.cyr` — frame eyeball harness (`build/frame00..02.ppm`); `programs/audio_demo.cyr` — SFX ear harness (`build/sfx_*.wav`); `programs/scores_demo.cyr` — font + table eyeball harness

All milestones M0–M6 are in; v1.0 is the polish-complete + playtested release, not new systems.

## Assets

Scaffold — no assets shipped yet.

Planned per [ADR 0002](../adr/0002-original-assets-only.md):
- Original sprite set (paddle, ball, brick variants) — new pixel art
- Era-spirit palette landed in M3 (`tier_rgb` — original 9-tier cool→warm band, not Atari's row colours)
- Original square-wave SFX landed in M4 (`src/audio.cyr` — self-rolled, no shravan; see [note 001](../architecture/001-no-ffi-audio.md))
- 5 original level layouts landed in M2 (`src/level.cyr` — ASCII grids, ADR 0002); final art pass in M6

No Atari-era assets. No ROM extraction. No ML-generated derivatives of Atari art.

## Tests

- `tests/cyrius-bb.fcyr` — fuzz harness over `hs_decode` and the input decoder (fixed seed, 38,000 cases, runs in CI as `cyrius fuzz`).
- `tests/cyrius-bb.tcyr` — **404 assertions**, 0 failed (fixed-point, geometry, ball, paddle, bricks, `world_step` scenarios + collision events, framebuf, the blit against a regular file, frame pacing, render + beveled-art/parallax, fx particle pool, audio synth (48 kHz S16_LE values, byte order, L == R, amplitude bound, frame offsets, cue lengths) + mute, the sound shell's pure pieces (ring sizing vs the worst one-tick burst, XRUN-retry policy, no-device / muted no-op), hud digits + letters, input decode, serve, level parser/tier-scoring/speed-curve, clear→advance progression, high-score qualify/insert/serialize/encode-decode/tamper, the save file and its directory). Headless, and deterministic but for the frame-pacing check, which reads the clock. The suite includes `vendor/vani-core.cyr` + `src/sound.cyr` but never opens a device.
- Playtest gate — the full interactive flow (menu → play → pause → game-over → high-score entry) + `/dev/fb0` present (now resolution-probing — verify scale/centre on the real console) + audible ALSA (`/dev/snd`, via vani-core; device path hardware-probed 2026-09-26, listening pending) + the *feel* of depth/audio/speed (parallax rate, palette, debris spread, SFX rhythm, deferred camera shake) need a real Linux console + audio device. Build/lint + headless-smoke + frame/WAV-dump-verified only so far; logic gated by 404 assertions + the `<frames>` smoke, save engine by an out-of-band disk round-trip. `present.cyr`'s ioctl probe is the highest-risk untested path.

## Dependencies

Per [ADR 0003](../adr/0003-self-rolled-primitives.md):
- **Core stdlib**: syscalls, alloc, fmt, io, fs, str, string, vec, args, hashmap, process, thread, fnptr, chrono, tagged, assert
- **Self-rolled** (no dep): fixed-point math, collision, game loop, framebuffer render, input, audio synth — on bare stdlib. (Audio *playback* moved to the vendored vani-core ALSA shim at 0.8.0, replacing the OSS `/dev/dsp` sink; the synth stays self-rolled.)
- **Save / scoring** (WIRED at M5): sankoch (compression) + sigil (HMAC hash) + freelist (sigil's allocator, started by `main`). All are in `[deps].stdlib` and resolve from the 6.7.24 toolchain snapshot, with no git fetch. They are half of the 165,168 B DCE binary ([note 002](../architecture/002-save-deps-binary-size.md)).
- **Deferred** (later in-depth projects, not this one): kiran (engine), impetus (physics), mabda (GPU), soorat (windowing), shravan (audio — self-rolled instead, see [note 001](../architecture/001-no-ffi-audio.md)) — all commented out in `cyrius.cyml`, except soorat, which was never in it. impetus and soorat have Cyrius ports now (2.1.0 and 2.0.1); kiran is still Rust.

## Next

Start here next session (0.9.3 is the current cut — all milestones M0–M6 done):

1. **Console playtest** (THE pre-v1.0 gate — user-driven, planned for the morning after 0.7.0). On a real Linux console, run the whole flow: menu → play 5 levels → pause → lose all lives / clear all → high-score entry → table → back to menu. Verify `/dev/fb0` present scales + centres correctly at the console's resolution (the highest-risk untested code — `present.cyr` ioctl probe); audible ALSA via vani-core (card/device are the `SoundDev` constants in `src/sound.cyr`; [note 001](../architecture/001-no-ffi-audio.md)). Before judging audio, find the analog codec in `/proc/asound/pcm` and make `SND_CARD` / `SND_DEVICE` match it, then rebuild: they are 1 / 0, and on a machine where that is not an output the game runs silent without a message. At the 0.9.3 cut the dev box's ALC897 was card 2 device 0, so there the unchanged build is silent. Then log in on the seat and make sure the codec's mixer is up and nothing else holds the card (note 001's last three gotchas). Then listen for all six cues: paddle blip, brick chirp, wall thud, ball-lost blip, game-over sting, level-clear fanfare. Tune *feel*: brick side hits (new at 0.9.2; a bot's clears ran about a third longer, and the audit report says how to revert), ball speed curve, paddle english, parallax rate, palette, debris spread, SFX rhythm; decide camera shake (deferred from M3) + a voice mixer if SFX overlap badly. Capture issues → fix.
2. **v1.0 close** — once the playtest is clean: closeout pass (CLAUDE.md), final size note, CI matrix green, then cut v1.0 (target **2026-06-13**, comfortably ahead). Knife article outline at [agnosticos/docs/articles/_outlines.md](../../../../Repos/agnosticos/docs/articles/_outlines.md).
3. **Binary size — resolved (0.9.3).** 1,165,272 B at 0.9.2, 165,168 B now. The direct `zlib_*` calls measured at 0.8.3 are in, and cyrius and sigil have done the upstream part ([note 002](../architecture/002-save-deps-binary-size.md)).
4. **Repo hygiene** (optional, anytime) — untrack the vendored stdlib: `git rm -r --cached lib/` + add `lib/*.cyr` to `.gitignore` (per first-party standards). CI's Build job then needs a plain `cyrius deps` between its `--locked` and `--verify` steps: with no `lib/` in the checkout, `--locked` passes on `cyrius.lock` alone, but `--verify` fails on every file (tried 2026-12-24 on 6.7.24; with that step added it verifies 56 files and the lock does not change).
5. **Audio sample format — resolved (0.8.4).** Found at 0.8.3 as a sign mismatch: the synth wrote *unsigned* 8-bit, and vani's `bits = 8` programs **S8**. The hardware probe then found a bigger problem. The ALC897 refuses 8-bit outright (`-EINVAL`, unchecked), so the game was silent, and the proposed `SND_PCM_FORMAT_U8` one-liner would not have helped. The fix renders 48 kHz S16_LE stereo, recovers the stream after each cue's XRUN, and silence-fills the ring (CHANGELOG `[0.8.4]`). The listening test is part of item 1.
6. **vani: busy-card open — resolved (0.8.4).** vani 1.2.6 fixed it upstream, and the re-vendor to 1.2.9 picks it up: a card held by another client now gives the null handle at once, so the game runs silent instead of hanging before its menu ([note 001](../architecture/001-no-ffi-audio.md)). Verified by vani's own hardware run, not re-run here (no device access at the bump), so confirm it during item 1.
