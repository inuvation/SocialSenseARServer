# SocialSenseAR Server

A GPU server that runs SAM3 text-prompted segmentation on incoming video frames and streams per-object masks + voice-driven effects back to a Meta Quest 3 (or webcam) client over WebSocket.

---

## Quick Start

```bash
pip install -r requirements.txt
cp .env.example .env                              # fill in GEMINI_API_KEY, OPENAI_API_KEY, HF_SAM_TOKEN
python -u -m server.main --device cuda            # run server on :8765
python -u -m server.test_client --show            # webcam client (keyboard)
python -u -m server.test_client --show --whisper  # webcam client + voice ("Hey Vibe, blur the laptop, thank you")
```

Open `http://localhost:8765/dashboard` for live FPS, active effects, and voice agent state.

---

## Structure

```
SocialSenseARServer/
├── server/
│   ├── main.py                 # Entry point + CLI
│   ├── config.py               # ServerConfig — all tunables in one place
│   ├── websocket_server.py     # WebSocket + protobuf + dashboard
│   ├── dashboard.py            # Dashboard HTML/JS
│   ├── test_client.py          # Webcam test client (no headset needed)
│   ├── pipeline/
│   │   └── orchestrator.py     # SAM background loop, tracking, RLE encoding
│   ├── vision/
│   │   ├── sam3_segmenter.py   # SAM3 PyTorch / TRT inference
│   │   └── sam3_trt.py         # TensorRT engine wrapper
│   ├── audio/
│   │   ├── voice_agent.py      # Wake-word gate + utterance assembler + planner
│   │   ├── transcriber.py      # OpenAI Whisper (cloud)
│   │   └── local_transcriber.py # faster-whisper (local)
│   ├── encoding/rle.py         # uint16 LE RLE mask format
│   └── proto/socialsense_pb2.py # Generated protobuf (Unity ↔ server contract)
├── deploy/
│   ├── app.py                  # Modal cloud deployment entry
│   ├── config.py               # Modal GPU / image / secret config
│   └── build_trt.py            # One-shot TRT engine build on Modal
├── config/                     # SAM3 metadata (TRT input shapes)
├── scripts/
│   ├── build_trt_engine.py     # Build FP32 TRT engine (local)
│   └── build_trt_int8.py       # Build INT8 TRT engine (local)
├── website/                    # Flask deployer UI (separate from server)
└── tests/                      # pytest suites + benchmarks
```

`server/config.py`, `server/proto/socialsense_pb2.py`, `server/encoding/rle.py`, and `server/websocket_server.py` are the contract files — changing them means updating the Unity C# side too.

---

## How It Works

1. The client (Quest or webcam) captures a frame, JPEG-encodes it, and sends a protobuf `ClientMessage` over WebSocket.
2. `websocket_server.py` parses the message and hands the JPEG bytes to `PipelineOrchestrator.process_frame`.
3. A background thread runs SAM3 continuously on the most recent frame; `process_frame` returns the cached mask set instantly.
4. The orchestrator tracks each mask across frames (centroid + IoU), encodes them as RLE, applies any active voice-commanded effects, and packages a `ServerMessage`.
5. Audio chunks from the client feed `VoiceAgent`, which uses Whisper for transcription and Gemini for command planning. New effects mutate the orchestrator's effect map and ride out with the next frame's response.
6. The client decodes the RLE masks, composites them with the camera passthrough, and renders the requested per-object effects.

---

## Tech Stack

| Component        | Stack                                                   |
|------------------|---------------------------------------------------------|
| Segmentation     | SAM3 (`facebook/sam3`), PyTorch, TensorRT               |
| Voice transcription | OpenAI Whisper (cloud) or `faster-whisper` (local)   |
| Voice planning   | Gemini 2.5 Flash (`google-genai`)                       |
| Transport        | `websockets`, protobuf                                  |
| Server runtime   | Python 3.12, asyncio                                    |
| GPU deployment   | Modal (`deploy/app.py`)                                  |
| Client           | Unity 6 (separate repo, included as submodule)          |

---

## CLI Flags

| Flag           | Default    | Description                                       |
|----------------|------------|---------------------------------------------------|
| `--host`       | `0.0.0.0`  | Bind address                                       |
| `--port`       | `8765`     | WebSocket port                                     |
| `--device`     | `cuda`     | `cuda` or `cpu`                                    |
| `--gpu-id`     | `0`        | GPU index                                          |
| `--no-audio`   | off        | Disable the voice agent pipeline                   |
| `--no-emotion` | off        | Disable emotion detection                          |
| `--stub`       | off        | Run without ML models (smoke testing)              |
| `--debug-view` | off        | Open an OpenCV preview window on the server        |
| `--metrics-log`| `None`     | JSONL path for per-frame metrics                   |

SAM resolution and confidence thresholds live in `server/config.py` (`sam3_resolution`, `sam3_confidence_threshold`).

---

## Environment Variables

Required:

| Variable          | Default | Description                                    |
|-------------------|---------|------------------------------------------------|
| `GEMINI_API_KEY`  | —       | Voice command planning + scene understanding    |
| `OPENAI_API_KEY`  | —       | Whisper transcription (when `transcriber_backend="cloud"`) |
| `HF_SAM_TOKEN`    | —       | Gated access for `facebook/sam3` on HuggingFace |

Optional:

| Variable        | Default | Description                              |
|-----------------|---------|------------------------------------------|
| `AUDIO_ENABLED` | `true`  | Set `false` to skip voice pipeline init  |
| `LOG_LEVEL`     | `INFO`  | Set `DEBUG` for per-stage timing logs    |

For Modal deployment, store the same keys in a Modal secret named `socialsense-secrets`.

---

## Modal Deployment

```bash
modal deploy deploy/app.py                         # deploy to Modal cloud
modal serve deploy/app.py                          # dev mode, hot reload
python -u -m server.test_client \                 # point a webcam at it
    --url wss://<your-modal-url>/ws --show
```

Pick a GPU via `MODAL_GPU=A10G` (default `A100`). See `deploy/config.py` for valid values.

---

## Key Docs

- `docs/RUNNING.md` — Modal + secrets setup
- `docs/BUILD.md` — TensorRT engine export
- `docs/VOICE_AGENT.md` — voice command syntax and examples
- `docs/TUNING_GUIDE.md` — perf tuning reference
- `docs/OPTIMIZATIONS.md` — SAM3 optimization history
