# GLEN videos

This repository holds the recipes and records for videos of GLEN apps: demos of the chat agent,
scripted tutorials, and storyboarded films of animated maps. We keep them here so that each video
can be made again, and so that the next person or agent does not have to rediscover how to record
a MapLibre page on a GPU.

The videos themselves are not in git. They are in the bucket described in
[docs/gpu-and-armada.md](docs/gpu-and-armada.md#storage).

## Recorders

We use three recorders, each for one kind of video. [docs/recorders.md](docs/recorders.md)
compares them.

| Recorder | Records | Clock | Code today |
|---|---|---|---|
| Live demo | one question to a live app, with the agent's work sped up | real time | `SchmidtDSE/glen-website` `tools/demo/` |
| Scripted session | a live app driven by a script of clicks, slider moves, zooms and questions, with captions added afterwards | real time | `SchmidtDSE/ca-wolves` `animation/tutorial/` |
| Storyboard film | a page with its own animation clock, drawn frame by frame from a storyboard of shots | stepped, one frame at a time | `SchmidtDSE/ca-wolves` `animation/render/` |

The code will move here; until then the table says where it is.

## GPU rendering

Headless Chromium draws MapLibre on the lab's GPUs through Vulkan, about a hundred times faster
than the software renderer. A full 1080p film of 3,645 frames takes about 6 minutes on one GPU
slice, against 78 minutes on 64 CPU workers. [docs/gpu-and-armada.md](docs/gpu-and-armada.md)
has the browser flags, the Armada job, storage, timings and the problems we met.

## Videos

[videos/README.md](videos/README.md) lists every video: the app and commit it shows, the
recorder, the model, how long the run took, and where the output is.

## Layout

| Path | Contents |
|---|---|
| `docs/gpu-and-armada.md` | GPU browser flags, Armada jobs on cirrus, storage, timings, problems |
| `docs/recorders.md` | the three recorders and how to choose and check each |
| `videos/README.md` | the catalog of videos |
| `AGENTS.md` | rules for agents working here |
