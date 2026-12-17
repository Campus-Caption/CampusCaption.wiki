# Speech pipeline

How a microphone signal becomes a caption line that appears quickly, does not flicker, and does not rewrite itself
in front of the reader.

```mermaid
flowchart LR
    A["Browser microphone<br/>pcm-worklet.js<br/>16 kHz PCM16, 100 ms"] --> B["CaptionSession.feed()<br/>PCM16 → float32"]
    B --> C["SileroVad<br/>speech probability<br/>per 32 ms frame"]
    C --> D["Segmenter<br/>Started / Cut / Dropped"]
    D -- "while speaking" --> E["Preview decode<br/>growing sentence"]
    E --> F["LocalAgreement<br/>committed + tentative"]
    F --> P(["partial event"])
    D -- "sentence ended" --> G["Final decode<br/>(queued, batched)"]
    G --> H["clean()<br/>hallucinations, loops"]
    H --> I["CaptionSession<br/>ids, crosstalk check, history"]
    I --> J(["final event → all viewers"])
```

## 1. Capture in the browser

`frontend/static/js/pcm-worklet.js` runs on the browser's audio thread. The microphone usually delivers 44.1 or
48 kHz; the worklet averages the samples of each step to bring it down to 16 kHz (a cheap low-pass that prevents
aliasing), converts to 16-bit integers and posts one block per 100 ms (1,600 samples) together with the RMS level for
the meter. Echo cancellation is off (it damages speech for recognition), noise suppression and automatic gain are on.
Each microphone has its own audio graph and its own WebSocket (`?mic=1` / `?mic=2`).

## 2. Voice activity detection

`app/stt/vad.py` runs **Silero VAD v6** (MIT licence, bundled as `assets/silero_vad_v6.onnx`) through onnxruntime on
one CPU thread. It takes 512-sample frames (32 ms) plus 64 samples of left context and keeps its recurrent state per
microphone, returning the probability that the frame contains speech. One ONNX session is shared by all streams; a
frame costs about a tenth of a millisecond, so this runs directly on the event loop.

Using a trained VAD instead of a loudness threshold matters in a lecture hall: keyboard clicks, chairs, paper and
breathing are loud but are not speech, and every piece of non-speech that reaches a Whisper-style model risks a
hallucinated sentence (see [[Model Research\|Model-Research#hallucinations-on-non-speech]]).

## 3. Cutting the stream into sentences

`app/stt/segmenter.py` is a pure state machine (no model, no I/O) that turns per-frame probabilities into events.

```mermaid
stateDiagram-v2
    [*] --> Silence
    Silence --> Speaking: 3 frames ≥ 0.5 (96 ms)<br/>emit Started (with 320 ms pre-roll)
    Speaking --> Speaking: speech, or short pauses
    Speaking --> Silence: 20 frames < 0.35 (640 ms)<br/>emit Cut (keep 192 ms tail)
    Speaking --> Silence: less than 200 ms of real speech<br/>emit Dropped (a click, a cough)
    Speaking --> Speaking: 12 s reached<br/>emit Cut at the latest pause + Started
```

| Parameter | Default | Effect |
|---|---|---|
| `threshold` / `neg_threshold` | 0.5 / 0.35 | hysteresis: a frame must be clearly speech to count, clearly silence to end |
| `start_ms` | 96 ms | speech must last this long to start a sentence |
| `preroll_ms` | 320 ms | audio kept from before the start, so the first syllable is not cut |
| `end_ms` | 640 ms | silence that ends a sentence; the main trade-off between delay and cutting at breath pauses |
| `tail_ms` | 192 ms | silence kept after the last word |
| `min_speech_ms` | 200 ms | shorter "sentences" are dropped |
| `max_utterance_s` | 12 s (set by `ChunkedRecognizer`) | long monologues are split in the middle of the latest pause of the last 5 s, or hard-cut if there is none |

## 4. Live previews that do not flicker

While someone speaks, `ChunkedRecognizer` (in `app/stt/recognizers.py`) repeatedly decodes the **whole sentence so
far**. Re-decoding gives the model full context every time, which is more accurate than decoding small chunks, but
each new hypothesis can differ from the last one. Showing them raw makes the text jump around.

**LocalAgreement-2** (Macháček et al., 2023, *Turning Whisper into Real-Time Transcription System*) fixes this: a word
is *committed* once two consecutive hypotheses agree on it (ignoring case and punctuation). Committed words never
change again; the rest is shown as a lighter *tentative* tail.

```
decode 1:  "Das ist ein"                  → committed: ""                 tentative: "Das ist ein"
decode 2:  "Das ist ein Test"             → committed: "Das ist ein"      tentative: "Test"
decode 3:  "das ist, ein Test der Vorl…"  → committed: "Das ist ein Test" tentative: "der Vorl…"
```

How often previews run adapts to the machine:

| Rule | Value |
|---|---|
| first preview after | 0.7 s of speech (`partial_min_s`) |
| at least between previews | 0.6 s (`partial_interval`) or 1.5 × the last decode time, whichever is longer |
| only if the sentence grew by | 0.4 s |
| previews in flight | at most 1 per microphone |
| previews paused when | 2 or more finished sentences are waiting |

On a slow CPU previews simply become less frequent; the finished sentences, which are what readers keep, always get
priority.

## 5. Final decode

When the segmenter cuts a sentence, its audio goes into a queue. One worker per microphone decodes it and emits a
`final` event with the text and the measured latency (time from the cut to the finished text). If several sentences
are waiting (the machine fell behind), up to 22 s of them are joined with 0.3 s gaps and decoded in one call, because
Whisper-style models cost about the same for 3 s of audio as for 25 s. The merged text replaces the first line and the
other lines are removed, so readers catch up in one step instead of falling further behind.

## 6. Cleaning the text

`clean()` removes two typical failure modes of speech models before anything is shown:

- **Hallucinations on near-silence:** phrases such as "Untertitel der Amara.org-Community", "Vielen Dank fürs
  Zuschauen" or "Thanks for watching" are dropped when they are the whole sentence (they come from subtitle
  training data).
- **Repetition loops:** a phrase of up to six words repeated four or more times ("ja ja ja ja ja") is collapsed to one.

## 7. Into the session

`CaptionSession._on_event()` in `app/stt/manager.py` then:

1. gives each sentence a **session-wide id**: both microphones count their sentences from 1, so their ids are mapped
   to one sequence;
2. drops sentences that were on screen when the lecturer pressed **Clear screen** (`cleared_upto`);
3. with two microphones, drops a sentence if **the other microphone captioned the same words** within the last 6 s
   (letters-only comparison, similarity ≥ 0.8), because an audience microphone also hears the lecturer;
4. stores it in the history and **broadcasts** it to every subscriber.

## The engines

Every engine implements `transcribe(audio: float32 16 kHz, language) -> str` and is loaded once by `LocalModels`.

| Engine | Runtime | Details |
|---|---|---|
| Parakeet TDT 0.6B v3 | sherpa-onnx, int8, CPU | Offline transducer, 25 European languages, detects the language itself. Audio shorter than 0.4 s is padded. Files (~465 MB) come from the sherpa-onnx GitHub releases; only the model files are unpacked, to fixed local names. |
| Nemotron 3.5 ASR Streaming 0.6B | sherpa-onnx, int8, CPU | Cache-aware streaming transducer (560 ms chunks). Gets 0.64 s of silence before the audio, otherwise it drops the first word, and 1.2 s after it to flush the last chunk. Takes a language hint. |
| Whisper large-v3-turbo / small | faster-whisper (CTranslate2) | float16 on the GPU, int8 on CPU. Greedy decoding (beam 1), temperature 0, no conditioning on earlier text, segments with `no_speech_prob ≥ 0.6` are skipped. The CUDA libraries from the `nvidia-*` pip wheels are put on the search path; a GPU test inference with a 30 s timeout decides whether the GPU really works, otherwise it falls back to CPU. |
| Voxtral Mini 4B Realtime | Transformers, bfloat16 | Needs an NVIDIA GPU with about 16 GB; refuses to run on CPU unless `STT_DEVICE=cpu` is set on purpose, because it would be far slower than real time. |

Which engine to pick, and how they compare on real lecture speech, is on [[Model Research\|Model-Research]].
