# Codebase structure

The whole project is about 5,000 lines in 35 files. It is organised in **four layers**, from what the user sees down
to the speech models, plus the tests next to them.

## The four layers

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 640}}}%%
flowchart TB
    L1["<b>Layer 1 · frontend/</b>: runs in the browser<br/>index.html (lecturer console) · watch.html (student phones)<br/>static/js/app.js (logic of both pages) · static/js/pcm-worklet.js (microphone audio) · static/css/"]
    L2["<b>Layer 2 · app/</b>: web server (Python, FastAPI)<br/>main.py (starts the app, serves pages) · api.py (all endpoints)<br/>config.py (settings from .env) · desktop_overlay.py (caption window)"]
    L3["<b>Layer 3 · app/stt/</b>: speech-to-text core<br/>manager.py (sessions) · recognizers.py, segmenter.py, vad.py (speech pipeline)<br/>models.py (model loading) · types.py (shared settings)"]
    L4["<b>Layer 4 · app/stt/engines/</b>: one file per speech model<br/>parakeet.py · nemotron.py · whisper.py · voxtral.py"]
    T["<b>tests/</b><br/>test_app.py · test_pipeline.py<br/>test_model_quality.py"]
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
├── requirements.txt             (28)   Python packages
├── .env.example                 (17)   settings template, copied to .env
├── pytest.ini                    (6)   test settings
├── README.md                   (170)   project front page
│
├── frontend/                           LAYER 1 · runs in the browser
│   ├── index.html              (139)   lecturer console page
│   ├── watch.html               (89)   student phone page
│   └── static/
│       ├── js/app.js           (802)   CaptionFeed (shared) + consolePage() + watchPage()
│       ├── js/pcm-worklet.js    (38)   turns the microphone into 16 kHz audio blocks
│       ├── css/console.css     (239)   console look
│       ├── css/watch.css       (151)   phone look, reading themes, text sizes
│       └── img/                        logo, favicon, icons
│
├── app/                                LAYER 2 · web server
│   ├── main.py                  (65)   creates the FastAPI app, serves the pages, QR redirect
│   ├── api.py                  (333)   every REST + WebSocket endpoint, lecturer password
│   ├── config.py                (66)   settings from .env, network address detection
│   ├── desktop_overlay.py      (712)   transparent caption window (tkinter) + its manager
│   │
│   └── stt/                            LAYER 3 · speech-to-text core
│       ├── manager.py          (473)   SessionManager, CaptionSession, Channel, Subscriber
│       ├── recognizers.py      (217)   ChunkedRecognizer, LocalAgreement, clean()
│       ├── segmenter.py        (160)   finds where sentences start and end
│       ├── vad.py               (49)   voice detector (Silero)
│       ├── models.py           (209)   model list, loading, inference thread
│       ├── types.py             (31)   SessionSettings, audio constants
│       ├── assets/                     silero_vad_v6.onnx (bundled voice detector) + licence
│       │
│       └── engines/                    LAYER 4 · one adapter per model
│           ├── parakeet.py     (104)   Parakeet v3 + model download/unpack
│           ├── nemotron.py      (52)   Nemotron 3.5 Streaming
│           ├── whisper.py      (131)   Whisper (GPU self-test, CPU fallback)
│           └── voxtral.py       (60)   Voxtral Mini 4B (NVIDIA GPU)
│
├── tests/                              TESTS
│   ├── conftest.py              (38)   test settings, fake model for every engine
│   ├── fakes.py                 (37)   fake model, synthetic audio
│   ├── test_app.py             (336)   end-to-end: API, password, phones, mics, privacy, overlay
│   ├── test_pipeline.py        (123)   segmenter, agreement, clean-up, recognizer, voice detector
│   ├── test_model_quality.py   (122)   compares the real models (accuracy, speed)
│   └── data/speech_en.wav              test recording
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
  to hand the same file to a lecturer's laptop as a standalone script.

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
| `LocalModels` | `stt/models.py` | server | loads each model once, runs inference |
| `ParakeetEngine`, `WhisperEngine`, … | `stt/engines/` | loaded model | `transcribe(audio, language) → text` |
| `DesktopOverlayManager` | `desktop_overlay.py` | server | starts and feeds the caption window |
| `DesktopOverlayApp` | `desktop_overlay.py` | window | draws the transparent caption bar |

In the browser, `app.js` has the same split: `CaptionFeed.connect()` (connection), `CaptionFeed.Renderer` (drawing
the lines), `consolePage()` and `watchPage()` (one function per page).

How these pieces work together at runtime is on [[How it works|How-It-Works]]; a step-by-step walk through the
functions is in the [[Developer guide|For-Developers]].
