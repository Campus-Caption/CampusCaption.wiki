# Desktop overlay: captions on top of the slides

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
- **Easy to adjust.** Move the mouse over it to change the text size, the number of lines or the colours, or to
  close it. Drag it anywhere on the screen.

## Two ways to start it

```mermaid
flowchart TB
    Q{"Where does the<br/>CampusCaption server run?"}
    Q -->|"on the lecturer's laptop"| A["Click 'Desktop overlay':<br/>the window opens directly"]
    Q -->|"on the GPU server"| B["Click 'Desktop overlay':<br/>a small file is downloaded.<br/>Double-click it to open the window"]
```

The GPU server cannot open a window on the lecturer's laptop. So in that case the console gives the lecturer a small
Python file that already contains the address and the session. When it is opened, it asks the server for new captions a
few times per second and shows them, through the same secure connection the browser uses.
