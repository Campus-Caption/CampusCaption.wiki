![CampusCaption](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/banner.png?v=5)

# CampusCaption

**Live captions for lectures.** The lecturer speaks, and about a second later the words appear as text: in the lecturer's
browser, on the projector, and on every student's phone.

It helps students who cannot hear well, who sit far from the front, or who follow the lecture in a second language.

Everything runs on university hardware. The audio is never recorded, nothing is sent to an outside company, and the
captions are gone when the lecture ends: this is a live caption tool, not a transcript.

It is a student project and still has weak spots. [[Challenges and what we solved|Challenges]] says what was hard,
what we tried and what is still open.

![Live captions floating over slides, a program window and a web browser](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/overlay.png?v=1aae588)

*On the projector: the captions float over slides, any program or a web page.*

| Lecturer's screen | Student's phone | Joining with a QR code |
|---|---|---|
| ![Console](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/console.png?v=10832f3) | ![Phone](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/phone.png?v=10832f3) | ![Share dialog](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/share.png?v=10832f3) |

## Pages

- [[Project overview|Project-Overview]]: the problem, goals, requirements, design decisions, limitations.
- [[Challenges and what we solved|Challenges]]: what went wrong, what we changed, and what is still unsolved.
- [[Codebase structure|Codebase-Structure]]: how the code is laid out: layers, folder tree, main classes.
- [[How it works|How-It-Works]]: the architecture: components, data flow, speech pipeline, security, deployment.
- [[Desktop overlay|Desktop-Overlay]]: how we put captions on top of the slides.
- [[Model research|Model-Research]]: which speech model we chose, and how we tested accuracy and speed.
- [[Testing]]: how we check that it works and that no audio is stored.
- [[Developer guide|For-Developers]]: setup, every file, how the code fits together, API, deployment, troubleshooting.

## Try it

On Windows, double-click `run.bat` and open http://127.0.0.1:8080/. Press **Start captions** and speak.
