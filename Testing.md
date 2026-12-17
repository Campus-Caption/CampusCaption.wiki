# Testing

We test CampusCaption in three ways.

## 1. Automatic tests (every change)

Running `pytest` starts 29 tests that finish in about 15 seconds. They use a **pretend speech model** that produces
predictable text, so they are fast, need no graphics card and never download anything. They talk to the real server
the same way a browser does, and check for example that:

- the lecturer's audio turns into captions that reach every connected screen;
- students can join with the room code in any spelling (`k7p42q`, `K7P-42Q`, …);
- with a password set, only the lecturer can start, clear or end a session, while students never need it;
- two microphones get their own speaker labels, and a sentence picked up by both is shown only once;
- *Clear screen* also removes the sentence that was being spoken at that moment;
- the text does not jump around while a sentence is still being spoken;
- a slow computer does not fall further and further behind.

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

The full research with real recordings is on [[Model research|Model-Research]].

## 3. Checks by hand (before a release)

- Open the lecturer page and the phone page in a real browser, start captions, share the QR code, try the reading
  settings, and make sure there are no errors.
- Open the desktop overlay over a white and a dark slide and check that the text is readable.
- After updating the GPU server, check that the pages load and the speech model reports *ready*.
