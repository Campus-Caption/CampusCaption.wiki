# Desktop overlay: solving the black box

## The problem

Captions are most useful where everyone already looks: **on the projector, on top of the lecturer's slides.** The
slides can be PowerPoint, a PDF viewer, a browser, an IDE: any application. So the captions cannot live inside the
slides; they need to float above whatever is on the screen, like subtitles over a film.

The first idea is a small browser window that stays on top and shows the captions. It works, but it always looks like
the left half of this picture:

![Illustration: the same slide with a browser caption window (left) and the native overlay (right)](https://raw.githubusercontent.com/wiki/Campus-Caption/CampusCaption/images/black-box.png)

*Illustration of the same slide with both approaches.*

**A web page cannot make its own window transparent.** Whatever the CSS says (`background: transparent`, `opacity`),
the browser paints the window's background, so the captions sit in an opaque **black box** that covers the bottom of
the slide: exactly where diagrams, formulas and footnotes tend to be. There is no web API to change
this, which made it the hardest user-facing problem of the project.

What the solution had to deliver:

| Requirement | Why |
|---|---|
| truly transparent background, only the text visible | the slide must stay readable |
| always on top, frameless, works over any application | lecturers use different tools |
| readable on any slide colour | white slides, dark slides, photos |
| nothing extra to install | lecturers cannot install software on lecture-hall PCs |
| works when the speech server runs on another machine | the GPU server is reached through an SSH tunnel |

## The solution: a native window with tkinter

`app/desktop_overlay.py` draws the captions in a native window with **tkinter**, the GUI toolkit that ships with
Python. Nothing extra has to be installed: if Python runs CampusCaption, it can draw the overlay.

```mermaid
flowchart LR
    A["tk.Tk()<br/>overrideredirect(True)<br/>no title bar, no frame"] --> B["attributes('-topmost', True)<br/>above every application"]
    B --> C["background = #010203<br/>attributes('-transparentcolor', #010203)"]
    C --> D["Canvas text with a<br/>black outline"]
    D --> E["Only the captions are visible"]
```

How each requirement is met:

- **Transparency through a chroma key.** The window and canvas background are painted in one specific near-black
  colour, `#010203`, and Windows is told that this colour is transparent (`-transparentcolor`). Every pixel of
  that colour disappears, so only the text remains. A near-black key (instead of pure black) keeps the text's own
  black outline visible.
- **Readable on any slide.** Each line is drawn nine times in black, offset by one to three pixels, and once in white
  on top: the broadcast-subtitle look that stays legible on white and on dark slides. The sentence still being spoken
  is a slightly dimmer white.
- **Always on top and frameless.** `overrideredirect(True)` removes the title bar and border, `-topmost` keeps the
  window above PowerPoint's full-screen slideshow.
- **Sharp on high-resolution screens.** The process declares itself DPI-aware (`SetProcessDpiAwareness`), so Windows
  does not blur it by scaling a bitmap.
- **Sized from the real font.** The window height is computed from the font's measured line height
  (`font.metrics("linespace")`), so three lines always fit at any display scaling, and a line is never drawn cut off
  at the top edge after a resize.
- **Controls only when needed.** Hovering shows a small toolbar: text size A− / A+, 1 to 5 lines, theme, and ✕.
  Moving the mouse away hides it again, so only the captions remain. The window can be dragged anywhere and resized
  from the corner grip. Keyboard: `+` / `−`, `t` for theme, `Esc` to close.
- **Themes.** *Transparent* (default), plus *Dark*, *Light* and *Contrast* as semi-transparent bars. The chroma key is
  used on Windows (the lecture-hall PCs); on macOS and Linux *Transparent* is shown as the dark bar.

The caption logic (`CaptionOverlayState`) is plain Python with no GUI code, so it is tested without opening a window.
It mirrors the browser's `CaptionFeed.Renderer`: the same events give the same lines, with the same speaker labels.

## Two ways to run it

The overlay has to appear on the **lecturer's screen**, but the speech server is not always on the lecturer's
computer. The same file therefore runs in two modes.

### Mode 1: server on the lecturer's computer

```mermaid
sequenceDiagram
    participant C as Console (browser)
    participant S as Server
    participant O as Overlay process
    C->>S: POST /api/captions/session/{id}/desktop-overlay
    S->>O: start "python -m app.desktop_overlay"
    S->>S: subscribe to the session like any viewer
    loop caption events
        S->>O: one JSON line per event on stdin
    end
    C->>S: DELETE /api/captions/desktop-overlay (or End session)
    S->>O: {"type":"close"}, then close stdin
```

`DesktopOverlayManager` starts the window as a child process and forwards every caption event as one line of JSON on
its standard input. The window is a separate process because tkinter needs the main thread of its own process. The
console button toggles between *Desktop overlay* and *Close desktop overlay*, and re-checks when the lecturer returns
to the tab in case the ✕ in the overlay was used. These two endpoints only accept requests from the same computer
(`127.0.0.1` / `::1`), so nobody on the network can open windows on the lecturer's screen.

### Mode 2: server somewhere else (GPU server, SSH tunnel)

```mermaid
sequenceDiagram
    participant C as Console (lecturer's browser)
    participant S as GPU server (through the SSH tunnel)
    participant O as CampusCaption-overlay.pyw (lecturer's laptop)
    C->>S: GET /api/captions/session/{id}/desktop-overlay.pyw
    S-->>C: this file, with REMOTE_URL and REMOTE_SESSION filled in
    Note over C,O: the lecturer double-clicks the downloaded file
    loop every 0.4 s
        O->>S: GET /api/captions/session/{id}
        S-->>O: snapshot (only queued when it changed)
    end
    S-->>O: 404 after End session → "The session has ended."
```

A server process cannot open a window on someone else's screen. When the console sees that the server cannot show
a window itself (`desktop_overlay.available` is false, e.g. a server without a display), the button **downloads the
overlay as a script** instead: the server returns `app/desktop_overlay.py` itself with two constants filled in, the
address the console is using and the session id. Because the file imports only the Python standard library at module
level, it runs on any laptop with Python, without the rest of the project. It reads the session through the same
address as the console, so it works through the SSH tunnel without any extra port. If the server becomes unreachable it
says so once ("Can't reach CampusCaption. Is the console (or SSH tunnel) still open?") instead of showing a frozen bar.

## Where to look in the code

| What | Where |
|---|---|
| window, drawing, toolbar, drag / resize | `DesktopOverlayApp` |
| caption state shared by both modes | `CaptionOverlayState` |
| child process and event forwarding | `DesktopOverlayManager` |
| remote polling | `poll_session()`, `run_remote()` |
| script download | `launcher_source()` and `GET …/desktop-overlay.pyw` in `app/api.py` |
| console button logic | `toggleDesktopOverlay()` / `downloadDesktopOverlay()` in `frontend/static/js/app.js` |
| tests | `test_desktop_overlay_*` and `test_remote_overlay_polls_until_the_session_ends` in `tests/test_app.py` |
