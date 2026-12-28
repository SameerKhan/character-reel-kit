# character-reel-kit

<p align="center">
  <img src="media/readme-demo.gif" width="440" alt="A clip from the example reel. Switch, an orange furry mascot, says It's doing numbers, nine hundred likes. Leo, a low-poly man with a beard, says Our launch post got twelve. Switch asks, Twelve hundred? Leo says, Twelve likes.">
</p>

Write a short funny scene for two characters, and Claude Code turns it into a finished vertical reel: acted voices, captions, camera cuts, music, all of it.

That is Leo. He posted his lunch on a client's LinkedIn by mistake, and it did better than the launch. [Watch the whole minute](media/example-ep01-540p.mp4), with sound, you need the gasps and sighs!

## Install

You need [Claude Code](https://claude.com/claude-code). Type these in it, one at a time:

```text
/plugin marketplace add SameerKhan/character-reel-kit
/plugin install character-reel@character-reel-kit
```

Then make Leo's reel on your own computer. It is free and needs no API key, because the voices are already in the repo:

```text
/character-reel render the ep01-wrap example in ~/reels
```

Claude installs what is missing (Node 20+, `ffmpeg`, Python 3.11+, and a speech model of about 500 MB) and then renders for a few minutes. If you would rather type the commands yourself, they are in [the walkthrough](plugins/character-reel/skills/character-reel/references/walkthrough.md).

## Now write your own

Leo and Switch belong to [Social Champ](https://www.socialchamp.com), so start with two characters of your own. Then give Claude the disaster, and who fixes it:

```text
/character-reel replace Leo, Switch and the Social Champ branding with my own: [your two
characters, your logo]. Then write a scene where [the disaster] and [who fixes it].
```

(The two characters live in [`switch.js`](plugins/character-reel/skills/character-reel/scripts/engine/switch.js) and [`man.js`](plugins/character-reel/skills/character-reel/scripts/engine/man.js), and the logo, the sign and the end card sit in the same folder.)

New lines need new voices, and those come from [ElevenLabs](https://elevenlabs.io), so set `ELEVENLABS_API_KEY` in your environment first. A 24-line scene uses about 900 characters. The free plan is enough to play with, but it has no commercial licence, so you need a paid plan before you publish a reel for a business.

## How a reel gets made

```mermaid
flowchart TD
  A[The story, in plain text] --> B[Directions for the voices: gasps, sighs, whispers]
  B --> C[Both characters voiced in one take]
  C --> D[Every caption matched to the word you hear]
  D --> E[3D set, camera cuts, music]
  E --> F{Checks pass?}
  F -- no --> D
  F -- yes --> G[You watch it]
```

It is all code, so if you change one line or one camera shot you can render again without starting over.

## Thirteen versions of one lunch

The example took thirteen versions in five days. The first ones used free voices, and the feedback was "the tone doesn't change", then "all robotic", then "the ones you did sound fake". What finally worked was sending the whole scene to ElevenLabs as one conversation, so the two voices react to each other.

And then the ending was cut off, and the captions were a second late! The note we got was that the subtitles were "slower to change", but the fault was further back. ElevenLabs' own timing had slipped by a second at one long sigh. So the kit now listens to the audio again, matches every line to what it hears, and stops if a caption is off by more than a quarter of a second.

There is a rule in the kit for each of these. [The case study](plugins/character-reel/skills/character-reel/references/case-study.md) has all thirteen.

![Nine frames from the example reel, That's a wrap, from Leo asking about his lunch to his last line, Same wrap.](media/example-storyboard.jpg)

## Good to know

<details>
<summary>Does it work on Linux and Windows?</summary>

It was made on a Mac, and that is where the full render is tested. On Linux the voice and caption steps run on every push, but nobody has tried the whole render there yet, so tell me if you do. Windows is untested.

</details>

<details>
<summary>It stops with a <code>metadata_errors</code> error</summary>

You have a newer `av` package than the speech library can use. Update the plugin, then run this in the Python environment you use for the kit:

```bash
pip install "av<19"
```

</details>

<details>
<summary>What does it check before I watch?</summary>

Captions within 0.25 seconds of the voice, no overlapping captions, no missing words, loudness at -14 LUFS, no clipping, and a length of 20 to 62 seconds. [The full list](docs/whats-inside.md#gates).

</details>

<details>
<summary>Who is Switch, really?</summary>

Switch is the AI assistant inside Social Champ. In the app it is a chat panel, and only in the reels does it get the fur. [What it does](docs/who-is-switch.md).

</details>

## More

[What is inside](docs/whats-inside.md) · [How the story works](plugins/character-reel/skills/character-reel/references/story.md) · [Directing the voices](plugins/character-reel/skills/character-reel/references/voice.md) · [What's new](CHANGELOG.md) · [Full size example](https://github.com/SameerKhan/character-reel-kit/releases/latest) · [All my Claude Code skills](https://www.sameerahmedkhan.com/claude-code-skills/)

The code is MIT. The Social Champ brand, Switch, Leo and the example reel are not, and [LICENSE](LICENSE) says exactly which files. The scene is made up, and so are the people and numbers in it. The example voices were made with [elevenlabs.io](https://elevenlabs.io) (Eleven v3, default voices "Liam" and "Jessica") on the free plan, so they are only here to show you the kit and can't be reused.
