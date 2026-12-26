<p align="center">
  <img src="assets/banner.svg" alt="RaysHouse — Honest Open Ray and Path Tracer Research" width="100%" />
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MPL--2.0-10b981?style=flat-square" alt="MPL-2.0 License" /></a>
  <img src="https://img.shields.io/badge/Rust-pure--rust-f97316?style=flat-square&logo=rust&logoColor=white" alt="Pure Rust" />
  <img src="https://img.shields.io/badge/wgpu-30.0%20%2F%20Metal%20RQ-06b6d4?style=flat-square" alt="wgpu 30" />
  <img src="https://img.shields.io/badge/Emerald%202--Light-29.1%20ms%20(2.85%C3%97)-10b981?style=flat-square" alt="29.09 ms 1080p 2-light" />
  <img src="https://img.shields.io/badge/W11%20GPU-19.91%20ms%20(50.2%20FPS)-06b6d4?style=flat-square" alt="19.91 ms total GPU 50.2 FPS" />
  <img src="https://img.shields.io/badge/RTX%20x17%20PR%20785--25%20MB%20VRAM-22d3ee?style=flat-square" alt="PR 785 Merged -25 MB VRAM" />
  <img src="https://img.shields.io/badge/GAP__AUDITOR-SHIP%20(P0%3D0%20%7C%20P1%3D0)-10b981?style=flat-square" alt="GAP_AUDITOR SHIP P0=0 P1=0" />
</p>

<p align="center">
  <b>RaysHouse</b> is an open, <code>MPL-2.0</code> real-time ray &amp; path tracer research snapshot in pure Rust + <code>wgpu</code> from <b>Foreplay</b> (<code>fp-engine</code>).<br/>
  We publish <b>wins, failures, rejected PRs, and gap audits side by side</b> — separating what actually passed strict same-picture gates on a real <b>NVIDIA RTX (<code>x17</code>)</b> from experimental <b>Apple M5 integrated GPU</b> prototypes.
</p>

---

## Live Emerald Beach Wave 11 Render (`1920×1080`, `light_count = 2`, Apple M5 Metal)

<p align="center">
  <img src="assets/emerald_beach_moonshot_1080p.png" alt="RaysHouse Emerald Beach v2 Moonshot 1080p — 2-light golden-hour sky, curling turquoise waves, leaning coconut palm shadows, zero fireflies" width="100%" />
</p>

<p align="center">
  <img src="assets/emerald_beach_swash_palms_1080p.png" alt="RaysHouse Emerald Beach v2 Swash and Leaning Palms 1080p — razor-sharp ray-traced coconut palm trunk shadows across wet sand" width="100%" />
</p>

### Animated Baseline ↔ Moonshot Wipe (Emerald Beach v2)

<p align="center">
  <img src="assets/rayshouse_emerald_wipe.gif" alt="Emerald Beach v2 Baseline vs Moonshot cosine sliding wipe (960x540)" width="100%" />
</p>

<p align="center">
  <a href="docs/scorecards/emerald_beach_w11_scorecard.json">Emerald Beach W11 JSON Scorecard</a>
  &nbsp;·&nbsp;
  <a href="docs/scorecards/wave11_ab_scorecard.json">Wave 11 Waterfall JSON Scorecard</a>
  &nbsp;·&nbsp;
  <a href="docs/GAP_LEDGER.md">Wave 9 Gap Ledger (<code>HOLD_P0</code> archive)</a>
  &nbsp;·&nbsp;
  <a href="docs/PIXSOMA_MOONSHOT_BLUEPRINT.md">PixSoma Research Blueprint (<code>arXiv:2612.41443</code>)</a>
  &nbsp;·&nbsp;
  <a href="docs/soma_jepa_rayshouse_colab_bench.ipynb">Colab Benchmark Notebook</a>
</p>

> **What you are seeing:** `neptune_emerald_beach_cove_2light` (`320,552` triangles, `6` draw items, `139` coconut palms, `135` coastal shrubs, **`light_count = 2`**) rendered end-to-end on Apple M5 Metal via `wgpu 30.0` hardware `ray_query` — **`83.01 → 29.09 ms` (`min = 27.61 ms`, `p95 = 29.49 ms`, `2.85×`)**, full ReSTIR DI intact, razor-sharp leaning palm shadows, golden-hour sky gradient, sparkling turquoise swash, **`hdr_max_abs = 1.94`, zero firefly crosses, zero NaNs**. *(Note: the embedded PNG/GIF captures are from the prior Emerald Beach v2 run; Wave 11 scorecard data is in [`emerald_beach_w11_scorecard.json`](docs/scorecards/emerald_beach_w11_scorecard.json).)*

---

## Verified on Real NVIDIA RTX (`x17`) vs. Apple M5 Research

Not every M5 micro-win survives a strict like-for-like gate on a discrete RTX GPU. Here is the exact scorecard as of `2026-12-26`:

| Status | Item / Track | Hardware | Measured Result | Verdict |
|---|---|---|---|---|
| **MERGED** | [**`PR 785`**](https://github.com/xirtus/Foreplay/pull/785) `PackedPrevSurface16` (`v662`) | **NVIDIA RTX (`x17`)** | Same picture (**`0.0011`** vs `0.0015` run-to-run noise floor), save pass **`0.18 → 0.12 ms`**, **`-25 MB` VRAM @ `1080p`** | **Merged to `foreplay` `master`** |
| **REJECTED / PARKED** | `PR 741` Early/future light (`v670`) | **NVIDIA RTX (`x17`)** | `28.76 → 53.67 ms` @ `1080p` (**`+87%` slower**); `16.20 → 31.24 ms` @ `720p`; GPU RT `22.64 → 42.03 ms` | Draft parked (per-pixel history alone `+4%`, `30.07 ms`) |
| **REJECTED / PARKED** | Wave 7 `1-bit` trainer & looped denoiser | **NVIDIA RTX (`x17`)** | `0.07 ms` (trainer) / `0.26 ms` (denoiser) on x17 | Negligible ceiling on discrete RTX |
| **NOT LIKE-FOR-LIKE** | `Soma` cache (`94%` skip, bounce off) | **NVIDIA RTX (`x17`)** | **`~14%` pixel diff (`~50×` over master's same-picture gate)** | Cannot claim drop-in parity; research path only |
| **RESEARCH (M5 W11)** | `Emerald Beach W11` (`light_count = 2`) | **Apple M5 Metal** | Wall `p50`: `83.01 → 29.09 ms` (**`2.85×`**), `min 27.61 ms`, `p95 29.49 ms`, `skip = 91.23%`, `max_abs 1.94`, `non_finite = 0` | Full ReSTIR DI intact (**`pass = true`**, zero fireflies!) |
| **RESEARCH (M5 W11)** | `Wave 11` Waterfall (`light_count = 1`) | **Apple M5 Metal** | Wall `p50`: `108.53 → 28.94 ms` (**`3.75×`**, `min 27.47 ms`, `p95 29.62 ms`), **`total_gpu_ms`: `99.73 → 19.91 ms` (`50.2 GPU FPS`!)**, `m1_m2`: `13.61 → 9.45 ms` (`1.44×`) / `18.07 → 9.28 ms` base (`1.95×`), `denoise`: `4.45 → 1.95 ms` (`2.28×`) | Single-light fast-path, **bit-identical HDR** (`MAE=0.01792`, `RMSE=0.04323`, `max_abs=4.09178`) |
| **RESEARCH (M5 W10)** | `Emerald Beach W10` / `Wave 10` Waterfall | **Apple M5 Metal** | Emerald: `80.91 → 29.96 ms` (`2.70×`); Waterfall: `112.91 → 31.90 ms` (`3.54×`), `total_gpu_ms`: `106.72` / `26.57 ms`, `vol_plumes_ms`: `79.23 → 1.46 ms` / `11.63 → 1.84 ms` | TBDR timestamp overlap **FIXED** (`16` slots + union) |
| **SHIPPED (W10)** | `FixedBindingTable<N>` & `PersistentBindTable` | **CPU / Bindings** | **`4.95 ns/frame`** (`1,171.4×` vs `5,803.11 ns` rebuild) / **`150.00 ns/frame`** (`38.7×`, `p99: 500 → 209 ns`) | Ready for x17 RTX validation |
| **SHIPPED (W10)** | `GeometryFaultLoader` | **SSD → VRAM** | Demand-paged async fault ring contract wired | Ready for world streaming bench |
| **SHIPPED (W10)** | `reference_pt` Fresnel + Beer–Lambert + caustics | **CPU Reference** | Unpolarized Fresnel + Beer–Lambert shadow transmittance (`1e-4` match); collimated caustic tracer (`95.24×` glass-sphere focus, dispersive RGB peak `832.778`) | Real-time frame still uses analytic caustic lobe |
| **SHIPPED (W10)** | [**`PixSoma`**](docs/PIXSOMA_MOONSHOT_BLUEPRINT.md) (`arXiv:2612.41443`) Colab suite | **Colab → WGSL** | Runnable suite, **`79,390` params = `155.1 KiB` FP16** | Ready for Colab falsification before Rust shaders |

**Verification Gate:** **`142 passed; 0 failed; 1 ignored`** · Fresh adversarial **`GAP_AUDITOR: SHIP | P0=0 | P1=0`** (closing the Wave 9 `HOLD_P0` items listed below).

---

## Wave 11 Single-Light Fast-Path & Wave 10 Timestamp Fix Summary

- **Wave 11 single-light fast-path (`enable_restir_di && lights.len() > 1`):** On `light_count = 1` scenes, bypasses the `3×` ReSTIR passes straight to exact 1-pass `m1_rq`/`m1_cwbvh8`, while keeping full ReSTIR DI intact on multi-light scenes (`emerald_beach_w11`, `light_count = 2`).
  - **`m1_m2_ms`:** `13.61 → 9.45 ms` (moonshot, **`1.44×`**) / `18.07 → 9.28 ms` (baseline, **`1.95×`**).
  - **`denoise_resolve_ms`:** `4.45 → 1.95 ms` (**`2.28×`**).
  - **`total_gpu_ms`:** `26.57 → 19.91 ms` (**`50.2 GPU FPS`!**; baseline `106.72 → 99.73 ms`).
  - **Wall `p50`:** `31.90 → 28.94 ms` (`min = 27.47 ms`, `p95 = 29.62 ms`, **`3.75×`** vs `108.53 ms` base).
  - **Bit-identical HDR:** `MAE = 0.01792`, `RMSE = 0.04323`, `max_abs = 4.09178` (`non_finite = 0`, `all_passed = true`).
- **`vol_plumes_ms` TBDR overlap FIXED (Wave 10):** Expanded `wgpu::QuerySet` to **`16` timestamp slots**, split plume spans into **`(10, 11) + (14, 15)`**, and computed `total_gpu_ms` via **`merged_interval_ticks` union**. On the waterfall scene (`light_count = 1`), `vol_plumes_ms` dropped from `79.23 → 1.46 ms` (W10 baseline) / `1.44 ms` (W11 baseline) and `11.63 → 1.84 ms` (W10 moonshot) / `1.57 ms` (W11 moonshot).
- **Persistent binding tables:** `FixedBindingTable<N>` hits **`4.95 ns/frame`** (`1,171.4×` faster than `5,803.11 ns` full rebuild); `PersistentBindTable` hits **`150.00 ns/frame`** (`38.7×`, `p99: 500 → 209 ns`).
- **True transmissive reference optics (`reference_pt`):** Added exact unpolarized Fresnel + Beer–Lambert shadow transmittance (`1e-4` analytical match) and a collimated caustic tracer (`95.24×` glass-sphere focus, dispersive RGB peak `832.778`).
- **Streaming contract (`GeometryFaultLoader`):** Added the SSD→VRAM fault ring contract for demand-paged world geometry.
- **Runnable `PixSoma` Colab suite:** `arXiv:2612.41443` residual decoder prototype (`79,390` params = `155.1 KiB` FP16) ready to falsify before WGSL port.

---

## Emerald Beach W11 Scorecard (Apple M5 Metal, `1920×1080`, `light_count = 2`)

Every figure below comes directly from [`docs/scorecards/emerald_beach_w11_scorecard.json`](docs/scorecards/emerald_beach_w11_scorecard.json) *(full ReSTIR DI intact; prior W10 was `80.91 → 29.96 ms`, `2.70×` in [`emerald_beach_w10_scorecard.json`](docs/scorecards/emerald_beach_w10_scorecard.json); v2 was `89.95 → 37.35 ms`, `2.41×` in [`emerald_beach_v2_scorecard.json`](docs/scorecards/emerald_beach_v2_scorecard.json))*:

| Metric | Baseline | Moonshot (Soma + HW RQ TurboPT) | Delta / Note |
|---|---:|---:|---|
| **Wall Frame Time `p50`** | `83.01 ms` | **`29.09 ms`** (`min 27.61 ms`, `p95 29.49 ms`) | **`2.85×` faster** |
| **Scene Complexity** | `320,552` tris | `320,552` tris (`6` draw items, `139` palms, `135` shrubs) | **`light_count = 2`** (full ReSTIR DI!) |
| **HW `wgpu_ray_query` TurboPT** | — | **`2.14 ms`** (`0` SW-BVH2 nodes built) | **Full-screen masked dispatch** (`91.23%` skip) |
| **Traced / Skipped Pixels** | — | `181,788` traced / `1,891,812` skipped | `2,073,600` total @ `1080p` |
| **Soma `MultiResHoloGrid16K` v2** | — | **`4.07 ms`** | ¼-res Stage 1 + full-res Stage 2 |
| **`m1_m2_ms` (prep + guide + ReSTIR)** | — | `11.98 ms` | Includes prep, guide, `cm_eval`, ReSTIR |
| **`denoise_resolve_ms`** | — | `3.45 ms` | Includes `cm_shade`, denoise, resolve, pack |
| **`blit_ms`** | — | `0.57 ms` | Copy / present pass |
| **Linear HDR Error (`MAE` / `RMSE`)** | ref | `0.04132` / `0.06698` | **`max_abs = 1.94`** (`pass = true`, zero fireflies!) |
| **Mean / Max Luma** | `0.3020` / `0.8421` | `0.2788` / `1.7727` (`-7.7%` mean) | `non_finite = 0` on both arms |

<p align="center">
  <img src="assets/emerald_beach_diff_x8_1080p.png" alt="Emerald Beach v2 8x amplified HDR difference — black sky (zero diff), tight palm canopy, warm diff along shallow swash and wave crests" width="100%" />
</p>

<sub><b>Reading the `8×` HDR diff:</b> Sky is pure black (`0` diff), palm canopies are tight blue, and most residual energy sits in the shallow swash / breaking wave crests where Moonshot alters grazing water brightness (`hdr_mae = 0.0413`, `max_abs = 1.94`, `non_finite = 0`).</sub>

---

## Brutal Honesty: Every `FALSE_CLAIM` Fixed (Zero-Trust Audit)

Our independent Wave 9 zero-trust audit ([`docs/GAP_LEDGER.md`](docs/GAP_LEDGER.md), historical verdict: **`HOLD_P0`**) caught inaccurate wording and hidden caveats in earlier README revisions. Wave 10 re-audited to **`GAP_AUDITOR: SHIP | P0=0 | P1=0`**, and every honest disclosure remains pinned here verbatim:

1. **HW `wgpu_ray_query` TurboPT is NOT indirect-compacted.**
   The hardware `ray_query` path (`pipeline.rs:9654`) runs a **full-screen masked dispatch** (`tw.div_ceil(8) × th.div_ceil(8)`) with per-pixel early-out. Indirect workgroup compaction runs **only** on the SW-BVH2 fallback (`!use_hw_rq`). What *is* verified: `bvh_node_count == 0` on HW RQ GPUs.
2. **Wave 4–7 ran `light_count: 2`, while Wave 8–11 waterfall runs `light_count: 1`.**
   Earlier claims attributing Wave 7→9 `max_abs` dropping `35.77 → 4.09` solely to the `chosen_phat` clamp were wrong — the campfire point light had been dropped (`baseline.max_luma` fell from `101.94` to `2.57`). **Emerald Beach v2, W10, and W11 restore `light_count: 2` cleanly (`hdr_max_abs = 1.94`, `non_finite = 0`, zero firefly crosses) with full ReSTIR DI intact.**
3. **`318,779` triangles is `mesh_by_hash` deduplication.**
   In Wave 8–11 waterfall runs, `318,779` vs `367,883` comes from deduplicating shared meshes by hash (`pipeline.rs:5552-5584`), **not** from excluding plume/sky draw items (plumes are `VolumetricPlume64` structs, not draw items).
4. **It is NOT "zero upscaling".**
   While `trace_scale = 1.0` at `1080p`, both **Soma Stage 1** and **`VolumetricPlume64`** evaluate at **¼-res (`480×270`) with bilateral upsampling**.
5. **Real-time `caustic_hits` (`12,838`) is an analytic 1-bounce lobe — NOT refracted seabed rays.**
   The real-time shader evaluates `pow(dot(refract_dir, l_dir), 6.0)` at the water surface hit without casting secondary refracted rays to the pool floor. Wave 10 shipped the true transmissive collimated caustic tracer (`95.24×` glass-sphere focus, dispersive RGB peak `832.778`) inside CPU **`reference_pt`**, not yet in the real-time GPU frame.
6. **`causal_matsynth` is inactive in Wave 8–11 waterfall `run_arm`.**
   It is wired on `LIVE_GPU`, but `set_causal_matsynth_scene` is never called during waterfall benchmark runs.
7. **`sms_caustics` & `gpu_hploc` (`ploc_sah`) are post-arm synthetic micro-benches.**
   Those scorecard numbers (`4,096` tris / `64` px) run after the frame loop and are **not** executed inside `pipeline.rs`.
8. **Coarse GPU timer labels (Wave 10 TBDR fix + Wave 11 fast-path).**
   - `m1_m2_ms` (`9.45 ms` W11 single-light fast-path / `13.61 ms` W10 / `11.91 ms` W9) wraps `rh_prep_guide_pass` + `cm_eval` + `rh_guide_pass` + direct DI (`3×` ReSTIR bypassed on `light_count == 1` in W11) + splats.
   - `denoise_resolve_ms` (`1.95 ms` W11 / `4.45 ms` W10 / `3.95 ms` W9) wraps `cm_shade` + denoiser + `resolve_hdr` + `cm_feedback` + `pack_prev_surf`.
   - `vol_plumes_ms` TBDR overlap from Wave 9 (`11.63 ms` / `79.23 ms`, `sum = 195.84 ms` vs `115.35 ms` wall) is **FIXED in Wave 10–11** via `16` timestamp slots, split `(10,11)+(14,15)`, and `merged_interval_ticks` union (`1.44 ms` base / `1.57 ms` moon in W11; `total_gpu_ms`: `99.73 ms` base / **`19.91 ms` moon = `50.2 GPU FPS`**).
9. **No real UE 5.8/5.9 oracle pack exists yet.**
   The `12.50 ms` UE 5.9 target literal in `rays_house_gate.rs` is a hardcoded constant — not a matched-scene Windows oracle capture.
10. **Storage buffer limit pressure.**
    `RaysHouseSurface` (`64 B/px` = `126.6 MiB` @ `1080p`) sits at `98.9%` of WebGPU/Metal's `128 MiB` per-binding wall, and `7` buffers exceed `128 MiB` at native `4K`. `PR 785` already cut `-25 MB` VRAM on `PackedPrevSurface16` on `x17`.

---

## Engineering Honesty: What Is `LIVE_GPU` vs. Research Today

Exact output of [`scripts/check_rayshouse_wiring.py --strict`](scripts/check_rayshouse_wiring.py) on `61,931 LOC` across `21` modules (`Gate verdict: PASS`, `Theater let _ =: 0`, `ISLAND=0`, `unsafe=1` in `backend.rs:4381`):

| Tier | Modules | LOC (%) | Meaning |
|---|---|---:|---|
| **`LIVE_GPU`** | `pipeline`, `denoiser`, `pathtracing_turbo`, `causal_matsynth`, `light_tree`, `haar_nrc`, `volumetric_plumes`, `handle_table` | `30,828` (**`49.8%`**) | Dispatched every frame inside `execute_pre_tonemap` on hardware GPU. |
| **`CPU_FEED`** | `backend`, `soma_jepa_causal`, `soma_hologram_rt`, `sasos_world_slab`, `scene_contract` | `19,755` (**`31.9%`**) | Live host-side structs, bakers, and scene contracts feeding the GPU frame. |
| **`BACKEND_OR_EXT`** | `gpu_hploc`, `sms_caustics`, `reference_pt` | `4,456` (**`7.2%`**) | Used by `backend.rs` / `foreplay-player` reference & BVH/caustic paths. |
| **`WRAPPER_ONLY`** | `soma_fwht_kivi`, `soma_had8_nrc`, `soma_looped_cfg_denoise`, `soma_procrustes_delta`, `soma_xnor_cull` | `6,892` (**`11.1%`**) | **Standalone Metal-verified prototypes NOT yet wired into the main frame.** |

---

<details>
<summary><b>Historical Wave 4–11 Archive (Primitive Waterfall Test Scene — click to expand)</b></summary>

<br/>

Earlier waves (`W4`–`W11`) benchmarked a primitive waterfall proving ground (`fernbank_m3_station3_plunge_pool_caustics`). It helped catch voxel hash blotches and fireflies, and in W10–W11 validated TBDR timestamps and the single-light fast-path, though it uses a flat cyan pool, sawtooth shoreline, and dropped from `light_count: 2` (`W4`–`W7`) to `light_count: 1` (`W8`–`W11`). The hero showcase is **Emerald Beach** (`light_count = 2`).

<p align="center">
  <img src="assets/wave9_moonshot_1080p.png" alt="Historical Wave 9 primitive waterfall moonshot 1080p" width="100%" />
</p>

<p align="center">
  <img src="assets/rayshouse_wave9_wipe.gif" alt="Historical Wave 9 Baseline vs Moonshot wipe" width="100%" />
</p>

<p align="center">
  <a href="assets/rayshouse_evolution_720p.mp4"><b>▶ Historical Wave 4 → Wave 9 Evolution Video (720p MP4)</b></a>
</p>

<p align="center">
  <img src="assets/gpu_pass_breakdown.svg" alt="Wave 11 vs Wave 10 vs Baseline GPU Pass Timings with single-light fast-path" width="100%" />
</p>

<p align="center">
  <img src="assets/progression_chart.svg" alt="Historical Wave 4 to Wave 9 Progression" width="100%" />
</p>

| Wave | Lights | Change | Base `p50` | Moon `p50` (`min`) | Speedup | `HDR MAE` | `max_abs` | Analytic Lobes | SW-BVH2 Nodes | Tris |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| [**W4**](docs/scorecards/wave4_ab_scorecard.json) | `2` | `VolumetricPlume64` mist, rainbow spray & flame coord fix | `118.58 ms` | `54.48 ms` (`51.73`) | `2.18×` | `0.03263` | `35.84` | `0` | `40,033` | `65,536`* |
| [**W5b**](docs/scorecards/wave5b_ab_scorecard.json) | `2` | Fixed voxel hash blotches + sparse ratio mod + sky early-out | `133.00 ms` | `63.38 ms` (`58.87`) | `2.10×` | `0.03153` | `35.84` | `0` | `40,033` | `65,536`* |
| [**W6**](docs/scorecards/wave6_ab_scorecard.json) | `2` | Lifted `TurboPT` cap `65.5k → 524k` + fused encoder | `150.42 ms` | `70.92 ms` (`62.83`) | `2.12×` | `0.03141` | `35.84` | `0` | `233,319` | `367,883` |
| [**W7**](docs/scorecards/wave7_ab_scorecard.json) | `2` | Fixed double-counted ambient & dielectric IOR `0.0` | `136.27 ms` | `74.16 ms` (`64.76`) | `1.84×` | `0.02117` | `35.77` | `5,948` | `233,319` | `367,883` |
| [**W8**](docs/scorecards/wave8_ab_scorecard.json) | **`1`**† | Real `wgpu::QuerySet`, HW `ray_query` TurboPT, ¼-res plumes | `106.40 ms` | `52.89 ms` (`51.71`) | `2.01×` | `0.01802` | `6.11` | `12,840` | **`0`** | `318,779`‡ |
| [**W9**](docs/scorecards/wave9_ab_scorecard.json) | **`1`**† | 2-stage hoisted ¼-res Soma (`25.49 → 4.44 ms`) + `chosen_phat` clamp | `115.35 ms` | `35.00 ms` (`31.30`) | `3.30×` | `0.01792` | `4.09` | `12,838` | **`0`** | `318,779`‡ |
| [**W10**](docs/scorecards/wave10_ab_scorecard.json) | **`1`**† | Fixed `vol_plumes_ms` TBDR overlap (`16` slots + union); `total_gpu_ms`: `106.72`/`26.57 ms` | `112.91 ms` | `31.90 ms` (`30.31`) | `3.54×` | `0.01792` | `4.09` | `12,838` | **`0`** | `318,779`‡ |
| [**W11**](docs/scorecards/wave11_ab_scorecard.json) | **`1`**† | Single-light fast-path (bypass `3×` ReSTIR); **`total_gpu_ms`: `99.73`/`19.91 ms` (`50.2 GPU FPS`)** | `108.53 ms` | **`28.94 ms`** (`27.47`) | **`3.75×`** | `0.01792` | `4.09` | `12,838` | **`0`** | `318,779`‡ |

<sub>*Wave 4/5b TurboPT capped at `65,536` triangles. †Wave 8–11 waterfall dropped campfire point light (`light_count: 2 → 1`). ‡`318,779` is unique mesh triangles after `mesh_by_hash` deduplication (not excluded plume/sky draw items).</sub>

| Wave 5: Caught Voxel Hash Blotches | Wave 7 `8×` HDR Diff (`light_count: 2`, fireflies) | Wave 9 `8×` HDR Diff (`light_count: 1`) |
|---|---|---|
| <img src="assets/wave5_caught_blotches_1080p.png" alt="Wave 5 voxel hash collision blotches" width="100%" /> | <img src="assets/wave7_diff_x8_1080p.png" alt="Wave 7 8x HDR diff showing old max_abs 35.77 firefly crosses" width="100%" /> | <img src="assets/wave9_diff_x8_1080p.png" alt="Wave 9 8x HDR diff" width="100%" /> |

</details>

---

## Repository Contents & Snapshot Note

This repository is the clean, **`MPL-2.0`** public snapshot of `crates/foreplay-render/src/rays_house` extracted from Foreplay (`fp-engine`). It excludes all `GPL-3.0-only` editor/harness crates. Because `src/rays_house/` depends on sibling runtime modules inside `foreplay-render` (platform, G-buffer, renderer context), it is published here as a **readable reference & audit snapshot** — full Cargo compilation lives inside `fp-engine`.

```text
rayshouse/
├── assets/
│   ├── banner.svg                          # Hero banner
│   ├── emerald_beach_moonshot_1080p.png    # Emerald Beach v2 hero (2-light, M5 Metal)
│   ├── emerald_beach_swash_palms_1080p.png # Leaning palm shadows & swash close-up
│   ├── emerald_beach_baseline_1080p.png    # Emerald Beach v2 baseline
│   ├── emerald_beach_diff_x8_1080p.png     # 8× amplified HDR diff (Emerald Beach v2)
│   ├── rayshouse_emerald_wipe.gif          # 960×540 cosine slider wipe (Emerald v2)
│   ├── gpu_pass_breakdown.svg              # Wave 11 vs Wave 10 vs Baseline GPU timings
│   ├── progression_chart.svg               # Historical Wave 4 → 9 progression
│   ├── wave{5,7,9}_*.png                   # Historical waterfall archive captures
│   ├── rayshouse_wave9_wipe.gif            # Historical waterfall wipe
│   └── rayshouse_evolution_720p.mp4        # Historical waterfall evolution video
├── docs/
│   ├── GAP_LEDGER.md                       # Wave 9 zero-trust audit archive + real x17 RTX receipts
│   ├── PIXSOMA_MOONSHOT_BLUEPRINT.md       # VAE-free residual neural renderer plan
│   ├── MOONSHOT_BLUEPRINT.md               # Wave 8 cut plan
│   ├── VALUE_LEDGER.md                     # Wave 9 receipt
│   ├── scorecards/
│   │   ├── emerald_beach_w11_scorecard.json # Emerald Beach W11 (light_count = 2, full ReSTIR DI)
│   │   ├── emerald_beach_w10_scorecard.json # Emerald Beach W10 (light_count = 2, prior)
│   │   ├── emerald_beach_v2_scorecard.json  # Emerald Beach v2 (light_count = 2, prior)
│   │   ├── wave11_ab_scorecard.json         # Wave 11 waterfall (single-light fast-path, 19.91ms GPU)
│   │   ├── wave10_ab_scorecard.json         # Wave 10 waterfall (TBDR overlap fixed)
│   │   └── wave{4,5b,6,7,8,9}_ab_scorecard.json
│   ├── soma_jepa_rayshouse_colab_bench.ipynb
│   └── soma_jepa_rayshouse_colab_bench.py  # SPDX-License-Identifier: MPL-2.0
├── scripts/
│   └── check_rayshouse_wiring.py           # Real call-graph honesty & 1080p/4K wall auditor
├── src/rays_house/                         # Complete MPL-2.0 Rust + WGSL snapshot (21 modules)
├── LICENSE                                 # Mozilla Public License 2.0
└── README.md
```

### Quick Local Run (No Rust Toolchain Needed)
```bash
# Run the standalone Soma-JEPA Python/Colab benchmark
python3 docs/soma_jepa_rayshouse_colab_bench.py

# Or run the wiring audit inside a full fp-engine checkout
python3 scripts/check_rayshouse_wiring.py --strict
```

---

## License

Licensed under the **[Mozilla Public License 2.0 (MPL-2.0)](LICENSE)** — file-level copyleft so games and engines can integrate RaysHouse cleanly while improvements to RaysHouse itself remain open.
