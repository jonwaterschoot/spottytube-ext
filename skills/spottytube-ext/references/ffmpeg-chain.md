# SpottyTube ffmpeg chain

Two passes run today; a third is added only when a setting needs it. All output
is PCM f32le at 48 kHz, re-headered to a plain 44-byte float WAV.

## Passes

1. Cut -- extract_segment (tools/sample_tool.py): `-ss <start> -t <seconds> -i
   <src>`, then an optional `-af`, then `-c:a pcm_f32le -ar 48000 -ac <ch>`.
   `-ss` before `-i` is fast input seek; moving it after `-i` is
   decode-then-seek (sample-accurate on long/compressed sources). Returns the
   plain slice, never speeded. Result re-headered with wb.convert.
2. Retime -- retime_segment: an `atempo` chain (pitch kept) or
   `asetrate`+`aresample` (varispeed). At 1x it copies the file, no ffmpeg
   spawned. Enforces the 42 s stored ceiling.
3. Final -- optional, only when a setting needs it: `alimiter` (ceiling,
   applied after retime so it guards the file the deck actually plays) and/or
   dual mono (`pan=stereo|c0=c0|c1=c0`; never `-ac 1` -- the firmware rejects
   a 1-channel file with upload status 12).

   The final pass must be its OWN pass, after retime. Do not append its filter
   to the retime argv: at 1x retime_segment is a plain copy that spawns no
   ffmpeg at all, so a term bolted onto it does nothing at 1x and the default
   build silently loses it.

## Filter chain order in the cut pass

highpass -> dcshift -> afftdn/arnndn -> silenceremove -> edge fades ->
loudnorm -> aresample

## Verified option syntax

- Rumble: `highpass=f=<hz>`.
- DC offset: `dcshift=shift=-<dc>`; measure the offset first (astats) so the
  shift is exact rather than guessed.
- Denoise: `afftdn` (self-contained, adaptive) or `arnndn=model=<path>` (needs
  a model file).
- Trim: `silenceremove=start_periods=1:detection=peak:start_threshold=<db>`;
  reverse the stream for the tail.
- Edge fades: `afade=t=in:st=<t0>:d=<s>` and `afade=t=out:st=<t0+len-s>:d=<s>`,
  where `t0` is the filter graph's clock origin (0 for the fast/input seek, the
  cut's start time for the accurate/output seek -- see the clock trap below; get
  it wrong and the cut comes out silent). For a loop crossfade, pair a head
  fade-in with a matching tail fade-out. Clamp the fade-out start at 0
  (`max(0, t0 + len - s)`): a segment shorter than the fade would otherwise get
  a negative `st` and ffmpeg drops the filter.
- Loudness: `loudnorm=I=<lufs>:TP=<dbtp>:LRA=<lra>`, plus `linear=true` with
  measured values for the two-pass form.
- Resample/dither: `aresample=resampler=soxr` and
  `aresample=dither_method=triangular_hp`; merge both into ONE `aresample=`
  when both apply (`resampler=` first).
- Ceiling: `alimiter=limit=<linear>:level=off`, where linear = 10 ** (dbtp/20).

## Measured facts -- prove a term does something before designing around it

Measure a raw-PCM differential with the term on and off (ffmpeg skill,
`scripts/probe-filter-effect.sh`). Two results that reasoning gets backwards:

- `dither_method=<x>` is inert here. Output is `pcm_f32le`, so nothing
  quantizes and dither cannot change one byte; the same source written as
  `pcm_s16le` does differ. Expose the term if the spec asks, but never write a
test or a help string implying it is audible on a 32-bit float deck.
- `aresample=resampler=soxr` with no rate argument is still real: the `-ar
  48000` output option makes the graph's aresample do the 44.1 -> 48 kHz
  conversion with the chosen resampler. `aresample=48000` alone is
  byte-identical to no term at all, i.e. swr is the old behaviour.
- Bare `afftdn` only works when the noise sits at or below its own default
  noise floor. Last-0.5 s tail RMS of a synthetic noise fixture: at -50 dBFS
  0.001716 -> 0.000431 (74.9% down), but at -26 dBFS 0.028810 -> 0.028558
  (0.9%). `afftdn=nf=-25` reaches 74.9% at -26 dBFS, and `nr=20:nf=-25`
  reaches 90.0% at both. So "noise reduction is on" is not a measurable claim
  by itself -- name the term, the floor, and the fixture you measured.

Passes actually spawned, counted by spying on subprocess: all settings at
defaults 2, dynamic loudnorm 2, linear loudnorm 3 (its measurement pass),
linear + dc_shift 4. A new setting must add no pass while at its default.

## Traps that cost time

- **Every `afade` `st=` is a time on the graph's clock, and the clock's origin
  follows the seek.** The measured `ashowinfo` clock of a 9 s cut starting at
  12 s: `-ss 12 -t 9 -i src` (fast, input seek) runs 0 .. 8.98, while
  `-i src -ss 12 -t 9` (accurate, output seek) runs 12.0 .. 21.0 -- on WAV and
  on opus/webm alike, so the container is not the variable. `afade` holds its
  terminal gain, so a taper left at the old 0-based anchor sits in the past
  (fade-out) or before the first frame (fade-in) and gain 0 is applied to the
  whole cut: -91.0 dBFS, nonzero sample count 0, correct length, exit 0, empty
  stderr. Isolation that pinned it: fade-out only = silent, fade-in only =
  untouched, same tapers at source times (`st=12` / `st=20.995`) = correct,
  fast mode = correct. `asetpts=PTS-STARTPTS` in the `-af` chain does NOT
  rebase the graph clock as hoped (still silent), which is why the fix threads
  the origin through as `t0`. Corollaries:
  - The in-point is exact in both modes (a click at t=12.000 lands at output
    index 0 either way), so a silent cut is never a mis-seek and "accurate"
    is not the culprit -- the anchor is.
  - In the trim branch the reverse pair **restarts the clock at 0** (measured
    on both seek shapes), so the tail taper keeps `st=0` and only the head
    taper takes `t0`. Threading `t0` into the shared fade string silences the
    reversed stream instead, because `afade=t=in:st=12` applies gain 0 to every
    frame before 12 s.
  - A fade pair still cancels correctly where the tapers overlap: on a cut
    shorter than twice the fade, both anchors land at 0 and the gains multiply.
- **Length is not content.** A duration check passes an all-zero cut, and
  nothing in ffmpeg's own output flags it, so the guard has to read the
  delivered bytes (count nonzero samples past the 44-byte header). Keep that
  check in the tool, not in a test.
- The loudnorm measurement pass must NOT carry `-loglevel error`: it swallows
  the `print_format=json` block the measured two-pass parses.
- `-t` travels with `-ss`. Moving the seek after `-i` without moving the length
  too changes the cut's length, it does not make the cut merely slower-but-right.
- Input seek is inexact on compressed sources: a requested start of 20.000 s on
  an mp3 began about 26 ms early (one frame), where output seek landed within
  0.3 ms. On WAV the two agree, so a WAV-only test cannot see this.
- To learn which in-point a cut really used, encode position in the signal
  (e.g. amplitude steps at each whole second) and read the head of the decoded
  cut: its amplitude names the block the cut actually started in.
- A filter-ORDER bug is invisible at 1x and invisible under `atempo`. Only
  varispeed (`asetrate` + `aresample`) exposes it: measured, a limiter applied
  before retime_segment lands at 0.891320 instead of the 0.891251 ceiling,
  6.9e-5 over. Drive the ordering test at a varispeed speed, and set its bound
  tighter than the effect (1e-5): a 1e-3 bound passes under that mutation, so
  the test is green and certifies nothing.
- `alimiter=limit=<x>` without `level=off` normalizes the output UP to
  1.000000 and the ceiling does nothing at all. `level=off` is load-bearing,
  not cosmetic.

## Deck facts

- 42 s max stored per slot; range / speed must fit.
- Plain 44-byte IEEE float header; EXTENSIBLE headers are rejected.
- 1-channel files are rejected too (upload status 12). Mono ships as dual mono,
  so the stored file is always 2 channels and wav_seconds stays 4 * CHANNELS.
- Tape order B G P R T Y, six slots each; slot files 1.WAV..6.WAV.
