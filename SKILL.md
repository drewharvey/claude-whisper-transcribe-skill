---
name: whisper-transcribe
description: Transcribe an audio file (mp3, wav, m4a, flac, etc.) into a timestamped transcript using the local OpenAI Whisper CLI. Trigger when the user asks to transcribe audio, get a transcript with timestamps, convert a voice memo or recording to text, find out what a recording says, generate subtitles or captions from audio, produce machine-readable transcript JSON for downstream processing, or get word-level timings (syncing animations, cues or captions to narration, cutting on words). Do not trigger for live/streaming transcription, music analysis (genre, beat, key detection), text-to-speech, or audio editing. Also trigger on meta-questions about the skill itself — "what can this skill do", "how do I use the whisper skill" — and answer from this file's contents.
---

# Whisper Transcribe Skill

Drive the local [OpenAI Whisper](https://github.com/openai/whisper) CLI to turn an audio file into a timestamped transcript. The canonical output is JSON — segments with `start` / `end` times in seconds and the spoken text — because that's what downstream tooling (subtitling, video pipelines, indexing) actually consumes.

## Before running: check it's installed

Whisper is a Python CLI; users install it themselves. Before the first transcription in a session, check whether it's on `$PATH`:

```bash
command -v whisper
```

Whisper also requires `ffmpeg` for audio decoding. Check that too:

```bash
command -v ffmpeg
```

If either is missing, tell the user what's required and offer to install it. The install steps:

```bash
pip install -U openai-whisper
# ffmpeg comes from the system package manager:
#   macOS:        brew install ffmpeg
#   Debian/Ubuntu: sudo apt install ffmpeg
#   Arch:         sudo pacman -S ffmpeg
#   Windows:      choco install ffmpeg   (or scoop)
```

Don't run `pip install` or any package-manager command without confirmation — both mutate the user's environment.

## Choosing a model

Whisper offers a ladder of models. Larger = more accurate, slower, more VRAM/RAM:

| Model | Params | VRAM | When to use |
|---|---|---|---|
| `tiny` / `tiny.en` | 39M | ~1 GB | Quick draft transcripts of clean English |
| `base` / `base.en` | 74M | ~1 GB | **Default.** Reasonable accuracy, fast on CPU |
| `small` / `small.en` | 244M | ~2 GB | Bump up when accuracy matters |
| `medium` / `medium.en` | 769M | ~5 GB | Noisy, accented, or multilingual audio |
| `turbo` | 809M | ~6 GB | Near-`large` accuracy at much higher speed (English-leaning) |
| `large` | 1550M | ~10 GB | Only when explicitly requested — slow, rarely needed |

Default to `base`. Bump to `small` or `medium` when the user mentions accuracy, non-English audio, accents, or noisy/low-quality recordings. For word-timed work (syncing to narration, cutting on words) start at `small.en` (English) or `small`: `base` drops and merges short words, and every missed word is a missed cue. Suggest `turbo` when the user wants high accuracy without the wall-time cost of `large`. Never default to `large`.

The `.en` variants are English-only and tend to outperform their multilingual siblings on English audio. Use them when the language is known to be English.

Whisper's *own* default (when `--model` is omitted) is now `turbo` — pass `--model` explicitly so the choice is deliberate and reproducible, not implicit.

## Invocation

The canonical command:

```bash
whisper <audio-file> --model base --output_format json --output_dir <dir>
```

Four flags, all deliberate:

- `--model <name>` — explicit per the model-selection rules above.
- `--output_format json` — always. JSON is the only format with structured per-segment timestamps suitable for downstream tooling. Other formats (`txt`, `srt`, `vtt`, `tsv`) are derived views; emit one of those *only* when the user explicitly asks for subtitles or a flat transcript.
- `--output_dir <dir>` — always. Whisper writes alongside the cwd by default; pass an explicit directory (e.g. `./transcripts/` or a temp dir the user named) so the working tree stays clean.
- `--language <code>` — only when the user names a language (e.g. `--language Japanese`, `--language es`). Otherwise let Whisper auto-detect. Auto-detection adds a few seconds of language-ID overhead but is robust.

Add `--word_timestamps True` whenever word timing matters: syncing animation cues or edits to narration, word-accurate captions, finding when a phrase is said. It adds a `words` list to every segment (see the output contract) at little extra cost.

When the audio uses names or jargon Whisper is likely to misspell (product names, APIs, people), pass them with `--initial_prompt "<short vocabulary sentence>"`. On its own the prompt only conditions the first 30-second window; add `--carry_initial_prompt True` so it applies to the whole file. Keep it to a short list of the terms that matter; it biases spelling, it doesn't add words that weren't said.

Add `--task translate` only if the user explicitly asks to translate non-English audio into English. Default behavior is transcription in the source language.

Do not pass other flags (temperature, beam size, condition_on_previous_text, etc.) unless the user describes a specific failure mode that those flags address.

## Output contract

Whisper writes one file per format into `--output_dir`, named after the input: `<basename>.json`, `<basename>.srt`, etc.

The JSON shape (the canonical machine-readable output):

```json
{
  "text": "Full transcript as one string.",
  "segments": [
    {
      "id": 0,
      "start": 0.0,
      "end": 4.32,
      "text": " First sentence of the audio.",
      "avg_logprob": -0.18,
      "no_speech_prob": 0.01,
      "...": "additional fields: seek, tokens, temperature, compression_ratio"
    }
  ],
  "language": "en"
}
```

`segments[].start` and `segments[].end` are seconds (float). Segment text is sentence-ish granularity. Don't reformat the JSON before handing it to downstream consumers; they expect Whisper's native shape.

With `--word_timestamps True`, each segment also carries its words:

```json
"words": [
  { "word": " First", "start": 0.0, "end": 0.42, "probability": 0.98 },
  { "word": " sentence", "start": 0.42, "end": 0.91, "probability": 0.95 }
]
```

Word times are seconds, accurate to roughly a tenth of a second (good enough to land a visual on a spoken word; not sample-accurate like forced alignment). Each `word` keeps its leading space and attached punctuation, and Whisper sometimes splits a word in two (`"25"`, `".3"`) or merges two (`"ObservabilityKit"`), so match phrases fuzzily (normalize case and punctuation, allow a split or merge) rather than by exact string.

## Long-file handling

Whisper handles long files internally; don't chunk. But warn the user before starting on slow combinations:

- A 1-hour file on `medium` CPU is ~30–60 minutes of wall time
- A 2-hour file on `large` CPU is hours
- GPU (CUDA) is auto-detected and dramatically faster

Surface the expected wall-time class before kicking off long jobs so the user can pick a smaller model or wait deliberately. Don't poll a running transcription; let it finish.

## After transcription

When the run completes, tell the user where the JSON landed and summarize: detected language, total duration, segment count. Open the file only if explicitly asked — JSON dumps aren't useful as auto-opened previews.

If the user asked for subtitles instead of structured data, re-run (or add to) the same command with `--output_format srt` or `--output_format vtt` and direct them to that file.

## Common mistakes to avoid

- **Letting Whisper write to cwd.** Always pass `--output_dir`. Stray `transcript.json` / `.srt` / `.vtt` / `.txt` files in the user's working directory are noise.
- **Defaulting to a large model.** `large` is slow and rarely the right first choice. Start at `base`, escalate only when warranted.
- **Emitting plain text when JSON was needed.** If the request hints at downstream programmatic use ("transcript with timestamps", "for the video pipeline", "to feed into…"), JSON is the only correct format.
- **Reformatting the JSON.** Pass through Whisper's native shape; downstream tools depend on it.
- **Word timing without `--word_timestamps True`.** Segment times are too coarse to sync anything to a word; re-run with the flag rather than interpolating inside segments.
- **Trusting spelling of names.** `small` hears "Vaadin" as "Voden" unless prompted; use `--initial_prompt` with `--carry_initial_prompt True` for known vocabulary.
- **`pip install`-ing without asking.** Whisper and its model weights are large; confirm before mutating the user's environment.
