# 002 — What the save file's libraries cost in the binary

**Status**: in force. First written at M5 (v0.6.0), when the answer was "about
four times the binary, and dead-code removal can't help". **Re-measured and
rewritten 2026-12-24** (0.9.3, cyrius 6.7.24): it can now, as long as the game
calls sankoch by codec.

## The constraint

Call `zlib_compress` / `zlib_decompress`, **not** `compress(FORMAT_ZLIB, …)` /
`decompress(FORMAT_ZLIB, …)`.

`compress` and `decompress` pick the codec at run time, so they name every one
sankoch has: LZ4, DEFLATE, gzip, bzip2, LZMA, xz, zstd, Brotli. Dead-code
removal has to keep whatever live code names, and Brotli alone brings a static
dictionary of about 120 KB. The save file only ever holds zlib. The two forms
write the same bytes.

`CYRIUS_DCE=1` builds of `src/main.cyr` on x86_64, cyrius 6.7.24, the same
source but for the calls named:

| The save code calls | Binary |
|---|---|
| no zlib and no HMAC | 83,168 B |
| `hmac_sha256` only | 99,576 B |
| `zlib_compress` + `zlib_decompress` only | 148,760 B |
| **all three (the game)** | **165,168 B** |
| `compress(FORMAT_ZLIB, …)` + `zlib_decompress` + `hmac_sha256` | 490,728 B |
| `compress` + `decompress` + `hmac_sha256` | 586,032 B |

So the save file costs 82,000 B, half of the binary.

## Why the answer changed

At 0.6.0 (cyrius 6.0.1) the binary went from 117,184 to 454,352 B when sankoch
and sigil came in, and no choice of calls made a difference. Two things have
moved since.

- **cyrius 6.7.21 drops a global that no surviving code names.** Before that,
  removal worked on functions only, and a table stayed in the binary after its
  last reader was gone. The 348,296 B that bayan added at 0.9.1 were mostly that:
  22 of its 1,118 functions were live.
- **sigil 3.14.0 has its own 256-bit arithmetic and no longer needs bayan.** The
  JSON, TOML and Unicode code that came along with it is not in the build any
  more, so `bayan` is not in `cyrius.cyml` either. This makes the plain build
  smaller (1,911,960 to 1,536,464 B) and takes 8 B off the DCE build.

The direct calls were measured at 0.8.3 too (999,864 to 778,680 B, 22 % less) and
left for later. The same change to 0.9.2 on cyrius 6.7.18 gives 1,165,272 to
899,032 B, 23 % less. On 6.7.24 it takes 72 % off, because the tables go with the
code.

## Consequence

- A plain build is still 1,536,464 B. Release builds set `CYRIUS_DCE=1`.
- If the save format ever needs another codec, call that codec by its own name.
