# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.9.3] — 2026-12-24

**Toolchain `6.7.18 → 6.7.24`, vani-core `1.2.10 → 1.3.2`, and a release binary
86% smaller: 1,165,272 → 165,168 B.** No gameplay, picture, sound or save-format
change on x86_64: every demo picture and sound file, the headless runs and the
high-score file are byte-identical to 0.9.2's. One repair, for aarch64 builds.

### Fixed
- **On aarch64 the picture would have been drawn in the wrong place.** The
  framebuffer blit moved to each row with a raw x86 `lseek` number, and that
  number is `getxattr` on aarch64. The call failed unseen, so every row landed
  where the last one ended. `src/present.cyr` now calls `sys_lseek`. Found by
  building for aarch64 and reading the compiler's warnings; the project releases
  x86_64 binaries only, so no published binary had it.

### Changed
- **Cyrius pin `6.7.18` → `6.7.24`** (`cyrius.cyml [package].cyrius`). `lib/`
  re-vendored with `cyrius deps` from an empty folder: 56 modules, each
  byte-identical to the 6.7.24 snapshot (62 before). The folded crates move with
  it: **sankoch 2.8.9 → 2.10.2**, **sigil 3.13.15 → 3.14.9**.
- **bayan is no longer a dependency.** sigil has its own 256-bit arithmetic since
  3.14.0. `lib/bayan.cyr`, `lib/math.cyr` and `lib/unicode/` are gone.
  `[deps].stdlib` also drops `thread_local`, `random`, `sys`, `ct` and `keccak`,
  which sigil and sankoch include for themselves, and the entry points drop their
  own include of `lib/thread_local.cyr`.
- **`bench` is now declared**, in a new `[test]` scope, and so is vendored and
  locked with the rest. Only `tests/cyrius-bb.bcyr` includes it. The manifest did
  not name it before, and `lib/` did not hold it.
- **vani-core `1.2.10` → `1.3.2`** (`vendor/vani-core.cyr`, copied from the tag;
  the release 6.7.24 folds as `lib/vani.cyr`). The functions the game uses keep
  their signatures and the ALSA ioctl numbers are the same.
- **The save code calls sankoch's `zlib_compress` / `zlib_decompress` directly**,
  not the `compress` / `decompress` dispatchers, which name every codec and so
  kept all of them in the binary. The bytes written are the same.
- **DCE binary: 1,165,272 → 165,168 B (-85.8%).** The toolchain and library move
  gives 586,032 B, because `CYRIUS_DCE=1` now drops globals that no surviving code
  names. The direct zlib calls give the rest. Plain build: 2,586,584 →
  1,536,464 B. The `large static data` advisory is gone, and the build prints no
  warnings. [Note 002](docs/architecture/002-save-deps-binary-size.md) is
  rewritten with the new measurements.
- Raw system call numbers in `src/` give way to the stdlib's names (`sys_read`,
  `sys_ioctl`, `sys_nanosleep`, `xmkdir`), except for the exit line.
- **Tests: 382 → 404 assertions.** The blit is tested for the first time, against
  a regular file in place of the device. So are frame pacing, the save directory
  (`hs_save_in`) and the encoder's output cap.
- Docs that had fallen behind are brought up to date: README and SECURITY still
  described 0.1.0, note 001 said compressed music was not possible without FFI
  (shravan 2.12.7 decodes Opus, MP3 and FLAC), and the tooling log's open items
  were run again on 6.7.24.

### Known issues (older than this release, not changed here)
- **The sound card is fixed at card 1 device 0**, as it has been since 0.8.0. On a
  machine whose analog output has another number the game runs silent, without a
  message. The dev box is one now: its ALC897 is card 2.
  [Note 001](docs/architecture/001-no-ffi-audio.md) says how to find the number
  and which two constants to change before a rebuild, and the console playtest
  steps in `state.md` now begin the sound check with it.

### Verified
- `cyrius test tests/cyrius-bb.tcyr`: **404 / 404**, also under `--bounds`,
  `CYRIUS_POISON=1` and aarch64 (qemu). `cyrius lint` on `src/`, `fmt --check` and
  `deny` clean. `cyrius fuzz` clean, plain and `--poison`.
- `cyrius vet` is not clean: it finds nothing missing, reports one untrusted file,
  the vendored `vendor/vani-core.cyr`, and exits 1. It did the same at 0.9.2,
  whose notes below call it clean.
- Eight changes that undo or break the new and touched code each turn the suite
  red. With the old seek, the blit test fails 12 checks on aarch64.
- 1,500 random score tables encode to the same bytes as 0.9.2 writes, and each
  build loads the other's files.
- A full game (menu, play, game over, initials, save, table, quit) ran in a pty on
  x86_64 and, under qemu, on aarch64. Both exited 0 with the terminal restored and
  wrote the same `scores.cyb` as 0.9.2.
- **Not verified:** the picture on a real console, sound on hardware (nothing was
  played through the new vani-core), and feel. All stay with the console
  playtest.

## [0.9.2] — 2026-11-08

**Code audit sweep and repair.** All first-party code read twice, by independent
readers, and every suspect reproduced before it was changed: no CRITICAL or HIGH
findings, 3 MEDIUM and 12 LOW, all fixed. The full report is
[`docs/audit/2026-11-08-audit.md`](docs/audit/2026-11-08-audit.md). One repair
changes how the game plays (see **Feel**) and needs the console playtest.

### Fixed
- **Arrow keys could quit the game.** An escape sequence split across reads was
  taken for a lone Esc. Eleven queued arrows (33 bytes against a 32-byte read)
  did it, as did application-mode arrows, and from the menu it exited the
  program. One decoder, `input_feed`, now keeps its position between reads and
  serves gameplay, the menu and the initials prompt. A lone Esc registers one
  poll later.
- **Held keys spoiled the post-game screens.** A movement key still held at game
  over typed `DDD` into the initials and dismissed the score table at once, and
  arrows typed letters at the prompt. Those screens now ignore input until it has
  been quiet for 30 frames (`INPUT_SETTLE_FRAMES`), and the prompt reads decoded
  keys (`initials_apply`).
- **A failed save destroyed the high scores.** `hs_save` truncated before writing:
  under `ulimit -f 0` a valid file became 0 bytes. It now writes atomically
  (`hs_save_to`, `file_write_atomic`), and the table shows `NOT SAVED` on failure.
- **Non-terminal stdin hung the game.** With stdin at EOF the menu spun forever,
  and on an idle pipe every read blocked. `input_init` now checks `TCGETS` /
  `TCSETS`, and the game prints a message and exits 1 before opening any device.
- **Ctrl-C did nothing.** `ISIG` is off, so it arrives as byte 3. It now quits.
- **Framebuffer geometry.** Blits ignored the console's pan offset and accepted
  any mode. A mode smaller than the surface produced refused `lseek`s and writes
  at stale offsets, and a non-32-bpp mode drew garbage. Offsets now include
  `xoffset` / `yoffset`, unusable modes are refused, and when there is no picture
  the game says so on stderr.
- `fb_get` is bounds-checked. `fb_write_ppm` truncates, so a shorter dump no
  longer keeps the old file's tail.
- **CI could not catch two things.** `cyrius lint` exits 0 on warnings, so the
  lint step now uses `--exit-with-count`. Emptying `cyrius.lock` passed because
  `cyrius deps` regenerated it, so the job now runs `cyrius deps --locked`.

### Feel
- **Brick side hits now flip `vx`, not `vy`** (`hit_is_side`, `brick_side_open`),
  closing the open roadmap item. Top and bottom hits are unchanged, and a ball
  under the seam of two bricks still bounces vertically. **Levels take longer to
  clear:** across 200 bot games, mean ticks went from 5,575 to 7,405 and the worst
  from 8,331 to 10,264, because a ball striking a side now bounces back instead of
  carrying on through the row. Every game still cleared and speed stayed constant.
  Needs the console playtest. To revert, take the `side == 1` branch out of
  `world_step`.
- **Reversing direction no longer stalls the paddle.** The old direction's latch
  cancelled the new one for up to 5 frames (`input_hold_dir`).

### Changed
- **`tests/cyrius-bb.fcyr` is a real fuzz harness** over `hs_decode` (garbage,
  mutated and truncated files, hostile plaintext behind a valid HMAC) and the
  input decoder (results must not depend on where reads split). It runs in CI as
  `cyrius fuzz`.
- **Tests: 253 → 382 assertions.** New groups cover the input decoder, settle and
  hold, initials, side hits, framebuffer geometry and the save file. Three old
  tests that could not fail or claimed too much now do their job (`fb_set` bounds,
  mute with a device open, the tunnelling invariant).
- Comments corrected where they contradicted the code: the tunnelling figure is
  `speed * 1.0`, not 0.94; `world`'s field count; stale toolchain and shravan
  notes. `input_read_byte` is replaced by `input_read_key`.
- **DCE binary: 1,156,752 B → 1,165,272 B (+8,520 B, +0.74%).** Plain build:
  2,578,064 → 2,586,584 B. The static-data advisory moved 153,096 → 153,232 B.

### Verified
- `cyrius test tests/cyrius-bb.tcyr`: **382 / 382**, also under `--bounds`,
  `CYRIUS_POISON=1` and aarch64 (qemu). `cyrius lint --strict` and `fmt --check`
  clean; `vet` and `deny` clean.
- `cyrius fuzz`: 8,000 save and 30,000 input cases, clean plain, `--poison` and
  `--bounds`.
- **33 / 33 mutations turn a check red** (31 suite, 2 fuzz). `file_write_atomic`
  is verified out of band: under a failing write the old file survives at 0.9.2
  and is lost at 0.9.1.
- **Real terminal path.** Ten pty scenarios replay the findings, each restoring
  termios. A full game (menu, play, pause, mute, game over, initials, save, table,
  quit) ran in a pty and exited 0 with the terminal restored.
- All 11 demo artifacts and `scores.cyb` are byte-identical to 0.9.1. Saves load
  in both directions, 6.6.6-era saves load, and tampered files are rejected.
  Headless smoke output matches; the frame after 600+ ticks differs as expected
  from the side-hit fix. Headless frames are identical across x86_64 and aarch64.
- **Not verified:** the framebuffer blit on a real console (the harnesses avoid
  `/dev/fb0` on purpose), audio on hardware (`-EACCES` on `pcmC1D0p`), and feel.
  All stay with the console playtest.

## [0.9.1] — 2026-11-08

**Dependency-currency release: toolchain `6.7.9 → 6.7.18`, with every library on
its latest tag.** No gameplay, render, audio-synth or save-format change, and no
edits under `src/`, `tests/` or `programs/`. The headless smoke, every demo
artifact and the high-score file are byte-identical to 0.9.0's. 253 assertions
green; lint + fmt clean. The binary grows 13.5%, nearly all of it bayan's.

### Changed
- **Cyrius pin `6.7.9` → `6.7.18`** (`cyrius.cyml [package].cyrius`). `lib/`
  re-vendored with `cyrius deps`. All 62 modules are byte-identical to the 6.7.18
  snapshot, and a resolve from an empty `lib/` gives the same file set and
  `cyrius.lock`. Eight are new: `lib/math.cyr` and the seven files under
  `lib/unicode/`, which bayan 1.11 requires. `[deps].stdlib` is unchanged. The
  snapshot's folded crates move with it: **sankoch 2.8.3 → 2.8.9**, **sigil
  3.13.11 → 3.13.15**, **bayan 1.5.13 → 1.11.1**. Each is also the latest tag
  upstream (checked against GitHub), so the bundled and latest versions are the
  same set.
- **vani-core stays at 1.2.10** (`vendor/vani-core.cyr`, unchanged). It is byte-
  identical to the latest vani tag, and 1.2.10 is the release 6.7.18 folds.
- **The 6.7.10–6.7.18 compiler changes need no source edits.** Their new
  refusals (generics, struct values, typed pointers) don't fire on this code.
- `cyrius.cyml`: the commented `[deps.sankoch]` / `[deps.sigil]` fallback tags
  now match the snapshot (2.8.9 / 3.13.15), and the commented `mabda`, `hisab`
  and `shravan` blocks name their latest tags (4.2.0 / 3.4.1 / 2.9.3). hisab and
  shravan now ship `dist/` bundles, so the notes saying they had none are
  corrected. All three stay commented out, per ADR 0003.
- **DCE binary: 1,019,000 B → 1,156,752 B (+137,752 B, +13.5%).** Staged builds
  on a scratch copy of the toolchain attribute it, applied in this order:
  - The 6.7.18 compiler alone: **−12,288 B**.
  - sankoch 2.8.9: **+67,040 B**.
  - sigil 3.13.15: **−264,872 B**. Its 262,144 B static crypto bank is gone,
    replaced by a lane pool.
  - **bayan 1.11.1: +348,296 B.** Only 22 of its 1,118 functions (the u256
    helpers) survive DCE, and `.rodata` grew 342,250 B, so the cost is static
    data that function-level DCE cannot drop, most likely the Unicode tables
    bayan 1.11 newly requires.
  - The rest of the stdlib: **−424 B**.

  Plain build: 2,186,360 → 2,578,064 B. The static-data advisory moved 394,464 →
  153,096 B.
- **The sigil frame-budget warning is gone**, with that static bank. The build's
  only warning is now the static-data advisory.

### Verified
- `cyrius test tests/cyrius-bb.tcyr`: **253 / 253**. `cyrius deps --verify`: 62
  verified, 0 failed. `cyrius lint src/*.cyr`: 0 warnings on all 18 files.
  `cyrius fmt --check`: clean.
- `programs/{demo,audio_demo,scores_demo}.cyr` and the bench / fuzz entry points
  build. All 11 artifacts the demos write are byte-identical to a 6.7.9 build of
  the same source, and so is the `<frames>` headless smoke (60 / 600 / 3000
  ticks: stdout and final-frame PPM).
- **Save-file compatibility, both directions.** 6.7.9 and 6.7.18 builds write
  byte-identical `scores.cyb` files and each loads the other's intact. A file
  written by a 6.6.6 build loads too, and a tampered file is still rejected
  (`-2`, HMAC mismatch).
- `CYRIUS_DCE=1`: 1,156,752 B, and a clean copy of the tree builds a
  byte-identical binary.
- The 6.7.18 release tarball is published, so CI's pin-read install step
  resolves.
- **Not checked on hardware.** The account that ran the bump still has no access
  to `pcmC1D0p` (`-EACCES`, with the seat ACL held by the login greeter). The
  console playtest and listening test remain open.

## [0.9.0] — 2026-11-08

**Dependency-currency release: toolchain `6.6.20 → 6.7.9`, vani-core re-vendored
`1.2.9 → 1.2.10`.** No gameplay, render, audio-synth or save-format change, and
no edits under `src/`, `tests/` or `programs/`. The headless smoke, every demo
artifact and the high-score file are byte-identical to 0.8.4's. 253 assertions
green; lint + fmt clean.

### Changed
- **Cyrius pin `6.6.20` → `6.7.9`** (`cyrius.cyml [package].cyrius`). `lib/`
  re-vendored with `cyrius deps`. All 54 modules are byte-identical to the 6.7.9
  snapshot, and a resolve from an empty `lib/` gives the same file set and
  `cyrius.lock`, so no stale leaves remain. `[deps].stdlib` is unchanged. The
  snapshot's folded crates move with it: **sankoch 2.8.1 → 2.8.3**, **sigil
  3.13.10 → 3.13.11**, **bayan 1.5.12 → 1.5.13**.
- **The 6.7.x language changes need no source edits here.** `dyn` is now
  reserved, a narrow `*T` dereference works at the element's width, a `: stack`
  pair can no longer be stored into one slot, forward calls are arity-checked,
  and a classic-`for` step must end at its `)`. The project has no `dyn`
  identifiers, narrow typed pointers, slices or `: stack` returns, and its
  forward calls and `for` steps compile unchanged.
- **Re-vendored `vani-core` 1.2.9 → 1.2.10** (`vendor/vani-core.cyr`, read from
  the vani `1.2.10` tag), the release 6.7.9 folds as `lib/vani.cyr`. The only
  code change in the core profile is `O_CLOEXEC` on the PCM open. No `audio_*`
  signature changed, and no call site did.
- `cyrius.cyml`: the commented `[deps.sankoch]` / `[deps.sigil]` fallback tags
  now match the snapshot (2.8.3 / 3.13.11).
- **DCE binary: 1,015,480 B → 1,019,000 B (+3,520 B, +0.35%)**. vani 1.2.10 is
  +0 B; the rest is the 6.7.9 compiler and stdlib/crate folds together, not
  split further. Plain build: 2,182,840 → 2,186,360 B. The static-data advisory
  moved 395,040 → 394,464 B.

### Known warnings (upstream sigil, harmless)
- `lib/sigil.cyr:28103: array local over the per-fn frame budget gets STATIC
  storage`: the same crypto-bank warning 0.8.4 listed, at a new line. There are
  no new warnings.

### Verified
- `cyrius test tests/cyrius-bb.tcyr`: **253 / 253**. `cyrius deps --verify`: 54
  verified, 0 failed. `cyrius lint src/*.cyr`: 0 warnings on all 18 files.
  `cyrius fmt --check`: clean.
- `programs/{demo,audio_demo,scores_demo}.cyr` and the bench / fuzz entry points
  build. All 11 artifacts the demos write are byte-identical to a 6.6.20 build
  of the same source, and so is the `<frames>` headless smoke (60 / 600 / 3000
  ticks: stdout and final-frame PPM).
- **Save-file compatibility, both directions.** 6.6.20 and 6.7.9 builds write
  byte-identical `scores.cyb` files and each loads the other's intact. A file
  written by a 6.6.6 build loads too, and a tampered file is still rejected
  (`-2`, HMAC mismatch).
- `CYRIUS_DCE=1`: 1,019,000 B, and a clean copy of the tree builds a
  byte-identical binary.
- The 6.7.9 release tarball is published, so CI's pin-read install step resolves.
- **Not done: the closeout pass's manual playthrough, and any hardware check.**
  The account that ran the bump still has no access to `pcmC1D0p` (`-EACCES`,
  with the seat ACL held by the login greeter), and there is no console in that
  session. The console playtest and listening test remain open.

## [0.8.4] — 2026-11-08

**The sound fix ships, and every dependency moves to the Cyrius 6.6.20 set.**
Toolchain `6.6.6 → 6.6.20`, vani-core `1.2.5 → 1.2.9`, with sankoch, sigil and
bayan following the snapshot. The bump changes no gameplay, render, synth or
save-format behaviour: the headless smoke, every demo artifact and the
high-score file are byte-identical to the same source on 6.6.6.

**Sound actually plays.** A hardware probe on the dev box (card 1, the ALC897
analog PCM) showed the in-game audio has been silent since the 0.8.0 ALSA port,
behind an unchecked return value. The fix renders in the device's own format,
keeps the stream recoverable between cues, and fails silent rather than broken.
It is cyrius-polyomino's audio fix, adapted to cyrius-bb's pre-rendered SFX
cache.

### Fixed
- **A format the device accepts.** `sound_open` asked the raw `hw:1,0` PCM for
  11025 Hz mono 8-bit, but the codec takes only S16_LE / S32_LE, exactly 2
  channels, at 44.1 kHz and up, and a raw hw PCM does no conversion.
  `HW_PARAMS` returned `-EINVAL`, and with its return unchecked every later
  write failed silently. `src/audio.cyr` now renders **48 kHz S16_LE
  interleaved stereo** (L == R), and `src/sound.cyr` programs it with vani's
  explicit-format `audio_set_params_fmt(…, SND_PCM_FORMAT_S16_LE, …)`. The
  square wave, sweeps and envelopes are unchanged, still integer-only and
  deterministic. Amplitudes scale ×256 (8-bit steps → S16), so every cue keeps
  its fraction of full scale. This also retires the sign bug `state.md` flagged
  at 0.8.3: the synth wrote *unsigned* 8-bit (silence = 128) while vani's
  `bits = 8` programs *signed* S8. The one-line `SND_PCM_FORMAT_U8` fix
  proposed there would not have helped, because this codec refuses 8-bit
  outright.
- **Every cue after the first.** The ring is fed only on events, so each cue
  ends with it running dry and the kernel stopping the stream (XRUN; the
  default `stop_threshold` is the buffer size). Every later write got `-EPIPE`
  until a PREPARE that nothing issued. `sound_play` now re-prepares and retries
  once on `-EPIPE` / `-ESTRPIPE`; the policy is the pure, tested
  `sound_write_recoverable`. On the hardware, every cue after the first takes
  that path.
- **No loop stalls on long cues.** Left to pick, the kernel gives this codec a
  1024-frame (21 ms) ring, so the blocking write of the 600 ms game-over sting
  would hold the ~60 fps loop for ~580 ms. The ring is now explicit: 32 periods
  × 1024 frames = 32768 frames (~683 ms; HD-Audio caps periods at 32). That is
  deeper than the worst one-tick burst, a wall hit plus the game-over sting at
  31,440 frames. Measured: `sound_play` returns in 5–155 µs, re-prepare
  included.
- **No stale-ring tails.** `sound_open` sets sw params with
  `silence_threshold = silence_size = buffer`, so the kernel keeps the ring
  past the queued audio zeroed. Without that, after each cue the DMA plays up
  to one period (21 ms) of whatever an earlier cue left in the ring before the
  underrun is noticed. vani's `audio_set_sw_params` pins both silence fields to
  0, so `sound_set_sw_silence` (polyomino's `audio_set_sw_silence`) issues the
  ioctl on vani's handle with vani-core's own `AlsaSwParamsLayout`. On agnos it
  is `#ifdef`'d to a no-op, as vani's own is, because the kernel owns the ring.
- **Fail silent, never unconfigured.** `sound_open` checks HW_PARAMS and
  PREPARE. A device that refuses the ring shape falls back to kernel-chosen
  period / buffer: sound plays, but long cues can stall the loop and there is
  no silence fill. A device that refuses the format, or the prepare, is closed
  and `snd_dev` stays 0, so no write reaches an unconfigured PCM.
- **A busy card no longer stalls start-up.** Through vani 1.2.5 the PCM was
  opened without `O_NONBLOCK`, so while another client held card 1, `sound_open`
  waited for the card before the menu (measured: 2.7 s while a second process
  held it for 3 s). vani 1.2.6 opens non-blocking and clears the flag before
  the first PREPARE, so a busy card gives the null handle at once and the game
  runs silent. Picked up by the re-vendor below; no cyrius-bb source changed.

### Changed
- **Cyrius pin `6.6.6` → `6.6.20`** (`cyrius.cyml [package].cyrius`). `lib/`
  re-vendored with `cyrius deps`; all 54 modules are byte-identical to the
  6.6.20 snapshot, including one new file, `lib/poison.cyr` (the allocator's
  debug-poison peer, now pulled in by `alloc` / `freelist`). The manifest's
  `[deps].stdlib` list is unchanged. The snapshot's folded crates move with it:
  **sankoch 2.8.0 → 2.8.1**, **sigil 3.12.18 → 3.13.10**, **bayan 1.5.6 → 1.5.12**.
- **Re-vendored `vani-core` 1.2.5 → 1.2.9** (`vendor/vani-core.cyr`, read from
  the vani `1.2.9` tag), the release 6.6.20 folds as `lib/vani.cyr`. Not vani
  1.2.10, which pins cyrius 6.7.x. Every `audio_*` signature `src/sound.cyr`
  calls is unchanged, as are the `AlsaSwParamsLayout` and
  `SNDRV_PCM_IOCTL_SW_PARAMS` names; the core profile only gains the private
  `_audio_open_pcm` and `_audio_ioctl`. No call site changed.
- **`cyrius.lock` is populated** (54 entries; it had been empty since the 6.0.1
  lockfile-writer regression), so CI's `cyrius deps --verify` step now runs
  instead of skipping.
- `cyrius.cyml`: the commented `[deps.sankoch]` / `[deps.sigil]` fallback tags
  now match the snapshot (2.8.1 / 3.13.10), and the `sys` note no longer
  predicts the `uname_release` warning (below).
- **DCE binary: 999,928 B → 1,015,480 B (+15,552 B, +1.6%)**, same source. vani
  1.2.9 is +16 B; the other +15,536 B is the 6.6.20 compiler and stdlib/crate
  folds together, not split further. Plain build: 2,073,080 → 2,182,840 B. The
  static-data advisory moved 394,112 → 395,040 B.
- **Frames, not bytes.** `ms_samples` → `ms_frames`. `synth_tone` offsets and
  lengths, `sfx_len` and `audio_write_wav`'s count are frames (4 bytes each),
  the unit vani's `audio_write` takes. `sound_play` passes the cached frame
  count to `audio_write` instead of a byte count to `audio_write_bytes`, and
  now returns the frames queued (0 when muted, with no device, or refused).
- **SFX cache 14.7 KB → 255 KB** (six heap buffers, 63,840 frames, built once
  by `audio_init`). It is heap-allocated as before, so no stack buffer grows;
  the largest new local is `sound_set_sw_silence`'s 136-byte sw-params struct.
- **Pitches land closer to their design values.** The synth counts each
  half-period in whole frames, which was coarse at 11025 Hz: the brick chirp
  topped out at 1378 Hz against a designed 1150 Hz, and the fanfare's C5
  measured 551 Hz against 523. At 48 kHz they measure 1171 Hz and 533 Hz.
  Durations, sweep shapes and envelopes are unchanged.
- **WAV dumps** (`audio_write_wav`, `programs/audio_demo.cyr`) are now 48 kHz
  16-bit stereo, byte for byte the PCM the game sends the device. The file is
  opened with `O_TRUNC`, so a shorter re-dump no longer leaves the old tail
  behind.
- `tests/cyrius-bb.tcyr` now includes `vendor/vani-core.cyr` + `src/sound.cyr`,
  so the device shell's pure pieces are tested. `vendor/README.md` lists the
  vani calls cyrius-bb makes, and
  `docs/architecture/001-no-ffi-audio.md` describes the format, the stream
  model and two console gotchas the probe surfaced (below).

### Known warnings (upstream sigil, harmless)
- `lib/sigil.cyr:28046: array local over the per-fn frame budget gets STATIC
  storage`: sigil's `var buf[262144]` crypto-bank init, the same warning 0.8.3
  listed at a different line. The `duplicate fn 'uname_release'` warning is
  gone, as sigil 3.13.x dropped its copy.

### Known issues (found while probing, not changed here)
- **A silent mixer is not a silent fix.** A raw hw PCM bypasses PipeWire's
  volume but not the codec's own amps. On the dev box, with only the login
  greeter on the seat (so PipeWire had not taken the card), the ALC897's DAC
  sat at −65 dB and both output pins were muted.

### Verified
- **Hardware probe** on card 1 (the ALC897), through the real `sound_open` /
  `sound_play` with the SFX cache zeroed, so nothing was audible:
  - The 0.8.3 call `audio_set_params(11025, 1, 8)` → `-22`;
    `(48000, 2, 16)` → `0`. Left to pick, the kernel chose period 32 / buffer
    1024.
  - `sound_open` negotiated (read back from `/proc/asound`) 48000 / S16_LE / 2,
    period 1024, buffer 32768, with start 1, stop 32768 and silence 32768 /
    32768.
  - All six cues queued in full, 800 ms apart. Each after the first started
    from the XRUN state and went through the re-prepare path in 139–155 µs.
  - Back-to-back bursts (wall + sting; wall + brick + fanfare) and ten brick
    cues one frame apart never blocked: each cue after a burst's first queued
    behind it in 5–9 µs. `sound_close` took 36 µs.
- **Listening test**: _pending the console playtest._
- `cyrius test tests/cyrius-bb.tcyr`: **253 / 253** (was 222). The audio group
  went from 15 to 34 assertions (48 kHz values, S16_LE byte order, L == R,
  amplitude bound, frame offsets, cue lengths). The new sound group adds 12:
  ring sizing against the worst one-tick bursts, the retry policy, and the
  no-device / muted no-op. Seven targeted mutations each fail the suite: an
  inverted R channel, unsigned samples, byte-swapped samples, 11025 Hz, a
  dropped `-ESTRPIPE` retry, a halved ring, and an ignored frame offset.
- Headless smoke (60 / 600 / 3000 ticks): output and final-frame PPM
  byte-identical to 0.8.3; audio is off the headless path.
- `cyrius lint src/*.cyr`: 0 warnings on all 18 files. `cyrius fmt --check`:
  clean across `src/`, `tests/` and `programs/`. `CYRIUS_DCE=1`: 999,864 →
  999,928 B (the sound fix alone, on 6.6.6).
- **After the 6.6.20 bump:**
  - `cyrius test tests/cyrius-bb.tcyr`: **253 / 253**. `cyrius deps --verify`:
    54 verified, 0 failed. Lint and `fmt --check` clean.
  - `programs/{demo,audio_demo,scores_demo}.cyr` and the bench / fuzz entry
    points build. All 11 artifacts the demos write are byte-identical to a
    6.6.6 build of the same source, and so is the `<frames>` headless smoke
    (60 / 600 / 3000 ticks: stdout and final-frame PPM).
  - **Save-file compatibility, both directions.** 6.6.6 and 6.6.20 builds write
    byte-identical `scores.cyb` files and each loads the other's intact. A
    tampered file is still rejected (`-2`, HMAC mismatch).
  - `CYRIUS_DCE=1`: 1,015,480 B, and a clean copy of the tree builds a
    byte-identical binary.
  - **Not re-checked on hardware.** The account that ran the bump has no access
    to `pcmC1D0p` (`-EACCES`, with the seat ACL held by the login greeter), so
    the busy-card fix rests on vani's own 1.2.6 hardware run. Listening test
    still pending.

## [0.8.3] — 2026-09-26

**Dependency-currency release: toolchain `6.6.2 → 6.6.6`, vani-core re-vendored
`0.9.9 → 1.2.5`.** No gameplay, render, audio-synth or save-format change. The
headless smoke, every demo artifact (frames, font and table renders, all six SFX
WAVs) and the high-score file are byte-identical to 0.8.2's. 222 assertions
green; lint + fmt clean.

### Changed
- **Cyrius pin `6.6.2` → `6.6.6`** (`cyrius.cyml [package].cyrius`). `lib/`
  re-vendored with `cyrius deps`, which 6.6.5 requires at the bump (its aarch64
  syscall peer moved `SYS_UNLINKAT` 35 → 263). All 53 modules are byte-identical
  to the 6.6.6 snapshot, including two new files: the platform peer
  `lib/alloc_cx.cyr` and `lib/sys.cyr` (below). The
  snapshot's folded crates move with it: **sankoch 2.7.14 → 2.8.0**, **sigil
  3.12.16 → 3.12.18**, **bayan 1.5.5 → 1.5.6**. These are the newest versions a
  toolchain ships. Upstream sigil 3.13.2 and bayan 1.5.7 arrive with the next
  snapshot refold, since the snapshot copy wins over a same-named git dep. Neither
  touches a path this game uses: sigil 3.13.x is ed25519/ECDSA/SHA-512
  hardening, and bayan 1.5.7 fixes its f64 parser.
- **`[deps].stdlib`: added `sys`.** sigil 3.12.18's `agnosys_uname` calls
  `lib/sys.cyr`'s `sys_uname` (3.12.16 used a raw syscall). Unlisted, the build
  warns `undefined function 'sys_uname'` and that call compiles to a trap. It is
  listed before `sigil`, as sigil's README requires.
- **Re-vendored `vani-core` 0.9.9 → 1.2.5** (`vendor/vani-core.cyr`, read from
  the vani `1.2.5` tag). The `audio_*` changes are additive only
  (`audio_set_params_fmt`, `audio_avail`, `audio_write_nb`). The six calls in
  `src/sound.cyr` keep their signatures, so no call site changed. vani 1.2.3's
  Result-pair break (`vani_result_unwrap`) is in the full profile only, not the
  `core` fold.
- `cyrius.cyml`: the commented `[deps.sankoch]` / `[deps.sigil]` fallback
  coordinates now match what the snapshot folds (2.8.0 / 3.12.18; they said
  2.1.0 / 2.9.3). `vendor/README.md`: the version line is refreshed (it still
  said 0.9.6), the `string` stdlib requirement is noted, and the refresh recipe
  now reads the file from the release tag instead of a working tree.
- **DCE binary: 832,152 B → 999,864 B (+167,712 B, +20.2%).** An A/B build
  attributes it:
  - The 6.6.6 compiler alone is **−8,112 B**: with the 6.6.2 stdlib held
    constant, it builds 824,040 B.
  - **sankoch 2.8.0 is +171,440 B.** Its new Brotli decoder, with the 122,784 B
    RFC 7932 static dictionary, is dispatched from the generic `decompress()`.
    `src/save.cyr` calls `decompress()` with `FORMAT_ZLIB`, so DCE must keep the
    decoder.
  - sigil and the rest of the stdlib: +4,320 B.
  - vani 1.2.5: +64 B. DCE drops its new, unused functions.

  The static-data advisory moved 383,568 → 394,048 B.

### Known warnings (upstream sigil, harmless)
- `duplicate fn 'uname_release'` (`lib/sigil.cyr:746` vs `lib/sys.cyr`). sigil
  3.12.18 still carries its own copy, identical in body and `UTS_*` values on
  every target. sigil 3.13.1 drops it, so the warning clears at the next
  toolchain refold. hoosh and majra carry the same warning at 6.6.6.
- `lib/sigil.cyr:25118: array local over the per-fn frame budget gets STATIC
  storage`. This is sigil's `var buf[262144]` crypto-bank init, stored exactly
  as before; 6.6.5 only promoted the compiler's `note:` to a `warning:`.

### Verified
- `CYRIUS_DCE=1 cyrius build`: clean, 999,864 B x86_64 ELF. It is reproducible:
  a clean copy of the tree builds a byte-identical binary. Plain build: 2,068,920 B.
- `cyrius test tests/cyrius-bb.tcyr`: **222 / 222** pass.
- `cyrius lint src/*.cyr`: 0 warnings on all 18 files. `cyrius fmt --check`:
  clean on all 18.
- `programs/{demo,audio_demo,scores_demo}.cyr` and the bench/fuzz entry points
  build. Every artifact they write is byte-identical to a 6.6.2 build, and so
  is the `<frames>` headless smoke (60 / 600 / 3000 ticks, including the final
  frame's PPM).
- **Save-file compatibility, both directions.** 0.8.2 and 0.8.3 write
  byte-identical `scores.cyb` files. Each version loads the other's file intact,
  and a tampered file is still rejected on 0.8.3 (`-2`, HMAC mismatch).
- The 6.6.6 release tarball is published, so CI's pin-read install step resolves.

## [0.8.2] - 2026-09-11

### Changed

- **Toolchain `6.3.5` → `6.6.2`.** No source change; the value form needed none.
  Build, tests, and any bench/fuzz/distlib target the repo ships re-verified at the new pin.


## [0.8.1] — 2026-07-04

### Changed

- **Re-vendored `vani-core` 0.9.6 → 0.9.9** (`vendor/vani-core.cyr`). Currency bump —
  0.9.9 adds the agnos `#ifdef` branches (compiled out on the host build) and is
  stdlib-folded (cyrius 6.4.3). No functional change on the host audio path.

## [0.8.0] — 2026-06-29

**Audio moves to ALSA via vani; toolchain bump to Cyrius 6.3.5.** The
square-wave SFX synthesis is unchanged, but playback now routes through vani's
`audio_*` core shim (vendored `vendor/vani-core.cyr`) — direct ALSA PCM ioctls
in pure Cyrius — instead of the legacy OSS `/dev/dsp` sink, which was silent on
modern ALSA-only systems. 222 assertions green; lint clean.

### Added
- **vani-core ALSA playback backend** (`vendor/vani-core.cyr`, vani 0.9.6
  `core` profile — the 22 `audio_*` symbols). `src/sound.cyr` now opens
  `/dev/snd/pcmC{card}D{device}p` via `audio_open_playback` / `audio_set_params`
  / `audio_prepare`, writes SFX with `audio_write_bytes`, and tears down with
  `audio_drain` / `audio_close`. Card/device default to 1/0 (editable
  `SoundDev` constants — vani's verified analog target); graceful silent-degrade
  preserved (no device → no-op). cyrius-bb is now a downstream vani consumer.

### Changed
- **Cyrius pin `6.2.2` → `6.3.5`.** Clears the build-time pin-drift warning and
  the `ERR_INVALID_INPUT` duplicate-symbol collision — 6.3.5's sigil namespaces
  its error enum to `SIGIL_ERR_*`, leaving sankoch the sole definer.
- **`[deps].stdlib`: added `random`** (6.3.x sigil's HMAC/nonce path calls
  `random_bytes`). `thread_local` and the `bench` harness are manual-include
  modules as of 6.3.x — `src/main.cyr` and the test/bench/fuzz entry points now
  `include "lib/thread_local.cyr"` explicitly (else 6.3.2's reachable-undefined-
  function check fatals on sigil's auto-prepended crypto-TLS path).
- **Bench harness modernized** to `lib/bench.cyr`'s `bench_new` / `bench_run` /
  `bench_report` API (the old runtime-injected `bench()` was removed at 6.3.x).

### Fixed
- **Audio is audible on modern desktops.** The vani ALSA sink plays on any box
  with a sound card; the prior OSS `/dev/dsp` path was silent on ALSA-only
  systems (no `/dev/dsp`). The no-FFI rule is satisfied — vani speaks ALSA in
  pure Cyrius (`docs/architecture/001-no-ffi-audio.md` updated).

### Verified
- `CYRIUS_DCE=1 cyrius build`: clean, 1,366,808 B x86_64 ELF (no pin-drift, no
  `ERR_INVALID_INPUT`, no undefined-function errors).
- `cyrius test tests/cyrius-bb.tcyr`: **222 / 222** pass.
- `cyrius bench` (noop) + fuzz build: clean under 6.3.5.
- `cyrius lint src/*.cyr`: clean. `cyrius fmt`: diff-clean across changed files.

## [0.7.2] — 2026-06-13

**Toolchain bump + game-loop review pass.** Pins Cyrius `6.0.1 → 6.2.2` and
acts on the two game-loop feel/physics issues the first console playtest (after
the 0.7.1 input fix) surfaced: a slowed-feeling paddle and an unconserved ball
speed. Both are now addressed in code with deterministic, unit-tested cores —
the exact *feel* numbers (latch length, rebound angles, per-level speeds) are
playtest knobs to tune on the console. 222 assertions green (was 199); lint clean.

### Fixed
- **Paddle hold-to-move no longer lurches** (game-loop bug #1). The loop moved
  the paddle only on frames a raw-tty key-*repeat* byte arrived (~half the
  frames once repeats start, after a ~250 ms initial stall), so a held key felt
  slow and steppy. Added a decaying key-held latch (`input_hold_step`,
  `PADDLE_HOLD_FRAMES`): a movement byte arms "held for N frames", refreshed by
  each repeat byte, so the paddle glides every frame across the repeat gaps.
  Pure + unit-tested; `N` is a playtest knob.
- **Ball speed is conserved across paddle bounces** (game-loop bug #2). The
  bounce set `vx = english × max` and only negated `vy`, so edge hits *added*
  total speed — the ball sped up unpredictably and level 1 ran too fast to
  clear. Replaced with a speed-conserving rebound (`paddle_rebound_vx/vy`):
  english picks a discrete angle *zone* (Breakout's segmented paddle, ADR 0001)
  and the ball leaves at the level's target speed, so paddle position changes
  the outbound *angle*, never the speed. No runtime sqrt — the unit vectors are
  baked constants.

### Changed
- **Per-level speed scaling is now the difficulty knob.** Added `level_speed`
  (5.0 → 7.0 px/tick across the 5 levels); the paddle bounce re-asserts `|v|` to
  it every hit, so the ball holds exactly one speed within a level and only
  steps up between levels. Serve velocity is derived from it along a fixed 3-4-5
  line (L1 still serves at `(3, -4)`). The steepest rebound's vertical component
  stays < brick height (8) so the ball can't tunnel a row. (`world` now carries
  a target-speed field, repurposed from the old max-english slot.)
- **Cyrius toolchain pin `6.0.1 → 6.2.2`** (`cyrius.cyml [package].cyrius`).
  Two manifest edits beyond the pin number, both forced by 6.1.x/6.2.x stdlib
  reorganisation (see `~/cyrius CHANGELOG`):
  - `[deps].stdlib`: **`bigint` → `bayan`.** The 6.1.x "bayan distfile carve"
    moved `bigint`/`u128` (+ json/toml/csv/base64) out of stdlib into the
    **bayan** sibling bundle (canonical `bayan_*` API). sigil's bignum path is
    now satisfied by `bayan`. Not a rename or a drop — a carve.
  - `[deps].stdlib`: **added `thread_local`.** 6.2.2's resolver no longer
    transitively pulls it with `thread`; sigil's HMAC path calls
    `thread_local_get/set`, so it's listed explicitly to keep the build clean.
  - `lib/` regenerated against 6.2.2 (72 → 42 vendored modules).
- **DCE binary: 460,384 B → 1,114,888 B** (2.4×). ~+533 KB is the unavoidable
  cost of 6.2.2's larger folded stdlib bundles (sankoch/sigil/keccak/ct);
  ~+120 KB is `bayan`, kept for a warning-free build (its `u256_*` refs back
  sigil's otherwise-unreachable signature path). One residual advisory remains
  — `large static data (335 KB)` from the stdlib bundles' lookup tables, not
  game code (the framebuffer is heap-allocated). See [note 002](docs/architecture/002-save-deps-binary-size.md).

### Added
- `docs/development/roadmap.md` — the "Game-loop review backlog (target 0.7.2)"
  section captures the root-cause analysis for both observations; #1 and #2 are
  resolved this release, with the still-open follow-ups noted (below).

### Feel
- The new paddle latch, rebound zones, and speed curve are **deterministic and
  unit-tested but not yet console-tuned** — `PADDLE_HOLD_FRAMES` (latch length /
  post-release drift), the four rebound-zone angles, and the `level_speed`
  ramp are all knobs to dial in on the real-VT playtest. The headless smoke
  confirms a centre hit now rallies straight up at constant speed.
- **Still open** (carried, not regressions): the brick collision still reflects
  `vy` regardless of which side was struck (side hits should flip `vx`); single-
  axis resolution with no swept test could tunnel at high speed; **camera shake
  on impact stays deferred** to the console pass.

## [0.7.1] — 2026-06-01

**Console-input fix.** First real-console playthrough surfaced a blocking-read
bug: the interactive loop only advanced a frame when a key was pressed (the
ball sat still between inputs). DCE release binary unchanged at **460,384 bytes**;
199 headless assertions still green (the raw-tty path is device-only, not
unit-tested).

### Fixed
- `input.cyr` — `input_init` set the raw-mode terminal control chars at the
  wrong `c_cc` offsets: it zeroed `VTIME` (byte 22) and `VEOF` (byte 21) but
  left `VMIN` (byte 23) at its inherited canonical value of `1`. With
  `VMIN=1, VTIME=0`, `read()` on stdin blocks until a byte arrives, so
  `input_poll`/`input_read_byte`/`input_nav` stalled the whole game loop
  between keypresses. Now writes `VMIN=0` (byte 23) and `VTIME=0` (byte 22)
  for the intended non-blocking poll. Console-only path — invisible to CI and
  to the headless smoke; only a real-VT run exposes it.

## [0.7.0] — 2026-05-26

**M6 — polish.** A title menu, pause, a beveled art pass, and a
framebuffer that adapts to real console resolutions — the last milestone
before v1.0; all core systems already exist, so this is presentation.
199 headless assertions (was 196). DCE release binary: **460,384 bytes**
(was 454,352 at 0.6.0; +6 KB for menu/art/present).

### Added
- `main.cyr` — a title-screen state machine: **menu** (BREAK BREAKER /
  PLAY / HIGH SCORES / QUIT, w-s + Enter nav via `input_nav`, `menu_move`
  wraparound) that returns to itself after each game; **pause** ('p'
  freezes the sim + shows PAUSED); the game loop is now `play_game` (fresh
  world + fx per game). High-score view reuses `render_scores`.
- `render.cyr` — final art pass (procedural, no asset files, per ADR
  0002): `draw_brick` beveled (lit top/left edge + the existing extrusion
  shadow → raised block), `draw_ball` rounded with a highlight (reads as a
  lit sphere), `draw_paddle` with a lit top edge. `lighten()` helper.
- `present.cyr` — **probes the real framebuffer geometry**
  (FBIOGET_VSCREENINFO / FSCREENINFO) and integer-scales + centres the
  surface, so it renders correctly on a normal console (e.g. 1920x1080)
  instead of filling only the top-left corner. Still best-effort / not
  CI-tested; graceful no-op without `/dev/fb0`.
- `input.cyr` — `input_nav` (menu navigation, arrow + w/s/Enter/q decode)
  and `ACT_PAUSE` ('p').
- `tests/` — `test_render` updated for the beveled/rounded art (bevel
  highlight, interior face, paddle edge + body, ball body + highlight). 3
  net new assertions.

### Accessibility
- Keyboard-only play (already true) is now also keyboard-only menus.
- Brick legibility no longer rests on hue alone: the bevel adds a
  shape/highlight cue and tier maps to row position, so colour-blind
  players can distinguish rows even where hues are close. The 9-tier
  palette keeps brightness variation; a full CVD-optimized repalette is a
  playtest-gated tweak, not done here.

**Carried forward** (the pre-v1.0 playtest gate — you're driving this):
- Console playthrough of the whole flow (menu → play → pause → game over →
  high-score entry → menu) on a real Linux console + `/dev/dsp` audio.
  Tune feel (depth/SFX/speed), verify the framebuffer scale/centre on the
  actual console resolution, and decide camera shake. `present.cyr`'s
  ioctl path is the highest-risk untested code — most likely to need a
  morning fix.
- Binary size (~460 KB) unchanged in character from M5 ([note 002](docs/architecture/002-save-deps-binary-size.md)).

## [0.6.0] — 2026-05-26

**M5 — high-score persistence.** A top-10 table with 3-letter initials,
saved to `~/.cyrius-bb/scores.cyb`: sankoch-compressed + sigil-HMAC-SHA256
integrity-hashed, tamper-rejecting. This is the first milestone to consume
the shared crates rather than self-roll (ADR 0003 — "use them, don't
self-roll zip/crypto"). 196 headless assertions (was 190). DCE release
binary: **454,352 bytes** — up from 117,184 at 0.5.0; the ~4x jump is the
cost of compiling in sankoch + sigil, which DCE can't trim (see
[architecture note 002](docs/architecture/002-save-deps-binary-size.md)).

### Added
- `src/save.cyr` — the persistence engine (pure + buffer-based, so it is
  headless-tested): top-10 table (`hs_insert` keeps it sorted descending,
  drops the overflow entry; `hs_qualifies`), a versioned serializer, and
  `hs_encode`/`hs_decode` — payload → sankoch zlib + a sigil HMAC-SHA256
  over the plaintext, in a `CYBB`-magic container. `hs_decode` rejects a
  bad magic / size (-1) or HMAC mismatch (-2) and leaves the table
  untouched, so a hand-edited file is refused, not trusted. `hs_save` /
  `hs_load` are the thin `~/.cyrius-bb/scores.cyb` file wrappers (best-
  effort `mkdir`, `$HOME` via `getenv`; first run with no file is rc=1,
  not an error).
- `hud.cyr` — an A-Z 3x5 font (`hud_draw_letter` / `hud_draw_char`) + a
  `hud_draw_text` string drawer, so initials + names render. `glyph()`
  helper factors the bit-packing.
- `input.cyr` — `input_read_byte` (raw non-blocking byte) for initials
  entry.
- `main.cyr` — high-score table loaded at start-up; on a natural finish
  (game over / all levels cleared, not a quit) a qualifying score opens an
  initials-entry screen, inserts + saves, then shows the table until a
  keypress. Console-only (not CI-tested), like the rest of the loop.
- `programs/scores_demo.cyr` — dumps the font + a sample table to PPM (the
  eyeball harness, like `demo`/`audio_demo`); used to verify the glyphs.
- `docs/architecture/002-save-deps-binary-size.md`.
- `tests/` — `test_scores` (qualify/insert ordering + overflow cap,
  serialize round-trip, zlib+HMAC encode/decode round-trip, tamper → -2,
  bad-magic → -1) + letter-font assertions. 23 new assertions.

### Changed
- `cyrius.cyml` — wired the M5 deps: sankoch + sigil (+ their transitive
  freelist / bigint / ct / keccak) added to `[deps].stdlib`. They ship in
  the 6.0.1 toolchain snapshot, so they resolve from the pinned lib with
  no git fetch; the commented git-source blocks are kept for reference.
  `main()` / tests call `fl_init()` (sigil's allocator) at start-up.

### Feel
- The score-entry + high-score screens are first-pass console UI; their
  layout/feel and a proper game-over/menu flow are playtest + M6 territory.

**Carried forward** (not blocking):
- Binary size: the 4x jump is accepted as the honest cost of real
  compression + crypto; leaner consumption of the bundles is an upstream
  DCE-friendliness concern, revisited only if size becomes a blocker.
- Carries from M1–M4: full console playthrough + the entry/high-score UI
  on a real console, depth/audio feel, audible `/dev/dsp`, camera shake,
  and a polished game-over/menu (M6).

## [0.5.0] — 2026-05-26

**M4 — the audio pass.** Era-spirit square-wave SFX, self-rolled on bare
stdlib — shravan has no consumable bundle and ALSA/Pulse/PipeWire need FFI
(banned), so cyrius-bb synthesises its own sound the way it self-rolled the
renderer ([ADR 0003](docs/adr/0003-self-rolled-primitives.md); rationale in
[architecture note 001](docs/architecture/001-no-ffi-audio.md)). Square
beeps are faithful to Breakout's 1976 sound anyway. 166 headless assertions
(was 147). DCE release binary: **117,184 bytes** (was 111,688 at 0.4.0).

### Added
- `src/audio.cyr` — SFX synthesis: `synth_tone` (square wave, linear
  frequency + amplitude sweep, unsigned 8-bit mono @ 11025 Hz) and six
  prebuilt SFX (paddle blip, brick chirp, wall thud, ball-lost blip,
  game-over sting, level-complete arpeggio). The *tested* core — no device
  I/O, sample-assertable (mirrors `framebuf.cyr`). Plus `audio_write_wav`
  (dump a buffer to a playable WAV) and a mute flag.
- `src/sound.cyr` — best-effort OSS `/dev/dsp` sink (write-only,
  non-blocking, requests the synth rate via `SNDCTL_DSP_SPEED`). The
  `present.cyr` analogue: environment-specific, **not unit-tested**, a
  silent no-op if the device is unavailable.
- `programs/audio_demo.cyr` — dumps all six SFX to `build/sfx_*.wav` so the
  sounds can be heard / verified without a device (the ear-equivalent of
  `demo.cyr`'s eyeball frames).
- `world.cyr` — `world_events` collision-event bitmask (`EV_WALL` /
  `EV_PADDLE` / `EV_BRICK`), set per tick and cleared each step — the audio
  trigger hook. `input.cyr` — `ACT_MUTE` ('m').
- `docs/architecture/001-no-ffi-audio.md` — the no-FFI / no-OGG-decoder
  constraint and its consequences.
- `tests/` — `test_audio` (square-wave sample pattern, amp-0 silence, amp
  envelope, SFX registry, mute toggle), `ACT_MUTE` decode, and `EV_*`
  assertions on the wall/paddle/brick world-step tests. 19 new assertions.

### Changed
- `main.cyr` — `audio_init` at start-up; the interactive loop opens the
  sink, fires SFX off the per-tick event bitmask + state transitions
  (ball-lost, game-over, level-complete), toggles mute on 'm', and closes
  the sink on exit. Headless mode stays silent (no device).

### Feel
- SFX params (frequencies, durations, envelopes) and the lack of a voice
  mixer are playtest territory — the synthesis is verified (WAV dumps +
  166 assertions), but whether the SFX *rhythm matches the gameplay rhythm*
  wants a console ear. Tune in the playtest pass.

**Carried forward** (not blocking):
- **Music** (slot-loaded `.ogg`, roadmap M4) is **deferred** — OGG decode
  is infeasible without FFI / a decoder; if revisited it will be WAV. The
  SFX-focused M4 acceptance does not depend on it.
- **Audible playback on a real device.** Modern desktops lack `/dev/dsp`;
  needs an OSS shim (`padsp ./cyrius-bb`) or an OSS console — same
  build-verified-only status as `/dev/fb0` present. WAV dumps are the
  always-works verification path.
- Carries from M1–M3: full console playthrough, depth-effect feel, camera
  shake, game-over/complete screen (M6).

## [0.4.0] — 2026-05-26

**M3 — the 2.5D depth pass.** The game now *reads* as 2.5D, not flat 2D
(orthogonal 2D + depth cues — still no 3D engine, per the scope rule): a
parallax background, per-tier brick colour with a raised-block extrusion,
and brick-destruction debris + collapse particles. 147 headless assertions
(was 127). DCE release binary: **111,688 bytes** (was 103,400 at 0.3.0).

### Added
- `src/fx.cyr` — transient visual-effects layer: a deterministic
  fixed-capacity particle pool, kept separate from the sim `world` so
  physics stays clean. `fx_debris` throws 5 colour-matched shards on a
  brick hit; `fx_collapse` emits one brick-sized shard that shrinks to a
  point (the destroyed brick receding in Z). Particles drift under gravity,
  shrink + dim with remaining life, and free their slot on expiry.
  `fx_step` / `fx_render` drive + draw the pool.
- `render.cyr` — `render_bg`: parallax background (three vertical depth
  zones + a far/slow and near/fast vertical-bar layer that shift with the
  ball's x at different rates — the depth cue). `tier_rgb` (original 9-tier
  cool→warm palette, ADR 0002 — *not* Atari's row colours) + `rgb_r/g/b`
  extractors. Bricks now draw a 2px bottom-right extrusion shadow under a
  tier-coloured face, so they read as raised blocks.
- `world.cyr` — `world_last_hit` / `world_last_tier`: a render-loop hook
  exposing the brick destroyed this tick (idx + tier, cleared to -1 each
  step) so the loop can spawn debris at the right spot + colour. Does not
  affect the deterministic sim.
- `tests/` — `test_colors`, `test_bg` (parallax shifts with ball x),
  `test_fx` (spawn / capacity cap / integration + gravity / expiry); 20 new
  assertions, plus `test_render` updated for tier colour + extrusion.

### Changed
- `main.cyr` — both loops create an `fx` pool, spawn destruction effects
  from `world_last_hit` (before any level swap), and step + draw the fx
  layer over the world frame each tick.
- `render_world` now paints `render_bg` instead of a flat clear, and
  colours bricks by tier.

### Feel
- Camera shake on impact (the one optional M3 bullet) is **deferred to the
  console-playtest pass** — it is not screenshot-visible (so it doesn't
  move the M3 "tell it's 2.5D from a screenshot" bar) and is best tuned
  live. The parallax rates, palette, and debris spread likewise want a
  playtest eye; the effects are headless-verified (frame dumps + 147
  assertions) but their *feel* is a console concern.

**Carried forward** (not blocking; same gate as M1/M2):
- Interactive console playthrough (loop + `/dev/fb0` present, 5-level run,
  feel of the depth effects + speed curve, camera shake) — build/lint +
  headless-smoke + frame-dump-verified only; no console in dev/CI.

## [0.3.0] — 2026-05-26

**M2 — level progression.** The single level becomes a five-level game. A
plain-text layout parser turns ASCII grids into brick layouts; levels
advance on clear, each faster than the last; score and lives carry across
levels; all lives lost ends the game. 5 original layouts (ADR 0002),
increasing brick count (18 → 25 → 34 → 40 → 49). 127 headless assertions
(was 93). DCE release binary: **103,400 bytes** (was 98,648 at 0.2.0).

### Added
- `src/level.cyr` — level system: 5 embedded original ASCII layouts, a
  plain-text layout parser (`layout_cols` / `layout_rows` / `layout_count`
  / `layout_fill`, `cell_tier` char→tier map), geometry that auto-fits the
  play width, a per-level speed curve (`level_serve_vx` / `level_serve_vy`,
  vy −4 → −6 px/tick, capped below brick height so the ball can't tunnel),
  `level_make_bricks` (build a grid from a layout), and `level_load`
  (advance: swap bricks + re-serve at level speed, score/lives untouched).
- `bricks.cyr` — `bricks_from_cells` (build a grid from a parsed tier
  mask) + `brick_tier` accessor. The per-cell byte is now a *tier*
  (0 = empty, 1..9 = brick of that tier); `brick_destroy` scores
  `tier * value`, so layouts carry varied per-brick worth (and, M3, colour).
- `world.cyr` — `world_set_bricks` (swap the grid on level advance; score /
  lives / paddle carry). `paddle.cyr` — `paddle_set_x` (recentre on advance).
- `tests/` — `test_level` + `test_level_progress` (parser, tier scoring,
  grid build with gaps, speed-curve climb, and a clear→advance→play
  transition that proves score + lives carry). 34 new assertions.

### Changed
- `main.cyr` — both loops (interactive + headless `<frames>`) now track a
  level index: re-serve on loss at the current level's speed, advance to
  the next level on clear, and end on the final clear (game complete) or
  game over. `build_world` builds level 0 via the level loader instead of
  the old hardcoded 7×4 grid.
- `brick_alive` normalises to 0/1 (tiers run 1..9; `world_step` / `render`
  gate on `== 1`). M1's `bricks_new` still fills tier 1, so all 93 prior
  assertions hold unchanged.

### Feel
- Speed ramp is deliberately gentle (vy 4,4,5,5,6) to stay collision-safe;
  the curve's *feel* across the five levels is a playtest item — see the
  carried-forward console-playtest gate below.

**Carried forward** (not blocking; same gate as M1's interactive loop):
- Interactive 5-level playthrough on a real Linux console (steering the
  paddle to clear each level, losing all lives, game-complete) is
  build/lint-verified + headless-smoke-verified only — no console in
  dev/CI. The level logic is gated by the 127 assertions + the `<frames>`
  smoke; per-level *feel* and a game-over / game-complete presentation
  screen (the screen itself is M6 polish) await a console pass.

## [0.2.0] — 2026-05-25

**M1 — the foundational loop.** A playable brick-breaker built entirely on self-rolled primitives + bare Cyrius stdlib ([ADR 0003](docs/adr/0003-self-rolled-primitives.md)): deterministic fixed-point physics, an offscreen renderer, a HUD, raw-tty input, and a real-time loop. The whole simulation is unit-tested headless (93 assertions); interactive play + `/dev/fb0` present run on a Linux console. DCE release binary: **98,648 bytes** (was 748,032 at 0.1.0).

### Added
- `src/ball.cyr` — ball entity (16.16 fixed-point): position/velocity/radius + `ball_integrate`.
- `src/paddle.cyr` — paddle entity: bounded horizontal `paddle_move` + `paddle_cx` centre reference for english.
- `src/bricks.cyr` — flat cols×rows brick grid: per-brick alive flags, index→rect derivation, `brick_destroy` (scores + decrements alive count).
- `src/world.cyr` — `world_step()`: one deterministic fixed-timestep tick — integrate → wall/paddle/brick collision via `geom.cyr` → score/lives/state (playing / ball-lost / level-clear / game-over) — plus `world_serve` / `world_set_state` (re-serve after a loss).
- `src/framebuf.cyr` — offscreen RGB surface: `fb_fill_rect` (clipped), `fb_set`/`fb_get`, `fb_clear`, `fb_write_ppm` (binary P6). Pixel-assertable and CI-friendly.
- `src/render.cyr` — `render_world()`: bricks / paddle / ball as flat rects (fixed-point → pixels).
- `src/hud.cyr` — score + lives overlay via a 3×5 bitmap digit font (`hud_draw_number`).
- `src/input.cyr` — keyboard via Linux terminal raw mode (termios ioctl, non-blocking): `bb_key_action` pure decoder (unit-tested) + `input_poll` (a/d/arrows → move, space → launch, q/ESC → quit).
- `src/tick.cyr` — ~60 fps frame pacing. `src/present.cyr` — best-effort `/dev/fb0` blit (graceful no-op without a console; untested in CI by design).
- `src/main.cyr` — real-time loop (tick → input → `world_step` → `render_world` → `hud_render` → present), ball re-serve on loss, quit/clear/over handling; plus a headless `cyrius-bb <frames>` smoke mode (step N, dump a PPM, print score/bricks).
- `programs/demo.cyr` — harness that dumps `build/frame00..02.ppm` to eyeball the sim + renderer.
- `tests/cyrius-bb.tcyr` — **93 assertions** (fixed-point, geometry, ball, paddle, bricks, five `world_step` scenarios, framebuf, render, hud, input decode, serve). All green; lint + fmt clean.

### Changed
- Dropped the unused engine/asset deps from `cyrius.cyml` per [ADR 0003](docs/adr/0003-self-rolled-primitives.md): `mabda` removed (renderer is self-rolled); `sankoch` + `sigil` commented out until M5 (save file). cyrius-bb builds against **bare stdlib** — zero external deps, zero link warnings.
- DCE release binary **748,032 → 98,648 bytes** (~7.6× smaller) from removing the dormant deps.

## [0.1.0] — 2026-05-25

Initial release: scaffold, deterministic game primitives, and full first-party doc compliance. No gameplay loop yet — the build approach is captured in [ADR 0003](docs/adr/0003-self-rolled-primitives.md). DCE release binary: **748,032 bytes** (x86_64, static, stripped).

### Added
- Project scaffold (`cyrius init`): `src/main.cyr`, test/bench/fuzz harnesses, CI + release workflows, docs tree, [ADR 0001](docs/adr/0001-homage-from-observation.md) (homage-from-observation) + [ADR 0002](docs/adr/0002-original-assets-only.md) (original-assets-only).
- `src/fixed.cyr` — deterministic 16.16 fixed-point math primitives (`asr`, `fixed_mul/div/clamp/abs`, int conversions). Self-contained: `asr` defined locally since cyrius-bb does not vendor bsp.
- `src/geom.cyr` — collision + reflection primitives: `aabb_overlap`, `reflect` (axis-aligned bounce), and `paddle_english` / `paddle_bounce_vx` (the documented Breakout outbound-angle mechanic, ADR 0001).
- `tests/cyrius-bb.tcyr` — 19 assertions across `smoke` + `fixed` + `geom` groups. All green; lint + fmt clean.
- [ADR 0003](docs/adr/0003-self-rolled-primitives.md) — defer kiran / impetus / mabda / soorat; tool primitives on bare stdlib (cyrius-doom pattern). sankoch + sigil retained for the M5 save file.
- `docs/doc-health.md` — whole-tree doc-currency ledger (fresh / stale / archive / open-question), adapted from the cyrius reference and scaled to the small tree.
- Required root files `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` — adapted from sibling first-party repos; complete the required-root set. CONTRIBUTING leads with the ADR 0001/0002 hard constraints and the playtest gate; SECURITY names the save file as the only untrusted-input surface.

### Changed
- Toolchain pinned to Cyrius **6.0.1** (from the `5.7.11` scaffold pin). All 16 stdlib modules in the dep list resolve against 6.0.1.
- Repointed first-party-standards links `docs/development/applications/` → `docs/development/first-party/` (`CLAUDE.md`, `roadmap.md`); added shared-crates + doc-health pointers to `CLAUDE.md`.
- CI/release workflows reworked to match the cyrius-doom reference: version-pinned toolchain install (`~/.cyrius/versions/$V/`, which the stdlib resolver prefers) + HTTP pre-flight, `cyrius.lock` presence gate, guarded `cyrius deps --verify` (around the 6.0.1 empty-lock regression), a `docs` job (required-files + version consistency), and `CYRIUS_DCE=1` on the release build + SHA256SUMS.

### Fixed
- CI was unrunnable as scaffolded: `ci.yml` lacked the `workflow_call:` trigger that `release.yml`'s CI-gate depends on, and the test step pointed at a non-existent `src/test.cyr` (tests live in `tests/cyrius-bb.tcyr`). Both fixed.
