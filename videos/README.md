# Videos

Each entry names the app, the recorder, how the take went, and where the output is. Outputs are in
buckets on the cirrus RustFS (`mirror:` in rclone): earlier takes in `glen-videos/takes/`, the
ca-wolves films and tutorial in `ca-wolves-film/`.

## Fire season film

The 2021 fire season in northern California with ungulate migrations and collared wolves, from the
globe down to Mount Shasta, through the H3 grid to the habitat that burned and the conserved land.
A storyboard film, 2 min 1.5 s at 1080p and 30 fps.

| Version | Commit | Where | Time | Output |
|---|---|---|---|---|
| v1 | ca-wolves `c004768` | 16 CPU workers | 13,311 s | `ca-wolves-film/films/fire-season/c004768/` |
| v2 | `68adddd`, with the habitat zoom | 64 CPU workers | 4,672 s | `ca-wolves-film/films/fire-season/68adddd/` |
| v3 | `2d49d8c`, after the tour button | one RTX 8000 slice | 371 s | `ca-wolves-film/films/fire-season/2d49d8c-rtx8000/` |
| v4 | `53477f1`, daily VIIRS imagery at 70% | one GB10 slice | rendering | `ca-wolves-film/films/fire-season/53477f1-gb10/` |

- Page: ca-wolves `animation/index.html`, also live at https://ca-wolves-migrations.nrp-nautilus.io/
  with a Tour button that plays the storyboard in the browser.
- Storyboard: ca-wolves `animation/storyboards/fire-season.json`, 11 shots.
- Daily imagery: NASA GIBS VIIRS true colour for each date of 2021, crossfading every 3 days, over
  the Esri imagery at 70% (ca-wolves #105). The opening 46 s alone at full opacity and at 70% are in
  `ca-wolves-film/films/fire-season/beb358b-rtx8000-test/` and `6ed01b5-gb10-test/` (frames).

## GLEN tutorial

An introduction to GLEN in the California wolf app (https://ca-wolves.nrp-nautilus.io/): the View
tab, the globe, an animated layer, layer toggles, then questions to the chat agent that add a fire
year slider, filter to 2021, map the habitat that burned as an H3 hex layer, give the share on 30x30
conserved land, and run the animation on the globe. A scripted session, with captions.

- Script and captions: ca-wolves `animation/tutorial/tutorial.json` and `captions.json`, on branch
  `glen-tutorial`.
- Model: NRP DeepSeek V4 Flash, the app's default.
- First GPU take, commit `45d1ecf`: the session ran in 881 s, with answers of 24 s (slider), 41 s
  (filter), 210 s (habitat), 55 s (30x30) and 31 s (globe). The job was evicted over the 8 GiB disk
  default before uploading. Second take, `a4bfe25`: in progress, output in
  `ca-wolves-film/tutorial/a4bfe25/`.

## Earlier takes

Made in November 2026 with the live demo recorder (glen-website `tools/demo/`). Each folder in
`glen-videos/takes/<name>/` has the video, its poster, `chat.txt` with every tool call, and
`settled.png`; the two wolf videos also have a README, the camera path and the scripts that made them.

| Take | App | Question | Agent time | Length |
|---|---|---|---|---|
| `ca-wolves-shasta` | California wolves | none: a camera flight to Mount Shasta with the wolf layer | none | 10.0 s |
| `ca-wolves-swap` | California wolves | Which SWAP species of greatest conservation need have ranges that overlap the Lassen pack territory? | 237 s | 60.7 s |
| `global-30x30-take3` | Global 30x30 | Rank all countries by progress to 30x30 based on WDPA vs by WDPA + LandMark sites | 456 s | 47.0 s |
| `global-30x30-take4` | Global 30x30 | the same | 373 s | 48.4 s |
| `global-30x30-take6` | Global 30x30 | the same | 408 s | 4 min 18 s |
| `global-30x30-take7` | Global 30x30 | the same | 1,818 s | 4 min 28 s |
| `global-30x30-take8` | Global 30x30 | the same | 960 s | 2 min 28 s |
| `tpl-ca-oakland` | TPL California | Show redlining in Oakland, then more | 13 s for the first | 2 min 2 s |
| `tpl-ca-oakland-take2` | TPL California | the same | 52 s for the first | 2 min 23 s |
| `tpl-ca-oakland-take3` | TPL California | the same | 91 s for the first | 6 min 0 s |
| `tpl-ca-oakland-take4` | TPL California | the same | 102 s for the first | 3 min 38 s |

## Website videos

The two videos on the GLEN website, recorded in October 2026 with the live demo recorder. Their
commands, models and checks are in glen-website `docs/demo-video.md`.

| Video | App | Question |
|---|---|---|
| `media/ca-30x30-richness-3d.mp4` | California 30x30 | Show bird species richness across California as 3D extruded hexes. |
| `media/global-30x30-sdm.mp4` | Global 30x30 | Model the habitat suitability of the Iberian lynx under current and 2050 SSP5-8.5 climate and show it with protected areas. |
