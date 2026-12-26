# MaxValue Value Ledger — `rays-house` (Wave 9 Complete · `31.3–35.0 ms` @ `1080p` · `soma 5.74×` · `MAE 0.01792`)

## Completed Wave 9 Receipt (Apple M5 Metal, `1920×1080`, `367,883` tris)
| Item | Skill | Verified `BEFORE → AFTER` | Status |
|---|---|---|---|
| **2-Stage Hoisted ¼-Res Soma Eval** (`pipeline.rs`) | `maxvalue` + `moonshot` | **`soma_ms`: `25.49 → 4.44 ms` (`5.74×` faster!)** — hoisted `wg_cells[8]`/`wg_meta[6]`, shared trilinear hash across `GI_Y`/`Co`/`Cg`, zero `wg_grid` load in full-res Stage 2 | **DONE** |
| **Close `P1` `vol_plumes_ms = 0.0`** (`volumetric_plumes.rs` + `pipeline.rs`) | `kintsugi` + `gaps-auditor` | Wired `encode_composite_timed` slots `10/11` with `ts_slot_mask` (**`vol_plumes_ms` live**, note Metal TBDR overlap on `quarter`→`upsample` span) | **DONE** |
| **`chosen_phat` Firefly Clamp + Single-Light Fast-Path** (`pipeline.rs`) | `kintsugi` | Guarded `chosen_phat > 1e-4` & clamped `<= 16.0` in `m2_init`/`m2_spatial`; **`m1_m2_ms`: `12.68 → 11.91 ms`**, **`HDR max_abs`: `6.11 → 4.09` (`8.8×` ↓ vs W7!)** | **DONE** |
| **Wave 9 `1920×1080` Verification** | `maxvalue` + `gaps-auditor` | **Wall `p50`: `52.89 → 35.00 ms` (`min=31.30 ms`, `3.30×` vs `115.35 ms` base!)** · **`turbo_pt_ms=1.82 ms`** · **`denoise=3.95 ms`** · **`HDR MAE=0.01792`** · **`RMSE=0.04323`** · **`luma=0.2007` vs `0.1996` (`+0.55%`)** · **`135/135` tests PASS** | **DONE** |

## Wave 10 High-EV Targets (`35.0 ms → ~12–16 ms` @ `1080p`!)
1. **Separate `vol_plumes` non-overlapping timestamp (or fuse `upsample` into `blit`)** and tile-cull plumes (skip pixels outside projected screen AABBs of the 9 ellipsoids!).
2. **Crush `m1_m2_ms` (`11.91 ms` → `< 4 ms`)** by fusing `m1`/`m2` single-light path into 1 kernel instead of `m2_init → m2_vis → m2_spatial` 3× full-res VRAM round-trips!
3. **Quarantine or wire the 5 `WRAPPER_ONLY` modules (`6,892 LOC`)** so `WRAPPER_ONLY = 0` cleanly.
