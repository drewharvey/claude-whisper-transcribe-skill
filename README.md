# whisper-transcribe

A Claude Code skill that drives the local [OpenAI Whisper](https://github.com/openai/whisper) CLI to turn an audio file into a timestamped transcript. Install it once and it triggers automatically whenever you ask Claude to transcribe a recording, generate subtitles, or produce a transcript with timestamps for downstream tooling.

The output is JSON by default — segments with `start` / `end` times in seconds and the spoken text — because that's the shape downstream pipelines (subtitling, video assembly, indexing) actually consume. Subtitles (`srt`, `vtt`) and plain text are one extra flag away when you ask for them.

The normal loop: hand Claude an audio file, get back a JSON transcript in a clean output directory, hand the JSON to whatever's next.

## What it does

When you ask Claude Code to transcribe audio — "transcribe this voice memo," "what does this recording say," "give me a timestamped transcript of meeting.mp3" — this skill activates and guides Claude to:

- Check that `whisper` and `ffmpeg` are installed before doing anything (and offer to install them if not, with your confirmation)
- Pick a sensible default model (`base`) and bump up only when accuracy, language, or audio quality demands it — never silently using `large`
- Always emit JSON so downstream tooling gets structured per-segment timestamps, not formatted text
- Write outputs to an explicit directory rather than scattering files across your working tree
- Pass `--language` only when you've named one; otherwise let Whisper auto-detect
- Warn before kicking off slow combinations (long audio + medium/large model + CPU)

## Prerequisites

This skill drives the Whisper CLI; it doesn't include it. You'll need:

- **Python 3.8+** and `pip`
- **`openai-whisper`**: `pip install -U openai-whisper`
- **`ffmpeg`** on your `$PATH` (Whisper uses it for audio decoding)

The skill checks for both before its first transcription in a session and offers to install them if missing. It won't install without your confirmation — `pip install` and package-manager commands mutate your environment.

## Install

The skill's `name:` field is `whisper-transcribe`, so it must be installed at `~/.claude/skills/whisper-transcribe/` regardless of what this repo's directory is called.

These instructions assume macOS or Linux with a POSIX shell (zsh, bash). On Windows, use WSL or substitute the equivalent PowerShell commands (`New-Item -ItemType SymbolicLink`, etc.).

If you've never installed a Claude Code skill before, the skills directory may not exist yet. Create it once:

```bash
mkdir -p ~/.claude/skills
```

### For personal use (all projects)

The simplest install — clone directly into your skills directory with the correct target name:

```bash
git clone https://github.com/drewharvey/claude-whisper-skill.git ~/.claude/skills/whisper-transcribe
```

If you want to edit the skill while it's installed, clone anywhere and symlink it into the skills directory. **The `cd` step matters** — without it, `$(pwd)` won't point at the cloned repo and the symlink will be broken:

```bash
git clone https://github.com/drewharvey/claude-whisper-skill.git
cd claude-whisper-skill
ln -s "$(pwd)" ~/.claude/skills/whisper-transcribe
```

If you'd rather use an absolute path (no `cd` required):

```bash
ln -s /absolute/path/to/claude-whisper-skill ~/.claude/skills/whisper-transcribe
```

Either way, the symlink means edits to `SKILL.md` take effect immediately — Claude Code reads the file fresh each time the skill is invoked.

To verify the symlink is good, run `ls -la ~/.claude/skills/whisper-transcribe/` — you should see `SKILL.md` listed. If you get "No such file or directory," the symlink is broken (it points at a path that doesn't exist); `rm` it and try again.

### For a specific project

Put the skill inside your project's `.claude/skills/` directory. Anyone who clones the repo gets the skill automatically:

```bash
mkdir -p your-repo/.claude/skills/whisper-transcribe
cp SKILL.md your-repo/.claude/skills/whisper-transcribe/
```

### After installing

**Start a new Claude Code session.** Skills are registered when a session starts — an existing session won't pick up a new install. Once registered, edits to `SKILL.md` take effect on the next skill invocation without needing another restart.

## Update

How you update depends on how you installed.

**Symlinked install** — pull in your clone; the symlinked install picks up the new `SKILL.md` immediately:

```bash
cd /path/to/claude-whisper-skill   # wherever you cloned
git pull
```

**Direct clone into skills directory** — pull from inside the install location:

```bash
cd ~/.claude/skills/whisper-transcribe
git pull
```

**Project-scoped install (copied `SKILL.md`)** — copy the updated file in and commit:

```bash
# from the cloned repo:
cp SKILL.md /path/to/your-repo/.claude/skills/whisper-transcribe/
```

## Uninstall

**Symlinked install** — remove the link only (your clone stays put):

```bash
rm ~/.claude/skills/whisper-transcribe
```

**Direct clone into skills directory** — delete the installed copy:

```bash
rm -rf ~/.claude/skills/whisper-transcribe
```

**Project-scoped install** — delete the skill directory from the project and commit so teammates' next pull removes it on their side too:

```bash
rm -rf your-repo/.claude/skills/whisper-transcribe
```

## Verify it works

Start a new Claude Code session and try:

```
Transcribe this audio file with timestamps: path/to/some-recording.mp3
```

Claude should check that `whisper` and `ffmpeg` are available, choose `base` as the model, and run `whisper <file> --model base --output_format json --output_dir <dir>`. The output is a JSON file with `text`, `segments[]` (each with `start` / `end` / `text`), and detected `language`.

## What the skill covers

The `SKILL.md` instructs Claude on:

**Install check** — confirm `whisper` and `ffmpeg` are on `$PATH` before doing anything; never `pip install` without confirmation.

**Model selection** — a model ladder (`tiny`, `base`, `small`, `medium`, `turbo`, `large`) with explicit when-to-use rules, defaulting to `base` and escalating only when warranted.

**Invocation** — a minimal four-flag canonical command (`--model`, `--output_format json`, `--output_dir`, optional `--language`) with deliberate omission of everything else.

**Output contract** — JSON shape (`text`, `segments[]` with `start`/`end`/`text`, top-level `language`) passed through unchanged for downstream consumers.

**Long-file handling** — warn on slow combinations (long audio × big model × CPU); don't chunk; don't poll.

**Common mistakes** — explicit list: writing to cwd, defaulting to `large`, emitting plain text when JSON was needed, reformatting the JSON, installing without confirmation.

## Pipeline composition

This skill is one part of an audio-to-video pipeline:

1. **`whisper-transcribe`** (this skill) — audio → timestamped JSON
2. **[`html-animation`](https://github.com/drewharvey/claude-html-animation-skill)** — animation briefs → HTML/CSS/JS animations → MP4 via `h2v`
3. **`voice-over-to-video`** — orchestrates the above plus `ffmpeg` to assemble a finished animated video from a voice-over track

Each skill is independent — install only the ones you need. They compose by Claude using all three when the task requires it.

## Development

### File structure

```
claude-whisper-skill/
├── SKILL.md       # The skill instructions (this is the only required file)
├── CLAUDE.md      # Sync-audit workflow for keeping the skill aligned with Whisper upstream
├── README.md      # This file
└── LICENSE        # MIT
```

### Editing the skill

Edit `SKILL.md` directly. If you installed via symlink, changes take effect in your current Claude Code session without restarting.

Key areas you might want to customize:

- **Default model** — Currently `base`. If you routinely transcribe noisy or accented audio, bump the default to `small` or `medium`.
- **Default output directory** — The skill defaults to "an explicit directory you name." If you have a preferred location (e.g. `~/transcripts/`), bake that in.
- **Always-on flags** — If you always want `srt` output for subtitles in addition to `json`, add `--output_format all` (or both formats) to the canonical invocation.

### Testing changes

After editing `SKILL.md`, test with a few prompts on a short audio clip:

```
Transcribe foo.mp3
```

```
Get a transcript with timestamps from this Spanish recording
```

```
What does this voice memo say? Use a more accurate model, the audio is noisy.
```

Check that the output follows your updated guidelines: correct model picked, JSON emitted, output written to a clean directory, language flag passed only when warranted.

### Skill triggering

The skill's `description` field in the YAML frontmatter controls when Claude activates it. It triggers on transcription-shaped requests (transcribe, transcript with timestamps, convert recording to text, generate subtitles) and explicitly does not trigger on live transcription, music analysis, TTS, or audio editing.

If the skill triggers too often or not enough, edit the `description` field. Making it more specific narrows triggering; making it broader widens it.

### Keeping aligned with Whisper

`SKILL.md` mirrors parts of Whisper's CLI surface — model names, install command, JSON schema, flag names. Whisper evolves; the mirror drifts. See `CLAUDE.md` for the sync-audit workflow that catches drift before it reaches users.

## Sharing

### GitHub

Push this repo and others install with:

```bash
git clone https://github.com/yourname/claude-whisper-skill.git ~/.claude/skills/whisper-transcribe
```

### Zip file

From the parent directory:

```bash
zip -r claude-whisper-skill.zip claude-whisper-skill/
```

Recipients unzip and rename the directory to match the skill name:

```bash
unzip claude-whisper-skill.zip
mv claude-whisper-skill ~/.claude/skills/whisper-transcribe
```

## Limitations

This skill drives the Whisper CLI; it inherits Whisper's strengths and weaknesses. Notably:

- **Word timings are approximate.** With `--word_timestamps True` Whisper reports each word's start and end to roughly a tenth of a second: enough to sync visuals or cut on words, not sample-accurate like forced alignment (WhisperX), which this skill doesn't reach for.
- **Not real-time.** Whisper transcribes recorded files, not live streams. The skill explicitly does not activate on live-transcription requests.
- **CPU is slow at the bigger models.** `medium` / `large` / `turbo` on CPU is minutes-to-hours per hour of audio. The skill warns before slow combinations but it can't make CPU faster.
- **Hallucination on silence.** Whisper sometimes invents text during long silences. If a transcript has implausible content in known-quiet stretches, that's why; re-running with a different model or VAD-preprocessing the audio can help.

## License

MIT
