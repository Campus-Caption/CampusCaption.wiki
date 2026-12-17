# Model research: which speech model?

A speech model is the part that turns audio into text. Good live captions need a model that is **accurate** (few
wrong words) and **fast** (the text appears soon after the words are spoken). We compared four free models that run on
our own hardware.

## Result

| Where CampusCaption runs | Best model | Wrong words | Text is final after |
|---|---|---|---|
| University GPU server | **Whisper large-v3-turbo** | 13 % | 0.8 seconds |
| Laptop without a graphics card | **Parakeet v3** | 15 % | 0.8 seconds |

This is how CampusCaption is set up today: Parakeet is the default, and the GPU server runs Whisper turbo.

![Word errors on real lecture recordings](https://raw.githubusercontent.com/wiki/Campus-Caption/CampusCaption/images/wer-real.png)

![How long until the captions appear](https://raw.githubusercontent.com/wiki/Campus-Caption/CampusCaption/images/latency.png)

## Many lecturers at the same time

All lecturers share one GPU. To find out how many can caption at once, we streamed 1 to 10 lectures **at the same
time** through one shared Whisper turbo model on the GPU server, every lecturer talking without breaks:

| Lecturers speaking at the same time | Final text after the last word (median) | Slowest 10 % | Worst |
|---|---|---|---|
| 1 | 0.84 s | 0.95 s | 0.95 s |
| 2 | 0.85 s | 0.94 s | 0.95 s |
| 4 | 0.88 s | 1.01 s | 1.07 s |
| 6 | 1.22 s | 1.46 s | 1.68 s |
| 10 | 1.73 s | 2.60 s | 2.92 s |

Up to about 4 lecturers nobody notices the others; with 10 the captions arrive about a second later but are still
live. Real lecturers pause, so the real load is lower than in this test. CampusCaption therefore allows 10 lecturers
at the same time by default (`STT_MAX_SESSIONS`, `0` = no limit). Serving many more lectures at once needs more GPU
servers. Students watching do not count against this limit (up to 500 per lecture).

## How we tested

**1. Recordings.** Team members read a German machine-learning lecture text aloud and recorded it, in six
versions: normal, fast, with a muffled voice, with a hand over the mouth, and with a spoon scratching a glass as noise.
Together that is 7.5 minutes and 658 words, with technical words like *PyTorch*, *Gradient Descent* and
*Softmax-Funktion*.

**2. Accuracy.** Each model wrote down every recording. We compared its text with the real text and counted the
words it got wrong (missing, extra or different). This is the **word error rate**: 10 % means 1 wrong word in 10.
Punctuation and capital letters do not count.

**3. Speed.** We played sentences into CampusCaption **in real time**, exactly as a microphone would, through the
same code the app uses, and measured two moments:
- **first words**: how long after the speaker starts until the first words appear;
- **final text**: how long after the speaker's last word until the sentence is finished on screen.

**4. Hardware.** All tests ran on the university GPU server (NVIDIA RTX 3070 graphics card). We tested each model on
the graphics card (GPU) and on the normal processor (CPU) where possible, because a lecturer's laptop usually has no
strong graphics card.

## What we learned

- **Whisper large-v3-turbo is the most accurate.** Its mistakes are mostly English technical terms inside German
  sentences, such as *Scikit-learn*.
- **The graphics card makes the difference for speed.** The same Whisper model gives final text after 0.8 seconds on
  the GPU but 3.3 seconds on the CPU, which is too late for live captions.
- **Parakeet is the best choice without a GPU.** Almost as good on clear speech and just as fast.
- **Smaller is not always better.** Whisper small and Nemotron are fast, but got 24–29 % of the words wrong, and
  Whisper small fails badly on a muffled voice.
- **Noise without speech is dangerous.** When we played only silence, chairs, keyboards or clapping to Whisper, it
  invented sentences like *"Vielen Dank."* almost every time. Through CampusCaption, with its voice detector in front,
  not a single invented sentence appeared.
- **Waiting about two thirds of a second** of silence before ending a sentence was the best balance. Shorter cut
  sentences in the middle; longer made every caption slower.

We also tried two newer models, **Qwen3-ASR** and **Voxtral**. Both were about as accurate as Whisper, but Voxtral
needs a graphics card with about 16 GB of memory (our server has 8 GB), and Qwen3-ASR was slower for the live preview.

## Limits

Our recordings are read text from a few speakers. A real lecture has more pauses, restarts and different voices, so
the exact numbers will vary. But Whisper turbo was ahead of Parakeet in every test round we ran.

Anyone can repeat the comparison on their own recording: see [[Testing]].
