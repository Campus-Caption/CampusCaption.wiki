# Codebase map

The whole project is about 2,700 lines of Python, 1,450 lines of HTML / CSS / JavaScript and 650 lines of tests. This page tells you where
everything lives and how it is connected.

## Folder tree

```
main.py                      start the server: download the default model, then run uvicorn
run.bat                      Windows one-click start: venv, install, .env, main.py
requirements.txt             all dependencies (Voxtral packages are optional, commented out)
.env.example                 the settings people actually change
app/
  main.py                    FastAPI app, lifespan (start/stop managers), security headers, pages, /j/{code}
  api.py                     every REST + WebSocket endpoint, request bodies, lecturer password check
  config.py                  Settings (pydantic-settings, reads .env), LAN address detection
  desktop_overlay.py         native caption window (tkinter) + DesktopOverlayManager + remote polling
  stt/
    types.py                 SAMPLE_RATE, FRAME, SessionSettings (model, language, speaker labels)
    manager.py               SessionManager, CaptionSession, Channel, Subscriber, room codes
    recognizers.py           ChunkedRecognizer, LocalAgreement, clean() (hallucination / loop filter)
    segmenter.py             Segmenter: VAD probabilities -> Started / Cut / Dropped
    vad.py                   SileroVad (bundled ONNX model, onnxruntime)
    models.py                LOCAL_MODELS catalogue, FACTORIES, LocalModels (load once, inference thread)
    engines/
      parakeet.py            Parakeet TDT 0.6B v3 via sherpa-onnx + shared model download/unpack
      nemotron.py            Nemotron 3.5 ASR Streaming 0.6B via sherpa-onnx
      whisper.py             faster-whisper (CTranslate2), CUDA library setup, GPU probe with timeout
      voxtral.py             Voxtral Mini 4B Realtime via Transformers (NVIDIA GPU)
    assets/silero_vad_v6.onnx  voice activity model (MIT), bundled so VAD works offline
frontend/
  index.html                 lecturer console (data-page="console")
  watch.html                 students' phone view (data-page="watch")
  static/js/app.js           CaptionFeed (WebSocket client + Renderer) + consolePage() + watchPage()
  static/js/pcm-worklet.js   AudioWorklet: resample the microphone to 16 kHz PCM16, level meter
  static/css/console.css     console theme and layout
  static/css/watch.css       phone view, reader themes (dark / light / contrast) and text sizes
  static/img/                logo, favicon, icon sprite
tests/
  conftest.py                test settings + FakeEngine for every model (tests never download)
  fakes.py                   FakeEngine, synthetic speech/silence, PCM helpers
  test_app.py                end-to-end: API, password, phones, two mics, no audio on disk, overlay
  test_pipeline.py           segmenter, LocalAgreement, clean(), recognizer back-pressure, Silero
  test_model_quality.py      ranks the real downloaded models by WER and speed
  data/speech_en.wav         synthetic test sentence
docs/images/                 screenshots used by the README
```

## How the Python modules depend on each other

Arrows point from the importer to the imported module. There are no cycles; the speech code (`app/stt`) knows
nothing about HTTP.

```mermaid
flowchart TD
    main_py["main.py"] --> config
    main_py --> parakeet & nemotron
    app_main["app/main.py"] --> api & config & overlay & manager
    api["app/api.py"] --> config & overlay & manager & types
    overlay["app/desktop_overlay.py<br/>(standard library only)"]
    manager["stt/manager.py"] --> config & models & recognizers & types
    recognizers["stt/recognizers.py"] --> segmenter & vad & types
    segmenter["stt/segmenter.py"] --> types
    vad["stt/vad.py"] --> types
    models["stt/models.py"] --> config
    models -. "lazy import" .-> parakeet & nemotron & whisper & voxtral
    nemotron["engines/nemotron.py"] --> parakeet
    parakeet["engines/parakeet.py"] --> types
    whisper["engines/whisper.py"] --> types
    voxtral["engines/voxtral.py"] --> types
    types["stt/types.py"]
    config["app/config.py"]
```

Two design rules follow from this graph:

- **Engines are imported lazily** (inside the factory functions in `models.py`), so the server starts even when an
  optional runtime like PyTorch is not installed; the console then shows that model as "not installed".
- **`desktop_overlay.py` imports only the standard library at module level.** The same file is downloaded and run
  as a standalone script on a lecturer's laptop that does not have the project, see
  [[Desktop Overlay\|Desktop-Overlay]].

## Front-end structure

`app.js` is one script for both pages. The `<body data-page="…">` attribute decides which part runs.

```mermaid
flowchart LR
    subgraph app.js
        CF["CaptionFeed<br/>connect(): WebSocket + polling fallback<br/>Renderer: lines, live tail, speaker tags, scrollback"]
        CP["consolePage()<br/>settings, microphones, ingest sockets,<br/>share dialog, overlay button, transcript"]
        WP["watchPage()<br/>join form, reader settings,<br/>follow / jump to live, wake lock"]
    end
    CP --> CF
    WP --> CF
    CP -- "audioWorklet.addModule" --> W["pcm-worklet.js"]
```

The worklet has to be its own file: browsers load an AudioWorklet as a separate module. It averages the samples of
each step down to 16 kHz, converts to 16-bit PCM and posts 100 ms blocks together with an RMS level for the meter.

## Where do I change …?

| I want to … | Change |
|---|---|
| add a speech model | an entry in `LOCAL_MODELS` and `FACTORIES` (`app/stt/models.py`), an engine class with `transcribe(audio, language) -> str` in `app/stt/engines/`, the name in `LocalModel` (`app/stt/types.py`) |
| make captions appear sooner / later | `Segmenter(end_ms=…)` and the `ChunkedRecognizer` arguments (`partial_interval`, `partial_min_s`, `max_utterance_s`), see [[Speech Pipeline\|Speech-Pipeline]] |
| filter another hallucinated phrase | `_HALLUCINATIONS` in `app/stt/recognizers.py` |
| change how captions look in the console | `frontend/static/css/console.css` (`.preview`, `.cap-line`) |
| change the phone reading themes | `frontend/static/css/watch.css` (`body[data-theme=…]`, `body[data-size=…]`) |
| add a setting | a field on `Settings` in `app/config.py`, a line in `.env.example` |
| add an endpoint | `app/api.py`; protect it with `Depends(require_lecturer)` or use `owned_session` |
| change the desktop bar | `DesktopOverlayApp` in `app/desktop_overlay.py` |

## HTTP API

All paths start with `/api`. "Lecturer" means the `X-Lecturer-Secret` header is required when `LECTURER_SECRET` is set.

| Method | Path | Who | Purpose |
|---|---|---|---|
| GET | `/health` | public | liveness check |
| GET | `/captions/engines` | public | models (available, loading state, size), defaults, `auth_required`, join address, `lan_ready`, desktop overlay status |
| POST | `/captions/session` | lecturer | create a session (optional `settings`), returns `session_id`, `code`, `join_url`, `settings` |
| GET | `/captions/join/{code}` | public | room code → `session_id` (accepts lower case, dashes, spaces) |
| GET | `/captions/session/{id}` | public | snapshot (status, settings, last 20 sentences, live lines) for polling clients |
| GET | `/captions/session/{id}/qr.svg` | public | QR code of the join link |
| PATCH | `/captions/session/{id}/settings` | lecturer | change model, language or speaker labels while running |
| POST | `/captions/session/{id}/clear` | lecturer | clear the screen everywhere |
| GET | `/captions/session/{id}/transcript` | lecturer | plain-text transcript (`captions.txt`) |
| DELETE | `/captions/session/{id}` | lecturer | end the session for everyone and delete its text |
| POST | `/captions/session/{id}/desktop-overlay` | lecturer, this computer | open the native caption bar |
| DELETE | `/captions/desktop-overlay` | lecturer, this computer | close it |
| GET | `/captions/session/{id}/desktop-overlay.pyw` | lecturer | the caption bar as a standalone script for another computer |

Pages: `GET /` (console), `GET /watch` (phones), `GET /j/{code}` (QR target, redirects to `/watch?session=…`).

## WebSockets

### `/api/captions/ws/ingest/{id}?mic=1|2`: microphone in

| Direction | Message | Meaning |
|---|---|---|
| → server | `{"type":"auth","secret":"…"}` | first message, only when a password is set |
| ← client | `{"type":"ready"}` | socket accepted, audio may follow |
| → server | `{"type":"start"}` | start recognition (loads the model if needed) |
| ← client | `{"type":"started","mic":1}` / `{"type":"start_failed","message":…}` | |
| → server | binary | 16 kHz mono PCM16 little-endian, ≤ 64 KB per frame |
| → server | `{"type":"ping"}` | every 4 s |
| ← client | `{"type":"pong","stats":{…}}` | sentences, average delay, backlog, dropped seconds |
| → server | `{"type":"stop"}` | finish the last sentence, then |
| ← client | `{"type":"stopped","mic":1}` | |

Close codes: `4401` wrong password, `4404` unknown session, `4409` this microphone is already streaming,
`4422` no such microphone slot, `1009` frame too large.

### `/api/captions/ws/listen/{id}?words=N`: captions out

`words=N` (phones use 100) makes the first snapshot hold the newest sentences that together have at least N words
instead of the last 20 sentences. Events:

| `type` | Fields | Meaning |
|---|---|---|
| `snapshot` | `status`, `settings`, `history[]`, `live[]`, `cleared_upto`, `code` | full state, first message and after reconnects |
| `partial` | `utterance`, `speaker`, `committed`, `tentative` | the sentence being spoken; `committed` words never change again |
| `final` | `utterance`, `speaker`, `text`, `start`, `end`, `latency` | the finished sentence; empty `text` means "drop this line" |
| `settings` | `settings` (model, language, `speakers`, `multi_mic`) | labels and whether to show them |
| `status` | `state` (`idle` / `loading` / `listening` / `error`), `message`, `progress` | model loading progress and errors |
| `clear` | | the lecturer cleared the screen |
| `ended` | | the session is over |
| `error` | `message`, `soft` / `fatal` | recognition problem, or the session does not exist |

Sentence ids (`utterance`) are unique within a session across both microphones.

## Configuration

Read from environment variables or `.env` by `app/config.py`:

| Variable | Default | Meaning |
|---|---|---|
| `LECTURER_SECRET` | empty | password for the lecturer controls; empty = none |
| `HOST` / `PORT` | `0.0.0.0` / `8080` | `127.0.0.1` keeps the server to this computer |
| `PUBLIC_URL` | empty | address in the join link and QR code; empty = detected LAN address |
| `STT_LOCAL_MODEL` | `parakeet` | `nemotron`, `parakeet`, `whisper-turbo`, `whisper-small`, `voxtral` |
| `STT_DEFAULT_LANGUAGE` | `de` | `auto` or a two-letter code |
| `STT_MODEL_DIR` | `./data/models` | where models are downloaded |
| `STT_DEVICE` | `auto` | `auto`, `cuda` or `cpu` for Whisper and Voxtral |
| `STT_PRELOAD` | `true` | load the default model at start-up |
