# HEIM_DSP — Chorus Clip Extractor

Simple Python pipeline to analyze a song, detect bar-aligned candidates, and export a high‑quality 20‑second stereo clip from the most “chorus‑like” section.

The core logic lives in `updateAudio.py`, which uses `librosa`, `numpy`, and `soundfile`.

## Requirements

- Python 3.9+ (tested with 3.10/3.11)
- Dependencies from `requirements.txt`
- Optional: `ffmpeg` for broader audio format support (WAV works without it)

## Quick Start

1) Clone the repository

```bash
git clone https://github.com/mattheim/HEIM_DSP.git
cd HEIM_DSP
```

2) Create a virtual environment and install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
pip install -r requirements.txt
```

3) Place your source audio

- Put your input file at `audio/HEIM_JT_remix_v3.wav`, or update the path in the script.

4) Run the program

```bash
python updateAudio.py
```

On success, you’ll see output similar to:

```
--- Results ---
Tempo Estimate: 124.25 BPM
Best Start Time: 85.40 sec
Score: 0.5321
Clip saved to: audio/JT_remix_clip.wav
```

The exported clip is saved as `audio/JT_remix_clip.wav` (stereo, 16‑bit PCM).

## Configuration

- Input/output paths: edit in `updateAudio.py`
  - `updateAudio.py:155` — `file_path = "audio/HEIM_JT_remix_v3.wav"`
  - `updateAudio.py:156` — `out_path = "audio/JT_remix_clip.wav"`
- Clip window and buffers:
  - `updateAudio.py:157` — `clip_duration = 20.0` (seconds)
  - `updateAudio.py:158` — `skip_end_buffer = 5.0` (avoid cutting too close to the end)
- Outro/intro safeguards (scoring rules):
  - `updateAudio.py:53` — `outro_cutoff = duration * 0.8` (avoid last 20%)
  - `updateAudio.py:60` — `if t < 20:` (skip first 20s as intro)

## Project Structure

- `updateAudio.py` — main analysis/extraction pipeline and entrypoint
- `requirements.txt` — Python dependencies
- `audio/` — input and output audio files

