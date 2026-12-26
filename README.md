<p align="center">
  <img src="assets/banner.svg" alt="RaysHouse — Soma-JEPA Guided Hardware Ray & Path Tracer" width="100%" />
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MPL--2.0-22d3ee?style=flat-square" alt="MPL-2.0 License" /></a>
  <img src="https://img.shields.io/badge/Rust-pure--rust-f97316?style=flat-square&logo=rust&logoColor=white" alt="Pure Rust" />
  <img src="https://img.shields.io/badge/wgpu-30.0%20%2F%20Metal%20RQ-8b5cf6?style=flat-square" alt="wgpu 30" />
  <img src="https://img.shields.io/badge/1080p%20p50-35.0%20ms%20(3.30%C3%97)-10b981?style=flat-square" alt="35.0 ms 1080p" />
  <img src="https://img.shields.io/badge/Soma%20GI-4.44%20ms%20(5.74%C3%97)-38bdf8?style=flat-square" alt="Soma GI 4.44 ms" />
  <img src="https://img.shields.io/badge/HDR%20MAE-0.0179-34d399?style=flat-square" alt="HDR MAE 0.0179" />
  <img src="https://img.shields.io/badge/Tests-135%2F135%20PASS-10b981?style=flat-square" alt="135/135 Tests" />
</p>

<p align="center">
  <b>RaysHouse</b> is an open, <code>MPL-2.0</code> real-time ray &amp; path tracer in pure Rust + <code>wgpu</code> from <b>Foreplay</b> (<code>fp-engine</code>).<br/>
  Instead of tracing brute-force indirect rays at every pixel, it pairs a <b>hoisted ¼-res Soma-JEPA holographic GI field</b> with <b>indirect hardware <code>wgpu_ray_query</code> TurboPT</b> on only the <code>6.18%</code> surprised pixels — eliminating the software BVH2 build and cutting full-frame <code>1080p</code> wall time from <b>115.35 ms → 35.00 ms</b> (<code>min 31.30 ms</code>, <b>3.30× faster</b>) on an <b>Apple M5 integrated GPU</b>.
</p>

---

## Live Wave 9 Render (`1920×1080`, Apple M5 Metal)

<p align="center">
  <img src="assets/wave9_moonshot_1080p.png" alt="RaysHouse Wave 9 Moonshot 1080p — Fernbank plunge pool caustics, waterfall mist, rainbow spray, coastal sky" width="100%" />
</p>

### Animated Baseline ↔ Moonshot Wipe (Wave 9)

<p align="center">
  <img src="assets/rayshouse_wave9_wipe.gif" alt="Wave 9 Baseline vs Moonshot sliding wipe comparison" width="100%" />
</p>

<p align="center">
  <a href="assets/rayshouse_evolution_720p.mp4"><b>▶ Watch the full Wave 4 → Wave 9 Evolution Video (720p H.264 MP4)</b></a>
  &nbsp;·&nbsp;
  <a href="docs/scorecards/wave9_ab_scorecard.json">Raw Wave 9 JSON Scorecard</a>
  &nbsp;·&nbsp;
  <a href="docs/soma_jepa_rayshouse_colab_bench.ipynb">Colab Benchmark Notebook</a>
</p>

> **What you are seeing:** `fernbank_m3_station3_plunge_pool_caustics` (`367,883` scene triangles, `39` draw items, `3` dynamic occluders, `1` analytic sun light) rendered end-to-end on Apple M5 Metal via `wgpu 30.0` hardware `ray_query` — **zero pre-rendered art, zero upscaling, `trace_scale = 1.0` (`1920×1080`).**

---

## Headline Numbers (Apple M5 Metal, Real Hardware GPU Timestamps)

Every number below comes directly from [`docs/scorecards/wave9_ab_scorecard.json`](docs/scorecards/wave9_ab_scorecard.json) and `wgpu::QuerySet` hardware timestamps (`valid: true`).

| Metric | Wave 9 Baseline | Wave 9 Moonshot | Delta |
|---|---:|---:|---:|
| **Wall Frame Time `p50` (1080p)** | `115.35 ms` | **`35.00 ms`** (`min 31.30 ms`, `p95 37.57 ms`) | **`3.30×` faster** |
| **M3 GI Pass (replaced)** | `84.29 ms` | **`0.00 ms`** | Replaced by Soma + TurboPT |
| **Soma `MultiResHoloGrid16K` v2** | `0.00 ms` | **`4.44 ms`** (down from `25.49 ms` in Wave 8) | **`5.74×` faster** |
| **HW `wgpu_ray_query` TurboPT** | `0.00 ms` | **`1.82 ms`** (`0` SW-BVH2 nodes built!) | **`93.82%` ray skip** |
| **Denoise + Resolve** | `12.37 ms` | **`3.95 ms`** | **`3.13×` faster** |
| **M1/M2 Direct DI** | `19.27 ms` | **`11.91 ms`** | **`1.62×` faster** |
| **Blit / Tonemap** | `0.68 ms` | **`0.62 ms`** | `1.10×` |
| **Refracted Caustic Hits** | `0` | **`12,838`** | Live dielectric IOR |
| **Surprised Pixels Traced** | `2,073,600` | **`128,071`** (`1,945,529` skipped) | `209,388` rays total |
| **Linear HDR Error (`MAE` / `RMSE`)** | ref | **`0.01792` / `0.04323`** | `max_abs = 4.09` (`8.8×` ↓ vs W7) |
| **Mean Scene Luma** | `0.1996` | **`0.2007`** (`non_finite = 0`) | **`+0.55%`** |
| **Unit / GPU Tests** | — | **`135 passed, 0 failed, 1 ignored`** | `check_rayshouse_wiring: PASS` |

> **Honest measurement note on `vol_plumes_ms`:** Wave 9 wired `VolumetricPlumeCompositor::encode_composite_timed` to timestamp slots `10/11`, reporting `11.63 ms` (moonshot) and `79.23 ms` (baseline). Because Metal TBDR overlaps the `quarter_pass` with surrounding `m3_gi` / `denoise` compute work, those two raw spans include overlapped work — and the naive `total_gpu_ms` sum fallback in the JSON (`195.84 ms` base / `34.37 ms` moonshot) double-counts that overlap on baseline. Always trust the **wall-clock `p50`** (`115.35 → 35.00 ms`, `3.30×`) for end-to-end frame time until Wave 10 isolates `vol_plumes` into a non-overlapping timestamp boundary.

<p align="center">
  <img src="assets/gpu_pass_breakdown.svg" alt="Apple M5 Metal Hardware GPU Pass Timings — Wave 9 vs Wave 8 vs Baseline" width="100%" />
</p>

<p align="center">
  <img src="assets/progression_chart.svg" alt="RaysHouse Wave 4 to Wave 9 Progression — Wall p50, HDR MAE, Caustic Hits" width="100%" />
</p>

---

## Wave-by-Wave Evolution (All Real Scorecards)

| Wave | Headline Change | Base `p50` | Moon `p50` (`min`) | Speedup | `HDR MAE` | `max_abs` | Caustics | SW-BVH2 Nodes | Scene Tris |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| [**W4**](docs/scorecards/wave4_ab_scorecard.json) | `VolumetricPlume64` waterfall mist, rainbow spray & flame coord fix | `118.58 ms` | `54.48 ms` (`51.73`) | `2.18×` | `0.03263` | `35.84` | `0` | `40,033` | `65,536`* |
| [**W5b**](docs/scorecards/wave5b_ab_scorecard.json) | Kintsugi fix for voxel hash blotches + sparse ratio mod + sky early-out | `133.00 ms` | `63.38 ms` (`58.87`) | `2.10×` | `0.03153` | `35.84` | `0` | `40,033` | `65,536`* |
| [**W6**](docs/scorecards/wave6_ab_scorecard.json) | Lifted `TurboPT` cap `65.5k → 524k` (100% scene tris) + fused encoder | `150.42 ms` | `70.92 ms` (`62.83`) | `2.12×` | `0.03141` | `35.84` | `0` | `233,319` | `367,883` |
| [**W7**](docs/scorecards/wave7_ab_scorecard.json) | Fixed double-counted ambient & dielectric IOR `0.0` (first caustics!) | `136.27 ms` | `74.16 ms` (`64.76`) | `1.84×` | `0.02117` | `35.77` | `5,948` | `233,319` | `367,883` |
| [**W8**](docs/scorecards/wave8_ab_scorecard.json) | Real `wgpu::QuerySet`, HW `ray_query` TurboPT (killed 60.4 MB SW-BVH2), ¼-res plumes, coastal sky, killed `+` fireflies | `106.40 ms` | `52.89 ms` (`51.71`) | `2.01×` | `0.01802` | `6.11` | `12,840` | **`0`** | `318,779`† |
| [**W9**](docs/scorecards/wave9_ab_scorecard.json) | **2-stage hoisted ¼-res Soma (`25.49 → 4.44 ms`)** + `chosen_phat` clamp + timed plumes | `115.35 ms` | **`35.00 ms`** (`31.30`) | **`3.30×`** | **`0.01792`** | **`4.09`** | **`12,838`** | **`0`** | `318,779`† |

<sub>*Wave 4/5b TurboPT capped at `65,536` triangles out of `367,883` scene triangles. †Wave 8/9 HW `ray_query` TLAS excludes non-raytraced plume/sky draw items (`318,779` raytraced tris out of `367,883` scene tris).</sub>

---

## Pipeline Architecture (Wave 9 Live Path)

```mermaid
flowchart LR
    G["Raster G-Buffer<br/>1920×1080 · 367.9k tris"] --> M1["M1 / M2 Direct DI<br/>11.91 ms · chosen_phat clamp"]
    M1 --> S1["Soma Stage 1 (¼-res 480×270)<br/>MultiResHoloGrid16K v2<br/>hoisted wg_cells / wg_meta"]
    S1 --> S2["Soma Stage 2 (Full-res)<br/>zero wg_grid loads<br/>total Soma: 4.44 ms (5.74×)"]
    S2 -->|"6.18% surprised px<br/>128,071 / 2,073,600"| PT["Indirect HW TurboPT<br/>wgpu_ray_query · 0 SW-BVH2<br/>1.82 ms · 12,838 caustics"]
    S2 -->|"93.82% skipped px"| DN["Fused Temporal + Spatial<br/>Denoise & Resolve<br/>3.95 ms"]
    PT --> DN
    DN --> VP["¼-res VolumetricPlume64<br/>bilateral upsample<br/>(mist · rainbow · flame)"]
    VP --> BL["Coastal Sky + HDR Blit<br/>0.62 ms → Linear / sRGB"]
```

### Core Innovations in This Snapshot
- **2-Stage Hoisted ¼-Res Soma GI (`soma_ms: 25.49 → 4.44 ms`):** Stage 1 evaluates the multi-resolution holographic irradiance grid (`MultiResHoloGrid16K` v2) once per `4×4` tile into shared `wg_cells[8]`/`wg_meta[6]` with a shared trilinear hash across `GI_Y`/`Co`/`Cg`. Stage 2 performs full-res application with zero `wg_grid` loads or trilinear loops.
- **Indirect HW `wgpu_ray_query` TurboPT (`1.82 ms`, `0` SW-BVH2 nodes):** Compacts only the `6.18%` surprised pixels into indirect dispatch workgroups and traces straight through Metal's hardware `rq_tlas` acceleration structure — eliminating Wave 7's `60.4 MB` software BVH2 rebuild and unlocking `12,838` live refracted caustic hits.
- **Causal MatSynth + Gaussian Relief (`causal_matsynth/`):** Live GPU-evaluated radiative feedback & physically coupled material response cards.
- **Zero-Trust Wiring Honesty Gate (`scripts/check_rayshouse_wiring.py --strict`):** Static call-graph audit separating real `LIVE_GPU` dispatches from `CPU_FEED` structs, `BACKEND_OR_EXT`, and standalone `WRAPPER_ONLY` research modules — flagging `let _ = CONST;` theater and per-binding `1080p`/`4K` `128 MiB` storage walls.

---

## Visual-Proof Kintsugi Gallery (Bugs We Caught & Killed)

We publish our failures alongside our wins because real engineering kills regressions visibly:

| Wave 5: Caught Voxel Hash Blotches | Wave 7 `8×` HDR Diff (Ambient + `+` Fireflies) | Wave 9 `8×` HDR Diff (Clean & Tight!) |
|---|---|---|
| <img src="assets/wave5_caught_blotches_1080p.png" alt="Wave 5 voxel hash collision blotches caught by visual inspection" width="100%" /> | <img src="assets/wave7_diff_x8_1080p.png" alt="Wave 7 8x HDR diff showing old max_abs 35.77 firefly crosses" width="100%" /> | <img src="assets/wave9_diff_x8_1080p.png" alt="Wave 9 8x HDR diff showing clean MAE 0.01792 and max_abs 4.09" width="100%" /> |
| <sub>Hash collisions + double `vis_weight` created severe blotches. Fixed in W5b via `MULTI_RES_V2_CELL_SIZES_M` & sparse ratio modulation.</sub> | <sub>`MAE 0.02117`, `max_abs 35.77`: unguarded `chosen_phat` point light caused white `+` firefly crosses on dry terrain.</sub> | <sub>`MAE 0.01792`, `max_abs 4.09` (**8.8×** ↓ vs W7): coastal sky gradient, `chosen_phat > 1e-4` clamp, clean foam edge.</sub> |

---

## Engineering Honesty: What Is `LIVE_GPU` vs. Research Today

Exact output of [`scripts/check_rayshouse_wiring.py --strict`](scripts/check_rayshouse_wiring.py) on `61,931 LOC` across `21` modules (`Gate verdict: PASS`, `Theater let _ =: 0`, `ISLAND=0`, `unsafe=1` in `backend.rs:4381`):

| Tier | Modules | LOC (%) | Meaning |
|---|---|---:|---|
| **`LIVE_GPU`** | `pipeline`, `denoiser`, `pathtracing_turbo`, `causal_matsynth`, `light_tree`, `haar_nrc`, `volumetric_plumes`, `handle_table` | `30,828` (**`49.8%`**) | Dispatched every frame inside `execute_pre_tonemap` on hardware GPU. |
| **`CPU_FEED`** | `backend`, `soma_jepa_causal`, `soma_hologram_rt`, `sasos_world_slab`, `scene_contract` | `19,755` (**`31.9%`**) | Live host-side structs, bakers, and scene contracts feeding the GPU frame. |
| **`BACKEND_OR_EXT`** | `gpu_hploc`, `sms_caustics`, `reference_pt` | `4,456` (**`7.2%`**) | Used by `backend.rs` / `foreplay-player` reference & BVH/caustic paths. |
| **`WRAPPER_ONLY`** | `soma_fwht_kivi`, `soma_had8_nrc`, `soma_looped_cfg_denoise`, `soma_procrustes_delta`, `soma_xnor_cull` | `6,892` (**`11.1%`**) | **Standalone Metal-verified prototypes NOT yet wired into the main frame.** Disclosed honestly as a warning until Wave 10 wires or quarantines them. |

**Full disclosure on `WRAPPER_ONLY` prototypes:** Each of the 5 modules (`FWHT-64` temporal compression, `1.00-bit` `Had8-ZO` NRC basis, `K=3` looped CFG denoiser, `SO(8)` Procrustes `5.5 B/px` delta tiles, and `1-bit XNOR-POPCNT` pre-filter) compiles and passes its own Metal parity / math unit tests, but **does not yet contribute to the Wave 9 `35.0 ms` frame time above**.

---

## Repository Contents & Snapshot Note

This repository is the clean, **`MPL-2.0`** public snapshot of `crates/foreplay-render/src/rays_house` extracted from Foreplay (`fp-engine`). It excludes all `GPL-3.0-only` editor/harness crates. Because `src/rays_house/` depends on sibling runtime modules inside `foreplay-render` (platform, G-buffer, renderer context), it is published here as a **readable reference & audit snapshot** — full Cargo compilation lives inside `fp-engine`.

```text
rayshouse/
├── assets/
│   ├── banner.svg                        # Hero banner
│   ├── gpu_pass_breakdown.svg            # Wave 8 vs Wave 9 vs Baseline GPU timings
│   ├── progression_chart.svg             # Wave 4 → Wave 9 wall p50, MAE & caustics
│   ├── wave9_moonshot_1080p.png          # Live 1080p Moonshot render
│   ├── wave9_baseline_1080p.png          # Live 1080p Baseline render
│   ├── wave9_diff_x8_1080p.png           # 8× amplified HDR diff (W9)
│   ├── wave7_diff_x8_1080p.png           # 8× amplified HDR diff (W7, pre-firefly fix)
│   ├── wave5_caught_blotches_1080p.png   # Caught voxel hash-collision bug (W5)
│   ├── rayshouse_wave9_wipe.gif          # 960×540 cosine slider wipe (Baseline ↔ Moonshot)
│   └── rayshouse_evolution_720p.mp4      # H.264 evolution video (W4 → W9)
├── docs/
│   ├── scorecards/wave{4,5b,6,7,8,9}_ab_scorecard.json
│   ├── VALUE_LEDGER.md                   # Wave 9 receipt & Wave 10 EV targets
│   ├── MOONSHOT_BLUEPRINT.md             # Wave 8 74ms → <8ms engineering cut plan
│   ├── soma_jepa_rayshouse_colab_bench.ipynb
│   └── soma_jepa_rayshouse_colab_bench.py
├── scripts/
│   └── check_rayshouse_wiring.py         # Real call-graph honesty & 1080p/4K wall auditor
├── src/rays_house/                       # Complete MPL-2.0 Rust + WGSL snapshot (21 modules)
├── LICENSE                               # Mozilla Public License 2.0
└── README.md
```

### Quick Audit (No Rust Toolchain Needed)
Inspect the wiring honesty gate or run the standalone Python/Colab Soma-JEPA benchmark:
```bash
# Run the Colab / PyTorch Soma-JEPA benchmark locally
python3 docs/soma_jepa_rayshouse_colab_bench.py

# Or run the wiring audit inside a full fp-engine checkout
python3 scripts/check_rayshouse_wiring.py --strict
```

---

## Wave 10 Roadmap (`35.0 ms → ~12–16 ms` @ `1080p`, then Native `4K`)

1. **Crush `m1_m2_ms` (`11.91 ms → < 4 ms`):** Fuse single-light `m2_init → m2_vis → m2_spatial` into 1 kernel instead of 3 full-res VRAM round-trips.
2. **Isolate & tile-cull `vol_plumes`:** Separate timestamp boundaries from Metal TBDR overlap and skip pixels outside the 9 projected plume AABBs (or fuse upsample into `blit`).
3. **Wire or quarantine the 5 `WRAPPER_ONLY` modules (`6,892 LOC`):** Bring `WRAPPER_ONLY = 0`, integrating `ProcrustesDeltaTile44` (`5.5 B/px`) + `FWHT-64` (`6.5 B/px`) to clear the `4K` `128 MiB` per-binding storage wall.
4. **Full `1080p` → `4K` binding diet:** Shrink `RaysHouseSurface` (`64 B/px` = `126.6 MiB` @ `1080p` / `506.2 MiB` @ `4K`), `DenoiserPixelInput` (`48 B/px`), and `CausalSurfaceEvalAux` (`48 B/px`) below `128 MiB` at native `4K`.

---

## License

Licensed under the **[Mozilla Public License 2.0 (MPL-2.0)](LICENSE)** — file-level copyleft so games and engines can integrate RaysHouse cleanly while improvements to RaysHouse itself remain open.
