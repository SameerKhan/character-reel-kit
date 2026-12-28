# Changelog

## 1.0.1 (2026-12-28)

- **A fresh install works again.** Version 19 of the `av` package dropped an option that `faster-whisper` 1.2.1 still
  uses, so every new install stopped with a `metadata_errors` TypeError before the first render. `requirements.txt` now
  asks for `av<19`. If you installed earlier and see that error, run the `pip install -r` line again.
- `render.mjs` asks Chrome for Metal graphics only on a Mac, so Linux can use its own. Nothing changes on a Mac.
- The skill's description is valid YAML now, so tools other than Claude Code can read it.
- Walkthrough: it starts from a clone, and no longer says that `pause` in `script.json` adds silence. Nothing reads it.
- README rewritten, with the longer parts moved to `docs/`.

## 1.0.0 (2026-10-19)

First release: the /character-reel skill, the ElevenLabs v3 dialogue pipeline with timing re-anchoring and gap-free
line tiling, the three.js desk world with the Switch mascot and Leo, sentence-aware captions with time digits,
two-shot facing cheats, the music mix, scripted gates, and the approved "That's a wrap" example.
