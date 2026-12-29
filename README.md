![video-skills banner](assets/banner.svg)

# video-skills

[![Claude Code](https://img.shields.io/badge/Claude_Code-compatible-3F3F46?style=flat-square\&labelColor=18181B)](https://claude.com/claude-code)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3F3F46?style=flat-square\&labelColor=18181B\&logo=python\&logoColor=white)](https://www.python.org/)
[![Engine](https://img.shields.io/badge/yt--dlp_%2B_faster--whisper-engine-3F3F46?style=flat-square\&labelColor=18181B)](docs/engine.md)
[![License](https://img.shields.io/github/license/kleos1337/video-skills?style=flat-square\&labelColor=18181B\&color=3F3F46)](LICENSE)

> Paste a YouTube link. Claude reads the whole talk and applies it to your project.

Built by **[Kleos](https://github.com/kleos1337)**.

***

![Six commands: /vask picks the skill, /vrefine writes a spec, /vdo applies the video to your code, /vqueue extracts a list, /vcompare compares videos, /vsteps writes a checklist](assets/features.svg)

***

## Quickstart

```powershell
git clone https://github.com/kleos1337/video-skills.git
cd video-skills
powershell -ExecutionPolicy Bypass -File install.ps1   # Windows
./install.sh                                           # Linux or macOS
```

Restart Claude Code and run `/vask` with your goal or a link.

***

## How it works

![Five steps: ask which skill fits, extract the transcript, read it, settle a spec, and ship the change with your tests](assets/workflow.svg)

![A YouTube URL feeds extract_video.py, and five skills read the transcript it writes](assets/architecture.svg)

***

## Reference

<details>
<summary><b>Commands</b></summary>

| Command | Role | Best for | Edits code |
|---|---|---|---|
| `/vask` | Router. Reads the suite and your project, recommends a skill, hands back the command. | You have a link or a goal and don't know where to start. | ❌ |
| `/vrefine` | Restates your goal in its own words, interviews you in rounds, writes an approved spec. | A fuzzy idea you need to pin down before any code. | ❌ |
| `/vdo` | Reads the video, maps it onto your files, implements it, runs your tests. | Applying a talk or tutorial directly to the project. | ✅ |
| `/vqueue` | Extracts a list or playlist in sequence and writes an `INDEX.md`. | Collecting talks to study later. | ❌ |
| `/vcompare` | Compares 2+ videos: agreements, disagreements, a recommendation for your project. | Choosing between competing approaches. | ❌ |
| `/vsteps` | Turns a tutorial into numbered steps with timestamps, commands, and gaps. | Following along without scrubbing the video. | ❌ |

</details>

<details>
<summary><b>Engine options</b></summary>

The engine, in one line:

```powershell
shared/extract_video.py <URL> [--out DIR] [--slides] [--scene 0.3] [--model base|small] [--langs pt,en,es]
```

| Option | Default | Description |
|---|---|---|
| `--out DIR` | `<temp>/yt_context_<id>` | Output folder. |
| `--slides` | off | Also download the video at 720p and save a frame at each scene change. |
| `--scene` | `0.3` | Scene-change threshold, 0 to 1. Lower gives more frames. `0.1` suits screen recordings. |
| `--model` | `base` | Whisper model size, `base` or `small`. |
| `--langs` | `pt,en,es` | Caption languages, in priority order. |

Full reference: [docs/engine.md](docs/engine.md).

</details>

> The sessions below are illustrative. They show the shape of each flow, not recorded output.

<details>
<summary><b><code>/vrefine</code> → <code>/vdo</code>: settle the plan, then build it</b></summary>

```text
> /vrefine https://www.youtube.com/watch?v=<id>

transcript: …\yt_context_<id>\transcript.txt
source: whisper
duration: 55 min
words: 9467

Here's what I think you want, in my own words:

  Goal     Stop our agent runs from needing a human at every step.
  Problem  Long tasks stall on small approvals and nobody notices for hours.
  From the talk  The speaker splits work into verifiable units [12:40] and
                 keeps a status note the agent rewrites each tick [31:05].

Is that right, or what did I miss?

> Close, but we only care about the status note, not the unit splitting.

Updated. Round 1:

❓ **Q1** - **Where the note lives**: In the repo, or outside it?
➡️ In the repo, as `docs/status.md`, so reviewers see it in diffs.

❓ **Q2** - **Who rewrites it**: The agent at each step, or a hook after each tool call?
➡️ The agent, at the end of each task.

> yes to both

Frontier is empty. Spec written to docs/specs/status-note.md.
Do we share the same understanding?

> yes

> /vdo docs/specs/status-note.md

Plan: 3 files (AGENTS.md, docs/status.md, checks/status.ps1).
Done. Tests: 14 passed. Temp folder cleaned.
```

</details>

<details>
<summary><b><code>/vqueue</code>: run a playlist</b></summary>

```text
> /vqueue https://www.youtube.com/playlist?list=<id>

Queue: 6 items, ~3h10m of video. That's over 2 hours.
Proceed? (yes / trim)

> yes

[1/6] extracting…  captions   4,812 words   ok
[2/6] extracting…  whisper    7,340 words   ok
[3/6] extracting…  captions   3,105 words   ok
[4/6] extracting…  whisper    —             error: video unavailable
[5/6] extracting…  captions   6,022 words   ok
[6/6] extracting…  captions   2,981 words   ok

5 ok, 1 failed. Index: queue\2026-11-23\INDEX.md
Transcripts stay on disk. Next: /vcompare on items 1, 3, 5 (same topic).
```

</details>

<details>
<summary><b>Scope</b></summary>

**In scope**

* Reading a video's full content (captions or local Whisper) and working from the transcript
* Turning a video into a spec, a checklist, a comparison, or a transcript library
* Applying a video to the current project, with your tests as the check

**Out of scope (by design)**

* **Downloading or redistributing videos.** The engine downloads media to a temp folder only to extract text and frames. It deletes the video file after extracting slides.
* **Visual understanding beyond slide frames.** Skills read the transcript and the extracted `slide_NNN.png` files, not the live video.
* **Guaranteed transcription accuracy.** Automatic transcripts misspell technical names. The skills flag doubtful terms instead of guessing.

</details>

<details>
<summary><b>Repository structure</b></summary>

```text
video-skills/
├── assets/
│   ├── banner.svg         Hero banner
│   ├── features.svg       The six commands
│   ├── workflow.svg       How-it-works storyboard, animated
│   └── architecture.svg   Engine and skills diagram
├── docs/
│   └── engine.md          Engine reference
├── .github/
│   ├── workflows/
│   │   └── readme-aura.yml  Rebuilds README.md from readme.source.md
│   └── PULL_REQUEST_TEMPLATE.md
├── AGENTS.md              Guide for AI agents working on this repo
├── CONTRIBUTING.md        Add a skill or change the engine
├── readme.source.md       README source. Edit this, not README.md
├── install.ps1            Windows installer (junctions)
├── install.sh             Linux/macOS installer (symlinks)
├── shared/
│   └── extract_video.py   yt-dlp + VTT cleanup + faster-whisper + slides
└── skills/
    ├── vask/              router
    ├── vrefine/           interview → spec
    ├── vdo/               video → code
    ├── vqueue/            batch extraction
    ├── vcompare/          multi-video comparison
    └── vsteps/            tutorial → steps
```

</details>

***

## Requirements

* [Claude Code](https://claude.com/claude-code), Python 3.10 or newer, and `ffmpeg` (`winget install Gyan.FFmpeg`, `brew`, or `apt`)
* No GPU: Whisper runs on CPU
* The `SKILL.md` files use Windows paths. On other systems, replace `.venv\Scripts\python.exe` with `.venv/bin/python` and `%TEMP%` with `/tmp`.
* Contributing? See [CONTRIBUTING.md](CONTRIBUTING.md) or open an [issue](https://github.com/kleos1337/video-skills/issues)

***

## License

[MIT](LICENSE)
