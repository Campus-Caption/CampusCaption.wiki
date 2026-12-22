# Codebase structure

The whole project is about 6,500 lines in 39 files. It is organised in **four layers**, from what the user sees down
to the speech models, plus the tests next to them.

## The four layers

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 640}}}%%
flowchart TB
    L1["<b>Layer 1 · frontend/</b>: runs in the browser<br/>index.html (lecturer console) · watch.html (student phones)<br/>static/js/app.js (logic of both pages) · static/js/pcm-worklet.js (microphone audio) · static/css/"]
    L2["<b>Layer 2 · app/</b>: web server (Python, FastAPI)<br/>main.py (starts the app, serves pages) · api.py (all endpoints)<br/>config.py (settings from .env) · desktop_overlay.py (caption window)"]
    L3["<b>Layer 3 · app/stt/</b>: speech-to-text core<br/>manager.py (sessions) · recognizers.py, segmenter.py, vad.py (speech pipeline)<br/>models.py, scheduler.py (loading and sharing the models) · terms.py (words from slides)<br/>audio_level.py (sound level) · types.py (shared settings)"]
    L4["<b>Layer 4 · app/stt/engines/</b>: one file per speech model<br/>parakeet.py · nemotron.py · whisper.py · voxtral.py · worker.py (runs Whisper in its own process)"]
    T["<b>tests/</b><br/>test_app.py · test_pipeline.py · test_smart_captions.py<br/>test_model_quality.py"]
    L1 -- "HTTP + WebSockets" --> L2
    L2 -- "Python calls" --> L3
    L3 -- "transcribe(audio) → text" --> L4
    T -. "tests" .-> L2
    T -. "tests" .-> L3
```

Each layer only talks to the layer directly below it:

- **frontend/** knows nothing about Python; it only uses the web API.
- **app/** handles the web (HTTP, WebSockets, passwords, pages) and hands the real work to the speech core.
- **app/stt/** knows nothing about the web; it could run in a different program (the model comparison test does
  exactly that).
- **app/stt/engines/** knows nothing about sessions or the web; each file only turns audio into text with one model.

This separation is why a new speech model needs only one new file in `engines/` plus two lines in `models.py`.

## Folder tree

Line counts in brackets.

```
CampusCaption/
├── main.py                      (32)   start here: downloads the default model, then runs the server
├── run.bat                      (12)   Windows one-click start
├── requirements.txt             (29)   Python packages
├── .env.example                 (19)   settings template, copied to .env
├── pytest.ini                    (6)   test settings
├── README.md                   (206)   project front page
│
├── frontend/                           LAYER 1 · runs in the browser
│   ├── index.html              (142)   lecturer console page
│   ├── watch.html               (90)   student phone page
│   └── static/
│       ├── js/app.js           (905)   CaptionFeed (shared) + consolePage() + watchPage()
│       ├── js/pcm-worklet.js    (81)   turns the microphone into 16 kHz audio blocks
│       ├── css/console.css     (256)   console look
│       ├── css/watch.css       (173)   phone look, reading themes, text sizes
│       ├── fonts/                      the caption font, served by us
│       └── img/                        logo, favicon, icons
│
├── app/                                LAYER 2 · web server
│   ├── main.py                  (65)   creates the FastAPI app, serves the pages, QR redirect
│   ├── api.py                  (384)   every REST + WebSocket endpoint, lecturer password
│   ├── config.py                (69)   settings from .env, network address detection
│   ├── desktop_overlay.py      (760)   transparent caption window (tkinter) + its manager
│   │
│   └── stt/                            LAYER 3 · speech-to-text core
│       ├── manager.py          (495)   SessionManager, CaptionSession, Channel, Subscriber
│       ├── recognizers.py      (312)   ChunkedRecognizer, LocalAgreement, clean()
│       ├── segmenter.py        (179)   finds where sentences start and end
│       ├── vad.py               (49)   voice detector (Silero)
│       ├── models.py           (215)   model list and loading
│       ├── scheduler.py         (78)   queue for all lectures: finished sentences first
│       ├── terms.py            (153)   technical terms from slides, corrects near misses
│       ├── audio_level.py       (63)   raises quiet speech, notices microphone problems
│       ├── types.py             (43)   SessionSettings, audio constants
│       ├── assets/                     silero_vad_v6.onnx (bundled voice detector) + licence
│       │
│       └── engines/                    LAYER 4 · one adapter per model
│           ├── parakeet.py     (104)   Parakeet v3 + model download/unpack
│           ├── nemotron.py      (52)   Nemotron 3.5 Streaming
│           ├── whisper.py      (160)   Whisper (GPU self-test, CPU fallback)
│           ├── worker.py       (123)   runs Whisper in its own process, restarts it after a crash
│           └── voxtral.py       (60)   Voxtral Mini 4B (NVIDIA GPU)
│
├── tests/                              TESTS
│   ├── conftest.py              (38)   test settings, fake model for every engine
│   ├── fakes.py                 (37)   fake model, synthetic audio
│   ├── test_app.py             (383)   end-to-end: API, password, phones, mics, privacy, overlay
│   ├── test_pipeline.py        (123)   segmenter, agreement, clean-up, recognizer, voice detector
│   ├── test_smart_captions.py (292)   sentence ends, queue, crash recovery, terms, session keys
│   ├── test_model_quality.py   (122)   compares the real models (accuracy, speed)
│   └── data/speech_en.wav              test recording
│
├── scripts/                            MEASURING
│   ├── benchmark_data.py    (75)   downloads real German talks
│   ├── benchmark.py        (237)   delay and accuracy in simulated rooms, one or many lecturers
│   └── many_lecturers.py    (93)   many lecturers and students on one running server
│
└── docs/images/                        screenshots for the README
```

## Which file uses which

Arrows mean "imports". There are no circular dependencies.

```mermaid
flowchart LR
    main["app/main.py"] --> api["app/api.py"]
    main --> overlay["app/desktop_overlay.py"]
    main --> manager
    api --> overlay
    api --> manager["stt/manager.py"]
    manager --> recognizers["stt/recognizers.py"]
    manager --> models["stt/models.py"]
    recognizers --> segmenter["stt/segmenter.py"]
    recognizers --> vad["stt/vad.py"]
    models --> scheduler["stt/scheduler.py"]
    recognizers --> level["stt/audio_level.py"]
    manager --> terms["stt/terms.py"]
    models -. "loads on demand" .-> engines["stt/engines/*"]
    config["app/config.py"]
    main --> config
    api --> config
    manager --> config
```

Two details that matter:

- **Model engines are loaded on demand.** `models.py` only imports an engine when that model is first used, so the
  server starts even if, for example, the optional Voxtral packages are not installed. The console then lists that
  model as "not installed".
- **`desktop_overlay.py` uses only Python's standard library** at the top of the file. That is what allows the server
  to send the same file to a lecturer's laptop, which runs it straight from the server without saving it.

## The main classes

| Class | File | One instance per | Job |
|---|---|---|---|
| `SessionManager` | `stt/manager.py` | server | owns all sessions, the models and the room codes |
| `CaptionSession` | `stt/manager.py` | lecture | microphones, caption history, viewers, status |
| `Channel` | `stt/manager.py` | microphone | its recognizer and buffered audio |
| `Subscriber` | `stt/manager.py` | viewer | queue of caption events for one screen |
| `ChunkedRecognizer` | `stt/recognizers.py` | microphone | audio → partial and final caption events |
| `Segmenter` | `stt/segmenter.py` | microphone | sentence start / end from speech probabilities |
| `SileroVad` | `stt/vad.py` | microphone | speech probability per 32 ms |
| `LocalModels` | `stt/models.py` | server | loads each model once |
| `InferenceScheduler` | `stt/scheduler.py` | server | decides which lecture's audio is recognised next |
| `WorkerEngine` | `stt/engines/worker.py` | loaded Whisper model | runs the model in its own process, restarts it after a crash |
| `TermFixer` | `stt/terms.py` | lecture | corrects near misses of the slide terms |
| `ParakeetEngine`, `WhisperEngine`, … | `stt/engines/` | loaded model | `transcribe(audio, language) → text` |
| `DesktopOverlayManager` | `desktop_overlay.py` | server | starts and feeds the caption window |
| `DesktopOverlayApp` | `desktop_overlay.py` | window | draws the transparent caption bar |

In the browser, `app.js` has the same split: `CaptionFeed.connect()` (connection), `CaptionFeed.Renderer` (drawing
the lines), `consolePage()` and `watchPage()` (one function per page).

How these pieces work together at runtime is on [[How it works|How-It-Works]]; a step-by-step walk through the
functions is in the [[Developer guide|For-Developers]].
