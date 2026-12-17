# Model research: accuracy and latency

Live captions are only useful if they are **right** and **fast**. A caption that arrives four seconds late belongs to a
sentence the lecturer has already finished; a caption with every fifth word wrong is hard to follow in a technical
lecture. This page shows how the speech models in CampusCaption were tested, what came out, and which model to use
where.

## Summary

| Where CampusCaption runs | Use | Why |
|---|---|---|
| **GPU server** (NVIDIA, ≥ 4 GB free) | **Whisper large-v3-turbo** | fewest errors that are still live: 12.8 % word errors on real lecture speech, sentence final 0.84 s after the last word |
| **Laptop or PC without a GPU** | **Parakeet v3** (default) | 14.7 % word errors, final after 0.81 s, uses about 5 % of one real-time second per second of audio on the CPU |
| avoid for live use | Whisper turbo on CPU | most accurate (10.9 %) but captions trail by 3–5 s |
| avoid for German lectures | Whisper small, Nemotron | 24–29 % word errors on the real recordings |

![Word errors on real lecture recordings](https://raw.githubusercontent.com/wiki/Campus-Caption/CampusCaption/images/wer-real.png)

![Live caption delay](https://raw.githubusercontent.com/wiki/Campus-Caption/CampusCaption/images/latency.png)

## How we tested

### Hardware

All numbers on this page come from the **THA GPU server**: NVIDIA GeForce RTX 3070 (8 GB), 32 CPU cores, 122 GB RAM,
Python 3.12, sherpa-onnx 2.0.3, faster-whisper 1.2.1. CPU models used 8 threads, as in the app. The production instance
of CampusCaption kept running on the same machine during the measurements (about 2.2 GB of GPU memory, idle).

### Test material

| Set | What | Why |
|---|---|---|
| **Real lecture recordings** (main result) | 6 recordings of German lecture text read by team members, 16 kHz mono, 7.5 minutes, 658 reference words: *normal*, *fast*, *a little muffled voice*, *a spoon scratching a steel glass* (noise), and a second text read *normally* and *with a hand over the mouth* | real voices, real microphones, the technical vocabulary of a machine-learning lecture (PyTorch, Gradient Descent, Batch Size, Softmax-Funktion, Datenschutz-Grundverordnung …) and realistic problems |
| **Synthetic sentences** | 8 English and 8 German lecture sentences (190 words) spoken by the Windows voices (David, Zira, Hedda), each also with room-like noise added at 10 dB signal-to-noise ratio | exact transcripts, identical input for every model, and separated sentences with known start and end times for the delay measurement |

The recordings are not published (they are personal data); the transcripts of the synthetic set are in the benchmark
script.

### Accuracy: word error rate (WER)

Each model transcribes each file with the **same engine settings the app uses** (`app/stt/engines/*`, e.g. Whisper
with greedy decoding, Nemotron with its lead-in padding). The output is compared with the reference text:

```
WER = (substituted + deleted + inserted words) / words in the reference
```

Both texts are lower-cased and reduced to words (`\w+`) first, so punctuation and capitalisation do not count. The
word alignment is a standard Levenshtein edit distance over words. For the real recordings the errors of all six
files are added up before dividing (so longer recordings weigh more).

### Speed: real-time factor (RTF)

`RTF = compute time / audio length`, measured on a warmed-up model. 0.05 means one second of audio takes 50 ms to
transcribe. Live captions re-decode the growing sentence several times, so a model needs a lot of head-room: in
practice an RTF well under 0.2.

### Latency: the delay a reader sees

This is the number that matters most in the lecture hall, and it cannot be computed from RTF alone because it depends
on the whole pipeline. So it was **measured end to end through the real code path**:

1. The 8 English sentences were joined into one 50-second stream, with 1.2 s of silence between sentences.
2. The stream was fed into the app's real `ChunkedRecognizer` (real Silero VAD, real segmenter, real LocalAgreement,
   real model) **in real time**, in 40 ms blocks, the way the browser sends it.
3. Every event the recognizer emitted was time-stamped against the stream clock.
4. For each sentence the first and last *spoken* sample were found in the audio (the synthetic files have silent
   padding, which must not count), and two delays were taken:
   - **first words**: from the start of speech to the first `partial` event with text;
   - **final**: from the last spoken sample to the `final` event of that sentence.
5. The median over the 8 sentences is reported, plus the 90th percentile for the final.

The final delay always includes the 640 ms of silence the segmenter waits for before it decides a sentence is over
(see [[Speech Pipeline\|Speech-Pipeline#3-cutting-the-stream-into-sentences]]); the rest is decoding and queueing.

### Reproducing it

The model-ranking part is built into the test suite and runs on any machine with models downloaded:

```bash
pytest tests/test_model_quality.py -s                 # built-in sample
CC_BENCH_WAV=lecture.wav CC_BENCH_TEXT="…" CC_BENCH_LANG=de pytest tests/test_model_quality.py -s
```

## Results

| Model | Device | WER real recordings (de) | WER synthetic en | WER synthetic de | WER synthetic de + noise | RTF | First words | Final after last word (median / p90) |
|---|---|---|---|---|---|---|---|---|
| Whisper large-v3-turbo | GPU | **12.8 %** | 2.9 % | 2.3 % | 2.3 % | 0.041 | 0.66 s | **0.84 s** / 0.95 s |
| Whisper large-v3-turbo | CPU | **10.9 %** | 2.9 % | 2.3 % | 2.3 % | 0.547 | 3.62 s | 3.31 s / 5.13 s |
| Parakeet v3 | CPU | **14.7 %** | 1.0 % | 6.9 % | 3.4 % | 0.050 | 0.53 s | **0.81 s** / 0.85 s |
| Whisper small | GPU | 26.1 % | 2.9 % | 2.3 % | 3.4 % | 0.018 | 0.53 s | 0.74 s / 0.78 s |
| Whisper small | CPU | 24.3 % | 2.9 % | 2.3 % | 3.4 % | 0.149 | 1.35 s | 1.57 s / 1.81 s |
| Nemotron 3.5 Streaming | CPU | 29.2 % | 1.9 % | 4.6 % | 4.6 % | 0.172 | 0.77 s | 1.43 s / 1.46 s |

Per recording (word errors / reference words):

| Model · device | Normal | Fast | Muffled voice | Spoon on glass | Normal (text 2) | Hand over mouth |
|---|---|---|---|---|---|---|
| Whisper turbo · GPU | 11.9 % | 2.5 % | 15.3 % | 20.3 % | 12.9 % | 14.0 % |
| Whisper turbo · CPU | 9.3 % | 2.5 % | 12.7 % | 15.3 % | 12.9 % | 14.0 % |
| Parakeet · CPU | 7.6 % | 6.8 % | 17.8 % | 16.9 % | 23.7 % | 18.3 % |
| Whisper small · GPU | 11.9 % | 5.1 % | 63.6 % | 23.7 % | 23.7 % | 29.0 % |
| Whisper small · CPU | 14.4 % | 5.1 % | 65.3 % | 12.7 % | 24.7 % | 23.7 % |
| Nemotron · CPU | 25.4 % | 25.4 % | 36.4 % | 30.5 % | 23.7 % | 33.3 % |

### What the numbers say

- **Synthetic speech is too easy to rank models.** Every model stays under 7 % on the clean computer voices, and
  10 dB of added room noise hardly changes that. Clear, evenly paced synthetic speech is not what a lecture hall
  sounds like; the **real recordings separate the models** and are the basis for the recommendation.
- **Whisper large-v3-turbo is the most accurate model.** Its errors are mostly technical English terms inside German
  sentences ("Scikit-learn", "Batch Size") and the speaker's own slips. The CPU and GPU versions differ slightly
  because the GPU computes in float16 and the CPU in int8.
- **Parakeet is the best choice without a GPU.** Almost as accurate as Whisper turbo on clear speech (7 % on the
  normal recording), with the shortest delay of all CPU options. It suffers more from a muffled voice and noise.
- **Device matters more than model size for delay.** Whisper turbo on the GPU finishes a sentence in 0.84 s; the same
  model on the CPU needs 3.3 s and its preview falls behind the speaker. On a CPU-only machine, Parakeet is the only
  model that stays below one second.
- **Whisper small is fast but fails on a muffled voice** (64 % errors on that recording), which is exactly the
  situation of a lecturer turning away from the microphone.
- **Nemotron did not live up to "fastest" in this pipeline.** CampusCaption decodes whole sentences; Nemotron is a
  streaming model that needs extra silence around every decode (0.64 s before, 1.2 s after), which makes each call more
  expensive (RTF 0.17 vs 0.05 for Parakeet) and its German accuracy was the lowest of all (29 %).

## Further experiments on the GPU server

Before this benchmark, several rounds of experiments were run on the same server with the same recordings, to tune
the pipeline and to try models that are not part of the app.

### Other models tried

| Model | Result | Outcome |
|---|---|---|
| A German fine-tune of Whisper large-v3-turbo | 8.0 % WER (vs 7.6 % for the original) on the first four recordings, 12.2 % (vs 13.9 %) on the hand-over-mouth set | no clear gain for an extra 1.6 GB download; not added |
| Qwen3-ASR | 11.7 % (vs 13.9 % for Whisper turbo) on the hand-over-mouth set, 4.6 GB GPU memory, RTF 0.04 | competitive, but its slowest single decode was 0.61 s (vs 0.22 s), which delays live previews |
| Voxtral Mini 4B Realtime, 4-bit build | 11.7 % on the lecture text, 9.0 % on public read speech; 5.9 GB GPU memory; 4.1 × faster than real time | the full-precision model needs about 16 GB (more than the server's 8 GB); the 4-bit build ran outside the app and its live preview could fall far behind the speaker. Voxtral stays optional, for machines with a large GPU |
| Parakeet on the GPU (CUDA build of sherpa-onnx) | failed to load on the server (onnxruntime graph error) | Parakeet runs on the CPU, where it is already fast enough |

### Tuning the live pipeline (Whisper turbo, GPU)

The same recordings were streamed in real time through the app while one setting at a time was changed:

| Change | Word errors | Final delay median / worst | First preview |
|---|---|---|---|
| baseline (current defaults) | 13.9 % | 0.68 s / 1.32 s | 0.87 s |
| beam search 5 instead of greedy | 11.7 % | 0.68 s / 1.33 s | 0.87 s |
| end silence 640 → 450 ms | 11.7 % | **0.48 s** / 2.0 s | 0.88 s |
| end silence 640 → 900 ms | 10.0 % | 0.96 s / 3.6 s | 0.89 s |
| longest sentence 12 → 8 s | 15.6 % | 0.69 s / 3.09 s | 0.89 s |
| earlier, more frequent previews (0.4 / 0.5 s) | 13.9 % | 0.68 s / 1.32 s | **0.68 s** |
| previous sentence as context | 14.4 % | 0.68 s / 1.32 s | 0.88 s |

Findings:

- **640 ms end silence is the right trade-off.** Shorter makes the typical caption faster but the worst case slower
  (sentences are cut at breathing pauses and have to be merged later); longer helps accuracy a little but every
  caption waits almost a second.
- **Cutting sentences shorter hurts accuracy.** The model loses context; 12 s stays.
- **Beam search 5 reduces errors** (13.9 → 11.7 %) without measurable extra delay on the GPU. It is a candidate for a
  future GPU setting; on CPU it would cost a lot more time.
- **Earlier previews** bring the first words forward by about 0.2 s without hurting accuracy.

### Hallucinations on non-speech

Whisper-style models are known to "hear" sentences in silence. To check how much this matters, 90 seconds each of
typical lecture-hall sounds (digital silence, hiss, pink noise, 50 Hz hum, keyboard, chairs and knocks, breathing,
paper, clapping, music tones, quiet room tone) were fed to Whisper turbo:

| | Pieces that produced text |
|---|---|
| 3-second windows sent **straight to Whisper** | 30 of 30 for almost every sound, mostly "Vielen Dank.", for clapping also "Bis zum nächsten Mal." |
| the same audio **through the app** (Silero VAD + segmenter + `clean()`) | **0** for every sound |

This is why the pipeline uses a trained voice detector before any model sees audio, and why `clean()` drops phrases
like "Vielen Dank fürs Zuschauen" when they are a whole sentence. See [[Speech Pipeline\|Speech-Pipeline]].

## Limits of these measurements

- One server, one set of speakers, mostly German; accuracy differs with other voices, accents and microphones.
- The real recordings are read text, not spontaneous speech; real lectures have more hesitations and restarts.
- The live delay was measured on the English synthetic sentences, which have clean starts and ends; with real speech
  the segmenter sometimes waits for a breathing pause, which can add a few hundred milliseconds.
- RTF and delay depend on what else the machine does; the production app was idle during the runs.
