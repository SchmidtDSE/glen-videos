# Agent guide

Read `docs/gpu-and-armada.md` before recording anything, and `docs/recorders.md` to choose a
recorder.

- **Record on a GPU slice.** Use the cirrus Armada queue (`armadactl -c cirrus`), never the bare
  `armadactl`, which goes to NRP. In the Jupyter pod, run at most one or two headless browsers, and
  only to check a script: an out-of-memory kill there takes down the other sessions in the pod.
- **No keys in jobs.** Jobs get presigned URLs signed with the rclone remote `mirror`. Never print a
  key or put one in a job file, a repo or a log. Job files hold working URLs, so they are ignored by
  git.
- **Outputs go to the bucket, not git.** Large files are ignored here. Record each new video or
  take in `videos/README.md`: the app and its commit, the recorder, the model, timings, and the
  output's bucket path.
- **Check a take before calling it done.** Make a contact sheet of frames and look at it; for chat
  questions, read the tool calls and check the map matches the answer (glen-website
  `docs/demo-video.md`).
- **Chat answers vary.** A live session can differ between takes, and each retry of a failed job
  repeats the live session.
- **The pages being filmed belong to their app repos.** Change a page in its own repo; record here
  which URL and commit a video used.
- **Disclose, do not credit.** Commits and PRs carry no co-author trailers or tool credit;
  `DISCLOSURE.md` records the use of Claude.
- **Headings and captions** are plain noun phrases and complete sentences, without commas in titles.
