# Blink & Attention Signal Extraction

Reliability analysis of the eye-aspect-ratio (EAR) signal I originally implemented in
real-time C++ (OpenCV/dlib) for a haptic assistive wearable at TEAM HART (team code not
public). This repo is a fresh, self-contained MediaPipe Face Mesh implementation that
quantifies how reliable the blink signal actually is: it extracts EAR from a single
continuous webcam take, detects blinks, and analyses false alarms across baseline,
talking, and looking-down segments.

## Run it

Use **Python 3.11** — current MediaPipe (0.10.x, Tasks API) installs cleanly there:

```bash
conda create -n blink python=3.11 -y
conda activate blink
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

Drop your single continuous clip in `videos/session.mp4` (see the notebook's config cell),
fill in your per-segment ground-truth blink counts, and run top to bottom. The notebook
auto-downloads the `face_landmarker.task` model on first run.

The raw video is **not** committed (privacy) — only the extracted per-frame signal
`ear_signals.csv` is published. On a fresh checkout the notebook loads that CSV directly
and reproduces every plot and table without the original video.

## Result

Across a 51.5s take (baseline → talking → looking-down), blink detection is near-perfect at
baseline (11 detected vs 10 true) but **collapses when looking down at a phone**: median EAR
drops from ~0.35 to **0.039**, so the eyes read as continuously closed and 10 real blinks
register as 1. No threshold recovers them — the headline failure mode of a naive EAR metric.

_(add the EAR-over-time plot image here)_
