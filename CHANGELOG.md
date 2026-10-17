# Changelog

## 1.4.0 — 2026-10-18

Generative services: Cloudflare Workers AI (a free daily allowance) and fal.ai (paid: pictures, video, any
model), with a price check before every paid call.

- **`cartoon gen`** (`scripts/gen.py`, standard library only):
  - `image`: FLUX.2 [klein] 9B by default (the only model there that repeats a picture by its seed), FLUX.2
    klein 4B / dev, FLUX.1 schnell, SDXL, Leonardo; aspect or size, `--n` variants with a side-by-side pick
    sheet, up to 4 `--ref` pictures (shrunk under 512 px); cached by request; every picture recorded in
    `OUT.json` and `SOURCES.md`;
  - `text`: ~40 LLMs by alias (gpt-oss, gemma, llama, kimi, qwen, glm, deepseek, mistral), `--image` for a
    model that sees pictures, `--json`; `--provider openai` for any OpenAI-compatible API (OpenRouter,
    Groq, Ollama, LM Studio);
  - `speech`: Deepgram Aura (40 English voices, Spanish) and MeloTTS; also the `cloud` engine of
    `cartoon voice`;
  - `transcribe`: Whisper with word times on the vocal stem, laid over the user's lyrics -> an enhanced
    LRC for `cartoon song --lrc`;
  - `models` (the live catalogue with prices), `keys` (masked; `--from` copies keys from another `.env`
    into `~/.config/code-cartoon/keys.env`).
- **fal.ai** (`FAL_KEY`): `image --model <fal id>` (GPT Image 2, Z-Image, FLUX, ...), `video` (Kling, Veo,
  Wan, ...; `--image` finds the model's first-frame field), `fal <model> -p k=v` for any model,
  `models --service fal --q` (search with unit prices), `info <model>` (fields, defaults, price from the
  model's llms.txt). A fal call without `--yes` prints the estimated price and sends nothing (exit 3); the
  answer is cached before the download, and `--request <id>` fetches an earlier paid result for free.
- SKILL.md: generating anything is the user's call; paid calls need a yes on the price.
- Errors made plain: the daily quota (3036) stops, "no capacity" and 5xx are retried, a refused token says
  which permissions it needs.
- New projects ignore `.env`. Privacy: SKILL.md, docs/PRIVACY.md and the READMEs say what `cartoon gen`
  sends and that photos of people are never sent.
- `references/generate.md`; 8 new pitfalls; selfcheck tests the requests, replies, keys, lyric timing and
  fal price estimates offline.

## 1.3.0 — 2026-10-17

Engravings from pictures: lessons from a second real clip ("Hermes Brings AI": museum statues, a fresco and
the artist's cover as white engraver's lines, gold and violet light).

- **`cartoon engrave`** (`scripts/engrave.py`): a picture -> white engraver's lines on black, three variants
  for the boil. Lines or stipple, a tone curve that drops a museum backdrop, local contrast for faces in shade,
  light contours, a traced mask with an inset (no halo), plain-backdrop and blue-sky removal, inverted prints,
  edge fades; `--grid` writes the source with a labelled grid to read crops and mask points off.
- **`engine/engraving.js`** (`Sketch.engraving`, in the template): draws engravings with coloured light
  (`tint`), darkness round a light (`dark`), a print-from-the-top reveal, CRT tearing, a black-silhouette
  shadow, `P()` to anchor sparks to a point of the picture, `crop()` for windows; the variant is wrapped
  before t = 0.
- `references/engraving.md`: the pipeline, options, public-domain and CC0 sources (Commons API with a licence
  filter, MET Open Access, NOAA), motifs (rays, a pulled checker grid, windows, an accelerating spread, a
  moth at the light) and the cost.
- 11 new pitfalls; storyboard: motion into the loudest part, a two-sided ending shown, not said.

## 1.2.1 — 2026-10-17

Fixes from a code review of 1.2.0.

- `P3.flight`: a plane that speeds up from rest is no longer taken for a jump in its path (its bank lagged
  for the first ~0.2 s). A jump is now a step 4x faster than any step before it, not than the speed at `t`.
- `P3.flight`: when the time window collapses to a point (a shot one drawing long), the speed is right
  again (it was 1000x too small).
- `P3.lag`: `n = 1` means no lag (it gave NaN).
- `cartoon frames --around` no longer crashes near the end of a video: tiles past the end show the last
  frame, labelled "end"; `--zoom` too.
- `cartoon frames --jumps`: changes that each sit on their own cue (a cut, then a lyric line 0.3 s later)
  are not reported as a cut that settles; a burst spans 0.5 s from its first change; the suggested
  `--around` commands list every problem spot in time order, eight per command.

## 1.2.0 — 2026-10-17

Lessons from a real song: a 2.5-minute instrumental clip (a WWII dogfight in coloured-pencil 3D).

- **Pencil 3D (`engine/pencil3d.js`, loaded by the 2D template):** meshes (bodies, airfoil wings,
  plates, struts) seen through a camera and drawn in coloured pencil — sunlit fills, hatching and
  cross-hatching in the shade, boiling outlines along silhouettes and creases, part by part so a near
  part covers a far one; insignia and damage-only decals; cumulus clouds from flattened bumpy puffs that
  fade when the camera flies through; `P3.flight` (bank from the sideways acceleration, never flips) and
  `P3.track` (a path from a flight simulation run once at load). Guide: `references/pencil3d.md`.
- **Reading the music:** `cartoon song` prints a table per part — key, loudness, brightness, bass,
  note density, dynamics, stereo width, in words relative to the song. SKILL.md step 0 for clips: say
  honestly that Claude cannot hear the song, give a short reading from the numbers, then ask the genre,
  the lead instrument, the story and the ending.
- **Staged review for long videos:** keyframes, then a draft of each part (`cartoon cut <part> --from
  --to --size`), then the full render; every version the user saw is kept beside the new one.
- **Cuts without jerks** (SKILL.md rule 9). `P3.flight` stops its time window where a path jumps (a plane
  no longer comes into a new shot sideways), `P3.lag` for chase cameras that ride behind
  instead of being bolted to the plane, `P3.horizon` for a sky that tilts with the camera, `world.keep`
  so a cloud never hides the planes.
  - `cartoon frames --jumps`:
    - a cut explains one changed frame; a burst of changes after it is reported;
    - events with a `dur` (flashes) are planned all along;
    - the baseline is the median of the frames that changed, so camera moves in 3D on twos are not flagged.
  - `cartoon frames --around` shows every drawing next to each cut.
  - A frozen frame is explained as an exception (`cartoon check-hf`).
- Palette `sky` (sunny sky with dramatic clouds); `storm`, `dusk` and `sky` have `red`, `black`, `white`
  for insignia; `assets/themes.jpg` shows all 16 palettes (`cartoon palettes` lays them out in a square
  grid). 24 new pitfalls (3D attitude, aiming, trails across cuts, clouds, palette before
  geometry, cameras and cuts), a recipe "a duel in the sky", instrumentals and your own parts in `song-clip.md`.

## 1.1.0 — 2026-10-16

Clips to a song.

- **`cartoon song`:** the parts of a song (intro, verse, chorus, bridge, outro) from the tags of the
  lyrics as Suno/Udio write them, placed on the bars where the texture changes and where the voice sings;
  without lyrics, from the music alone. Every lyric line timed from the vocal stem, an LRC file (enhanced
  word times too) or spread on the bars. Writes `audio/song.lrc` (edit it to fix the timing), `song.srt`,
  `song.map.png` and `lyrics-preview.mp4` — the song with karaoke lines to check the timing in seconds,
  before any rendering. Pure numpy/scipy.
- **Template `clip`** (`cartoon new --template clip --song ... --lyrics ... --vocals ...`): the length
  comes from the song; a starter with one world per part — a pencil landscape drawn bar by bar, a neon
  sun in the chorus that grows with every repeat, a night with a star per beat, a poster on the outro.
- **`cartoon cut`:** a cut of the clip (the chorus for Reels, any format) as a generated project in
  `cuts/<name>/`, on bar lines, with its own poster; the audio fades in 20 ms and out 1.5 s.
- **Engine 1.2:** `Sketch.songScenes`, `d.beat`, `d.pulse()`, `d.energy`, `d.sec`, `d.lyric()` +
  `Sketch.fx.lyric` (write / karaoke / stamp / ribbon), `Sketch.safe()`, `Sketch.cam.kick`, `d.cue()` of
  a part, beatLock (on twos a new drawing starts on every beat), cues `window` for cuts. An iris no longer
  lets the old world's glow shine through the new one. Scenes without a song render as before.
- **Your own parts** for instrumentals or when the found parts are wrong: `cartoon song --parts
  "intro:0,fight:41.8,storm:1:23.1,outro:138.3"` (any labels, kept for later runs); music that changes
  every phrase is segmented per 4-bar phrase instead of per bar. New palettes `storm` and `dusk`.
- **Example `song-clip`** on a synthesized demo song (no third-party audio); `cartoon frames --jumps`
  knows part changes and lyric lines; `cartoon doctor` checks libass; `cartoon selfcheck` tests the song
  analysis against the demo song's known answers.

## 1.0.0 — 2026-10-16

First public release.

- **Engine 1.1 (2D):** several worlds in one video (`Sketch.sequence`: one palette, paper and camera
  per scene; iris and flash transitions), keyframed cameras (`Sketch.cam.keys`, `anchor`), line widths
  that follow the camera zoom, palette-pinned caches, captions from cues, crayon / marker / flat pens,
  lubok ornament frame and ribbon. Old scenes render pixel-identically.
- **Styles:** `crayon` (a child's drawing), `lubok` (Bilibin print), `cosmos` (photo + 3D); Ruslan
  Display and Lora fonts.
- **Templates:** the starter scene lays itself out for 9:16, 16:9, 1:1 and 4:5; a new `photo3d`
  template with `kit3d.js` (a pop-up book from any picture, a space kit, a face on a ball, falling
  leaves, Ken Burns on a real photo).
- **Sound:** music moods (`musicbox`, `folk`, `space`), new effects (`page`, `rumble`, `magic`,
  `wind`), your own tracks with ducking, narration with Piper / the system voice / your recordings
  (`cartoon voice --fit`), beat tracking and snapping (`cartoon beats`).
- **QA:** `cartoon frames` (zoomed crops, twitch and jump detector), `cartoon share` (light MP4, GIF,
  WebP), `cartoon doctor`, `cartoon selfcheck`.
- **Packaging:** one entry point `cartoon` (a real Python on every OS, pinned HyperFrames, UTF-8), a
  Claude Code plugin and marketplace, `claude plugin eval` cases, CI, English instructions and
  references, bundled examples (`cartoon example`).
