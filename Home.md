![CampusCaption](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/banner.png?v=4096ba0)

# CampusCaption

**Live captions for lectures.** The lecturer speaks, and a second later the words appear as text: in the lecturer's
browser, on the projector, and on every student's phone.

It helps students who cannot hear well, who sit far from the front, or who follow the lecture in a second language.

Everything runs on university hardware. The speech recognition happens on our own server, the audio is never
recorded, and nothing is sent to an outside company.

![Live captions floating over slides, a program window and a web browser](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/overlay.png?v=1aae588)

*On the projector: the captions float over slides, any program or a web page.*

| Lecturer's screen | Student's phone | Joining with a QR code |
|---|---|---|
| ![Console](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/console.png?v=c624e58) | ![Phone](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/phone.png?v=c624e58) | ![Share dialog](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/share.png?v=c624e58) |

## Pages

- [[Project overview|Project-Overview]]: the problem, goals, requirements, design decisions, limitations.
- [[Codebase structure|Codebase-Structure]]: how the code is laid out: layers, folder tree, main classes.
- [[How it works|How-It-Works]]: the architecture: components, data flow, speech pipeline, security, deployment.
- [[Desktop overlay|Desktop-Overlay]]: how we put captions on top of the slides.
- [[Model research|Model-Research]]: which speech model we chose, and how we tested accuracy and speed.
- [[Testing]]: how we check that it works and that no audio is stored.
- [[Developer guide|For-Developers]]: setup, every file, how the code fits together, API, deployment, troubleshooting.

## Try it

On Windows, double-click `run.bat` and open http://127.0.0.1:8080/. Press **Start captions** and speak.
