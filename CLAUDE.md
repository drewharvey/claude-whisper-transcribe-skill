# Project Guidance

This is a Claude Code skill that drives the [OpenAI Whisper](https://github.com/openai/whisper) CLI to transcribe audio files into timestamped JSON transcripts.

Whisper is the upstream this skill depends on. Many pieces of information in `SKILL.md` — model names, VRAM/parameter counts, install command, CLI flag examples, JSON output schema, default behavior — were copied or derived from Whisper's docs and CLI surface.

## Tasks

### Sync audit (review Whisper for drift)

**Why:** Whisper evolves — new models land (`turbo` was added after `large-v3`), defaults change (Whisper's own default model is now `turbo`, not `small`), and CLI surfaces shift over time. Content in `SKILL.md` that mirrors Whisper drifts as Whisper changes. Drift means the skill instructs Claude using stale or wrong information — a wrong model in a recommendation, a flag that no longer exists, an outdated VRAM estimate. A periodic sync audit catches the drift before it leaks into user-facing transcripts.

**How:**

1. Fetch Whisper's current docs from https://github.com/openai/whisper. Start with the README.
2. Run `whisper --help` against the installed CLI to capture the live flag surface — README content is incomplete (output flags and the JSON schema aren't documented in the README itself).
3. Walk `SKILL.md` identifying every piece of Whisper-derived content. Categories to check:
   - Model ladder: names, parameter counts, VRAM estimates, English-only `.en` variants, presence of `turbo` and any newer additions
   - Whisper's *own* default model when `--model` is omitted (currently `turbo`)
   - Install command (`pip install -U openai-whisper`) and `ffmpeg` prerequisite
   - CLI flags used in this skill: `--model`, `--output_format`, `--output_dir`, `--language`, `--task`, `--word_timestamps`, `--initial_prompt`, `--carry_initial_prompt`
   - Accepted values for `--output_format` (`txt`, `vtt`, `srt`, `tsv`, `json`, `all`)
   - JSON output schema: `text`, `segments[]` (`id`, `start`, `end`, `text`, `avg_logprob`, `no_speech_prob`, `seek`, `tokens`, `temperature`, `compression_ratio`), top-level `language`; with word timestamps, `segments[].words[]` (`word`, `start`, `end`, `probability`)
4. Compare each piece against the current upstream. Note drifts with `file:line` references.
5. Surface findings to the user before editing. Don't apply changes unprompted.
6. When fixing drifts, fix the drifted *content* in this project. Don't retarget cross-repo links to deeper paths — see [Linking to Whisper](#linking-to-whisper) below.

**Out of scope:** Original guidance authored by this skill — model-selection heuristics, the "always emit JSON" stance, output-directory hygiene, long-file warnings, common-mistakes list. None of that depends on Whisper's docs and none of it needs upstream review.

## Conventions

### Linking to Whisper

When `SKILL.md` or `README.md` cross-references Whisper, link to the top-level repo at https://github.com/openai/whisper — not to specific files inside the repo. Whisper's file layout can change; deep links break when files are renamed or merged. The repo root is a stable entrypoint and the extra navigation hop is negligible.

If a sync audit finds drift, fix the drifted content here — don't migrate the link.
