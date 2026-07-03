<div align="center">

# SocialSenseAR

**Real-time AR object segmentation for Meta Quest 3, controlled by voice.**

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![SAM3](https://img.shields.io/badge/Model-SAM3-purple.svg)](https://huggingface.co/facebook/sam3)
[![TensorRT](https://img.shields.io/badge/GPU-TensorRT-76B900.svg)](https://developer.nvidia.com/tensorrt)

Say *"Hey Vibe, blur the laptop, thank you"* — the object blurs in your headset in real time.

</div>

---

## How It Works

The Quest streams passthrough camera frames over WebSocket to a Python GPU server. SAM3 segments the scene continuously; masks are tracked across frames and RLE-encoded; the client renders them as world-locked overlays with per-object effects. A voice agent (Whisper + Gemini) turns spoken commands into effects.

```
Quest 3 / Webcam                        GPU Server
┌──────────────────┐    WebSocket    ┌──────────────────────────┐
│ Camera JPEG      │ ───────────────>│ SAM3 segmentation (TRT)  │
│ + mic audio      │    protobuf     │ Tracking + RLE encoding  │
│ Overlay render   │ <───────────────│ Voice agent (Gemini)     │
└──────────────────┘                 └──────────────────────────┘
```

## Features

- **Text-prompted segmentation** — SAM3 with TensorRT acceleration (FP16 / INT8)
- **Voice control** — wake-word gate → Whisper transcription → Gemini command planning
- **Per-object effects** — blur, color, highlight, custom textures, applied per tracked segment
- **World-locked overlays** — capture-time pose reprojection to prevent angle-dependent drift
- **Live dashboard** — FPS, active effects, and agent state in a local OpenCV window
- **No headset needed** — webcam test client for local development

## Quick Start

Requires an NVIDIA GPU (CUDA) and gated access to [`facebook/sam3`](https://huggingface.co/facebook/sam3).

```bash
pip install -r requirements.txt
cp .env.example .env        # add GEMINI_API_KEY, OPENAI_API_KEY, HF_SAM_TOKEN

python -u -m server.main --device cuda    # server on :8765
python -u -m server.test_client --show    # webcam client (voice on by default)
```

Run `python -m server.main --help` for all flags; every tunable lives in `server/config.py`.

## Cloud Deployment

Runs serverless on [Modal](https://modal.com) — store the same API keys in a Modal secret named `socialsense-secrets`.

```bash
modal deploy deploy/app.py
python -u -m server.test_client --url wss://<your-modal-url>/ws --show
```

## Testing

```bash
python -m pytest tests/test_voice_agent_smoke.py   # voice agent
python -m pytest tests/test_fps.py                 # FPS benchmark
```

## Structure

```
server/            Python server — WebSocket, SAM3 pipeline, voice agent, RLE
deploy/            Modal cloud deployment
scripts/           TensorRT engine builds
website/           Companion Flask app — deploy this server to Modal from a browser
docs/              Architecture, tuning, and build guides
```

## Tech Stack

SAM3 · PyTorch · TensorRT · OpenAI Whisper · Gemini · protobuf over WebSocket · Modal

---

<div align="center">
<sub>Built as a university project.</sub>
</div>
