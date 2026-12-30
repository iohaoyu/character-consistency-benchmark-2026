# 2026 Multi-Angle Character Consistency Benchmark

Reproducible evaluation data, visual comparisons, and audit notes from **100 first-return image-edit runs** (plus 5 pre-run calibration checks) comparing 5 active 2026 image models from **Google**, **OpenAI**, and **ByteDance**.

> **Canonical report:** [https://charaflow.com/character-consistency-benchmark](https://charaflow.com/character-consistency-benchmark)  
> **Run date:** 2026-12-30  
> **Subjects:** 4 original fictional adult characters (3 photorealistic + 1 hand-painted gouache illustration)  
> **Disclosure:** Published by [CharaFlow](https://charaflow.com). All outputs represent first returns only (no cherry-picking, no retries). Only official model names and user-facing retail pricing are included.

---

## Key Findings

1. **Duplicate-Profile Trap (`12/12` vs `0/8`):** In single-image `1×4` turnaround sheets (Front / Left Profile / Back / Right Profile), all three Google models produced two opposite side profiles (`12/12`, though `Nano Banana Pro` reversed order to `R/L`). Both **GPT Image 2.6 Flare (`low`, `0/4`)** and **Seedream 5.5 (`0/4`)** duplicated the **same profile direction twice** across every test character.
2. **Anchor-Pinned vs. Chained Drift (`+8.2` to `+8.5` pts at Frame 3):** Across 8 counterbalanced 3-frame trajectories, pinning the original anchor image held a mean MediaPipe facial geometry score of **`91.6`** (`n=14`) versus **`87.5`** (`n=12`) for chained editing (`F1 → F2 → F3`). At Frame 3, chaining dropped **`-8.5`** points on GPT Image 2.6 Flare (`93.3` vs `84.8`) and **`-8.2`** points on Nano Banana 2.1 (`89.4` vs `81.2`).
3. **Expression Grids & Non-Photorealistic Style:** All 5 models preserved the gouache texture, freckles, and round glasses of our illustrated character (`Maya`). `19/20` expression sheets rendered clean `3×2` grids; `1/20` (`Nano Banana 2.1 × Maya`) emitted a `3×3` grid repeating row 2.

---

## Visual Summary

### 1. Turnaround Stress Test — The Duplicate-Profile Trap
![Turnaround Duplicate-Profile Trap](figures/fig1-turnaround-mirror-trap.jpg)

### 2. Non-Photorealistic Gouache — 6-Expression Grid
![Maya 6-Expression Grid](figures/fig2-maya-expressions-grid.jpg)

### 3. Anchor-Pinned vs. Chained Editing — Facial Geometry Drift
![Anchor vs Chain Drift](figures/fig3-anchor-vs-chain-drift.jpg)

---

## Stage 1 Results (`4 Characters × 5 Models × 3 Tasks = 60 Calls`)

| Vendor & Model | Delivered | Turnaround Opposite Sides | Valid `3×2` Expressions | Dual-AI Strict `Pass`* | Portrait Geometry (`MediaPipe`, `n=4`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Google · **Nano Banana 2.1** | `12/12` | **4/4** (`L/R`) | `3/4` | `0/12` | `94.6` |
| Google · **Nano Banana 3** | `12/12` | **4/4** (`L/R`) | **4/4** | `2/12` | `97.4` |
| Google · **Nano Banana Pro** | `12/12` | **4/4** (`R/L` rev.) | **4/4** | `2/12` | `95.2` |
| OpenAI · **GPT Image 2.6 Flare** (`low`) | `12/12` | **0/4** (dup. side) | **4/4** | **`6/12`** | **`98.5`** |
| ByteDance · **Seedream 5.5** | `12/12` | **0/4** (dup. side) | **4/4** | `2/12` | `90.2` |

*\*Both independent blinded AI evaluators (Gemini and GPT) had to grade all 4 handoff dimensions `Pass` (zero `Minor Drift` allowed).*

## Stage 2 Drift Control (`8 Counterbalanced Trajectories = 40 Calls`)

- Characters: `arthur`, `hana`
- Models: `Nano Banana 2.1`, `GPT Image 2.6 Flare (low)`
- Round 1: `dusk_street → rooftop_breeze → night_alley`
- Round 2: `rooftop_breeze → night_alley → dusk_street`
- Shared `Frame 1` is reported once (never double-counted). `Frame 2` and `Frame 3` use word-for-word identical, frame-independent prompts.

| Metric (`F2` & `F3` Only) | Arm A · Anchor Pinned | Arm B · Chained |
| :--- | :---: | :---: |
| Delivered | `16/16` | `16/16` |
| Mean Facial Geometry (`0–100`) | **`91.6`** (`n=14`) | `87.5` (`n=12`) |
| `GPT Image 2.6 Flare (low)` · `Frame 3` | **`93.3`** (`n=4`) | `84.8` (`n=4`) |
| `Nano Banana 2.1` · `Frame 3` | **`89.4`** (`n=3`) | `81.2` (`n=2`) |
| Dual-AI Visual `Pass` | `6/16` | `8/16` |

---

## Repository Contents

```text
.
├── README.md
├── data/
│   └── benchmark-2026-public.json   # Sanitized per-item scores, aggregates & verified handoff audit
└── figures/
    ├── fig1-turnaround-mirror-trap.jpg
    ├── fig2-maya-expressions-grid.jpg
    └── fig3-anchor-vs-chain-drift.jpg
```

---

## Methodology & Known Corrections

- **Geometric metric (commercial-safe):** [Google MediaPipe Face Landmarker](https://developers.google.com/mediapipe/solutions/vision/face_landmarker) (Apache-2.0) normalized Procrustes landmark error across 35 stable facial anchors, mapped monotonically to `0–100` (`100 * exp(-4 * rmse)`). Applied only to single-portrait outputs; steep profiles or undetected faces are marked `N/A`.
- **Blinded dual-AI handoff review:** Outputs were EXIF-stripped, shuffled into random IDs (`B001–B100`), placed beside anchors, and scored independently by Gemini and GPT on 4 criteria (`structure`, `identity`, `outfit_style`, `coherence`). This is an **automated + dual-AI blinded evaluation**, not a large-scale human crowd study.
- **Latency omitted:** API response times depend on routing queues and upstream load rather than intrinsic model inference speed and are intentionally excluded.
- **Audit correction:** Raw GPT blinded pass flagged 5 `Maya` expression sheets as `Fail` citing *"the scarf remains."* However, the expression-sheet prompt explicitly required keeping Maya's brick-red scarf (removal applied only to `outfit_scene`). Raw records are preserved in `data/benchmark-2026-public.json` alongside the `verified_handoff_audit` section.
- **Resolution note:** At `1K` settings, `GPT Image 2.6 Flare (low)` returned mixed `1024×1024` and `1254×1254` pixels across runs; all other tested models returned `1024×1024` consistently.
- **Scope:** Testing higher quality tiers (`medium`/`high`) or `2K/4K` outputs may change turnaround profile accuracy. Single frontal anchors cannot verify "true" back views—only cross-panel coherence.

## License & Citation

Dataset and charts are shared for reference and reproducibility (CC BY 4.0). If citing these results, please link to the canonical study at [charaflow.com/character-consistency-benchmark](https://charaflow.com/character-consistency-benchmark).
