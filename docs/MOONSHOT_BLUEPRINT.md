# RaysHouse `74 ms → < 8 ms` Moonshot Blueprint (Wave 8)

> **Date:** `2026-12-26` · **Mode:** `ENGINE R&D` (`MPL-2.0`, `#![forbid(unsafe_code)]`, zero new `unsafe`)  
> **Trigger:** `/cynic` audit exposed that `wave7_amok` runs at **`74.16 ms` (`13.5 FPS`) @ `1080p`** (`18×–26×` off Apple M5 speed-of-light `2.8–4.2 ms`), running a **`60.4 MB` software BVH2** on a GPU with `ray_query_supported: true`, `10` full-res passes (`2.73 GB/frame`), fake CPU-encode timers, and **`44.5%` non-GPU museum LOC** hidden behind regex import checks.

## Wave 8 Baseline (`BASELINE` = `wave7_amok`)
- `1920×1080`, `367,883` tris, Apple M5 Metal (`ray_query_supported: true`, `TIMESTAMP_QUERY` supported)
- Wall-clock poll time: `baseline p50 = 136.27 ms` (`7.3 FPS`), `moonshot p50 = 74.16 ms` (`13.5 FPS`), `HDR MAE = 0.02117`, `RMSE = 0.08267`

## 4 Surgical, Strictly Disjoint Wave 8 Cuts
1. **`W8-S1` (`scripts/check_rayshouse_wiring.py`):** True call-graph reachability gate distinguishing `LIVE_GPU` vs `CPU_FEED` vs `WRAPPER_ONLY` vs `LIB_ONLY`; flags `let _ = CONST;` theater and prints exact `% LIVE_GPU LOC`.
2. **`W8-S2` (`rays_house/volumetric_plumes.rs`):** **`¼`-res (`480×270`) volumetric raymarch + bilateral depth-aware upsample** (`16×` fewer 3D `fbm3` ops, crisp rock/waterfall edges, zero extra scene tris).
3. **`W8-S3` (`rays_house/pipeline.rs`):**
   - **Real `wgpu::QuerySet` GPU timestamp queries** per pass (`m1_m2`, `m3_gi`, `denoise_resolve`, `soma`, `turbo_pt`, `vol_plumes`, `blit`, `total_gpu_ms`).
   - **Kill the `60.4 MB` SW-BVH2 in `execute_turbo_pt_pass` on `ray_query` GPUs:** trace directly through existing Metal **`rq_tlas`** (`enable wgpu_ray_query;`) with zero duplicate `rh_turbo_tris` / `rh_turbo_bvh` build!
   - **Physical coastal sky gradient on miss pixels** (`pos_depth.w < 0.0`) eliminating the pitch-black upper-right sky void.
   - Delete `let _ =` dead-const lines inside `pipeline.rs`.
4. **`W8-S4` (`fernbank_island/rt_proving_ground.rs`):** Emit real **GPU hardware per-pass timestamps** in `ab_scorecard.json` and stdout, fix the white sparkle spill on dry grass around the plunge pool, and label standalone micro-benches (`gpu_hploc`, `sms_caustics`) honestly.

## Pre-Registered Falsification Criteria
- **GPU Timer Truth:** `ab_scorecard.json` must report real `total_gpu_ms > 0` from hardware `wgpu::QuerySet` (not CPU `Instant::now()`).
- **HW `ray_query` TurboPT Win:** Eliminate `build_turbo_bvh2` (`0` SW-BVH2 nodes built on `use_rq == true`) and beat Wave 7's `74.16 ms` **significantly** (target `<= 25 ms` on first HW cut, clear path to `< 8 ms` with uber-kernel fusion in Wave 9!).
- **¼-Res Volumetrics:** Preserve clean mist/rainbow/flame visual quality on inspected `1080p` PNGs at `<= 0.5 ms` GPU time.
- **Honesty Gate:** `check_rayshouse_wiring.py` must honestly show exact `LIVE_GPU` / `CPU_FEED` / `WRAPPER_ONLY` LOC counts with zero false `WIRED` theater.
