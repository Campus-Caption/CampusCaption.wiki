# Desktop overlay: captions on top of the slides

## What it looks like

![Live captions floating over slides, a program window and a web browser](https://raw.githubusercontent.com/Campus-Caption/CampusCaption/main/docs/images/overlay.png?v=1aae588)

## The problem: the black box

Captions are most useful on the projector, right on top of the lecturer's slides, like subtitles on a film. The slides
can be PowerPoint, a PDF or a website, so the captions have to float above any program.

Our first idea was a small browser window with the captions. But **a browser window cannot be see-through.** The
captions always sit inside a solid black box, and that box covers the bottom of the slide, where diagrams and formulas
often are. There is no setting in the browser to change this.

![The same slide with a browser window (left) and with our overlay (right)](https://raw.githubusercontent.com/wiki/Campus-Caption/CampusCaption/images/black-box.png)

*Illustration: the same slide with a browser window (left) and with the CampusCaption overlay (right).*

## Our solution

We built the caption bar as a small **desktop window with tkinter**, the window toolkit that comes with Python. So
nothing extra has to be installed.

- **The background is invisible.** The window is painted in one special colour, and Windows is told to make exactly
  that colour transparent. Only the words remain.
- **Readable on any slide.** The white text has a black outline, like TV subtitles, so it can be read on white and
  on dark slides.
- **Always on top, no frame.** It stays above PowerPoint, even in full-screen mode.
- **Easy to adjust.** Move the mouse over it to change the text size or the background, or to
  close it. Drag it anywhere on the screen.
- **Three lines, always.** More would cover the slide, fewer would cut long sentences.

## Two ways to start it

```mermaid
flowchart TB
    Q{"Where does the<br/>CampusCaption server run?"}
    Q -->|"on the lecturer's laptop"| A["Click 'Desktop overlay':<br/>the window opens directly"]
    Q -->|"on the GPU server"| B["Click 'Desktop overlay':<br/>the window opens on the laptop<br/>(after a one-time setup)"]
```

The GPU server cannot open a window on the lecturer's laptop. So the laptop is set up once with
`setup-overlay-link.ps1` (in the repository). It teaches Windows a `campuscaption://` link. When the lecturer clicks
*Desktop overlay*, the console opens that link, and Windows starts the laptop's Python. Python loads the caption
window's code from the server through the SSH tunnel and runs it straight away, so **no file is downloaded or saved**.
The first time, the browser asks whether it may open Python; ticking *Always allow* makes it one click from then on.

On a shared server every lecturer gets **their own captions**: the link carries the id of the session it was opened
from. When that session ends, the window closes. Laptops that were set up before this change need the setup script once
more.

For safety, the link only ever loads code from the laptop itself (`localhost`, i.e. the SSH tunnel), and only runs it
if it really is the CampusCaption caption window, so no website can use the link to run anything else.
