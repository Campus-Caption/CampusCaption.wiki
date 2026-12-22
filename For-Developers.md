# Developer guide

Everything you need to work on the code: setup, where every file is, how the pieces call each other, the full API,
common changes, deployment and troubleshooting. For the big picture read [[How it works|How-It-Works]] first.

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate             # Windows   (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
copy .env.example .env             # optional settings (macOS/Linux: cp)
python main.py                     # downloads the default model once, then serves http://127.0.0.1:8080/
pytest                             # 62 tests, ~20 s, no model download
```

Python 3.10 or newer. On Windows `run.bat` does all of this in one double-click. Voxtral needs three extra packages
that are commented out at the bottom of `requirements.txt`.

## Where every file is

The folder tree with every file, the four code layers and which file uses which are on
[[Codebase structure|Codebase-Structure]].

## Follow one sentence through the code

The best way to understand the code is to follow what happens when the lecturer says one sentence.

```mermaid
flowchart TB
    subgraph Browser["Browser · app.js"]
        B1["start() → openMic()<br/>getUserMedia + pcm-worklet.js"] --> B2["openIngest()<br/>WebSocket, sends PCM"]
    end
    subgraph API["app/api.py"]
        A1["ws_ingest()<br/>auth → ready → start → frames"]
    end
    subgraph Session["app/stt/manager.py · CaptionSession"]
        S1["begin() → _start_new() → _build()<br/>model loaded via LocalModels.ensure()"]
        S2["feed()<br/>bytes → float32"]
        S3["_on_event()<br/>ids, clear, crosstalk, history"]
        S4["broadcast() → Subscriber.push()"]
    end
    subgraph Rec["app/stt/recognizers.py · ChunkedRecognizer"]
        R1["feed(): SileroVad.prob()<br/>→ Segmenter.push()"]
        R2["_maybe_partial() → _run_partial()<br/>LocalAgreement.update()"]
        R3["_final_loop()<br/>transcribe → clean()"]
    end
    subgraph Out["Viewers"]
        O1["ws_listen() sender"] --> O2["CaptionFeed.Renderer.apply()<br/>console + phones"]
    end
    B2 --> A1 --> S1
    A1 --> S2 --> R1
    R1 --> R2 --> S3
    R1 --> R3 --> S3
    S3 --> S4 --> O1
```

1. **Browser.** `start()` asks for every microphone first (`openMic()`), which loads `pcm-worklet.js` into an
   AudioWorklet. Then `openIngest()` opens `/api/captions/ws/ingest/{id}?mic=1`, sends the session key (and the password if one is set),
   waits for `ready`, sends `start`, and from then on sends each 40 ms audio block as a binary frame.
2. **API.** `ws_ingest()` checks the password, finds the session and the microphone slot, calls
   `CaptionSession.begin()` for `start`, and hands every binary frame to `CaptionSession.feed()`.
3. **Starting the recognizer.** `begin()` → `_start_new()` → `_build()` asks `LocalModels.ensure()` for the model
   (loaded once on the loading thread, with progress shown in the console) and creates a `ChunkedRecognizer` for this
   microphone. Audio that arrived while the model was loading is replayed (`_drain_pending()`).
4. **Detecting speech.** `ChunkedRecognizer.feed()` cuts the audio into 512-sample frames, gets a speech probability
   from `SileroVad.prob()` and passes it to `Segmenter.push()`, which returns `Started`, `Cut` or `Dropped`.
5. **Previews.** While speech continues, `_maybe_partial()` decides whether a new preview is due and `_run_partial()`
   transcribes the sentence so far (through `LocalModels.transcribe()`, which puts it in the queue of `scheduler.py`).
   `LocalAgreement.update()` splits the text into committed and tentative words; the result is emitted as a
   `partial` event.
6. **Finals.** When the speaker pauses, `_watch_pause()` already decodes the sentence (the *draft*) and ends it early if
   it sounds complete. A `Cut` puts the sentence in a queue. `_final_loop()` uses the draft or transcribes the audio (several waiting sentences
   together if the machine fell behind), runs `clean()` and emits a `final` event.
7. **Session.** `CaptionSession._on_event()` maps the per-microphone sentence number to a session-wide id, skips
   sentences that were cleared, drops a sentence the other microphone already captioned (`_is_crosstalk()`), stores
   finals in `history`, and calls `broadcast()`.
8. **Viewers.** Each viewer has a `Subscriber` queue (newest preview only, everything else in order). `ws_listen()`
   sends each batch as JSON; in the browser `CaptionFeed.Renderer.apply()` updates the lines. The desktop overlay
   receives the same events through `DesktopOverlayManager` (stdin) or `follow_current()` (HTTP, when the server runs on another machine).

## Front-end structure

`app.js` is one script for both pages; the `data-page` attribute on `<body>` picks which part runs.

| Part | What it contains |
|---|---|
| `CaptionFeed.connect()` | opens the caption WebSocket, reconnects with back-off (0.5 → 8 s), polls `GET /session/{id}` every 1.5 s while disconnected |
| `CaptionFeed.Renderer` | keeps one `<p>` per sentence, draws committed and tentative words, speaker tags, trims to a word limit (phones: 500 words), follows the newest line unless the reader scrolled up |
| `consolePage()` | settings (saved in `localStorage`), password prompt (kept in `sessionStorage`), microphones and level meters, ingest sockets, status and clock, share dialog, desktop overlay button, end session |
| `watchPage()` | join form, reading settings (size, theme), badge, "jump to live", screen wake lock |
| `pcm-worklet.js` | must be a separate file: browsers load AudioWorklets as their own module |

## API reference

All paths start with `/api`. **Lecturer** = needs the `X-Lecturer-Secret` header when `LECTURER_SECRET` is set. **Owner** = also
needs the `X-Session-Key` header with the `key` that creating the session returned.

| Method | Path | Who | Purpose |
|---|---|---|---|
| GET | `/health` | public | liveness check |
| GET | `/captions/engines` | public | models (installed, loading state, size), defaults, whether a password is needed, join address, `lan_ready`, overlay status |
| POST | `/captions/session` | lecturer | create a session; returns `session_id`, `key`, `code`, `join_url`, `settings` |
| GET | `/captions/join/{code}` | public | room code → session id (accepts lower case, dashes, spaces) |
| GET | `/captions/session/{id}` | public | status, settings, last 20 sentences, live lines |
| GET | `/captions/session/{id}/qr.svg` | public | QR code of the join link |
| PATCH | `/captions/session/{id}/settings` | owner | change model, language, speaker labels or terms while running |
| POST | `/captions/session/{id}/clear` | owner | clear the screen everywhere |
| POST | `/captions/session/{id}/say` | owner | show a typed caption |
| GET | `/captions/session/{id}/audience` | owner | how many students are reading, and how many can't follow |
| POST | `/captions/terms` | lecturer | PowerPoint or PDF → list of technical terms; the file is not kept |
| DELETE | `/captions/session/{id}` | owner | end the session for everyone and delete its text |
| POST | `/captions/session/{id}/desktop-overlay` | owner, same computer | open the caption window |
| DELETE | `/captions/desktop-overlay` | lecturer, same computer | close it |
| POST | `/captions/session/{id}/remote-overlay` | owner, same computer | the next caption window without a session id shows this lecture |
| GET | `/captions/current` | same computer | the session the remote caption window shows (newest with a microphone on, else newest) |
| GET | `/captions/overlay.py` | same computer | the caption window's code, run on the lecturer's laptop without saving it |

Pages: `GET /` (console), `GET /watch` (phones), `GET /j/{code}` (QR target → `/watch?session=…`).

**Microphone socket** `WS /captions/ws/ingest/{id}?mic=1|2`

| Direction | Message |
|---|---|
| → | `{"type":"auth","key":"…","secret":"…"}` always first; `secret` only when a password is set |
| ← | `{"type":"ready"}` |
| → | `{"type":"start"}` → ← `{"type":"started","mic":1}` or `{"type":"start_failed","message":…}` |
| → | binary: 16 kHz mono 16-bit little-endian PCM, ≤ 64 KB per frame |
| → | `{"type":"ping"}` every 4 s → ← `{"type":"pong","stats":{…}}` (sentences, average delay, backlog, microphone problem) |
| → | `{"type":"stop"}` → ← `{"type":"stopped","mic":1}` after the last sentence is finished |

Close codes: `4401` wrong password · `4403` wrong session key · `4404` unknown session · `4409` microphone already streaming · `4422` no such
microphone · `1009` frame too large.

**Caption socket** `WS /captions/ws/listen/{id}?words=N` (phones use `words=100`). Phones send `cant_follow` or `following` as text.

| Event | Fields | Meaning |
|---|---|---|
| `snapshot` | `status`, `settings`, `history[]`, `live[]`, `cleared_upto` | full state, sent first |
| `partial` | `utterance`, `speaker`, `committed`, `tentative` | the sentence being spoken |
| `final` | `utterance`, `speaker`, `text`, `start`, `end`, `latency` | finished sentence; empty `text` = remove the line |
| `settings` | `settings` (incl. `speakers`, `multi_mic`) | labels changed or a second mic started |
| `status` | `state` (`idle`/`loading`/`listening`/`error`), `message`, `progress` | model loading and errors |
| `clear` / `ended` | | screen cleared / session over |
| `error` | `message`, `fatal` | e.g. the session does not exist |

## Configuration (`.env`)

| Variable | Default | Meaning |
|---|---|---|
| `LECTURER_SECRET` | empty | lecturer password; empty = none |
| `HOST` / `PORT` | `0.0.0.0` / `8080` | `127.0.0.1` = this computer only |
| `PUBLIC_URL` | empty | address in the join link / QR code; empty = detected automatically |
| `STT_LOCAL_MODEL` | `parakeet` | `nemotron`, `parakeet`, `whisper-turbo`, `whisper-small`, `voxtral` |
| `STT_DEFAULT_LANGUAGE` | `de` | `auto` or a two-letter code |
| `STT_MODEL_DIR` | `./data/models` | where models are downloaded |
| `STT_DEVICE` | `auto` | `auto` / `cuda` / `cpu` for Whisper and Voxtral |
| `STT_PRELOAD` | `true` | load the default model at start-up |
| `STT_MAX_SESSIONS` | `10` | lecturers who can caption at the same time (they share the GPU); `0` = no limit |

Fixed in the code: 2 microphones per session (`MAX_MICS`), idle sessions removed
after 12 h (`manager.py`); up to 8 CPU threads for inference (`models.py`).

## Common changes

| I want to … | Do this |
|---|---|
| add a speech model | add an engine class with `transcribe(audio, language) → str` in `app/stt/engines/`; add an entry to `LOCAL_MODELS` and a factory to `FACTORIES` in `app/stt/models.py`; add the name to `LocalModel` in `app/stt/types.py` |
| make captions faster / wait longer for pauses | `end_ms` in `Segmenter` (`segmenter.py`); preview timing via `partial_interval` / `partial_min_s`, sentence end via `complete_pause_s` in `ChunkedRecognizer`; then run `scripts/benchmark.py` |
| filter another invented phrase | add it to `_HALLUCINATIONS` in `recognizers.py` |
| add an endpoint | `app/api.py`; protect it with `Depends(require_lecturer)` or use `owned_session` |
| add a setting | a field in `Settings` (`app/config.py`) and a line in `.env.example` |
| change how captions look | `.preview`, `.cap-line` in `console.css`; `.feed`, themes in `watch.css` |
| change the overlay | `DesktopOverlayApp` in `desktop_overlay.py`; its caption logic is `CaptionOverlayState` |

Every change should keep `pytest` green; new behaviour gets a test in `tests/test_app.py` or `tests/test_pipeline.py`.

## Deployment on the GPU server

The server runs from a checkout of the repository inside a tmux session called `captions`; the team reaches it
through an SSH tunnel (`ssh -L 8080:localhost:8080 <account>@<server>`, then http://localhost:8080). To update:

```bash
cd ~/CampusCaption && git pull           # get the new code
tmux attach -t captions                  # open the server's terminal
# Ctrl+C to stop the running server, then:
.venv/bin/python main.py                 # start it again
# detach with Ctrl+B, then D  (do NOT press Ctrl+C to leave)
```

Check afterwards: `curl localhost:8080/api/health` answers `ok`, and the console shows the model as ready.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| phones cannot open the join link | phones and server are not on the same network, or the network isolates devices; set `PUBLIC_URL` to an address the phones can reach; on Windows allow Python through the firewall for private networks |
| a model is "not installed" | its Python package is missing: `pip install -r requirements.txt` (Voxtral: the optional lines) |
| Whisper is slow although there is a GPU | the GPU self-test failed and it fell back to CPU; the log says why; install `nvidia-cublas-cu12` and `nvidia-cudnn-cu12` (in `requirements.txt`) and update the NVIDIA driver |
| captions lag behind | the console shows the delay and a warning; choose Parakeet or use a GPU |
| "Lecturer password required" | `LECTURER_SECRET` is set; the console asks for it once per browser tab |
| "CUDA failed" in the log | the graphics driver crashed; Whisper is restarted by itself and continues on the CPU if the GPU does not come back. If it happens often, update the NVIDIA driver |
| microphone not available | the page must be opened via `localhost` or HTTPS; the browser must allow the microphone |
| port 8080 already in use | another instance is running; stop it or set `PORT` |
