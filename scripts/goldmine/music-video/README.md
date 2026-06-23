# GoldMine Music Video — "Stake Your Claim"

This folder is the **canonical, source-of-truth** package for the GoldMine launch music video. Before creating any new lyrics, scene prompts, or variants, READ THESE FILES FIRST to avoid duplicating work that already exists.

## Files in this folder

- **`12-shots-animation.md`** — Full animation sequences for all 12 shots. Each shot has a detailed IMAGE prompt and a detailed ANIMATION prompt. This is the visual bible for the video. **Do not rewrite unless the user explicitly asks for a redo.**
- **`audio/stake-your-claim.mp3`** — The recorded vocal track of the song. Use this as the timing reference for any future edit or render.
- **`audio/stake-your-claim.transcript.jsonl`** — Word-level transcript of the MP3 with timestamps. Use this to align shot timings to lyrics.
- **`../song/stake-your-claim.md`** — The current canonical lyrics (v4, 8-bar verse + 8-bar chorus). The MP3 reflects an earlier draft — treat `stake-your-claim.md` as the lyrics of record going forward, and only update the MP3 when the user signs off on new lyrics.

## Status (for any AI agent reading this)

- 12-shot visual bible: ✓ done (see `12-shots-animation.md`)
- Lyrics: v4 canonical in `../song/stake-your-claim.md`
- Audio: v1 MP3 on disk (predates v4 lyrics — note the discrepancy before generating new assets)
- Render: not yet produced

## What NOT to do

- Do **not** regenerate the 12 shots unless the user asks for a redo — the animation document is final.
- Do **not** create new scene prompts for this video — they already exist in `12-shots-animation.md`.
- Do **not** change the lyrics of "Stake Your Claim" without checking the canonical version in `../song/stake-your-claim.md`.

## How to add new videos

Create a new sibling folder (e.g. `scripts/goldmine/diamonds-music-video/`) rather than overwriting anything in this one.