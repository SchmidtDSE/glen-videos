# Recorders

## Choosing a recorder

| Video | Recorder |
|---|---|
| One question to an app, showing what the agent does | live demo |
| A tour of an app's controls and several questions, with captions | scripted session |
| An animation the page draws on its own clock, with camera moves and captions | storyboard film |

The live demo and the scripted session record the real app in real time, including the time the
agent spends working, and speed that part up afterwards. The storyboard film controls the page's
clock and draws each frame when its tiles have loaded, so it never drops a frame and can be
rendered in parallel.

## Live demo

Code: `SchmidtDSE/glen-website` `tools/demo/` (`record.py`, `edit.py`, `still.py`), documented in
glen-website `docs/demo-video.md`.

`record.py "QUESTION" OUT --app URL --model LABEL` opens the app at 1600 x 900, chooses the
model, types the question, and saves Chrome's screencast frames with their times while the agent
works. It logs the app's camera moves so that `edit.py` plays those at normal speed. `--orbit`
turns and tilts the map with the keyboard after the answer; `--tour-layers` shows each new layer
in turn. `edit.py OUT film.mp4 poster.jpg SECONDS` speeds the agent's work up to fill SECONDS and
labels it.

Check every take before using it: a tool call can report success without changing the map.
glen-website `docs/demo-video.md` lists the checks (the `[HOOK]` lines, `ERROR` lines,
`settled.png` and `chat.txt`).

## Scripted session

Code: `SchmidtDSE/ca-wolves` `animation/tutorial/`.

- `tutorial.json` is the script: a list of steps, each one of `click`, `toggle` (a layer, by part
  of its id), `wheel` (zoom with the mouse wheel about a place to a zoom), `slide` (move a handle of
  a slider the agent made), `ask` (type a question and wait for the answer), `read` (scroll the chat
  through the answer at reading pace), `wait` and `mark`.
- `record_session.py SCRIPT OUT` runs it against the live app and saves the screencast frames,
  `frames.json` (each frame's time) and `events.json` (the marks, and the start and end of every
  answer). While the agent works it keeps at most four frames a second, since that part is sped
  up anyway.
- `compose.py OUT captions.json film.mp4 --fonts DIR` cuts the film. Each wait for the agent
  keeps 1.5 s at the start and 1 s at the end at normal speed and plays the rest in 4 s, labelled
  with the speed and the agent's real time. Captions are timed from the marks, so they can be
  edited and the film cut again without recording again. With `--fonts` pointing at Inter, the
  captions use Inter; otherwise DejaVu Sans.
- `cirrus/job.py REF` writes the Armada job that records on a GPU slice and uploads the frames,
  the log and a first cut.

The recorder draws a mouse pointer and a ring on each click, since headless Chromium shows none.
It reads the map's zoom and projects places to pixels through the MapLibre map, which an init
script finds when the app adds its first control. Every camera move is still a mouse wheel or a
click.

## Storyboard film

Code: `SchmidtDSE/ca-wolves` `animation/render/`, with the page `animation/index.html` and the
storyboard `animation/storyboards/fire-season.json`.

The page must expose `window.anim`:

| Member | Use |
|---|---|
| `ready` | a promise that resolves when the page's data have loaded |
| `setTime(t)` | draw the clock at time t |
| `setState(state)` | set film layers and their opacities |
| `setCaption(html, opacity)` | show a caption |
| `jumpTo(camera)` | move the camera |
| `frameReady()` | resolve when every tile is loaded and the state is drawn |

A storyboard is a list of shots. Each shot sets a length, a clock range, camera keyframes,
captions and state fades. `record.py STORYBOARD OUT --workers N` shares the frames among N
browsers through a queue, retries a frame that fails with a fresh browser, and encodes the film.

**Scene cache.** Each shot has a fingerprint: a hash of its planned frames, the frame size, the
page's query string and the git blob ids of the page and its data. `--cache DIR` reuses finished
shots and stores each new one as soon as it is drawn, so an edit re-renders only the shots it
changes. On cirrus the cache is `films/<storyboard>/shots/<id>-<fingerprint>.tar` in the bucket.
Map tiles fetched over the network are not in the fingerprint: after changing a tile source,
delete the affected shots' cache entries by hand.

A shot with `"join": "fade"` crossfades with the end of the shot before it.

**On cirrus.** `render/cirrus/job.py REF --gpu [PRODUCT] --workers N` plans the shots at commit
REF, checks which are cached, and writes a job that renders the rest; `--frames A-B` renders only
those frames, as a test.
