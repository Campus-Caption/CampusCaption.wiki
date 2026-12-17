# For developers

CampusCaption is a Python web server (FastAPI) with two web pages. There is no database: everything lives in memory
while a lecture runs.

## Where things are

```mermaid
flowchart LR
    Pages["frontend/<br/>web pages"] <-->|"WebSockets"| API["app/api.py<br/>web API"]
    API --> Sessions["app/stt/manager.py<br/>sessions"]
    Sessions --> Speech["app/stt/<br/>speech pipeline"]
    Speech --> Models["app/stt/engines/<br/>speech models"]
```

| Folder / file | What it does |
|---|---|
| `main.py` | starts the server (and downloads the default model the first time) |
| `app/api.py` | all web addresses the pages talk to |
| `app/stt/manager.py` | sessions: room codes, microphones, sending captions to everyone |
| `app/stt/recognizers.py`, `segmenter.py`, `vad.py` | the voice-to-text steps from [[How it works\|How-It-Works]] |
| `app/stt/models.py`, `app/stt/engines/` | loading and running the speech models |
| `app/desktop_overlay.py` | the caption bar on top of the slides |
| `frontend/index.html`, `frontend/watch.html` | the lecturer page and the phone page |
| `frontend/static/js/app.js` | the code for both pages |
| `tests/` | the tests, see [[Testing]] |

## Common changes

| I want to … | Look at |
|---|---|
| add a speech model | `LOCAL_MODELS` and `FACTORIES` in `app/stt/models.py`, plus a file in `app/stt/engines/` |
| make captions appear faster or slower | the segmenter settings in `app/stt/segmenter.py` |
| change how the captions look | `frontend/static/css/console.css` and `watch.css` |
| add a setting | `app/config.py` and `.env.example` |

## Settings (`.env`)

| Setting | Meaning |
|---|---|
| `LECTURER_SECRET` | optional password for the lecturer |
| `STT_LOCAL_MODEL` | which model starts by default (`parakeet`, `whisper-turbo`, …) |
| `STT_DEFAULT_LANGUAGE` | `de`, `en`, … or `auto` |
| `HOST`, `PORT`, `PUBLIC_URL` | network address; `PUBLIC_URL` only if the QR code shows a wrong address |
| `STT_DEVICE` | `auto`, `cuda` or `cpu` |

## Run it

```bash
pip install -r requirements.txt
python main.py          # http://127.0.0.1:8080/
pytest                  # the tests
```
