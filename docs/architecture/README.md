# Architecture notes

Non-obvious constraints / invariants. Numbered chronologically — never renumber.

Not decisions (those live in [`../adr/`](../adr/)) and not guides. Items here describe *how the world is*.

## Items

- [001 — no-FFI audio](001-no-ffi-audio.md): why audio is self-rolled square-wave PCM played through vani's ALSA shim in the codec's own format (48 kHz S16 stereo), the XRUN-recovering stream model, why there's no music, and the console gotchas (a card number that does not fit the machine, the codec's mixer, a busy card).
- [002 — save-deps binary size](002-save-deps-binary-size.md): what sankoch and sigil cost in the binary, and why the save code calls `zlib_*` directly and not the `compress` / `decompress` dispatchers.
