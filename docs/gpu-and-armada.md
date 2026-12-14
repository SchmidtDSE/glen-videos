# GPU rendering on Armada

We record in headless Chromium. Without a GPU, Chromium draws WebGL with SwiftShader, its software
renderer, and a MapLibre frame with terrain or a globe can take minutes on one core. On a GPU the
same frame takes about a tenth of a second. Every recording that draws many frames, or that needs
a smooth real-time screencast, should run on a GPU slice.

## Nodes

The lab's Armada queue on cirrus (`armadactl -c cirrus`, queue `cboettig`, namespace
`armada-jobs`) reaches these GPUs. Each is shared in time slices: one slice gives a pod the whole
card when it is otherwise idle.

| Node | GPU | Architecture | `nvidia.com/gpu.product` |
|---|---|---|---|
| cirrus | Quadro RTX 8000, 48 GB | amd64 | `Quadro-RTX-8000-SHARED` |
| nimbus2 | NVIDIA GB10 | arm64 | `NVIDIA-GB10-SHARED` |

In December 2026 there was spare GPU capacity on cirrus, nimbus2 and thelio. Thelio's product label
is not recorded here yet [verify].

## Browser

| Setting | Value |
|---|---|
| Image | `mcr.microsoft.com/playwright/python:v1.66.0-noble`, with `pip install playwright==1.66.0` (the image has the browsers but not the Python package) |
| Packages | `libvulkan1 libegl1 libgl1 vulkan-tools` (the image has the browsers but not the loaders) |
| Pod | `runtimeClassName: nvidia`, one `nvidia.com/gpu`, `NVIDIA_DRIVER_CAPABILITIES=all` (the default leaves out graphics) |
| Playwright | `channel="chromium"` (full Chromium, not the headless shell) |
| Flags | `--use-angle=vulkan --enable-features=Vulkan --ignore-gpu-blocklist --enable-gpu` |

`--use-angle=gl-egl` also reaches the card. `--use-gl=egl` falls back to SwiftShader without an
error, so check the renderer: the job should print the WebGL renderer string, which names the card,
for example `ANGLE (NVIDIA, Vulkan 1.4.312 (NVIDIA Quadro RTX 8000 ...))`. ca-wolves
`animation/render/cirrus/gpu_probe.py` tries each combination of channel and flags and prints the
best as `BEST <json>`; the recorders read it from `RECORD_CHROME`.

Frames from the GPU match SwiftShader's to JPEG noise (a mean difference of 1.4 to 2.4 out of 255).

## Armada job

A job generator script writes the job file, and `armadactl -c cirrus submit <file>` submits it.
The job:

1. starts from the Playwright image and downloads its own script from GitHub at a pinned commit;
2. installs ffmpeg and the GPU loaders, runs the GPU probe and exports `RECORD_CHROME`;
3. records, then uploads its outputs and log through presigned URLs.

Requests equal limits. Memory is about 1.5 GiB per browser. A browser on a GPU needs about one
core; on SwiftShader it needs two.

**Local disk must be requested.** The namespace's default limit on `ephemeral-storage` is 8 GiB,
and a pod over it is evicted. A 15-minute session at 1080p saved about 15,000 JPEG frames; with
their tar file that passed 8 GiB, and the job was evicted three times before it asked for 40 GiB:

```yaml
requests: {cpu: "4", memory: "8Gi", ephemeral-storage: "40Gi", nvidia.com/gpu: "1"}
limits:   {cpu: "4", memory: "8Gi", ephemeral-storage: "40Gi", nvidia.com/gpu: "1"}
```

**Armada retries a failed job**, so a job that fails late repeats its whole run. For a session
with a live chat agent, every retry is another live session.

**Watch with one call, not a loop.** `timeout 15 armadactl -c cirrus watch cboettig <jobset> --raw`
prints the event history; `JobFailedEvent` lines carry the reason. Cancel with
`armadactl -c cirrus cancel job cboettig <jobset> <job-id>`. A job can wait in the queue behind
another one on the same GPU product; a different product often starts at once.

## Storage

Outputs go to the cirrus RustFS at https://s3.carlboettiger.info. The bucket `glen-videos` is
for all videos; its `takes/` folder holds the earlier takes. The ca-wolves films and tutorial are
still in `ca-wolves-film`, where their job generators write. The job holds no key. The generator signs one presigned URL per object with the rclone remote
`mirror`, valid for 24 hours, and passes the URLs in the job's environment. The job file therefore
holds working URLs: it is written next to the generator and ignored by git, never committed.

The log's URL can be reused until it expires, so a job uploads its log every few minutes and
progress can be read while it runs:

```bash
rclone cat mirror:ca-wolves-film/<prefix>/render.log | tail
```

A waiter that polls the bucket should look for the job's own last line ("uploaded ..."), not for
the file's name: an object can be listed before its upload completes.

## Timings

| Video | Frames | Where | Time |
|---|---|---|---|
| ca-wolves fire-season film | 3,645 at 1080p | 16 SwiftShader workers on CPU | 13,311 s |
| ca-wolves fire-season film | 3,645 | 64 SwiftShader workers on CPU | 4,672 s |
| ca-wolves fire-season film | 3,645 | one RTX 8000 slice, 8 browsers | 371 s |
| fire-season opening with daily imagery | 1,380 | one RTX 8000 slice, 8 browsers | 244 s |
| fire-season opening with daily imagery | 1,380 | one GB10 slice, 8 browsers | 191 s |
| GLEN tutorial session | 881 s of live session | one RTX 8000 slice, 1 browser | screencast at about 17 frames per second on average |

Daily satellite tiles cost time: the opening ran at 0.2 s per frame with them against 0.1 s
without, since each new date fetches new tiles.

## Problems we met

- **Removing a MapLibre source while its tiles load** leaves tiles that never finish, so
  `areTilesLoaded()` stays false and a frame recorder waits forever. MapLibre logs
  `Cannot read properties of undefined (reading 'signal')`. Keep sources and change their tiles with
  `source.setTiles(...)` instead (ca-wolves #105).
- **`map.loaded()` may never settle** on a page with animated layers, which keep loading data. Wait
  for the app's own ready signal and for its loading overlay to go instead.
- **A recorder's wait for a chat answer** should watch the send button's state, not text on the
  page: GLEN's send button reads "Send" only when the agent is idle.
- **Clicks on hidden controls** fail: GLEN's sidebar has View and Chat tabs, and a control on the
  hidden tab is not visible. Open its tab first.
- **Software rendering in the Jupyter pod** is for checking a script, at one or two browsers. A
  headless browser at 1080p uses about 1.5 GiB, and several of them can exhaust the pod's memory.
