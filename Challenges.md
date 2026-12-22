# Challenges and what we solved

CampusCaption started as "put a speech model behind a web page". That part took days. Most of the work since then went
into the problems below. For each one: what went wrong and what we changed.

## 1. The captions came too late

**What went wrong.** A caption that arrives three seconds late is useless when the lecturer is already pointing at the
next formula. We first blamed the speech model. Measuring showed two other causes:

- **Waiting.** To know that a sentence is over, the program waits for 0.64 s of silence. Only then did the model start.
- **Padding.** Whisper always processes 30 seconds of audio. For a 4-second sentence, most of the computing time went into silence that was added at the end.

**What we changed.**

```mermaid
flowchart LR
    subgraph Before
        direction LR
        A1["last word"] --> A2["wait 0.64 s"] --> A3["recognise<br/>30 s window"] --> A4["caption"]
    end
    subgraph Now
        direction LR
        B1["last word"] --> B2["pause of 0.19 s:<br/>recognise already<br/>15 s window"] --> B3["sounds complete?<br/>finish at 0.51 s,<br/>else at 0.64 s"] --> B4["caption"]
    end
```

We tried shorter windows and shorter pauses too. Both made the captions faster, but cost accuracy.

## 2. One server, many lecturers

**What went wrong.** The server accepted several lecturers, but they got in each other's way. All lectures share one
graphics card, and previews of one lecture delayed the finished sentences of another. Anyone who knew the address of a
session could control it, and the caption window on the projector showed whichever session was newest, which could be
someone else's.

**What we changed.** All recognition goes through one queue: finished sentences first, then only the newest preview of
each lecture. Every session has its own key, and the caption window belongs to the session it was opened from.

## 3. The graphics card crashed in the middle of a lecture

**What went wrong.** During our tests the graphics driver was reset by Windows. Every sentence after that failed with
*"CUDA failed with error unknown error"* until the server was restarted, for every lecture on it.

**What we changed.** After such a crash a program cannot use the card any more, so catching the error is not enough.
Whisper now runs in a process of its own. If it fails, it is started again and gets the same sentence once more; if the
card does not come back, it continues on the processor. The driver crashed once more while we were testing, and this
time the captions went on.

## 4. Everything depended on the microphone

**What went wrong.** A muted or badly placed microphone meant no captions, and nobody in the room was told why. A video
shown in the lecture or a guest on Zoom could not be captioned at all.

**What we changed.**

- The console says when the source is muted, too quiet, distorted or drowned in noise. Quiet speech is raised.
- *Computer sound* captions what the laptop plays: a video or an online guest.
- A line can be typed by hand, for example while the microphone is being changed.
- Students can press *Can't follow*. The lecturer sees "3 of 40 students can't follow", never who.

## 5. Technical terms

**What went wrong.** Students need captions most for the words they don't know yet, and those are the ones the models
get wrong, especially English terms in German sentences.

**What we changed.** *Add your slides* reads a PowerPoint or PDF and picks out names and technical terms. Whisper gets
them as a hint; for every model, near misses such as "pie torch" are corrected afterwards. The file itself is not kept.

## 6. Text that jumps while you read it

Previews are recognised again and again while the sentence grows, and each time a word may change. A word is shown as
fixed (white) only once two recognitions in a row agree on it, and fixed words then stay until the sentence is finished.
Words that are still open are grey.

## 7. Invented sentences

Speech models write *"Vielen Dank."* when they hear a chair or a keyboard. A small voice detector in front of the model
lets only speech through. In our noise test not a single invented sentence appeared.

## Still unsolved

- **Noisy rooms.** A microphone far away from the speaker picks up echo and chatter, and no model fully removes them. A
  headset or the hall's own sound system helps more than any setting.
- **Real lectures.** Our test talks are TEDx talks: well prepared, with a headset microphone. We simulate the lecture
  hall, but have not measured in one with an audience.
- **Phones and the GPU server.** The server is only reachable through an SSH tunnel. Students' phones can only join if
  the university gives it an address inside the campus network.
- **A model made for live speech.** Whisper is made for finished recordings; we feed it the growing sentence again and
  again. Streaming models write each word only once, but the one that fits our server made more mistakes in
  German, and the more accurate one needs a graphics card with 16 GB.
- **Two people talking at once** end up in the same caption unless each has a microphone.
