# Architecture

CampusCaption is one Python process (FastAPI + uvicorn) that serves two web pages, a REST + WebSocket API and the
speech recognition itself. Browsers do the audio capture and the display; the server does everything in between.
There is no database: a session lives in memory for as long as the lecture needs it.

## System context

```mermaid
flowchart LR
    subgraph Lecturer["Lecturer's computer"]
        Console["Console page /<br/>(browser)"]
        Mic["Microphone<br/>AudioWorklet 16 kHz"]
        Overlay["Desktop overlay<br/>(tkinter window)"]
    end
    subgraph Server["CampusCaption server (Python)"]
        API["app/api.py<br/>REST + WebSockets"]
        STT["app/stt<br/>sessions + speech pipeline"]
        Models[("Local speech models<br/>data/models")]
    end
    Phones["Student phones<br/>/watch page"]

    Mic -- "PCM16 audio<br/>WebSocket /ws/ingest" --> API
    Console -- "control: start, settings,<br/>clear, end (REST)" --> API
    API --> STT --> Models
    STT -- "caption events<br/>WebSocket /ws/listen" --> Console
    STT -- "caption events<br/>WebSocket /ws/listen" --> Phones
    STT -- "JSON lines on stdin<br/>or HTTP polling" --> Overlay
```

- **Audio only goes in one direction:** from the lecturer's browser to the server. It is never sent onwards, never
  written to disk, and dropped as soon as a sentence is recognised.
- **Captions go to everyone:** the console preview, every phone and the desktop overlay all receive the same event
  stream.
- **The server can run on the lecturer's laptop** (CPU models are fast enough) **or on a GPU server.** On the THA GPU
  server (NVIDIA RTX 3070, 8 GB) the lecturer reaches it through an SSH tunnel, so the console sees
  `http://localhost:8080` and nothing is exposed to the internet.

## Server components

```mermaid
flowchart TB
    main["app/main.py<br/>FastAPI app, pages, /j/{code}"] --> api["app/api.py<br/>routes + WebSockets + auth"]
    main --> cfg["app/config.py<br/>Settings from .env"]
    api --> mgr["app/stt/manager.py<br/>SessionManager · CaptionSession<br/>Channel · Subscriber"]
    api --> ovl["app/desktop_overlay.py<br/>DesktopOverlayManager"]
    mgr --> rec["app/stt/recognizers.py<br/>ChunkedRecognizer<br/>LocalAgreement · clean()"]
    rec --> seg["app/stt/segmenter.py<br/>Segmenter"]
    rec --> vad["app/stt/vad.py<br/>SileroVad"]
    mgr --> models["app/stt/models.py<br/>LocalModels · FACTORIES"]
    models --> eng["app/stt/engines/<br/>parakeet · nemotron<br/>whisper · voxtral"]
    ovl -. "subscribes like a viewer" .-> mgr
```

| Layer | Responsibility |
|---|---|
| `app/main.py` | Creates the FastAPI app, starts the `SessionManager` and `DesktopOverlayManager` in the lifespan hook, adds security headers, serves `frontend/index.html` (`/`) and `frontend/watch.html` (`/watch`), redirects QR links `/j/{code}`. |
| `app/api.py` | Every HTTP and WebSocket endpoint, request bodies, the lecturer password check. Thin: it validates and hands over to the session objects. |
| `app/stt/manager.py` | The heart of the server. `SessionManager` owns all sessions and the models; a `CaptionSession` owns its microphones (`Channel`), its caption history, its viewers (`Subscriber`) and its status. |
| `app/stt/recognizers.py` | Turns a stream of audio into caption events for one microphone (`ChunkedRecognizer`). |
| `app/stt/models.py` | Loads each model once, shares it between sessions, runs inference on dedicated threads. |
| `app/stt/engines/*` | One thin adapter per model family; each exposes `transcribe(audio, language) -> str`. |
| `app/desktop_overlay.py` | The native caption window and the manager that starts it; see [[Desktop Overlay\|Desktop-Overlay]]. |

## What happens when the lecturer starts captions

```mermaid
sequenceDiagram
    autonumber
    participant B as Console (browser)
    participant A as app/api.py
    participant S as CaptionSession
    participant R as ChunkedRecognizer
    participant M as LocalModels
    participant V as Viewers (console, phones, overlay)

    B->>A: POST /api/captions/session (settings)
    A->>S: SessionManager.create() + room code
    A-->>B: session_id, code K7P-42Q, join_url
    B->>A: WebSocket /ws/listen/{id}
    A-->>B: snapshot
    B->>A: WebSocket /ws/ingest/{id}?mic=1
    B->>A: {"type":"auth","secret":…} (only if a password is set)
    A-->>B: ready
    B->>A: {"type":"start"}
    A->>S: begin(mic=1)
    S->>M: ensure(model) (load once, report progress)
    S->>R: new recognizer, replay up to 10 s of buffered audio
    A-->>B: started
    loop every 100 ms
        B->>A: binary PCM16 frame
        A->>S: feed()
        S->>R: feed() → VAD → segmenter
        R->>M: transcribe(growing sentence) (partials)
        R-->>S: partial / final events
        S-->>V: broadcast to every subscriber
    end
    B->>A: {"type":"stop"}
    S->>R: stop(flush) (last sentence is finished first)
    A-->>B: stopped
```

The console asks for the microphone before it opens the ingest socket, so a browser permission prompt never loses
audio. Audio that arrives while the model is still loading is buffered (at most 10 seconds) and replayed once the
recognizer is ready.

## What happens when a student joins

```mermaid
sequenceDiagram
    autonumber
    participant P as Phone
    participant A as Server
    participant S as CaptionSession

    P->>A: GET /j/K7P42Q (QR code) or type the code on /watch
    A-->>P: 303 → /watch?session={id}
    P->>A: WebSocket /ws/listen/{id}?words=100
    A->>S: subscribe(words=100)
    S-->>P: snapshot: the newest sentences totalling ≥ 100 words, live lines, status, cleared_upto
    loop while the lecture runs
        S-->>P: partial, final, settings, status, clear …
    end
    S-->>P: ended (lecturer pressed End session)
```

- If the WebSocket drops (a phone going through a tunnel, Wi-Fi switching), the page polls
  `GET /api/captions/session/{id}` every 1.5 s and reconnects with exponential back-off (0.5 s up to 8 s).
- Phones keep up to 500 words of scrollback across reconnects. Each snapshot carries `cleared_upto`, so a phone
  that was offline when the lecturer pressed *Clear screen* still removes those lines.
- The phone page asks for a screen wake lock so the display stays on during the lecture.

## Concurrency model

Everything that touches session state runs on **one asyncio event loop**, so sessions need no locks apart from one
`asyncio.Lock` per session that serialises starting and stopping recognizers. Blocking work runs on threads:

| Thread | Owner | Why |
|---|---|---|
| event loop | uvicorn | WebSockets, VAD (≈ 0.1 ms per 32 ms frame), segmenting, fan-out |
| `stt-infer` (1 thread) | `LocalModels` | Every `transcribe()` call of every session. CPU inference already uses all cores, so two decodes at once would only make both slower; one queue keeps the order fair. |
| `stt-load` (1 thread) | `LocalModels` | Model download and loading, so a model that is still downloading never blocks captions that already run. |
| GPU probe thread | `WhisperEngine` | A test inference with a 30 s timeout, because a half-working CUDA install can hang instead of failing. |
| overlay reader | `DesktopOverlayApp` | Reads caption events from stdin / HTTP while tkinter owns the main thread. |

Back-pressure is designed in at three places, so a slow computer degrades gracefully instead of falling further and
further behind:

1. **At most one preview decode in flight** per microphone, and its cadence adapts to how long decodes take
   (`ChunkedRecognizer._maybe_partial`).
2. **Finished sentences have priority:** previews pause while two or more finished sentences wait, and waiting
   sentences are decoded together in one call (up to 22 s of audio), because Whisper-style models cost about the
   same for 3 s as for 25 s.
3. **Viewers never slow the server:** each `Subscriber` has its own queue (500 events); live previews are coalesced
   so a slow phone only gets the newest one.

## Sessions

| Property | Value (code) |
|---|---|
| Room code | 6 characters from `ABCDEFGHJKMNPQRSTUVWXYZ23456789` (no 0/O, 1/I/L), shown as `K7P-42Q`; unique among open sessions |
| Microphones per session | 2 (`MAX_MICS`), each with its own recognizer and speaker label |
| Sessions with live audio at once | 4 (`MAX_SESSIONS`) |
| History | 3000 sentences in memory; new viewers get the last 20 sentences, phones the last ≥ 100 words |
| Viewers per session | 500 (`MAX_LISTENERS`) |
| Clean-up | idle sessions (no audio, no viewers) are removed when a new one is created, and swept after 12 h |
| End session | stops the recognizers, sends `ended` to every viewer, closes the overlay, deletes the session and its text |

## Security and privacy

| Concern | How it is handled |
|---|---|
| Who may control captions | Optional `LECTURER_SECRET`. Control endpoints need the `X-Lecturer-Secret` header; the microphone WebSocket expects `{"type":"auth","secret":…}` as its first message (in the body, so it never shows up in access logs) and closes with code 4401 otherwise. Comparison is constant-time (`hmac.compare_digest`). |
| What is public | The pages, joining by code, the QR code, the caption feed and the session snapshot. Students never need the password. |
| Desktop overlay | Opening the window on the server is only allowed from `127.0.0.1` / `::1`. |
| Browser hardening | `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `X-Frame-Options: DENY` on every response. |
| Limits | WebSocket frames ≤ 64 KB, 500 viewers per session, snapshot word count capped at 1000. |
| Audio | Kept in RAM only; `tests/test_app.py` streams audio through the whole pipeline and fails if any file is written or any audio reaches the logs. See [[Testing]]. |

## Deployment

```mermaid
flowchart LR
    Laptop["Lecturer's laptop<br/>browser + overlay script"] -- "SSH tunnel<br/>localhost:8080" --> GPU["THA GPU server<br/>RTX 3070 · 8 GB<br/>tmux session 'captions'"]
    Phones["Student phones<br/>(university network)"] -- "join link / QR" --> GPU
```

| Where | How |
|---|---|
| Lecturer's own Windows laptop | `run.bat` creates `.venv`, installs `requirements.txt` when it changes, copies `.env.example` → `.env`, downloads the default model, starts `main.py`. |
| THA GPU server | The repository is checked out on the server and runs `python main.py` inside the tmux session `captions`. Updating means `git pull` and restarting it in that session. Whisper turbo is preloaded on the GPU. |
| Settings | `.env` (see the table in [[Codebase Map\|Codebase-Map#configuration]]). |
