# Repository structure for developers

This repository is organized to separate raw resources, documentation, and implementation code.
Everything below reflects the current checkout; folders marked *placeholder* only contain a
`.gitkeep` and are reserved for future work.

## Top-level files

- `README.md` — project intro and entry point.
- `CONTRIBUTING.md` — onboarding checklist and team working style.
- `AGENTS.md` — fast-path map for coding agents.
- `LICENSE` — project license.
- `pyproject.toml` — project metadata and dependencies (managed with `uv`).
- `marks.json` — dataset metadata for the tracking run (channel, plant/stop-growth frames and dates).
- `.env.example` — template for the `HF_TOKEN` environment variable (Hugging Face access token).
- `.devcontainer/` — VS Code / GitHub Codespaces dev container (`devcontainer.json` + `Dockerfile`).
- `notebooks/` — empty local directory; not used (and not tracked).

## Top-level folders

- `/paper/` — research notes and manuscript-related material (placeholder).
- `/docs/` — developer and project documentation.
- `/src/` — source code for the ML pipeline.

## Documentation layout (`/docs`)

- `/docs/onboarding/` — project orientation:
  - `0_readme.md` — what CanopyMap is, the advisor, and the project plan.
  - `related_works.md` — related research (Leaf Only SAM, FastSAM, LeafTrackNet, …).
  - `repo.md` — this guide.
  - `setup.md` — dev environment setup (Codespaces or Colab).
- `/docs/meetings/` — chronological meeting notes:
  - `Oct 8th Meet.md`, `Oct 29th Meeting.md`, `Nov 5th Meeting.md`,
    `Nov 12th Meeting.md`, `Nov 26th meeting.md`, `Dec 3rd meeting.md`.
- `/docs/camp_qmind/` — Camp QMIND demo-day material:
  - `qmind_mvp.md` — the MVP plan for the demo day.
  - `AI_usage.md` — team rules for allowed AI usage (docs/development/paper).
- `/docs/segmentation/` — segmentation documentation (placeholder).
- `/docs/tracking/` — tracking documentation (placeholder).
- `/docs/deployment/` — deployment documentation (placeholder).
- `/docs/assets/` — images used across the docs:
  - Farm/plant photos: `farm_overview.jpg`, `farm_overview_2.JPG`, `roots.jpg`,
    `holder + roots.jpg`, `plants_small.jpg`, `plants_big.jpg`.
  - `sam_meme.jpg` — SAM illustration used in `qmind_mvp.md`.
  - `nov12_plot_doodle.jpg` — growth-plot sketch from the Nov 12th meeting.
  - ChaiNNer tracking figures: `chainner_viewport_snapshot_workflow.png`,
    `chainner_python_grabcut_results.png`, `chainner_sam_green_intersection.png`,
    `chainner_growth_tracking_plot.png` (used in `Dec 3rd meeting.md`).

## Source layout (`/src`)

- `/src/dataset/` — dataset ingestion and cleaning notebooks (Hugging Face `datasets`):
  - `how_to_load.ipynb` — load the dataset and inspect rows/images.
  - `upload_photos_to_huggingface.ipynb` — upload raw photos + metadata to the HF dataset.
  - `post_process.ipynb` — score images by colour and split off black-and-white ones.
  - `filter_out_bad_things_yolo26.ipynb` — run YOLO26 detection to flag/remove images with
    unwanted objects (hands, people, scissors, …).
  - `de_fish_eye.ipynb` — de-fisheye the raw photos via `defisheye`.
  - `upload_seg_to_dataset.ipynb` — attach SAM segmentations (RLE/polygons) to the dataset.
- `/src/segementation/` — SAM3 segmentation and tracking (note: the folder name is misspelled
  "segementation"; it is referenced as-is elsewhere):
  - `sam3_plant_tracking.ipynb` — track plants over time with SAM3, seeded by hand-drawn polygons.
  - `sam3_plant_base_tracking.ipynb` — track plant pots over time, seeded from stored detections.
  - `how_to_load_segmentations.ipynb` — load images + segmentations and overlay them.
  - Tracking outputs: `plant_tracked.jsonl` (per-frame tracks) and the overlay videos
    `plant_tracked.mp4` / `plant_base_tracked.mp4`.
- `/src/tracking/` — growth tracking from segmentation data:
  - `look_for_green_in_segments_chain.chn` — ChaiNNer prototype that isolates green pixels
    (node graph).
  - `look_for_green_in_segments_chain.ipynb` — Python/OpenCV (GrabCut) port of the green filter.
  - `chainner_tracking_green_pixels_and_graphing.ipynb` — runs the green filter across the
    dataset, intersects it with the SAM masks, and graphs plant growth (uses multiprocessing).
  - `graphing/` — exploratory growth-graphing notebooks and ad-hoc files:
    - `geet_graphing_simple_nov19.ipynb`, `kinnel_graphing_simple_nov19.ipynb` — early area /
      green-pixel plots.
    - `budget_flow_table.xlsx`, `Meeting with Pooria Roy-*.mp4`, `Meeting with Pooria Roy.vtt`,
      `Screenshot 2026-11-22 ….png` — supporting/ad-hoc files (may be accidental additions).
- `/src/utils/` — shared helpers:
  - `distortion.py` — `de_fish_eye_image()` wrapper around `defisheye`.
- `/src/assets/` — runtime assets used by the code:
  - `images/` — reference annotations on the undistorted frame:
    `plant_ref.png` + `plant_ref.json`, `plant_holder_ref.png` + `plant_holder_ref.json`.
  - `models/` — model binaries/checkpoints (placeholder).
  - `tracking/green filter/` — reference frames for verifying the green filter:
    `input.zip` / `output.zip` (frames 211–221, input segment vs. expected output).

<!--
## Onboarding flow

1. Read `/README.md` for project goals.
2. Read `/CONTRIBUTING.md` for collaboration workflow.
3. Start from docs in `/docs/segmentation`, `/docs/tracking`, and `/docs/deployment` based on your area.
4. Implement features in the matching `/src/*` module.
-->
