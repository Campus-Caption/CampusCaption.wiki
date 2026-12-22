# How it works: architecture

CampusCaption is a single Python server (FastAPI on uvicorn) plus two browser pages. The browsers capture audio and
display text; the server does everything in between: receiving audio, detecting speech, running the speech model and
distributing the captions. There is no database: a lecture session lives in memory while it runs.

## System architecture

```mermaid
flowchart LR
    subgraph Input["Lecturer's laptop (browser)"]
        direction TB
        Worklet["Audio capture<br/>pcm-worklet.js<br/>16 kHz PCM, 40 ms blocks"]
        Controls["Console controls<br/>index.html + app.js"]
    end

    subgraph Server["CampusCaption server (Python, FastAPI)"]
        direction TB
        API["Web API · app/api.py<br/>REST + WebSockets, password check"]
        Sessions["Session manager · app/stt/manager.py<br/>sessions, microphones, history, viewers"]
        Pipeline["Speech pipeline · app/stt/<br/>voice detector → segmenter → recognizer"]
        ModelMgr["Model manager · app/stt/models.py<br/>loads models once"]
        Queue["Queue · app/stt/scheduler.py<br/>finished sentences first"]
        Engines["Speech models · app/stt/engines/<br/>Parakeet, Whisper, Nemotron, Voxtral"]
        API --> Sessions --> Pipeline --> ModelMgr --> Queue --> Engines
    end

    subgraph Viewers["Caption viewers (all get the same events)"]
        direction TB
        Preview["Console live preview"]
        Phones["Students' phones<br/>watch.html + app.js"]
        Overlay["Desktop overlay<br/>app/desktop_overlay.py"]
    end

    Worklet -- "audio" --> API
    Controls -- "commands" --> API
    Sessions -- "captions" --> Viewers
```

| Component | File | Responsibility |
|---|---|---|
| Console page | `frontend/index.html`, `static/js/app.js` | lecturer controls: sound source, model, language, slides, start/stop, typed captions, share, end |
| Audio capture | `static/js/pcm-worklet.js` | runs on the browser's audio thread; converts the microphone to 16 kHz 16-bit mono and sends a block every 40 ms |
| Phone page | `frontend/watch.html`, `static/js/app.js` | join by room code, show captions, reading settings, scroll back |
| Web API | `app/api.py` | all HTTP and WebSocket endpoints, input validation, lecturer password check |
| Session manager | `app/stt/manager.py` | one `CaptionSession` per lecture: its microphones, caption history, connected viewers and status |
| Speech pipeline | `app/stt/vad.py`, `segmenter.py`, `recognizers.py` | turns a continuous audio stream into caption events (details below) |
| Model manager | `app/stt/models.py` | loads each model once and shares it between all lectures |
| Queue | `app/stt/scheduler.py` | one speech-model call at a time for all lectures: finished sentences first, then the newest preview of each lecture |
| Slide terms | `app/stt/terms.py` | picks technical terms out of a PowerPoint or PDF and corrects near misses in the captions |
| Sound level | `app/stt/audio_level.py` | raises quiet speech and notices a muted, quiet, distorted or noisy source |
| Speech models | `app/stt/engines/*.py` | one small adapter per model; each offers `transcribe(audio, language) → text` |
| Desktop overlay | `app/desktop_overlay.py` | caption bar over the slides, see [[Desktop overlay\|Desktop-Overlay]] |

**Communication.** Audio travels over a WebSocket (`/api/captions/ws/ingest`), commands are HTTP requests, and
captions go out over a WebSocket (`/api/captions/ws/listen`) to the browser pages and over standard input or HTTP to
the desktop overlay. Control actions (create a session, change the model, clear, end) are ordinary HTTP requests.
Everything continuous uses **WebSockets**: one socket per microphone carries audio to the server, and one socket per
viewer carries caption events back. If a phone loses its connection, it falls back to asking for the current state
every 1.5 s and reconnects automatically.

## Lifecycle of a caption

```mermaid
sequenceDiagram
    autonumber
    participant L as Lecturer browser
    participant A as Web API
    participant S as Session
    participant P as Speech pipeline + model
    participant V as All viewers

    L->>A: POST /api/captions/session
    A->>S: create session, room code K7P-42Q
    L->>A: open audio WebSocket, "start"
    A->>S: start recognizer (model loads once)
    loop every 40 ms while the lecturer speaks
        L->>A: audio frame
        A->>S: feed audio
        S->>P: detect speech, cut sentences
        P-->>S: preview of the sentence so far
        S-->>V: partial event
    end
    P-->>S: finished sentence
    S-->>V: final event (stored in history)
    L->>A: DELETE session ("End session")
    S-->>V: ended (text removed everywhere)
```

Viewers that join late first receive a **snapshot** (status, settings and the last sentences; phones get the newest
sentences that together have at least 100 words) and then the live events.

## The speech pipeline

```mermaid
flowchart LR
    A["Audio stream<br/>16 kHz"] --> B["Voice detector<br/>Silero VAD<br/>32 ms frames"]
    B --> C["Segmenter<br/>cuts sentences<br/>at pauses"]
    C -- "while speaking" --> D["Preview decode<br/>(growing sentence)"]
    D --> E["LocalAgreement<br/>stable words"]
    E --> F(["partial"])
    C -- "short pause" --> X["Draft decode<br/>(as if it had ended)"]
    X -- "sounds complete" --> G
    C -- "sentence ended" --> G["Final text<br/>(the draft, if there is one)"]
    G --> H["Clean-up filter"]
    H --> I(["final"])
```

| Step | What it does | Key numbers (defaults in the code) |
|---|---|---|
| **Voice detector** (`vad.py`) | a small neural network (Silero VAD v6, bundled) gives the probability that each 32 ms frame contains speech; noise like coughs, chairs and keyboards is ignored | speech ≥ 0.5, silence < 0.35 |
| **Segmenter** (`segmenter.py`) | a state machine that decides where a sentence starts and ends | starts after 96 ms of speech (keeps 320 ms before it), ends after 640 ms of silence (510 ms if the text already sounds complete), drops "sentences" under 200 ms, splits monologues longer than 12 s at the latest pause |
| **Preview decode** (`recognizers.py`) | while someone speaks, the whole sentence so far is transcribed again and again | first preview after 0.4 s, then at most every 0.3 s; never more than one decode at a time per microphone |
| **LocalAgreement** | a word is fixed once two consecutive previews agree on it; fixed words never change again, the rest is shown lighter | this is what stops the text from jumping around |
| **Draft decode** | as soon as the speaker pauses, the sentence is recognised as if it had ended. If they go on, it counts as one more preview; if not, the final text is already there | starts after 190 ms of silence; skipped while the model is behind |
| **Final text** | the draft, or a new decode if there is none, is sent as `final` | if sentences pile up on a slow machine, up to 22 s of them are decoded together so captions catch up |
| **Clean-up** | removes phrases models invent on silence ("Vielen Dank fürs Zuschauen", "Thanks for watching") and repetition loops ("ja ja ja ja") | |
| **Session** (`manager.py`) | gives each sentence a unique id, drops sentences the lecturer cleared, and with two microphones drops a sentence the second mic overheard from the first | duplicate = ≥ 80 % similar text within 6 s |

## Concurrency: why it stays responsive

| Where | Runs | Why |
|---|---|---|
| Event loop (asyncio) | all WebSockets, voice detection, segmenting, distributing captions | cheap work; one loop means sessions need no complex locking |
| Queue (1 thread) | every speech-model call of every session, one after the other | the model already uses the whole processor or graphics card; two calls in parallel would only slow each other down |
| Whisper process | Whisper has a process of its own | when a graphics driver crashes, only this process dies; it is restarted and the same sentence is tried again, on the CPU if the GPU stays away |
| Loading thread (1) | downloading and loading models | a model that is still loading never blocks captions that already run |

Three rules keep a slow computer from falling behind: at most one preview decode per microphone, finished sentences
always go before previews, and each viewer has its own queue where only the newest preview is kept, so a slow phone
never slows down the server.

## Sessions and data

| Item | Rule |
|---|---|
| Room code | 6 characters without look-alikes (no 0/O, 1/I/L), shown as `K7P-42Q` |
| Microphones | up to 2 per session, each with its own recognizer and speaker label |
| Sessions | up to 10 lecturers captioning at the same time by default (`STT_MAX_SESSIONS`, `0` = no limit); viewers per session: 500 |
| What is kept | the last 50 sentences, in memory, for screens that join or reconnect |
| End of session | text is deleted on the server and removed from every phone; sessions without sound or readers are cleaned up after 15 minutes, idle ones after 12 h |

## Security and privacy

| Concern | Solution |
|---|---|
| Several lecturers on one server | every session has its own random key that only the browser that created it knows; without it nobody can stop, change or feed the session |
| Who controls the captions | optional lecturer password (`LECTURER_SECRET`), checked on every control request and on the audio socket; compared in constant time |
| Students | need no password, no account and no name; *Can't follow* only counts, it never says who |
| Outside services | none: the pages, fonts included, load only from the CampusCaption server |
| Audio | only in memory while it is processed, never written to disk or logs; an automated test proves it ([[Testing]]) |
| Desktop overlay | can only be opened from the computer the server runs on, or through its SSH tunnel |
| Browser hardening | security headers on every response (no framing, no sniffing, no referrer) |

## Deployment

```mermaid
flowchart LR
    Laptop["Lecturer laptop<br/>browser + overlay"] -- "SSH tunnel<br/>(encrypted, localhost:8080)" --> GPU["University GPU server<br/>NVIDIA RTX 3070<br/>CampusCaption + Whisper turbo"]
```

CampusCaption runs in one of two ways:

- **On the lecturer's laptop**: `run.bat` installs everything and starts the server; the Parakeet model runs on the CPU.
- **On the university GPU server**: the server runs permanently, and the lecturer connects through an SSH tunnel, so
  it is never exposed to the internet. The GPU makes the more accurate Whisper turbo model fast enough for live use
  (see [[Model research|Model-Research]]).

Students' phones open the join link from the QR code, so that link must point to an address they can reach from the
lecture hall's network. CampusCaption detects the server's network address automatically; `PUBLIC_URL` overrides it
when that is not the right one.
