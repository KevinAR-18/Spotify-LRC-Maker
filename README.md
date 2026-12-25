# Spotify LRC Maker

Spotify LRC Maker is a Windows desktop editor for creating and correcting line-synced `.lrc` lyric files while following Spotify Desktop playback. It reads the local Windows media session, so normal timestamping does not require Spotify credentials or a login flow.

## Preview

From plain lyrics to a saved `.lrc` file in three steps. The clips show the app's own interface with simulated Spotify playback (sped up) and sample lyrics written for this demo.

### Write the Lyrics

Start a new LRC, type or paste one lyric per line, then continue to timestamp mode.

![Animated preview of creating a new LRC and entering lyrics](assets/screenshots/write-lyrics.gif)

### Stamp While the Song Plays

Press `Space` as each line is sung to capture its timestamp.

![Animated preview of stamping lyric lines with the Space key during playback](assets/screenshots/timestamp-mode.gif)

### Fine-Tune, Check, and Save

Nudge single lines, shift every timestamp at once, run **Quality Check**, and save.

![Animated preview of adjusting timestamps, running Quality Check, and saving the LRC file](assets/screenshots/fine-tune-and-save.gif)

## Requirements

- Windows 10 or Windows 11.
- Spotify Desktop for playback control and timestamp capture.
- Python 3.10 or newer.
- Internet access only when using the optional LRCLIB import.

## Setup

`requirements.txt` contains only the packages required to run or build the application.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

Start Spotify Desktop and play a track before opening the timestamp screen. The app locks the current track on entry; if Spotify changes tracks, confirm the relock prompt before continuing to stamp.

## Main Workflow

1. Choose **New LRC**, open an existing file, drop an `.lrc` / `.txt` file onto the app, or optionally import from LRCLIB.
2. Edit lyric text. Existing matching lines preserve their timestamps.
3. Set an optional capture offset, then continue to timestamp mode.
4. Press `Space` to stamp the next unstamped line. The list scrolls to keep the active line in view. Use per-line controls or **Shift all** to correct timing.
5. Run **Quality Check**, then save. Unstamped lines are intentionally omitted from the exported LRC after confirmation.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Space` | Stamp the next unstamped line in timestamp mode |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Ctrl+I` | Import from LRCLIB |
| `Ctrl+Shift+Q` | Quality Check |
| `F11` | Toggle fullscreen |

## LRCLIB

LRCLIB import is optional. The application sends only the current Spotify title and artist to the LRCLIB search endpoint when you explicitly request an import. Search results are shown in a picker; nothing replaces the current draft until you select a result and confirm. The app continues to work fully offline for manual editing and timestamping.

## Build

Use the included build script from a prepared virtual environment:

```bat
build.bat
```

The executable is created at `dist\Spotify LRC Maker.exe`. Release notes are in [docs/releases](docs/releases).

## Development And Tests

`requirements-dev.txt` installs the runtime packages above plus development-only tools (`pytest` and `ruff`). It is not required to run the app.

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m ruff check src tests
.\.venv\Scripts\python.exe -m pytest
```

## License

MIT License. See [LICENSE](LICENSE).
