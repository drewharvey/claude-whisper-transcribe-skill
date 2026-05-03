# Voice-over-to-video pipeline plan

This document is a hand-off brief for a Claude Code instance that's about to plan and implement one of the unbuilt skills in this pipeline. It contains the project context, the per-skill specs, and the open questions you're expected to resolve as part of planning. Read the whole file once before starting — the skills compose, so design decisions in one affect the others.

## The broader goal

Turn a voice-over audio file (mp3/wav) into a finished video where animated visuals match the timing and content of the narration end-to-end. Today this is a manual workflow: listen to audio, decide what to show when, hand-author each animation, time-align everything, render and assemble. The pipeline collapses that into:

```
audio file
    ↓  whisper
timestamped transcript (JSON segments with start/end times)
    ↓  orchestrator: storyboard + segment
per-segment animation briefs, each with target duration
    ↓  html-animation skill (this repo)
N HTML animation files, each declaring h2v-duration matching its segment
    ↓  h2v export
N silent MP4 files
    ↓  orchestrator: ffmpeg concat + audio mux
single MP4 with the original audio track and all animations sequenced
```

## The three skills

| Skill | Status | Purpose |
|---|---|---|
| `html-animation` | **Exists** — this repo | Generate self-contained HTML/CSS/JS animations and drive `h2v` to export them as MP4 |
| `whisper-transcribe` | To build | Drive the OpenAI Whisper CLI to produce a timestamped transcript from an audio file |
| `voice-over-to-video` | To build | Orchestrate the above two plus `ffmpeg` to turn a voice-over into a full animated video |

The skills are independent and composable: they don't import each other; each describes a behavior Claude follows when its trigger description matches. The orchestrator works by Claude using all three skills' guidance during a single multi-turn conversation.

## How Claude Code skills work (quick reference)

Each skill lives in its own directory with at minimum a `SKILL.md`:

```
~/.claude/skills/<skill-name>/SKILL.md
```

`SKILL.md` starts with YAML frontmatter that defines the trigger:

```markdown
---
name: <skill-name>
description: Short prose describing what the skill does and when to activate. Claude reads this on every prompt; words/phrases in the user's message that match this description activate the skill.
---

# Skill body — instructions Claude follows when activated
```

The body is loaded into context every time the skill triggers, so verbosity costs tokens on every invocation. Keep it prescriptive and terse.

Conventions established by this repo (recommend matching):

- One repo per skill, named `claude-<skill-name>-skill`, with `SKILL.md`, `README.md`, `LICENSE` at root.
- Install via clone or symlink into `~/.claude/skills/<skill-name>/` — see this repo's `README.md` for the user-facing install instructions to mirror.
- Tone: prescriptive, comment-light, opinionated. Walk Claude through decisions before code patterns.
- Sync-audit pattern: when a skill consumes an external tool's contract, periodically re-fetch that tool's docs and compare against the skill's content to catch drift. See this repo's `CLAUDE.md` for the established workflow.

---

## Skill brief: `whisper-transcribe`

### Goal

Take an audio file path; produce a timestamped transcript downstream tooling can consume.

### Trigger

Activate on: "transcribe this audio", "get a transcript with timestamps", "convert this voice memo to text", "what does this recording say", and similar.

Do not activate on: live transcription, music analysis (genre/beat detection), text-to-speech, audio editing.

### External dependency

OpenAI Whisper CLI — https://github.com/openai/whisper

- Local, Python-based, no API
- Install: `pip install -U openai-whisper` (requires `ffmpeg` on PATH for audio decoding)
- Models: `tiny`, `base`, `small`, `medium`, `large` (and `*.en` English-only variants). Larger = more accurate, slower, more VRAM/RAM
- Output formats: `txt`, `vtt`, `srt`, `tsv`, `json`. JSON is the canonical machine-readable form — per-segment text with `start` / `end` timestamps in seconds
- GPU via PyTorch CUDA (auto-detected); CPU fallback works but is slow at `medium`+

### Behavior contract

- **Install check first.** Mirror the `command -v h2v` pattern from this repo's `SKILL.md` (see `### Before running: check it's installed`). Don't `pip install` without confirmation — it mutates the user's environment.
- **Model selection.** Default to `base`. Bump to `small`/`medium` if the user mentions accuracy, non-English language, or noisy/accented audio. Don't default to `large` — slow, rarely needed.
- **Always emit JSON.** Pass `--output_format json` so downstream consumers (the orchestrator) get structured data instead of formatted text.
- **Output directory hygiene.** Whisper writes to cwd by default; pass `--output_dir` to keep the user's working directory clean.
- **Language hint.** If the user mentions a language, pass `--language <code>`; otherwise let Whisper auto-detect (slower but robust).
- **Sync audit.** Periodically re-fetch the Whisper README and compare CLI surface (model names, flags, JSON schema) against this skill's content. Same pattern as this repo's `CLAUDE.md` describes.

### Open questions to resolve during planning

- Single-command surface (`transcribe <file>`) vs. multi-flag exposure (model, language, format, output dir)? Lean toward minimal surface in `SKILL.md`, expand only when needed.
- Long-file handling: chunk? warn about runtime? Whisper handles long files internally but a 2-hour podcast on `medium` CPU is *very* slow.
- WhisperX (forced-alignment word-level timestamps) vs. plain Whisper? WhisperX is more accurate per-word but adds dependency complexity. Probably skip unless the orchestrator's storyboarding turns out to need word-level timing.

### Useful starting reading

- Whisper README: https://github.com/openai/whisper
- This repo's `SKILL.md` (the `## Video export` → `### Before running: check it's installed` section is the install-check pattern to mirror)
- This repo's `CLAUDE.md` (sync-audit workflow)

---

## Skill brief: `voice-over-to-video`

### Goal

Take a voice-over audio file; produce a single MP4 where animated visuals accompany the narration end-to-end. The skill is the orchestrator that turns transcript → storyboard → animations → assembled video.

### Trigger

Activate on: "make a video from this voice-over", "turn this audio into an animated video", "animate this narration", "voice-over to video", and similar — anything that implies *audio in, complete video out*.

Do not activate on: requests to make a single animation (that's the html-animation skill alone) or to just transcribe (that's the whisper skill alone).

### External dependencies

- Whisper CLI (or the `whisper-transcribe` skill if extracted) — transcription
- `h2v` CLI — HTML → MP4 export (driven through the `html-animation` skill)
- `ffmpeg` — final assembly: concatenating per-segment MP4s, muxing in the original audio track

### Behavior contract — the four hard parts

**1. Storyboarding from transcript.** Read the timestamped JSON transcript. Segment it into *scenes* — usually larger than a Whisper segment (which is sentence-ish). Use semantic clustering: a 30-second explanation of one concept is one scene, not seven. Output: an ordered list of `(start_time, end_time, animation_brief)` tuples covering the full audio with no gaps and no overlaps.

**2. Timing constraints.** Each animation must run for *exactly* its segment duration:
- `<meta name="h2v-duration" content="<seconds>">` set to the segment duration (sub-second precision matters; `4.7s` not `5s`)
- The animation's internal timing (entrances, holds, transitions) fills the window without dead time
- For short segments (<2s), the `html-animation` skill's defaults (300–800ms entrance delay, 1–2s end hold) won't fit. The orchestrator must communicate "compress timing" downstream
- For long segments (>15s), single-shot animations get boring; consider sub-phasing or pacing guidance

**3. Generation.** For each storyboard tuple, invoke the `html-animation` skill's conventions to produce one HTML file. Maintain visual continuity across the set (`html-animation`'s `### Multi-animation runs` section already prescribes this — match palette, typography, surface conventions).

**4. Assembly.** After `h2v export`:
- Concatenate per-segment MP4s with `ffmpeg`'s `concat` demuxer (segments share codec/resolution by construction, so re-encode isn't required)
- Mux the original audio over the silent video track (h2v's recordings have no audio)
- Watch for drift: rounding errors in segment durations vs. transcript timestamps accumulate over long voice-overs. Anchor the final pass to the audio track's actual duration

### Bundle vs. files for the intermediate animations

h2v supports two input shapes — individual files in a directory, or a single bundle file with `ANIMATION_START`/`ANIMATION_END` markers. h2v's docs prefer files when both options are available, but the orchestrator is generating programmatically — the file-vs-bundle ergonomics differ:

- **Files**: easier human inspection and selective re-generation; bigger working-tree footprint
- **Bundle**: cleaner programmatic generation; harder to iterate on a single animation

Default to files (matches the existing `html-animation` skill's preference); revisit if the working-tree noise becomes a problem.

### Open questions to resolve during planning

- Sequential generation (lower memory, longer wall time) vs. batch-then-export with `--concurrency`? See this repo's `SKILL.md` for h2v's parallel guidance.
- Iteration loop: "re-do animation for segment 5" should be cheap; "re-time everything because I re-recorded the audio" needs more thought. Re-storyboard from scratch, or diff the new transcript against the old?
- Pacing of pauses: when the transcript has a 5-second silence, does the orchestrator hold the previous animation, generate an "ambient" animation, or ask?
- Music/SFX support, or narration track only?
- Failure modes: what happens when one animation in a 30-segment run fails to export? Skip and stitch the rest? Hard fail?
- Storyboard review step: does the orchestrator show the storyboard to the user for approval before generating 30 animations, or commit and let them iterate after? (Strongly recommend the former — a 30-animation batch is expensive in tokens and wall time.)

### Useful starting reading

- This repo's `SKILL.md` — especially `## Multi-animation runs` (visual continuity) and `## Video export` (h2v-duration semantics, bundle handling, concurrency)
- This repo's `CLAUDE.md` — sync-audit workflow, link-stability convention
- h2v: https://github.com/drewharvey/html-to-video — see `docs/authoring.md` (bundle format, meta tags) and `docs/cli.md` (CLI flags, output paths, parallel recording)
- Whisper: https://github.com/openai/whisper
- `ffmpeg` `concat` demuxer documentation (for the assembly step)

---

## Project-level decisions still open

- **Inline Whisper or extract it?** This document assumes extraction (3-skill model). If the user decides Whisper handling is small enough to inline in the orchestrator, drop `whisper-transcribe` and fold its content into `voice-over-to-video`. The break-even is whether you can name a second consumer for the transcribe step (subtitles, meeting notes, podcast indexing) — if yes, extract; if no, inline.
- **Repo strategy.** Each skill in its own repo (matching this project) keeps install/sync-audit uniform; a monorepo with subdirectories is also defensible. Pick based on whether you expect the skills to evolve at very different rates.
- **Where this file lives long-term.** Currently in `claude-html-animation-skill/` because that's where the conversation started. Once the new repos exist, consider moving this to a top-level meta-repo or deleting it (the per-skill `SKILL.md` files become the source of truth).
