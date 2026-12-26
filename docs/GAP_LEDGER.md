# Gap Ledger — `rays-house-wave9`

- **Audited:** `2026-12-26 09:49` @ `fp-engine HEAD: 2dd2d2f3` (`super-persona-wip-2026-12-21`) · `xirtus/rayshouse HEAD: bacacd3`
- **Target / Host:** `aarch64-apple-darwin` (Apple M5 Metal, `wgpu 30.0`, `ray_query_supported: true`, `1920×1080`)
- **Reference / Competitor:** UE 5.8/5.9 Lumen HWRT + MegaLights · `juggrnaute/rayengine v0.1.7` · RAGE/GTA VI visual continuity target
- **Overall Verdict:** **`HOLD_P0`** *(zero-trust audit found 3 `FALSE_CLAIM`s in published README/gate claims, 1 silent W7→W8/W9 workload drop, TBDR-overlapped `vol_plumes_ms`, and an unconvincing primitive waterfall scene)*
- **Truth Snapshot:** `9 VERIFIED` · `7 PARTIAL` · `3 UNVERIFIED` · `4 FALSE_CLAIM`
- **Open Counts:** `4 P0` · `10 P1` · `4 P2` · `1 SKIP_OBLIGATION`

## 1. Reality & Claim Audit (Visual + Code + Published Repo)

| Claim / Requirement | Truth State | Evidence (`file:line` / capture) | Notes |
| --- | --- | --- | --- |
| Indirect HW `wgpu_ray_query` TurboPT compacts `6.18%` surprised px into indirect workgroups | **`FALSE_CLAIM`** | `pipeline.rs:9654` vs `:9900` | HW RQ path dispatches full-screen `tw.div_ceil(8)×th.div_ceil(8)` with early-out; indirect compaction runs only on SW-BVH2 fallback (`!use_hw_rq`). `bvh_node_count == 0` is `VERIFIED`. |
| W7→W9 `max_abs` `35.77 → 4.09` (`8.8× ↓`) attributed to `chosen_phat` clamp | **`FALSE_CLAIM`** | `rt_proving_ground.rs:4042-4048`; `wave7` vs `wave8/9` JSON | W4–W7 ran **`light_count: 2`** (`baseline.max_luma: 101.94`, `mean_luma: 0.1538`); W8–W9 silently dropped campfire point light to **`light_count: 1`** (`baseline.max_luma: 2.57`, `mean_luma: 0.1996`). 2-light mode has NOT been re-tested with the clamp. |
| `318,779` raytraced tris excludes non-RT plume/sky draw items | **`FALSE_CLAIM`** | `pipeline.rs:5552-5584`, `scene_contract.rs:1624-1626` | `318,779` is unique mesh triangles after `mesh_by_hash` deduplication; plumes are `VolumetricPlume64` structs, not draw items. |
| UE 5.9 Lumen HWRT + MegaLights matched-scene `20%` p95 gate | **`FALSE_CLAIM`** | `rays_house_gate.rs:105-110, 2433-2435` | Compares against hardcoded literal `12.50 ms` (and Wave 9 `p95=37.57 ms` is **3.0× slower** than that literal). No real UE 5.8/5.9 oracle pack exists. |
| "`12,838` refracted caustic hits — Live dielectric IOR" | `PARTIAL` | `pipeline.rs:2963-2972`, `wave9_moonshot_1080p.png` | Analytic 1-bounce lobe `pow(dot(refract_dir, l_dir), 6.0)` at water hit — **zero** refracted secondary ray to pool floor; pool looks completely flat cyan in PNG! |
| Visual showcase quality (`wave9_moonshot_1080p.png`) | `PARTIAL` | Direct image read of `wave9_{moonshot,baseline,diff_x8}_1080p.png` | Moonshot adds **crisp white foam-cushion outlines** absent in baseline, discrete dark squares in `diff_x8` grass, flat cyan pool, sawtooth shoreline clip seam, floating green leaf specks, flat solid blue sky, and blurry stretched cliff. Primitive scene hides real RT value! |
| "zero upscaling" (`trace_scale = 1.0`) | `PARTIAL` | `pipeline.rs:9189-9310`, `volumetric_plumes.rs:766-872` | `trace_scale=1.0` at 1080p, **but** Soma Stage 1 & `VolumetricPlume64` run at ¼-res (`480×270`) with bilateral upsample. |
| Causal MatSynth live GPU radiative feedback | `PARTIAL` | `rt_proving_ground.rs:5955-6045` vs `:1756` | Wired on `LIVE_GPU`, **inactive in Wave 9 `run_arm`** (`set_causal_matsynth_scene` never called). |
| `sms_ran_on_gpu: true` & `ploc_sah` in scorecard | `PARTIAL` | `rt_proving_ground.rs:6085-6170` | Post-arm synthetic micro-benches (4,096 tris / 64 px), NOT inside `pipeline.rs` frame. |
| `m1_m2_ms` (`11.91 ms`) = M1/M2 Direct DI | `PARTIAL` | `pipeline.rs:6750-6894` | Timestamp slots `0→1` wrap `rh_prep_guide_pass` + `cm_eval` + `rh_guide_pass` + 3 ReSTIR passes (`m2_init/vis/spatial`) + splats. |
| `denoise_resolve_ms` (`3.95 ms`) | `PARTIAL` | `pipeline.rs:7041-7156` | Slots `4→5` wrap `cm_shade` + denoiser + `resolve_hdr` + `cm_feedback` + `pack_prev_surf`. |
| 2-stage hoisted ¼-res Soma (`25.49 → 4.44 ms`, `0` `wg_grid` in Stage 2) | `VERIFIED` | `pipeline.rs:490-530, 798, 915` | Stage 2 reads only `q_rad`/`q_depth`. |
| `vol_plumes_ms` TBDR overlap (`11.63 ms` / `79.23 ms`) | `VERIFIED` | `volumetric_plumes.rs:815-867`, `pipeline.rs:4689-4698` | `quarter` starts at slot `10`, `upsample` ends at slot `11`; baseline `sum=195.84 ms` vs `115.35 ms` wall. |
| `queue.submit()` = 1 (`!use_sr`), 0 steady-state readbacks | `VERIFIED` | `pipeline.rs:7321, 7397` | Readbacks only in post-frame/tool methods. |
| `MPL-2.0` license hygiene & `unsafe=1` (`backend.rs:4381`) | `VERIFIED` | `foreplay-render/Cargo.toml`, `backend.rs:4378-4381` | All runtime deps `MPL-2.0`; valid `// SAFETY:` comment. |
| `check_rayshouse_wiring.py --strict` exact tier counts | `VERIFIED` | Live run | `LIVE_GPU=8 (49.8%)`, `CPU_FEED=5 (31.9%)`, `BACKEND_OR_EXT=3 (7.2%)`, `WRAPPER_ONLY=5 (11.1%)`, `ISLAND=0`, `PASS`. |
| `135 passed, 0 failed, 1 ignored` runtime test result | `UNVERIFIED` | Static grep: `136` `#[test]` / `1` `#[ignore]` | Read-only audit did not re-run `cargo test`. |
| `xirtus/rayshouse` standalone compilability | `VERIFIED` (gap) | `/tmp/rayshouse-publish/` | Reference snapshot only — no `Cargo.toml` / standalone runnable binary. |

## 2. Reference Parity Matrix

| Capability | Reference | Ours | Status | Notes |
| --- | --- | --- | --- | --- |
| M1a/b Analytic sun + emissive panel + moving blocker | Plan M1 / `rayengine` | Verified in legacy `scorecard.json` | `MATCH` | `ComputeCwbvh8` + `WgpuRayQuery` pass |
| M1c Alpha-cutout + `reference_pt` oracle | Plan M1 / `rayengine` | `64×64` only (`37.90 dB`) | `MISSING` | No full-scene `reference_pt` oracle on Wave 9 / realistic waterfall |
| M2 Many lights (`2` → `100+`), ReSTIR DI vs LightTree | UE MegaLights / `rayengine` | `light_count: 1` in Wave 9 | `REGRESSED` | 2nd light omitted due to blowup |
| M2 Dynamic door/switch/pan/wind (GPU) | `rayengine v0.1.7` | Synthetic `32×32` CPU denoiser | `MISSING` | Not asserted on live GPU `RayPipeline` |
| Motion-vector reprojection & temporal continuity | `rayengine v0.1.7` / RAGE | Static camera only in Wave 9 | `MISSING` | Zero multi-frame video/flicker metric |
| M3 1-bounce RT GI + rough reflections | UE Lumen HWRT / RAGE | Disabled (`m3_gi_ms = 0`) when Soma on | `MISSING` | Replaced by `≤144`-sample CPU-baked box grid |
| Visual showcase scene quality | GTA VI / Unreal demo scenes | Primitive waterfall + flat cyan pool | `REGRESSED` | User flagged: swap to perfected Neptune waterfall scene! |
| UE 5.8/5.9 matched-scene `20%` p95 gate | Plan M3 | Hardcoded `12.50 ms` literal | `MISSING` | Needs real Windows oracle run |
| Zero UE Blueprint/UObject/POSIX bloat | `AGENTS.md` | Pure Rust + `wgpu 30` (`MPL-2.0`) | `SKIP_OBLIGATION` | Structural moat |

## 3. Performance & Physics-Floor Scorecard (Apple M5 Metal, `1920×1080`, `153 GB/s` peak / `120 GB/s` cons.)

| Pass / Metric | Current (W9) | Reference / Target | Physics Floor (DRAM) | Gap / Caveat |
| --- | ---: | --- | ---: | --- |
| `m1_m2` (`0→1`: prep+guide+3×ReSTIR) | `11.91 ms` | `< 4.0 ms` | `8.46–10.78 ms` (`1,234 MiB`) | Unfused; reads zeroed `126.6 MiB` `full_decal_surf`; 3 ReSTIR passes for 1 light |
| `m3_gi` (`2→3`) | `0.00 ms` | Live 1-bounce GI | — | Disabled when `soma_hologram_enabled` |
| `denoise_resolve` (`4→5`) | `3.95 ms` | `< 2.5 ms` | `5.64–7.19 ms` (`822.7 MiB`) | Beats raw DRAM via M5 L2/SLC hits + sky early-out |
| `soma` (`6→7`: ¼-res + apply) | `4.44 ms` | `<= 1.8 ms` | `1.93–2.46 ms` (`281.3 MiB`) | `2.3×` over floor; Stage 2 re-reads `surfaces[]` 3× & loops OBB handbook |
| `turbo_pt` (`8→9`: 6.2% active px) | `1.82 ms` | `<= 0.7 ms` | `0.13–0.17 ms` (`19.7 MiB` excl. TLAS) | Full-screen masked dispatch + divergent HW rays |
| `vol_plumes` (`10→11`) | `11.63 ms*` | `<= 0.5 ms` | `1.16–1.47 ms` (`168.6 MiB`) | **TBDR-overlapped fake span** (`79.23 ms*` baseline!) |
| `blit_final` (`12→13`) | `0.62 ms` | `0.00 ms` (fused) | `0.54–0.69 ms` (`79.1 MiB`) | Pure copy pass |
| **Total Wall `p50` (`1080p`)** | **`35.00 ms`** (`p95 37.57`) | `12.50 ms` literal / `< 16 ms` W10 | `17.86–22.77 ms` (`2.54 GiB`) | Must cut DRAM ≥2.1× to approach `8 ms` |
| `RaysHouseSurface` / `ClusteredDecalSurface` | `126.6 MiB` (`98.9%`!) | `< 64 MiB` @ 1080p | — | **1 byte growth breaks `128 MiB` at 1080p!** 7 buffers OVER at 4K |

## 4. Prioritized Gap Queue (`EV = (I × U × P) / C`)

| ID | Class | Sev | Gap | I | U | P | C | **EV** | Route | Exact Close Proof | Status |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `G0` | `PARITY` | **`P0`** | **Primitive waterfall test scene** hides RT quality (flat cyan pool, sawtooth shore, white foam outlines, stretched cliff, flat sky). Switch to latest perfected **Neptune waterfall / realistic shadow scene**! | 5 | 5 | 5 | 2 | **62.5** | `fpdev+amok` | Live 1080p A/B capture on perfected Neptune scene with real shadows, water refraction/caustics, and zero outline/sawtooth artifacts | `OPEN` |
| `G1` | `PERF_FLOOR` | **`P0`** | Corrupted `vol_plumes` TBDR-overlapping timestamp (`11.63`/`79.23 ms`) & fallback-sum `total_gpu_ms` (`195.84 ms` vs `115.35 ms` wall). | 5 | 4 | 5 | 1 | **100.0** | `kintsugi+fpdev` | Non-overlapping timestamp pairs; `pair_valid(0,13)==true`, `total_gpu_ms <= wall_p50*1.15` | `OPEN` |
| `G2` | `REALITY` | **`P0`** | Silent `light_count: 2 → 1` drop (`rt_proving_ground.rs:4042-4048`) un-disclosed in README; 2-light ReSTIR firefly fix never verified. | 5 | 5 | 5 | 2 | **62.5** | `kintsugi+fpdev` | Re-enable 2nd light + 100-light arm + moving-cam trajectory; `0` `+` crosses, `non_finite=0` | `OPEN` |
| `G3` | `REALITY` | **`P0`** | `README.md` `FALSE_CLAIM`s: HW RQ indirect dispatch (`pipeline.rs:9654` is full-screen), `318,779` tris cause (`mesh_by_hash`), `"zero upscaling"`, analytic caustic lobe, inactive `causal_matsynth`, side-bench `sms`/`ploc`. | 4 | 5 | 5 | 1 | **100.0** | `kintsugi` | Patch `xirtus/rayshouse` README to match live code verbatim (and/or wire real indirect dispatch + traced caustics) | `OPEN` |
| `G4` | `MAX_POTENTIAL` | `P1` | CPU-baked `MultiResHoloGrid16K` (`<=144` box samples, `pipeline.rs:9064-9127`) replaces `m3_gi`. Needs live GPU online bounce updates. | 5 | 5 | 4 | 2 | **50.0** | `cynic+moonshot` | Feed live `turbo_pt` GPU hits into `rh_soma_multi_res_grid` on-GPU; beat baseline vs `reference_pt` | `OPEN` |
| `G5` | `PERF_FLOOR` | `P1` | Unfused `m1_m2` (`11.91 ms`, `1,234 MiB`, reads zeroed `full_decal_surf`) + `blit_final` (`0.62 ms`). | 5 | 5 | 4 | 2 | **50.0** | `moonshot+fpdev` | Skip zeroed decals, fuse single-light + blit, cut DRAM ≤1.1 GiB, wall `p50 <= 12–16 ms` | `OPEN` |
| `G6` | `PERF_FLOOR` | `P1` | Mislabeled GPU timestamp spans (`m1_m2_ms`, `denoise_resolve_ms`) & missing VRAM/compile/4K telemetry. | 4 | 4 | 5 | 2 | **40.0** | `kintsugi+fpdev` | Individual slot names per pass + emit `peak_vram_bytes`, `shader_compile_ms` | `OPEN` |
| `G7` | `PARITY` | `P1` | M2 dynamic tests verify synthetic `32×32` CPU denoiser (`rt_proving_ground.rs:995+`), not live GPU `RayPipeline`. | 4 | 4 | 4 | 2 | **32.0** | `kintsugi+fpdev` | Assert `m2a..m2d` on live GPU `RayPipeline` buffers | `OPEN` |
| `G8` | `PERF_FLOOR` | `P1` | `soma` Stage 2 at `4.44 ms` (`66.5 GB/s`, `2.3×` over DRAM floor); re-reads `surfaces[]` 3× & loops OBBs. | 4 | 4 | 4 | 2 | **32.0** | `kintsugi+fpdev` | Fuse Stage 2 with `resolve_hdr`; `soma_ms <= 1.8 ms` | `OPEN` |
| `G9` | `PARITY` | `P1` | Hardcoded UE 5.9 `12.50 ms` literal in `rays_house_gate.rs:105-110`. | 4 | 5 | 3 | 2 | **30.0** | `cynic+fpdev` | Label `UNVERIFIED_CONSTANT` until real Windows UE 5.8 oracle run | `OPEN` |
| `G10` | `PERF_FLOOR` | `P1` | `RaysHouseSurface`/`ClusteredDecalSurface` at `98.9%` of `128 MiB` at 1080p; 7 buffers OVER at 4K. | 4 | 5 | 4 | 3 | **26.7** | `moonshot+fpdev` | Pack `32 B/px` surface + wire `ProcrustesDeltaTile44` / `FWHT-64` (`5.5–6.5 B/px`) | `OPEN` |
| `G11` | `PERF_FLOOR` | `P1` | `turbo_pt` (`1.82 ms`) dispatches full-screen masked grid instead of real indirect compacted worklist. | 3 | 4 | 4 | 2 | **24.0** | `moonshot+fpdev` | Wire `dispatch_workgroups_indirect` on HW `ray_query`; `turbo_pt_ms <= 0.7 ms` | `OPEN` |
| `G12` | `MAX_POTENTIAL` | `P1` | 5 `WRAPPER_ONLY` modules (`6,892 LOC = 11.1%`) with `0` hot-path callers. | 3 | 4 | 4 | 2 | **24.0** | `cynic+kintsugi` | Wire `Procrustes`/`FWHT`/`XNOR` or move to `experimental/` (`WRAPPER_ONLY=0`) | `OPEN` |
| `G13` | `PARITY` | `P1` | No full-scene `reference_pt` oracle for M3/Wave 9 (only `64×64` M1c). | 4 | 4 | 4 | 3 | **21.3** | `kintsugi+fpdev` | Log `ref_pt_mae` / `ref_pt_psnr_hdr` on showcase scene | `OPEN` |
| `G14` | `PERF_FLOOR` | `P2` | `vol_plumes` has no screen-space projected AABB tile culling. | 2 | 3 | 4 | 1 | **24.0** | `kintsugi+fpdev` | Tile bitmask culling; measure after `G1` | `OPEN` |
| `G15` | `MAX_POTENTIAL` | `P2` | `xirtus/rayshouse` is non-compilable snapshot (no `Cargo.toml`). | 3 | 5 | 3 | 3 | **15.0** | `megawave` | Standalone crate/example `cargo run --release` | `OPEN` |
| `G16` | `MAX_POTENTIAL` | `P2` | Unwired `sasos` non-POSIX zero-syscall submit & `polyamour` live baker. | 3 | 4 | 3 | 3 | **12.0** | `moonshot` | Linux/SexOS `SatinFrameBatch` vs POSIX Vulkan bench | `OPEN` |
| `G17` | `PERF_FLOOR` | `P2` | Cross-platform `BLIND_SPOT` (Linux Vulkan, Windows DX12, discrete GPUs). | 4 | 4 | 2 | 3 | **10.7** | `megawave` | Run `--rt-ab-moonshots` on Vulkan/DX12 | `OPEN` |

## 5. Intentional Divergences (`SKIP_OBLIGATION`)
- Pure-Rust `wgpu 30` (`MPL-2.0`) avoiding UE `UObject`/Blueprint/POSIX ring-crossing tax.

## 6. Unverified / Blocked Checks
- `cargo test -p foreplay-render --lib rays_house` (not re-run in read-only audit; static count: `136` `#[test]`, `1` `#[ignore]`).
- Real Windows UE 5.8/5.9 Lumen HWRT + MegaLights oracle run (`docs/ports/hyper-gamedev-suite/oracle-runbook.md`).
- Linux Vulkan / Windows DX12 `wgpu_ray_query` captures.

## 7. Real x17 RTX Ground Truth (`2026-12-26`, PR 785 `v662` & PR 741 `v670`)
- **Merged to `master` — `PR 785` (`PackedPrevSurface16`, x17 image `v662`):** **PASS** — image diff `0.0011` (unchanged run-to-run noise `0.0015`), save step **`0.18 → 0.12 ms`**, **`-25 MB` VRAM @ `1080p`**, all gates pass.
- **Rejected / deprioritized on x17 RTX (`11.7 ms` baseline room):**
  - Wave 7 `1-bit` trainer (`0.07 ms` on x17) & looped denoiser (`0.26 ms` on x17) target already-negligible steps on discrete RTX.
  - `Soma` cache (`94%` skip, bounce off): **`~14%` pixel diff (`~50×` over master's same-picture gate)** — NOT like-for-like.
  - `turbo_pt`: matte-only, treats all lights as point lamps (ignores directional sun), glass/water still block shadow rays completely (`0` true seabed caustics), firefly filter biases result. Keep only `sms_caustics` solver idea (later add to proper CPU reference & glass-ball gate).
  - Early/future-light tracing (`PR 741`, x17 `v670`, `e2af94ed`): **doubles frame time** (`28.76 → 53.67 ms` @ `1080p`, `+87%`; `16.20 → 31.24 ms` @ `720p`; GPU RT `22.64 → 42.03 ms`). Per-pixel history alone: `+4%` (`30.07 ms`). Draft stays parked.
- **Confirmed HIGH-EV items worth testing on x17:**
  1. **Fixed GPU binding list (`handle_table`)** — attacks **`~1.5 ms`/frame CPU overhead** on x17.
  2. **Ray fault ring → real SSD-to-VRAM loader** (`sasos_world_slab` demand geometry).
  3. **One GPU submit per frame** (`queue.submit()` collapse) & **fused denoiser** (measured like-for-like on x17).
  4. **Real `sms_caustics` solver** wired into the proper reference path tracer (transmissive shadow rays + glass-ball oracle).
