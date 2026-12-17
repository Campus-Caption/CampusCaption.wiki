# How it works

## The big picture

```mermaid
flowchart LR
    Mic["🎤 Lecturer's<br/>microphone"] -->|audio| Server["CampusCaption<br/>server"]
    Server -->|text| Console["💻 Lecturer's<br/>screen"]
    Server -->|text| Phones["📱 Students'<br/>phones"]
    Server -->|text| Overlay["🖥️ Captions over<br/>the slides"]
```

1. The lecturer opens the CampusCaption page in the browser and presses **Start captions**.
2. The browser sends the microphone audio to the CampusCaption server.
3. The server turns the speech into text with a speech recognition model.
4. The text is sent to everyone who is watching: the lecturer's screen, the students' phones, and the caption bar
   on top of the slides.

The audio only travels from the lecturer to the server. It stays in memory for a few seconds while it is turned into
text and is then thrown away. It is never saved to a file.

## From voice to text

The server handles the audio in four steps:

```mermaid
flowchart LR
    A["1. Is someone<br/>speaking?"] --> B["2. Where does the<br/>sentence end?"]
    B --> C["3. Speech to text<br/>(the model)"]
    C --> D["4. Clean up and<br/>send to everyone"]
```

1. **Is someone speaking?** A small voice detector listens to every 32 ms of audio and ignores noise like coughing,
   chairs or keyboards.
2. **Where does the sentence end?** When the lecturer pauses for about two thirds of a second, the sentence is
   complete.
3. **Speech to text.** A speech recognition model writes down the sentence. While the lecturer is still talking, the
   model already shows a preview of the words so far, so readers do not have to wait for the end of the sentence.
4. **Clean up and send.** Known mistakes are removed (for example, models sometimes "hear" *"Thanks for watching"* in
   silence) and the sentence is sent to every screen.

**Why the text does not jump around:** the preview is updated several times per sentence. A word is only fixed once
the model has written the same word twice in a row; until then it is shown in lighter grey. Fixed words never change
again, so the text is calm to read.

## Students join with a code

When the lecturer clicks **Share with students**, CampusCaption shows a room code (like `K7P-42Q`) and a QR code.
Students scan it with their camera, and the captions open in their phone's browser. No app, no account, no name.
Students can choose the text size and colours, and scroll back to re-read. Someone who arrives late still sees the last
few sentences.

## Two microphones

A second microphone can be added, for example for questions from the audience. Each line then shows who is speaking,
like **[Lecturer]** or **[Audience]**. If the audience microphone also picks up the lecturer, that sentence is only shown
once.

## Where it runs

CampusCaption can run on the lecturer's own laptop, or on the university's GPU server, which is faster and more
accurate (see [[Model research|Model-Research]]). On the GPU server, the lecturer connects through a secure SSH
connection, so the server is never open to the internet.

## Privacy and access

- **No audio is stored.** An automatic test checks this, see [[Testing]].
- **Students stay anonymous.** Joining needs no login and the server stores nothing about them.
- **Only the lecturer controls the captions.** An optional password protects starting, clearing and ending a session.
  Students never need it.
- **Ending the session deletes the text** from the server and from every phone.
