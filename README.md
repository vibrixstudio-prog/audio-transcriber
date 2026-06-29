# Smart Timestamps — Audio Transcriber

Transcribe any audio with precise **per-word and per-segment timestamps** and **natural-pause detection**. Drag-drop a file → get a clickable, audio-synced transcript in seconds.

- **Local & private by default** — runs entirely on your machine with local Whisper.
- **Pluggable engine** — local Whisper (faster-whisper) or OpenAI Whisper API, switchable via config.
- **Smart timestamps** — every word is timestamped and clickable; click any word to jump to that moment.
- **Pause detection** — natural pauses (gaps between words) are detected and shown inline.

> Status: **POC / proof-of-concept** — a focused, polished local demo. Not multi-user, no auth, no persistence.

---

## Architecture

```
Browser (React + Vite + TS + Tailwind)  ──HTTP──▶  FastAPI backend (Python)
  • Dropzone (drag-drop upload)                    • POST /api/transcribe
  • AudioPlayer (HTML5 <audio>)                    • GET  /api/audio/{job_id}
  • Transcript (clickable, audio-synced)           • Provider layer (local Whisper | OpenAI API)
  • Export (.txt / .json / .srt)                   • Pause detection (gap-based post-processing)
```

## Prerequisites

- **Python 3.11+** (3.12 tested)
- **Node 18+** (26 tested)
- **ffmpeg** on your PATH (used by faster-whisper and pydub)
- *(optional)* `OPENAI_API_KEY` only if using the OpenAI engine

## Quick start

### 1. Backend
```bash
cd backend
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS/Linux
pip install -r requirements.txt
copy .env.example .env          # then edit if using the OpenAI engine
# On first run with the local engine, the Whisper model is downloaded automatically.
uvicorn app.main:app --reload --port 8000
```

### 2. Frontend
```bash
cd frontend
npm install
npm run dev
```
Open the printed URL (default http://localhost:5173). The Vite dev server proxies `/api/*` to the backend.

## Configuration (backend `.env`)

| Variable | Default | Description |
|---|---|---|
| `TRANSCRIPTION_ENGINE` | `local` | `local` (faster-whisper) or `openai` |
| `WHISPER_MODEL` | `base` | faster-whisper model size: `tiny`/`base`/`small`/`medium`/`large-v3` |
| `WHISPER_DEVICE` | `auto` | `auto`/`cpu`/`cuda` |
| `PAUSE_THRESHOLD_SEC` | `0.5` | gap (seconds) at/above which a natural pause is recorded |
| `MAX_AUDIO_MB` | `25` | upload size cap |
| `OPENAI_API_KEY` | *(unset)* | required only when `TRANSCRIPTION_ENGINE=openai` |

## License

MIT
