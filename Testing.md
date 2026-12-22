# Testing

We test CampusCaption in four ways.

## 1. Automatic tests (every change)

Running `pytest` starts 56 tests that finish in about 20 seconds. They use a **pretend speech model** that produces
predictable text, so they are fast, need no graphics card and never download anything. They talk to the real server
the same way a browser does, and check for example that:

- the lecturer's audio turns into captions that reach every connected screen;
- students can join with the room code in any spelling (`k7p42q`, `K7P-42Q`, …);
- with a password set, only the lecturer can start, clear or end a session, while students never need it;
- two microphones get their own speaker labels, and a sentence picked up by both is shown only once;
- *Clear screen* also removes the sentence that was being spoken at that moment;
- the text does not jump around while a sentence is still being spoken;
- a slow computer does not fall further and further behind;
- with many lecturers, finished sentences are recognised before previews;
- one lecturer cannot stop, change or listen in on the microphone of another lecturer's session;
- when the speech model's process dies in the middle of a sentence, the sentence still arrives;
- terms from slides are corrected, but similar ordinary words are left alone;
- the pages load nothing from other servers.

### The privacy test

We promise that **audio is never saved**, so a test checks it. It sends five seconds of audio through the whole system
and watches the computer while it works:

```mermaid
flowchart LR
    A["Take a list of<br/>all files"] --> B["Send audio through<br/>CampusCaption"]
    B --> C["Captions<br/>came out?"]
    C --> D["Compare the files<br/>and the logs"]
```

The test fails if any file was written or changed, or if any piece of the audio shows up in the log messages. It also
checks that captions really came out, so it cannot pass by accident.

## 2. Model comparison (when choosing a model)

`pytest tests/test_model_quality.py -s` runs every speech model that is installed on a recording, counts the wrong
words and measures the speed, and prints which model is best on this computer. Anyone can use their own recording:

```bash
CC_BENCH_WAV=lecture.wav CC_BENCH_TEXT="what is said in the recording" CC_BENCH_LANG=de pytest tests/test_model_quality.py -s
```

## 3. Benchmark with real talks (when changing the speech pipeline)

The short recording above is clean and easy. The benchmark plays real German talks in real time through the whole
pipeline, in three simulated rooms and with several lecturers at once, and measures what a reader notices:

```bash
python scripts/benchmark_data.py                                  # once: downloads the talks
python scripts/benchmark.py --model whisper-turbo --room hall --lecturers 9
python scripts/benchmark.py --model whisper-turbo --app ../older-version   # compare with an older version
```

## 4. Checks by hand (before a release)

- Open the lecturer page and the phone page in a real browser, start captions, share the QR code, try the reading
  settings, and make sure there are no errors.
- Open the desktop overlay over a white and a dark slide and check that the text is readable.
- After updating the GPU server, check that the pages load and the speech model reports *ready*.
