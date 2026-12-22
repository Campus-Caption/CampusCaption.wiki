# Project overview

## The problem

In a lecture hall, not everyone can follow what is said. Students with a hearing impairment, students in the back
rows, international students listening in their second language, and anyone in a room with poor acoustics miss parts
of the lecture. Professional live captioning (human captioners) is expensive and rarely available; automatic captions
in video-conferencing tools need the lecture to run through that tool and send the audio to an external cloud.

## Goal

A tool that any lecturer can start in a minute and that shows **live captions of the lecture** for everyone in the
room, while keeping the **audio private** and running on **hardware the university controls**.

## Requirements

| # | Requirement | How CampusCaption meets it |
|---|---|---|
| R1 | Captions appear while the lecturer speaks | preview of the sentence while it is spoken; finished sentence about 0.8 s after the last word ([[Model research\|Model-Research]]) |
| R2 | Readable text that does not jump around | words are only fixed after two consistent recognitions; fixed words never change ([[How it works\|How-It-Works]]) |
| R3 | Students follow on their own phones without installing anything | web page opened by QR code or room code; no app, no account |
| R4 | Captions on the projector, on top of any slides | transparent desktop overlay ([[Desktop overlay\|Desktop-Overlay]]) |
| R5 | No audio leaves the university's hardware and no audio is stored | local speech models only; audio only in memory; automated test ([[Testing]]) |
| R6 | Students stay anonymous | no login, no names, nothing stored about viewers |
| R7 | Only the lecturer controls the captions | Lecturer has console to control in web browser |
| R8 | German and English lectures, technical vocabulary | multilingual models; tested on a German machine-learning lecture |
| R9 | Works on a normal laptop, better on a GPU server | Parakeet on CPU, Whisper turbo on GPU both running on virtual machine |
| R10 | Questions from the audience can be captioned too | second microphone with speaker labels |

## Key design decisions

| Decision | Why | Trade-off |
|---|---|---|
| **Only local speech models**, no cloud service | lecture audio is personal data; it must not leave university hardware | needs a capable machine; cloud models can be more accurate |
| **No audio stored, ever** | protects lecturers and students; no recordings can leak | nothing can be replayed or downloaded after the lecture |
| **No student accounts** | anonymous, zero friction, nothing to protect | no per-student features (e.g. personal notes) |
| **Browser for capture and display** | works on every laptop and phone, nothing to install | browsers cannot draw transparent windows, hence the native overlay |
| **Native tkinter overlay** | the only way to get transparent captions over any application without installing software | Windows-specific transparency |
| **Re-decode the growing sentence + LocalAgreement** | full-sentence context gives better accuracy than tiny chunks, and agreement keeps the text stable | more compute per sentence; needs back-pressure rules |
| **Trained voice detector (Silero) before the model** | speech models invent sentences from noise; the detector removes non-speech | one more model in the pipeline (small, bundled, CPU) |
| **One server, everything in memory** | simple to run and to understand; no database to operate | sessions are lost when the server restarts |
| **Choice of model per lecture** | different hardware and languages need different models | users must pick; defaults cover the common cases |

## What was built

- A lecturer console in the browser: microphones or the computer's own sound, model and language choice, terms from
  slides, start/stop, live captions, share
  dialog with QR code, end session.
- A phone view for students: join by code, live captions, text size and colour themes, an anonymous *Can't follow* button.
- A desktop caption overlay over any application, also usable when the server runs on another machine.
- A speech pipeline with voice detection, sentence segmentation, stable live previews and clean-up.
- Support for four local model families (Parakeet, Nemotron, Whisper, Voxtral) with automatic download.
- A test suite (62 tests) including a privacy test, a model comparison test and a benchmark with real talks.
- A deployment on the university GPU server.
- A model study on real lecture recordings ([[Model research\|Model-Research]]).

## Limitations

- Accuracy drops with a muffled voice, strong background noise and English terms inside German sentences (about
  13–15 % wrong words with the recommended models on our recordings).
- Speakers are told apart only by microphone (two at most), and captions are not translated.
- Browsers only allow the microphone on `localhost` or over HTTPS. On the GPU server the lecturer therefore needs the
  SSH tunnel.
- Sessions live in memory: restarting the server ends running sessions.
- The transparent overlay is Windows-only; other systems show a semi-transparent bar.
- Phones must be able to reach the server's address on the local network.

## Possible next steps

- Beam search for Whisper on the GPU (fewer errors at no measurable delay in our tests).
- Live translation into a second language.
- Keeping sessions across a server restart.
