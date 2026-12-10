# autoedit

Automatically generate MP4 videos from **audio narration**, **numbered sequential media**, and a **transcript**.

Each sentence in the transcript is mapped to one visual clip, then rendered into an MP4 with optional burned-in captions.

```text
audio narration + images 001.jpg, 002.jpg, ... + transcript
                              ↓
           Project Name.mp4  +  Project Name.timeline.json
```

## Features

- **PySide6** desktop GUI with settings sidebar, numbered media table, and image preview.
- Two timestamp sources: **Whisper** (automatic audio transcription) or **SRT files** (uses existing cue timestamps directly).
- Single `.txt` or `.srt` transcript workflow with no extra modes.
- Media ordering follows numeric prefixes in filenames (`001.jpg`, `002.jpg`, …).
- Automatic warnings for missing numbers, duplicate numbers, and unnumbered files.
- Automatic per-sentence caption generation with permanent burn-in support.
- Smooth zoom and pan motion presets on still images.
- JSON timeline manifest (`*.timeline.json`) as the single source of truth for re-rendering.
- Live progress reporting inside the application window.
- 100% local processing with no external cloud uploads.

## Requirements

- Windows 10 or 11
- Python 3.10+
- FFmpeg resolved in the following order:
  1. `AUTOEDIT_FFMPEG` environment variable
  2. `ffmpeg` on system `PATH`
  3. `imageio-ffmpeg` package (installed automatically as a dependency)

Whisper is only required when using `.txt` transcripts. First run downloads the model into `data/cache/whisper`.

## Installation

```powershell
git clone https://github.com/Jarotttttt/autoedit.git
cd autoedit
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
```

## Running the App

```powershell
autoedit
```

or:

```powershell
python -m autoedit
```

## Usage

1. Select your **audio narration** file.
2. Select the **media folder** containing numbered images or video clips.
3. Select a `.txt` or `.srt` **transcript** file.
4. Choose the **timestamp source**: Auto, Whisper, or SRT.
5. Configure project name, resolution, FPS, and output folder.
6. Click **Build Video** (*Buat video*).

**Auto** mode uses SRT timestamps when the transcript extension is `.srt`, and Whisper alignment when `.txt`.

Generated outputs in the target directory:

```text
output/
├── Project Name.mp4
└── Project Name.timeline.json
```

## Input Formats

### Media

```text
001.jpg
002.jpg
003.mp4
```

Supported image extensions: `.jpg .jpeg .png .webp .bmp .gif .tif .tiff`
Supported video extensions: `.mp4 .mov .mkv .avi .webm .m4v .wmv`

The media count must match the sentence count in the transcript; mismatches report a clear diagnostic message.

### `.txt` Transcript

```text
Have you ever wondered what happens next?
The world slowly fades into darkness.
```

Sentences are split on punctuation marks (`. ! ? … 。！？`), not newlines. `.txt` transcripts require Whisper for timestamp alignment.

### `.srt` Transcript

```srt
1
00:00:00,590 --> 00:00:04,050
Have you ever wondered what happens next?

2
00:00:04,050 --> 00:00:09,210
The world slowly fades into darkness.
```

Each cue represents one sentence. Gaps between cues are tightened automatically, overlaps are resolved, and cues exceeding audio length are trimmed.

## Project Structure

```text
src/autoedit/
├── core/      manifest, probe, scanner, numbering, planner
├── speech/    splitter, tokenizer, srt_parser, aligner, normalizer, whisper
├── render/    ffmpeg, filters, captions, renderer
├── app/       pipeline, settings
├── gui/       PySide6 window, theme, widgets
├── assets/    application icons and UI assets
└── runtime.py temporary paths, cache, and asset lookup
```

## Testing

```powershell
py -m pytest
```

## Building a Standalone `.exe`

Uses [PyInstaller](https://pyinstaller.org) in *onedir* mode, producing `dist\autoedit\autoedit.exe`:

```powershell
py -m pip install pyinstaller
.\build.ps1
```

Build configuration lives in `autoedit.spec` (bundles app icon, UI assets, FFmpeg, and the Whisper `small` model while trimming unused Qt components). The packaged output is ~870 MB; place the Whisper model under `src/autoedit/assets/models/small/` before building.

## Data Storage

Whisper caches, temporary artifacts, and preferences are stored in `data/` (git-ignored). Override the location using the `AUTOEDIT_DATA_DIR` environment variable.

## License

Released under the [MIT License](LICENSE).
