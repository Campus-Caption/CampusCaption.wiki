# Testing

CampusCaption is tested at four levels. The first two run on every `pytest`, in about 15 seconds, without a GPU and
without downloading anything. The last two use the real models and real or recorded speech.

| Level | What | Where | Runs |
|---|---|---|---|
| 1. Pipeline logic | segmenter, LocalAgreement, text clean-up, recognizer back-pressure, Silero VAD | `tests/test_pipeline.py` | every `pytest` |
| 2. Whole server | API, WebSockets, password, phones, two microphones, privacy, desktop overlay | `tests/test_app.py` | every `pytest` |
| 3. Model quality | accuracy and speed of the real models on a recording | `tests/test_model_quality.py` | `pytest tests/test_model_quality.py -s` |
| 4. Research benchmark | accuracy, noise robustness and live delay of every model on the GPU server | see [[Model Research\|Model-Research]] | by hand |

```bash
pytest                                   # levels 1 and 2
pytest tests/test_model_quality.py -s    # level 3, prints a ranking table
```

## How the automated tests are built

**No model is ever loaded in levels 1 and 2.** `tests/conftest.py` replaces every entry in `FACTORIES`
(`app/stt/models.py`) with a `FakeEngine` that "recognises" about three words per second of audio, like a real model
whose hypothesis grows while someone speaks. That makes previews, LocalAgreement and finals behave realistically while
the tests stay fast and deterministic. Settings are pinned too (`HOST=127.0.0.1`, no password, a temporary model
folder), so a developer's own `.env` cannot change the outcome.

**Speech is synthetic where the model does not matter.** `tests/fakes.py` generates a 220 Hz tone with a 3 Hz
"syllable" envelope as speech and zeros as silence. Tests that check the server rather than the VAD replace Silero
with a simple loudness gate, so they do not depend on what a neural network thinks a sine wave is. The real Silero
model is tested separately on a recorded sentence (`tests/data/speech_en.wav`) and on background noise.

**The server is tested through its real interfaces.** `tests/test_app.py` uses FastAPI's `TestClient`, which runs the
real app with its lifespan, and talks to it over HTTP and real WebSockets, the same way the browser does: it opens a
listener socket, streams PCM frames into the ingest socket in 100 ms pieces and reads the caption events that come out.

## What the tests prove

| Test | Proves |
|---|---|
| `test_pages_and_every_static_file_they_use_load` | both pages load, and every CSS, JS and image they reference exists (follows references recursively), security headers are set |
| `test_microphone_audio_becomes_captions_and_transcript` | a recorded sentence streamed over the WebSocket comes out as a `final` caption and in the transcript |
| `test_session_settings_switch_and_validation` | model and language can be switched live; invalid values are rejected; empty speaker labels fall back to defaults |
| `test_clear_removes_text_including_the_sentence_being_spoken` | *Clear screen* also removes the sentence that was being spoken, and phones learn it via `cleared_upto` |
| `test_control_endpoints_need_the_password_but_viewing_does_not` | with `LECTURER_SECRET` set, every control endpoint answers 401 without or with a wrong password, and all student paths still work without one |
| `test_microphone_stream_needs_the_password` | the microphone socket closes with 4401 on a wrong password and accepts the right one |
| `test_room_code_join_link_and_qr` | readable room codes, join by code in any spelling, QR is an SVG, ended sessions cannot be joined |
| `test_late_phones_get_the_last_words_and_the_console_the_last_20_sentences` | late joiners get context by word count |
| `test_two_mics_are_captioned_separately_with_speaker_labels` | two microphones stream at once, a third is refused, labels appear in the transcript, a sentence overheard by the second mic is not shown twice |
| `test_streaming_audio_writes_nothing_to_disk_or_logs` | **the privacy promise**, see below |
| `test_desktop_overlay_*`, `test_remote_overlay_polls_until_the_session_ends` | the overlay process receives the caption stream and closes with the session; the downloadable script is standalone and has the session filled in; remote polling stops when the session ends |
| `test_segmenter_*` | sentences are cut on silence but not on short pauses, clicks are dropped, long speech is split inside a pause |
| `test_agreement_*`, `test_clean_*` | committed words never change; hallucinated phrases and repetition loops are removed |
| `test_recognizer_emits_growing_partials_then_one_final` | previews only grow (no flicker) and each sentence gets exactly one final |
| `test_slow_engine_never_piles_up_and_merges_the_backlog` | with an engine slower than real time, at most two decodes run at once and queued sentences are merged |
| `test_silero_ignores_noise_and_finds_real_speech` | the bundled VAD stays quiet on noise and finds the speech in a real recording |

### The privacy test

"Audio is never stored" is a promise to students, so it is tested, not just stated.
`test_streaming_audio_writes_nothing_to_disk_or_logs`:

1. takes a snapshot (size and modification time) of every file in the temp folder, the project folder and the model
   folder;
2. replaces Python's `open` (and `io.open`) with a spy that records every file opened for writing;
3. streams 5 seconds of audio through the whole pipeline (WebSocket → VAD → segmenter → engine → captions) and
   checks that captions really came out, so the test cannot pass by doing nothing;
4. fails if any file was opened for writing, if any file appeared or changed, or if the raw audio bytes (or any
   bytes object at all) show up in the captured logs.

## Model quality test

`tests/test_model_quality.py` answers "which model should we use on this computer?". It transcribes a recording with
every model that is already downloaded (it never downloads), computes the word error rate and the real-time factor,
prints a ranking and names the best model that is fast enough for live use. It fails if a model gets more than 30 %
of the words wrong on a clean recording, which catches a broken install.

```bash
pytest tests/test_model_quality.py -s
CC_BENCH_WAV=lecture.wav CC_BENCH_TEXT="what is said" CC_BENCH_LANG=de pytest tests/test_model_quality.py -s
```

| Variable | Default | Meaning |
|---|---|---|
| `CC_BENCH_WAV` | `tests/data/speech_en.wav` | 16 kHz mono 16-bit recording (`ffmpeg -i in.mp3 -ar 16000 -ac 1 out.wav`) |
| `CC_BENCH_TEXT` | its transcript | what is said in the recording |
| `CC_BENCH_LANG` | `en` | language passed to the models |
| `CC_TEST_MODEL_DIR` | `./data/models` | where the downloaded models are |

## Manual checks

Some things are only visible on a screen, so they are checked by hand (or with a scripted browser) before a release:

- **Console and phone view in a real browser.** The server is started with a scripted lecture fed into a session;
  the console and the phone view (390 × 780 px) are opened, the share dialog, live captions, speaker labels, reader
  themes and text sizes are checked, and the browser console must show no errors. The screenshots on the
  [[Home]] page come from this check.
- **Desktop overlay on Windows.** Transparency, outline readability on white and dark slides, toolbar, drag,
  resize, and the downloaded `.pyw` script through an SSH tunnel.
- **Deployment smoke check on the GPU server** after every update: `/api/health` answers, `/`, `/watch` and
  `/static/js/app.js` load, and the default model reports `ready` in `/api/captions/engines`.

## How the models were evaluated

The research benchmark (level 4) is described step by step on [[Model Research\|Model-Research#how-we-tested]]:
which recordings were used, how the noise was added, how WER and live delay are measured and on which hardware.
