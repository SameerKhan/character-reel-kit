# What is inside

| Part | What it does |
|---|---|
| `SKILL.md` | the order of work and the hard rules |
| `references/` | story format (with measured reference numbers), voice direction and casting, timing, camera and captions, QA gates, case study, walkthrough |
| `scripts/make-reel.sh` | the whole pipeline with gates |
| `scripts/voice/` | `eleven_generate.py` (one dialogue call), `eleven_episode.py` (re-anchor, tile, caption timing), `check_sync.py` (caption gate), `textalign.py`, `music.py` |
| `scripts/engine/` | `desk.html` (shot planner, captions, facing cheats), `switch.js` (fur mascot), `man.js` (low-poly human), `set-desk.js`, `render.mjs` (headless Chrome, frame by frame), `mix.sh` (ducked music bed, -14 LUFS) |
| `examples/ep01-wrap/` | the approved example: script, tagged dialogue, voice ids and the ElevenLabs output, so it renders offline |

## Gates

Caption sync (every line within 0.25 s of what Whisper hears), no overlapping or zero-length caption words, every
line's audio contains all its words, -14 LUFS +- 0.5, true peak <= -1 dBTP, 20 to 62 s. The example passes all of
them; the kit reproduces the approved voice track byte for byte.
