![CampusCaption](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/banner.png)

# CampusCaption

CampusCaption turns what a lecturer says into live captions, a second or two after the words are spoken. The
lecturer runs it from a browser console; students read along on their own phones after scanning a QR code; and a
transparent caption bar can float over the slides on the projector.

Everything runs on hardware the university controls. Speech recognition uses local models (Parakeet, Nemotron,
Whisper, Voxtral), audio stays in memory only while it is being recognised, and nothing is recorded or sent to a third
party.

| Lecturer console | Student phone | Joining |
|---|---|---|
| ![Console](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/console.png) | ![Phone](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/phone.png) | ![Share dialog](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/share.png) |

## Pages

| Page | What you will find |
|---|---|
| [[Architecture]] | How the pieces fit together: processes, components, data flow, threading, sessions, security. |
| [[Codebase Map\|Codebase-Map]] | Every file and what it does, how modules depend on each other, the full HTTP / WebSocket API. |
| [[Speech Pipeline\|Speech-Pipeline]] | From microphone samples to a stable caption line: VAD, segmenter, LocalAgreement, engines. |
| [[Desktop Overlay\|Desktop-Overlay]] | The "black box" problem with captions over slides, and how the native tkinter overlay solves it. |
| [[Model Research\|Model-Research]] | Which speech model to use: accuracy (WER) and live delay measured on the THA GPU server. |
| [[Testing]] | What the test suite proves, and how to compare the models on your own recordings. |

## Quick start

Windows: double-click `run.bat`, then open http://127.0.0.1:8080/. Anywhere else:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python main.py        # downloads the default model on the first start, then serves http://127.0.0.1:8080/
```

On the THA GPU server the app runs in the tmux session `captions` and is reached through an SSH tunnel
(`ssh -L 8080:localhost:8080 …`), see [[Architecture#deployment]].
