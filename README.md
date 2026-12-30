# 2026 Multi-Angle Character Consistency Benchmark

Public dataset, charts, and audit notes from 100 first-return image-edit runs (plus 5 pre-run calibration checks) across 5 image models from Google, OpenAI, and ByteDance.

- Full write-up: https://charaflow.com/character-consistency-benchmark
- Run date: 2026-12-30
- Subjects: 4 original fictional adult characters (3 photorealistic, 1 hand-painted gouache illustration)
- Note: Published by [CharaFlow](https://charaflow.com). First returns only (no cherry-picking, no retries). Only official model names and user-facing retail pricing appear here.

## Main takeaways

1. **Duplicate side profiles in 1x4 turnarounds (12/12 vs 0/8).** All three Google Nano Banana models produced two opposite side profiles (`12/12`, with Nano Banana Pro reversing order to `R/L`). Both GPT Image 2.6 Flare (`low`, `0/4`) and Seedream 5.5 (`0/4`) duplicated the same side profile twice on every test character.
2. **Anchor-pinned vs chained drift (+8.2 to +8.5 points at Frame 3).** Across 8 counterbalanced 3-frame trajectories, pinning Image 1 held a mean MediaPipe geometry score of `91.6` (`n=14`) compared to `87.5` (`n=12`) for chained editing (`F1 -> F2 -> F3`). At Frame 3, chaining dropped `-8.5` points on GPT Image 2.6 Flare (`93.3` vs `84.8`) and `-8.2` points on Nano Banana 2.1 (`89.4` vs `81.2`).
3. **Expression grids & illustration style.** All 5 models preserved Maya's gouache texture, freckles, and round glasses. `19/20` expression sheets rendered clean 3x2 grids; `1/20` (Nano Banana 2.1 on Maya) emitted a 3x3 grid repeating row 2.

## Figures

### Turnaround stress test (duplicate-profile bug)
![Turnaround Duplicate-Profile Trap](figures/fig1-turnaround-mirror-trap.jpg)

### Gouache storybook test (6-expression grid)
![Maya 6-Expression Grid](figures/fig2-maya-expressions-grid.jpg)

### Anchor-pinned vs chained editing (facial geometry drift)
![Anchor vs Chain Drift](figures/fig3-anchor-vs-chain-drift.jpg)

## Stage 1 results (4 characters x 5 models x 3 tasks = 60 calls)

| Model | Delivered | Opposite turnaround sides | Valid 3x2 grids | Dual-AI strict Pass* | Portrait geometry (MediaPipe, n=4) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Google · Nano Banana 2.1 | 12/12 | 4/4 (`L/R`) | 3/4 | 0/12 | 94.6 |
| Google · Nano Banana 3 | 12/12 | 4/4 (`L/R`) | 4/4 | 2/12 | 97.4 |
| Google · Nano Banana Pro | 12/12 | 4/4 (`R/L` rev.) | 4/4 | 2/12 | 95.2 |
| OpenAI · GPT Image 2.6 Flare (`low`) | 12/12 | 0/4 (dup. side) | 4/4 | 6/12 | 98.5 |
| ByteDance · Seedream 5.5 | 12/12 | 0/4 (dup. side) | 4/4 | 2/12 | 90.2 |

*\*Strict Pass requires both independent blind graders (Gemini and GPT) to grade all 4 checklist items Pass, with zero Minor Drift allowed.*

## Stage 2 drift control (8 counterbalanced trajectories = 40 calls)

- Characters: `arthur`, `hana`
- Models: Nano Banana 2.1, GPT Image 2.6 Flare (`low`)
- Round 1 order: `dusk_street -> rooftop_breeze -> night_alley`
- Round 2 order: `rooftop_breeze -> night_alley -> dusk_street`
- Shared Frame 1 is reported once. Frame 2 and Frame 3 use identical, frame-independent prompts.

| Metric (F2 and F3 only) | Arm A (anchor pinned) | Arm B (chained) |
| :--- | :---: | :---: |
| Delivered | 16/16 | 16/16 |
| Mean facial geometry (0–100) | 91.6 (`n=14`) | 87.5 (`n=12`) |
| GPT Image 2.6 Flare (`low`), Frame 3 | 93.3 (`n=4`) | 84.8 (`n=4`) |
| Nano Banana 2.1, Frame 3 | 89.4 (`n=3`) | 81.2 (`n=2`) |
| Dual-AI visual Pass | 6/16 | 8/16 |

## Files

```text
.
├── README.md
├── data/
│   └── benchmark-2026-public.json   # Sanitized per-item scores, aggregates & audit notes
└── figures/
    ├── fig1-turnaround-mirror-trap.jpg
    ├── fig2-maya-expressions-grid.jpg
    └── fig3-anchor-vs-chain-drift.jpg
```

## Method & corrections

- **Geometry metric:** [Google MediaPipe Face Landmarker](https://developers.google.com/mediapipe/solutions/vision/face_landmarker) (Apache-2.0) normalized Procrustes error across 35 stable anchors, mapped to `0–100` via `100 * exp(-4 * rmse)`. Single-portrait outputs only; steep profiles or undetected faces are marked `N/A`.
- **Blind grading:** Outputs were EXIF-stripped, assigned random IDs (`B001`–`B100`), placed next to anchors, and scored independently by Gemini and GPT across `structure`, `identity`, `outfit_style`, and `coherence`. This is an automated plus dual-AI blinded pass, not a large human crowd study.
- **Latency excluded:** API turnaround varies with queue load and routing rather than raw model speed.
- **Correction log:** The raw GPT blind pass marked 5 Maya expression sheets Fail because "the scarf remains," even though the expression prompt asked to keep her scarf (only `outfit_scene` removed it). Raw records remain intact inside `data/benchmark-2026-public.json` alongside `verified_handoff_audit`.
- **Resolution note:** At `1K`, GPT Image 2.6 Flare (`low`) returned mixed `1024x1024` and `1254x1254` pixels; all other tested models returned `1024x1024`.
- **Limits:** Higher quality tiers (`medium`/`high`) or `2K`/`4K` resolutions may change turnaround profile accuracy. A single front reference cannot verify a true back view, only cross-panel coherence.

## License

Shared under CC BY 4.0. Please link back to [charaflow.com/character-consistency-benchmark](https://charaflow.com/character-consistency-benchmark) when citing.
