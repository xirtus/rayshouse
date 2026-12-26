# Moonshot Blueprint — `PixSoma`: VAE-Free 2D Residual Neural Renderer (Beating `PixRenderer` & `DLSS 5`)

- **Date:** `2026-12-26` · **Mode:** `ENGINE R&D` (`MPL-2.0`, pure Rust + WGSL, `#![forbid(unsafe_code)]`)
- **Paper Studied:** [`PixRenderer: VAE-Free Streaming Generative Reference Rendering` (`arXiv:2612.41443`)](https://arxiv.org/abs/2612.41443) · [HF](https://huggingface.co/papers/2612.41443) · [GitHub](https://github.com/Enderfga/PixRenderer)
- **Incumbent Benchmarks:** `PixRenderer` (`5B` Wan2.2 backbone, `21 GiB` VRAM, `25.65 FPS` @ `1280×704` on **2× workstation GPUs**, `5.83 FPS` on 1 GPU) · **NVIDIA DLSS 5** (one-step 3D-guided pixel-space diffusion, RTX 50 Tensor Core lock-in, ~`16 ms` budget, closed weights, generalized artistic override risk)

---

## 1. Incumbent Comparison & Escapeless Obligations

| Dimension | `PixRenderer` (`2612.41443`) | NVIDIA `DLSS 5` | **`PixSoma` (RaysHouse + Soma)** |
|---|---|---|---|
| **Backbone Size** | `5B` params (`Wan2.2-TI2V-5B`) + `5.5M` struct enc + `26.7M` 2D decoder | Closed-weight diffusion (Tensor Core scale) | **`~60k–250k` params (`120–500 KB` FP16 / 1-bit Had8!)** |
| **Target Hardware** | 2× workstation GPUs (`21 GiB` VRAM) | GeForce **RTX 50 only** | **Apple M5 Metal, Vulkan, DX12, WebGPU, SexOS** (`< 64 MiB` extra VRAM) |
| **Resolution / Target Time** | `1280×704` @ `39 ms` (`25.65 FPS`, 2 GPUs) | `1080p–4K` @ `~16 ms` (RTX 50) | **`1920×1080` decoder target: `<= 1.2 ms` on Apple M5** |
| **VAE Latency Tax** | **Eliminated** (`25.7×` faster decode, `2.3×` faster response) | Pixel-space 1-step diffusion | **Zero VAE** — reads RaysHouse G-buffer + linear HDR directly |
| **Artist / Geometry Control** | Randomized-color struct encoder + adherence knob | General prior; can override artist intent | **Bounded residual `ΔL_hdr` + `λ ∈ [0,1]` live knob** (geometry, silhouettes & UI untouchable) |
| **Ground-Truth Data Source** | Synthetic/video pairs | Proprietary real-world capture | **Live `fp-engine` `reference_pt` + `neptune v0.4.1` + `matsynth` linear HDR pairs** |

**What we steal from `PixRenderer` (`2612.41443`):**
1. **No 3D VAE — direct 2D Feature-Coupled Streaming Decoder** fusing current G-buffer features with compact temporal hidden state.
2. **Randomized-Color Structure Conditioning** — randomly hue/saturation/roughness-jitter training inputs so the network learns **pure physical light transport & shadow bounce** instead of memorizing sand/grass colors.
3. **Live Adherence Control (`λ`)** — smoothly interpolate between pure ray-traced physics and neural photoreal enhancement.

**What we weaponize that neither has:**
- **Real HW `wgpu_ray_query` visibility + `Soma` holographic GI + `Neptune` / `MatSynth` metadata** already sit in L2/VRAM.
- **Only surprise/residual lighting needs neural inference** — **don't regenerate the world, just predict the missing multi-bounce color, SSS, soft penumbra, and atmospheric harmony!**

---

## 2. Six Ranked Wild Bets (Falsify on Colab BEFORE Writing Full Rust Shaders)

| Bet | Mechanism | Upside | Falsification Test (Colab T4/L4, ~5–15 min) | Hard Kill Criterion |
|---|---|---|---|---|
| **B1 — `PixSoma-Tiny` Residual Lighting Decoder** | `0` VAE, `0` diffusion. 4-block **depthwise-separable 2D Conv + Temporal GRU/EMA** (`~120k` params, linear HDR `Rgba16Float`) mapping `[direct_hdr, soma_gi, albedo, normal, depth, rough_metal, water_foliage_flag, prev_feat_warped]` → **bounded residual `ΔL_hdr` + color-balance ratio `r ∈ [0.5, 2.0]`**. | **20,000× smaller** than PixRenderer; `< 1.0 ms` WGSL @ `1080p`; **cannot** hallucinate silhouettes or text. | Train on 500–2,000 `(RaysHouse 1-SPP linear HDR, reference_pt / Neptune v0.4.1 high-SPP HDR)` crops from `emerald_beach`, `fernbank`, `rainline`. | Kill if PSNR gain vs raw `RaysHouse` `< +1.5 dB` OR edge IoU drift `> 0.5%` OR temporal flicker RMS `> 1.15×`. |
| **B2 — Randomized-Albedo Light-Transport Invariance** *(direct steal from `2612.41443`)* | During Colab training, randomly rotate albedo hue (`0–360°`), scale albedo (`0.5–1.5×`), and flip sun azimuth so the network **cannot memorize textures** — forced to learn **sun-vs-sky color separation, palm backlit SSS, wet darkening, contact AO, and soft shadow bounce**. | Zero per-game retraining; **one `250 KB` weight blob works across Fernbank, Emerald Beach, Rainline, and City Sample**. | Leave-one-biome-out test: train on Fernbank + Rainline, eval zero-shot on **Emerald Beach**! | Kill if zero-shot cross-biome PSNR gain `< +1.0 dB` vs baseline. |
| **B3 — `Looped-Organ K=3` + `CFG-Spectral` Weight Sharing** *(uses `soma_looped_cfg_denoise.rs`!)* | Reuse **ONE** tiny `128 B–16 KB` L2-resident 2D conv block `K = 3` times inside `var<workgroup>` (`10×10` halo tile, **0 extra VRAM**), controlled by PixRenderer-style adherence slider `λ ∈ [0, 1]`. | **3× effective receptive field** (captures wide soft penumbras + coastal color bleed) at **1× weights & 0 DRAM spill**. | Compare `K=1` vs `K=3` looped shared block vs `K=3` unshared block on Colab L4. | Kill if `K=3` looped loses `> 0.5 dB` vs unshared OR exceeds `1.5 ms` @ `1080p` in WGSL. |
| **B4 — `Procrustes SO(8)` / `FWHT-64` Compressed Streaming Feature Cache** *(uses `soma_procrustes_delta.rs` + `soma_fwht_kivi.rs`!)* | Store `PixRenderer`'s streaming temporal decoder features at **`5.5 B/px` (`43.5 MiB` @ 4K)** instead of FP16 (`32–64 B/px` = `253–506 MiB` @ 4K)! | Unlocks **native 4K neural streaming** cleanly inside WebGPU/Metal's **`128 MiB` binding limit** (`5.8×` smaller!). | Round-trip temporal feature compression on 60-frame moving camera video; measure PSNR drop & ghosting. | Kill if compressed streaming loses `> 0.3 dB` or causes visible ghosting trails on moving palms. |
| **B5 — Surprise-Gated Sparse Neural Dispatch** *(invert `DLSS 5`!)* | Run the heavier neural branch **only** on the `6–15%` high-surprise / edge / water / backlit-foliage pixels (`soma_surprise_mask` + indirect dispatch), while flat sunlit sand/sky run a 0.05 ms linear shader. | **5×–10× less GPU compute** than full-screen DLSS 5 — brings total `1080p` frame toward **`8–12 ms`** on integrated Apple M5! | Compare full-screen vs top-`15%` surprise-gated decoder on `emerald_beach_v2` & `wave9_gpu`. | Kill if visible seam appears between neural & non-neural tiles. |
| **B6 — Online `1-bit Had8-ZO` Per-Scene Lighting Adaptation** *(uses `soma_had8_nrc.rs`!)* | Freeze the `Colab`-trained `PixSoma-Tiny` backbone, then adapt **only `M = 12` scalar coefficients (`48 B`)** live on-GPU via `AdaSign-Newton-Had8` against sparse `turbo_pt` rays each frame! | Eliminates DLSS 5's static-prior color mismatch (e.g., sudden campfire ignition, storm clouds, cave entry) with **zero backprop & zero readback**. | Switch campfire ON/OFF & move sun angle in Colab sim; measure settle frames & color accuracy. | Kill if online adaptation oscillates or settles slower than `8` frames. |

---

## 3. Explicit Graveyard Pre-Warnings (Do NOT Waste Colab Credits On These)
- **Running a `500M–5B` video diffusion model (`Wan2.2`) for real-time `16 ms` Apple M5 rendering:** Physics violation (`> 500 GB/s` weight reads per step vs `153 GB/s` M5 peak).
- **Training on sRGB / tonemapped PNGs:** Breaks physical linear HDR lighting ratios & destroys firefly/exposure invariance. **Always train in linear HDR (`Rgba16Float` / `log1p(HDR)`).**
- **Full RGB image hallucination without residual clamping:** Repeats DLSS 5's artistic-override flaw and wrecks UI/text/silhouettes.
- **Unanchored multi-frame recurrence without motion-vector warping + `Procrustes`/`Welford` reset:** Causes melting geometry & color drift over long rollouts.

---

## 4. Exact 15-Minute Colab Experiment Plan (`pixsoma_colab_train.ipynb`)
1. **Generate tiny real training dataset** locally from `fp-engine` (100% ours, `MPL-2.0`):
   - `input`: `RaysHouse` 1-SPP linear HDR + albedo + normal + depth + roughness + water/foliage mask (from `emerald_beach`, `fernbank`, `rainline`)
   - `target`: high-SPP `reference_pt` + `neptune v0.4.1` linear HDR (spectral caustics, SSR, atmospheric haze, soft shadows)
2. **Train on free/pro Colab GPU (5–10 min):**
   - Baseline CNN vs **`B1` `PixSoma-Tiny` (residual + `log1p`)** vs **`B2` Randomized-Albedo invariance** vs **`B3` `Looped-Organ K=3`** vs **`B4` `FWHT-64`/`Procrustes` `5.5 B/px` temporal cache**
   - Loss: `L1_logHDR + 0.2 * SSIM + 0.1 * Sobel_edge_lock + 0.05 * EP_SIGReg_latent + 0.1 * temporal_warp_consistency`
3. **Export tiny `FP16`/`INT8` weights (`<= 500 KB`)** directly into a WGSL compute shader inside `foreplay-render::rays_house` (`#ifdef PIXSOMA`), wire into `emerald_beach_rt.rs`, and measure **real `1080p` Apple M5 Metal ms + PSNR vs `neptune v0.4.1`!**
