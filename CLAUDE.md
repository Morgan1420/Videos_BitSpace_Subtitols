# BitSpace subtitle generator

Generates styled ASS subtitles for the "Building BitSpace" devlog from the voice recording, so Jan can import them into Kdenlive (26.08) instead of typing them by hand.

Jan's Kdenlive projects live in a separate repo. Never read, write or move anything there.

## Workflow

1. Jan finishes cutting a chapter in Kdenlive, then exports the VOICE ONLY (music and sound effects muted) as WAV to `videos/<episode>/<chapter>/voice.wav`.
2. `scripts/transcribe.py` makes `transcript.json` (word-level timings) and `transcript.txt` (readable text, for proofreading).
3. Jan proofreads `transcript.txt`.
4. `scripts/build_ass.py` makes `subtitles.ass` from the proofread text and the original word timings.
5. Jan imports it in Kdenlive (Project > Subtitles > Import Subtitle File, "import at timeline cursor position" with the cursor at the chapter start), then deletes the stretches that don't need subtitles.

Current scope: ONLY the default "subtitle alone" look. Later phases (do NOT build yet, but keep the code easy to extend): named layout presets such as right-of-demo and left-of-demo, a range file saying which time ranges use which layout, and a list of timestamps for every time Jan says "BitSpace" or "Jan".

## Ground rules

- Never modify `voice.wav`. Make a 16 kHz mono copy in `tmp/` (git-ignored) for Whisper.
- Use a project `.venv`. Do not install system packages or use sudo without asking.
- Jan's machine runs Linux with the open-source NVK graphics driver, so CUDA is probably not available. Plan for CPU transcription (faster-whisper, int8). Check with `nvidia-smi`, then benchmark and report real timings instead of guessing.
- The video is English. Set the language to `en`. Start by comparing `small.en` and `medium.en` on the first 30 seconds (speed and accuracy), then recommend one.
- Feed the `[terms]` of `glossary.txt` to Whisper as the initial prompt, and apply its `[replacements]` to the text.
- Keep scripts small, readable and in `scripts/`. Document each command at the bottom of this file once it exists.
- Work in stages. Stop at the end of each stage and wait for Jan.

## The default subtitle look

All numbers live in `style/style.json` (the single source of truth). See `reference/` for two screenshots of the previous video: one full sentence, one mid-sentence.

What the screenshots show:

- Text is ALL UPPERCASE, white, font "Hug Me Tight" (`style/fonts/`), size 80 on a 1920x1080 canvas at 60 fps.
- It is centered on screen, in at most 2 lines of roughly equal length (about 17-18 characters, 800 px, per line).
- The whole sentence (or half of a long sentence) is on screen together. Words appear one by one, in time with the speech.
- Layout is stable. In the mid-sentence screenshot the words not yet spoken are invisible but already take up space, so the lines do not jump. Because of that, build each chunk with ALL its words from the start and reveal them with transparency, not by adding text.
- Each word fades in. The whole chunk fades out together after its last word.

## Chunking rules

1. Split the word stream into sentences using Whisper's punctuation and pauses longer than `split_on_pause_ms`.
2. Measure text width with Pillow (`ImageFont`, the OTF at the style's font size). A chunk must fit in `max_lines` lines of at most `max_line_width_px`.
3. If a sentence doesn't fit, split it into chunks. Prefer commas and natural pauses, near the middle.
4. Break each chunk into lines with `\N`, balancing the line widths. Never rely on automatic wrapping.

## Timing rules

- A word starts fading in at its Whisper start time (keep a `word_offset_ms` setting, default 0, in case timestamps feel early or late).
- The chunk starts at its first word's start time. Its fade-out begins `hold_after_last_word_ms` after the last word ends and lasts `chunk_fade_out_frames`.
- If the next chunk would start before the fade-out ends, shorten the hold so chunks never overlap.
- Frames convert to ms using the style's fps (10 frames at 60 fps is about 167 ms).

## Rules for the .ass file (Kdenlive-safe)

- `PlayResX: 1920`, `PlayResY: 1080`, `WrapStyle: 2`, `ScaledBorderAndShadow: yes`.
- One `Style` line built from `style.json`: Fontname `Hug Me Tight`, size 80, white, alignment 5 (middle center), outline and shadow from the style.
- One `Dialogue` line per chunk. Kdenlive drops events that share the same start time, so never emit two events with the same start time. Each chunk starts at a different time anyway.
- Suggested tag recipe, to be verified by rendering: each word is written as `{\alpha&HFF&\t(a,b,\alpha&H00&)\t(c,d,\alpha&HFF&)}WORD`, where a-b is that word's fade-in and c-d the chunk's fade-out, in ms relative to the event start. This avoids mixing `\fad` with per-word `\t`. If it renders badly, find something that works, and tell Jan what changed.
- Dialogue times in ASS have centisecond precision. Round carefully so a rounding doesn't make events overlap or reorder words.

## Text rules

- Uppercase everything.
- Strip trailing commas, periods, semicolons and colons at the end of a chunk; keep `?`, `!` and apostrophes.
- `transcript.txt` has one sentence per line, with a `[mm:ss]` prefix for orientation. Jan edits the words. When building, align the edited words to the original word timings with `difflib`: replaced words inherit the original timing, inserted words get interpolated timing, deleted words are dropped. Print a short summary of the differences, and warn if more than 15% of the words changed.

## Testing before delivering

- Render test frames without Kdenlive: use ffmpeg with the libass `subtitles` filter over a dark background at 1920x1080, and export PNGs at: mid-sentence, a sentence fully shown, and a moment during the fade-out. Put them in `tmp/frames/`. Compare them with `reference/`.
- Check automatically that: no two events share a start time, no event overlaps the next, every line fits the max width, and the number of words matches the transcript.
- The final check is Jan importing the file into Kdenlive. Say exactly what to look at.

## Commands

(fill in as the scripts get created)
