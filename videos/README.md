# Videos

Each entry names the app, the recorder, how the take went, and where the output is. Outputs are in
one bucket, `glen-videos`, on the cirrus RustFS (`mirror:` in rclone). Anyone can read
`films/` and `tutorials/` at https://s3.carlboettiger.info/glen-videos/ followed by the path;
`takes/` stays private. The bucket allows no listing, so each entry gives its full path. The older
bucket `ca-wolves-film` holds copies of the first fire season films and tutorial takes.

Published films are re-encoded for the web as `film-web.mp4`: H.264 at CRF 23, preset slow, with
`+faststart`. On the Wyoming film this cut 342 MB to 130 MB at an SSIM of 0.974 against the
original; CRF 20 gave 219 MB at 0.984, and x265 saved only another 6%.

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

## Wyoming season film

A year with the Red Desert to Hoback mule deer: the camera follows the herd north in spring on the
MODIS 16-day vegetation index (NASA GIBS), flies low along the Teton front in summer, follows the
herd south in autumn past the Roosevelt fire, and ends on the private-land pinch points the routes
share and the growth of developed land around Pinedale (Landsat 1985 against today's imagery, with
Annual NLCD developed classes). A storyboard film, 3 min 34 s at 1080p and 30 fps.

- Page and storyboard: wyoming-public-demo `animation/index.html` and
  `animation/storyboards/wyoming-season.json`, branch `wyoming-season-film`.
- Render: commit `fb56565` on one GB10 slice with 4 workers. Output:
  https://s3.carlboettiger.info/glen-videos/films/wyoming-season/fb56565-gb10/film-web.mp4
- The render job asks for 16 GiB of memory and 64 GiB of disk. The 8 GiB disk default and a memory
  check that counted page cache as used memory each stopped one attempt.

## GLEN tutorial with the California wolf app

A scripted live session in https://ca-wolves.nrp-nautilus.io/, recorded on a GB10 slice with
`animation/tutorial/record_session.py` (ca-wolves, branch `glen-tutorial`). It opens on the globe
with the migrations animated, flies in over the Sierra, opens the sidebar, shows layers, the info
button and the H3 grid, then asks the chat agent to frame the Lassen pack territory, add a fire year
slider, filter to 2021 and map the habitat that burned as an H3 hex layer.

- Camera flights are recorded slower than they play (`slow` in a `fly` step), with the page's
  animation clock slowed to match through a hook on `requestAnimationFrame`; `compose.py` speeds
  them back up. A `clock` step sets the migration date before a flight.
- `retime.py` cuts a clean take to a set pace from `pace.json`, and `compose.py` burns the captions
  from `captions.json` on the result.
- The recorder loads the branch's `layers-input.json` in place of the app's, so a take can show
  layer settings before they are merged.
- Model: NRP DeepSeek V4 Flash, the app's default.

| Take | Commit | Notes | Output |
|---|---|---|---|
| 2 | `39a43f5` | Wolf layers on at the start, sparse migrations, a 55 s wheel zoom | `tutorials/ca-wolves/39a43f5/` |
| 3 | `bba245d` | October migrations, larger dots; cut to 3 min 54 s | https://s3.carlboettiger.info/glen-videos/tutorials/ca-wolves/bba245d/film-paced.mp4 |
| 4 | `b0417fd` | No clicks on an open tab; the grid too faint to see on video | `tutorials/ca-wolves/b0417fd/` |
| 5 | `bdef7ce` | Grid in white down to Wellman Hall, ending on the wolves; cut to 4 min 20 s | https://s3.carlboettiger.info/glen-videos/tutorials/ca-wolves/bdef7ce/film-paced.mp4 |
| 6 | `5c154d6` | Every pack territory back for a slower ending over the northeastern packs | https://s3.carlboettiger.info/glen-videos/tutorials/ca-wolves/5c154d6/film-paced.mp4 |

## GLEN tutorial with the Wyoming app

The same recorder in https://wyoming-public-demo.nrp-nautilus.io/: a flight up the Red Desert to
Hoback route to the Tetons, the layer tour and H3 grid, Annual NLCD switched between 1985 and 2025
at Pinedale, and three chat questions on the herd's routes, its private-land pinch points and the
growth of developed land on them. Script in wyoming-public-demo `animation/tutorial/`.

- Take `2fa16f6`, cut to 3 min 36 s:
  https://s3.carlboettiger.info/glen-videos/tutorials/wyoming/2fa16f6/film-paced.mp4
- Take `2ec415d`, cut to 5 min 56 s: one herd from the opening, the autumn return before the
  sidebar, NLCD at Pinedale, new development since 1985 as a hex layer with the H3 grid zoomed to its
  cells, the herd's corridor, and every herd at the close:
  https://s3.carlboettiger.info/glen-videos/tutorials/wyoming/2ec415d/film-paced.mp4
- Take `db3b74b`, cut to 5 min 56 s: take 7 with a lower tilt at the Tetons, the camera kept in
  place when the agent clears the herd filter, and the close starting in mid-April:
  https://s3.carlboettiger.info/glen-videos/tutorials/wyoming/db3b74b/film-paced.mp4
- Take `cfb7d2c`, cut to 5 min 56 s: take 8 with the Teton shot looking west at the range, so
  Jackson Lake and a miscoloured imagery tile on it stay out of frame:
  https://s3.carlboettiger.info/glen-videos/tutorials/wyoming/cfb7d2c/film-paced.mp4
- Take `e941031`, cut to 5 min 59 s: take 9 recorded on GLEN v5.8.0, whose seasonal clock loops
  exactly one year. The migrations' speeds are scaled by 458/365, so the same dates fall at the
  same moments as in takes 7 to 9:
  https://s3.carlboettiger.info/glen-videos/tutorials/wyoming/e941031/film-paced.mp4
- The NLCD year selector and larger dots the take shows are live in both Wyoming apps
  (wyoming-public-demo #90, wyoming #140).

## Cocoa and protected forest with the nature-policy app

A scripted live session in https://nature-policy.nrp-nautilus.io/screen/ that tells the story of the Wallacea study (SchmidtDSE/wallacea, `explorer/BASKET.md`): most global maps cannot tell cocoa farms from protected forest in the Peruvian Amazon. The camera flies to the Ucayali moist forests with the cocoa probability map and protected areas on, and the chat agent answers three questions: mean species abundance, human modification and canopy height on cocoa and protected areas; how two land cover maps class the cocoa; and bird records at equal numbers of records. A closing card lists the data sources. Script and captions in nature-policy `animation/tutorial/` (#44), with the recorder copied from wyoming-public-demo `animation/tutorial/` at `584447f`.

- Take `bfb7f76`, on one Quadro RTX 8000 slice (WebGL through Vulkan on the GPU), 3 min 5 s. The three answers took 6 min 34 s, 6 min 8 s and 6 min 53 s, with no page errors. The badge was moved from the top right to the bottom right of the map and the captions were recut from `clean.mp4`:
  https://s3.carlboettiger.info/glen-videos/tutorials/nature-policy/bfb7f76/film-captioned.mp4
- The flight to the Ucayali was recorded in real time (`slow` 1). The screencast gave about 19 distinct frames a second, with some frames held for up to 8 film frames, so the zoom judders. A later take should record the flight with `slow` 4, as the Wyoming takes do.
- Model: NRP DeepSeek V4 Flash, the app's default.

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
