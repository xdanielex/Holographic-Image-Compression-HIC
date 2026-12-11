# holocomp — Rate–Distortion Optimised Image Codec

**Developer:** Daniele Rufo
**Year:** 2026

A dependency-free C++17 still-image codec built on rate–distortion optimised block
coding: quadtree partitioning, 35 directional intra prediction modes, adaptive
DCT-II/DST-VII selection, trellis quantisation and a context-adaptive binary
arithmetic coder.

**Current release: v6.2.0** (`HCMPv6`) — one binary, with an optional archival mode
for scanned documents behind a single flag. On the full 24-image Kodak test set
(December 2026 measurement, method below) it reduces bitrate against JPEG by
**13.5 % at equal PSNR** and **27.7 % at equal SSIM** — ahead of WebP method 6 in
PSNR (−9.6 %), behind WebP in SSIM (−32.6 %), and still behind AVIF
(−43.7 % / −51.0 %). Its measured strength is archival document scans above
~2.5 bpp, where it beats WebP and AVIF in PSNR (see Archival mode).

v5 remains in the repository as `src/holocomp5.cpp`; its bitstream is *not*
compatible with v6.

---

## What is new in v6.2.0 (11 December 2026)

The `.hc6` format is unchanged: v6.2.0 decodes files written by earlier v6
releases, and earlier v6 decoders read v6.2.0 files. Encoder decisions changed,
so new encodes are not byte-identical to v6.1.0 output.

- **Robustness.** The decoder distinguishes truncated input (exit code 3) from
  corrupt input (exit code 1; 0 = success, 2 = usage error), validates the
  header before allocating, and rejects trailing or unconsumed data. Verified
  on 2,602 hostile inputs (truncations at every length, header bit flips,
  random mutations, invalid CLI values): 0 crashes, 0 hangs, no invalid input
  accepted as success.
- **Low-bitrate quality (encoder tuning only).** On real document scans at
  matched bitrate: **+0.18 dB PSNR at 0.75 bpp, +0.14 dB at 1.0 bpp,
  +0.11 dB at 1.5 bpp** (42.64 dB at 1.5 bpp, level with AVIF at that
  bitrate), and **+0.05 dB in archival mode at 2.5–3.0 bpp** with SSIM
  unchanged. No scan regressed by more than 0.02 dB PSNR or 0.0002 SSIM at
  any measured bitrate. On the 24 Kodak photographs the same tuning is
  −2.28 % BD-rate (PSNR) against the previous build, improving all 24 images.
  Reference smoothing is now on by default (`--no-refsmooth` disables it).
  At equal *quality setting* files are slightly larger (about +2–4 %); the
  gain is at equal bitrate.
- **Speed.** The encoder is **24.5 % faster** and the decoder 24.2 % faster
  than the previous tuning build (interleaved A/B, median, 6 real scans × 3
  configurations), with byte-identical output to that build.

Earlier Kodak figures in this README (−36.8 % PSNR BD-rate) could not be
reproduced on the full 24-image set and have been replaced by the December
2026 measurement below, with its method stated.

## Project history and scope

This repository began as *Holographic Image Compression via Sparse Representation
and Orthogonal Pursuit* (HIC), which decomposed images with Orthogonal Matching
Pursuit over a Kronecker-product DCT dictionary. That design is preserved in this
repository as version 1 and is still buildable, but it **has been superseded**.

Two findings drove the redesign, both documented in the current paper:

1. **The dictionary was orthonormal, not overcomplete.** For `D = C ⊗ C` with `C`
   an orthonormal DCT matrix, `DᵀD = I` holds exactly (measured deviation
   `1.2×10⁻⁷`, single-precision round-off). OMP over such a dictionary is
   *provably identical* to keeping the K largest transform coefficients — the
   greedy pursuit is redundant. Replacing it with `Dᵀy` plus a partial sort gives
   **byte-identical output 8× to 30× faster**, confirmed across 2 736
   configurations.

2. **The rate–distortion performance was far below JPEG.** Swept over all four
   tuning parameters, the best-case convex envelope of the v1 design sits at
   **+787.9 % BD-rate** against JPEG: it needs roughly 10× to 20× the bitrate of
   JPEG for equal quality.

Version 5 abandons the sparse-coding formulation entirely. The v1 sources remain
for reproducibility of the negative result.

---

## What is new in v6

Four tools were added after v5, each accepted or rejected on measured BD-rate
against a frozen baseline.

| tool | BD-rate vs v5 | status |
| :--- | ------------: | :----- |
| **32×32 coding units** | **−4.60 %** | default |
| **Cross-component chroma prediction (CCLM)** | −1.2 to −2.5 % | default |
| **Independently decodable slices** | −0.1 % | default (auto) |
| Multi-model CCLM (MMLM) | +0.1 to +0.6 % | opt-in `--mmlm` |
| Reference sample smoothing | −0.3 to +0.15 % | default since v6.2.0 (`--no-refsmooth` to disable) |
| PDPC | +0.7 to +1.6 % | **removed** |

**CCLM.** Chroma predicted as `a·Y + b` from the collocated reconstructed luma,
with `a,b` fitted by least squares on causal neighbours by both encoder and
decoder — only a one-bin flag is transmitted. Slope clamped to ±2.

**Slices.** Horizontal bands with reset contexts and their own arithmetic
streams, decoded in parallel. Luma and chroma get separate streams per slice so
no thread has to replay a band to reposition its coder. Default is adaptive:
≥16 CU rows per band, capped at 4.

**32×32 units.** The quadtree starts at 32×32; transforms, quantisation tables,
zigzag scans and per-size contexts were extended to a fourth size class. Largest
single gain, positive on all eight Kodak images — though neutral-to-negative on
dense foliage (+0.58 % on the `foresta` test image), where large partitions
cannot capture high-frequency texture.

**SIMD.** SSE2 kernels for the transforms, the horizontal deblocking pass and
the colour transform. SSE2 is baseline on x86-64, so there is no runtime
dispatch; a scalar fallback compiles on other targets.

Three of these are standard in modern video codecs. MMLM, PDPC and reference
smoothing did not pay for themselves at the block sizes and context granularity
used here, and are reported as negative results rather than quietly dropped.

## Measured performance

### Kodak, full 24-image set (December 2026)

Bjøntegaard delta-rate against JPEG, averaged over all 24 Kodak images
(`kodim01`–`kodim24`, 768×512). **Negative is better** (less bitrate for the
same quality). HIC at `--speed 4`, qualities 30–97; JPEG, WebP (method 6) and
AVIF (speed 6, still-picture, yuv420p) via ffmpeg 8.1.2. PSNR is RGB; SSIM is
on luma (11-tap Gaussian), with the same definitions for every codec.
BD-rate is by linear interpolation in log-bpp on the mean curve over the
common metric range (a stated approximation, not the classic cubic fit).

| Codec                    | BD-rate (PSNR) | BD-rate (SSIM) |
| :----------------------- | -------------: | -------------: |
| **holocomp v6.2.0**      |    **−13.5 %** |    **−27.7 %** |
| WebP (method 6)          |         −9.6 % |        −32.6 % |
| AVIF (speed 6)           |        −43.7 % |        −51.0 % |

HIC is ahead of JPEG by +0.5 to +2.0 dB at matched bitrate (the margin grows
at low bitrate) and ahead of WebP in PSNR over the measured range, behind
WebP in SSIM. AVIF keeps a clear advantage on both metrics on photographs.

Mean HIC rate–distortion points (24 images, `--speed 4`):

| quality | bpp   | PSNR (dB) | SSIM   |
| ------: | ----: | --------: | -----: |
|      30 | 0.375 |     30.05 | 0.8507 |
|      45 | 0.547 |     31.57 | 0.8895 |
|      60 | 0.717 |     32.77 | 0.9133 |
|      75 | 1.013 |     34.51 | 0.9391 |
|      85 | 1.419 |     36.47 | 0.9594 |
|      92 | 2.047 |     38.91 | 0.9767 |
|      97 | 3.268 |     42.30 | 0.9917 |

`--speed 0` buys about +0.4 to +0.6 dB at matched bitrate over `--speed 4`,
at roughly 6× the encoding time.

An earlier eight-image measurement reported −36.8 % PSNR BD-rate for HIC;
it does not reproduce on the full set under the method above (nor does the
corresponding WebP figure), so it is no longer cited. The old matched-bitrate
table was also internally inconsistent (JPEG PSNR falling as bitrate rose)
and has been removed.

### Speed and runtime

1920×1280 image, two cores, decode times exclude file writing for every codec:

| codec               | encode  | decode |
| :------------------ | ------: | -----: |
| v6 `--speed 0`      | 2244 ms |  79 ms |
| **v6 `--speed 4`**  |  551 ms |  79 ms |
| WebP (method 6)     |  587 ms |  34 ms |
| JPEG                |   18 ms |  10 ms |

Encoding is multithreaded (wavefront over coding units, **bit-exact** — the
thread count never changes the output). The decoder threads its slices, the
deblocking filter and the colour-conversion pass; the arithmetic stage is
inherently serial.

| threads | encode (2.46 MP) | speedup |
| :------ | ---------------: | ------: |
| 1       | 4.64 s           |  1.00×  |
| 2       | 2.50 s           |  1.85×  |

93 % parallel efficiency on two cores.

### Speed presets

`--speed` trades a little compression for encoding time. Level 0 is the
reference and is bit-exact with the original exhaustive search; higher levels
add SATD-gap candidate pruning, early split termination, two-pass trellis
quantisation, a coarse-to-fine angular scan and a quadtree depth cap.

| speed | encode (2.46 MP, 2 cores) | size   | PSNR     |
| :---- | ------------------------: | -----: | -------: |
| 0     | 2244 ms                   | ref    | ref      |
| 2     | 1289 ms                   | +1.6 % | +0.02 dB |
| 3     | 1083 ms                   | +1.4 % | -0.06 dB |
| 4     |  551 ms                   | +2.6 % | -0.11 dB |

### Equal-quality comparison

Matched PSNR on a 2.46 Mpixel photograph of dense foliage — a worst case for any
transform coder. Quality parameters bisected to hit each target.

| PSNR    | v6 bytes | ratio  | vs JPEG | vs WebP m6 |
| :------ | -------: | -----: | ------: | ---------: |
| 24.0 dB |  192 242 | 38.4:1 | −19.7 % |    +3.3 %  |
| 25.5 dB |  275 897 | 26.7:1 | −21.6 % |    +8.5 %  |
| 27.0 dB |  372 107 | 19.8:1 | −19.9 % |   +10.1 %  |
| 28.0 dB |  444 637 | 16.6:1 | −19.3 % |   +13.2 %  |

On this image v6 produces **about 20 % fewer bytes than JPEG** at equal quality
and trails WebP by 3–13 %. Dense foliage is where the codec is weakest: its
BD-rate here is far behind the Kodak average, because high-frequency texture
defeats large partitions and directional prediction alike.

Rate is always reported as `R = 8B / (W·H)` bits per pixel, where `B` is the coded
file size. Ratios of the form *(source file size)/(coded size)* are not used: when
the source is a PNG or a RAW scan such a ratio measures the source container, not
the codec, and is not comparable across experiments.

---

## Archival mode for scanned documents

The codec ships a single switch, **off by default**. The `.hc6` format is the
same with the switch on or off, and archival files decode with any v6 binary.

```bash
holocomp6u encode --in scan.png --out scan.hc6 --doc            # archival, quality 97
holocomp6u encode --in scan.png --out scan.hc6 --archival -q 99
holocomp6u encode --in photo.png --out photo.hc6 --quality 50   # normal, unchanged
```

**What it changes:** 4:4:4 chroma above quality 95, and a quantisation step floor
relaxed from 1.0 to 0.25 above quality 96. Both are encoder-side — the chroma
format is already in the header, so archival files decode with the standard
binary. Below ~3 bpp the flag does nothing.

**Why it exists.** Above 3 bpp all three 4:2:0 codecs stop improving: WebP
saturates near 35.9 dB, AVIF near 36.1 dB. On document scans the chroma planes
are not smooth — coloured stamps, ink bleed, ruled lines — so discarding three
quarters of them imposes a hard fidelity ceiling.

Four synthetic 1700×2200 pages at ~200 dpi (running text, numeric table, filled
form with signature, mixed text+photo), degraded with 0.35° rotation, paper
grain, uneven illumination and slight blur. **PSNR at matched file size:**

| bpp | normal | **archival** | WebP | AVIF | JPEG 4:4:4 |
| --: | -----: | -----------: | ---: | ---: | ---------: |
| 1.0 | 33.78 | 33.78 | 33.79 | 33.74 | 33.03 |
| 2.0 | 34.55 | 34.55 | 34.70 | 34.82 | 33.97 |
| 3.0 | 35.36 | **37.08** | 35.58 | 35.48 | 34.64 |
| 4.0 | 35.92 | **37.12** | 35.92 | 35.83 | 35.41 |
| 6.0 | 36.25 | **40.24** | 35.94 | 36.12 | 37.97 |

**+1.5 dB on WebP and AVIF at 3 bpp, +4.1 dB at 6 bpp** — the largest margin the
codec achieves over either anchor on any content class.

### The catch: SSIM

Archival mode wins on PSNR and **loses on SSIM**.

| bpp | normal | archival | WebP | AVIF |
| --: | -----: | -------: | ---: | ---: |
| 3.0 | 0.9831 | 0.9698 | 0.9804 | 0.9885 |
| 4.0 | 0.9925 | 0.9702 | 0.9908 | 0.9946 |
| 6.0 | 0.9969 | **0.9856** | 0.9912 | 0.9999 |

The sub-integer quantisation floor spends bits on coefficients that lower squared
error without adding perceptible structure — the perceptual lambda in reverse.
The two metrics rank the codecs differently here.

**Use it for pixel-accurate retention** — legal archives, OCR masters,
digitisation masters. **Do not use it** for material a person will look at, or
below 3 bpp where it does nothing.
### Real-scan verification (10 December 2026)

The synthetic results above were checked on real scanner output:
6 public-domain pages (Internet Archive and Wikimedia Commons/NARA),
192 encode points, binary `holocomp6u` v6.1.0, HIC at `--speed 4`,
WebP method 6, AVIF speed 6, JPEG 4:4:4. PSNR is RGB; SSIM is on luma.

Mean PSNR (dB) at matched bitrate, colour scans only (n = 4):

| bpp | normal | **archival** | WebP | AVIF | JPEG 4:4:4 |
| --: | -----: | -----------: | ---: | ---: | ---------: |
| 1.5 | 42.56 | — | 41.45 | 42.64 | 40.92 |
| 2.5 | 47.36 | **48.35** | 44.19 | 45.25 | 44.71 |
| 3.0 | 48.94 | **50.24** | 42.79 (n=1) | 43.65 (n=1) | 46.26 |

**What held up:** above ~2.5 bpp, archival mode beats WebP and AVIF in
PSNR on real scans, as on the synthetic corpus. The clearest measured
difference is saturation: at maximum quality WebP and AVIF stop at
43-44 dB and about 2 bpp on text pages, while HIC archival reaches
52-57 dB spending 3-6 bpp.

**What did not hold up as a general claim:** at 1-1.5 bpp AVIF is
ahead (42.64 dB vs 42.56 at 1.5 bpp). Archival mode wins in PSNR, not
in SSIM — at 3 bpp AVIF 0.9972, WebP 0.9962, HIC archival 0.9958 —
and not in OCR: on printed text AVIF averaged 0.967 word accuracy
vs 0.952 for HIC, and OCR is saturated for all codecs at ~3 bpp.

**Update (v6.2.0, 11 December 2026):** the encoder tuning described above
adds +0.05 dB in archival mode at 2.5–3.0 bpp (SSIM unchanged) and +0.11 dB
at 1.5 bpp in normal mode, bringing HIC to 42.64 dB at 1.5 bpp — level with
AVIF at that bitrate on this sample. The table above is the v6.1.0
measurement it improves on.

**Limits:** only 6 pages; pages resized once to 1700 px wide, which
smooths paper grain, so absolute PSNR values (~50 dB) are not
comparable with the synthetic corpus (~37 dB) — only the margins
between codecs on the same sample are. The JP2 reference pages were
already slightly lossy. At 3 bpp the WebP/AVIF means rest on a single
image, because on text-only pages they do not reach 3 bpp at maximum
quality.


---

## Binaries

holocomp is distributed as **prebuilt binaries plus documentation**; the
source code is not published (see License). Static x86-64 binaries for Linux
and Windows are attached to each GitHub release:

- `holocomp6u-linux-x86_64`
- `holocomp6u-win-x86_64.exe`

No DLLs, no OpenCV, no FFmpeg — the binary is self-contained. SHA-256 hashes
of the release binaries are listed in the release notes.

---

## Usage

The **command comes first**, before any option:

```bash
holocomp6u <command> [options]

# encode
holocomp6u encode --in image.png --out file.hc6 --quality 60

# decode
holocomp6u decode --in file.hc6 --out reconstructed.png

# encode, decode and report bpp / PSNR / SSIM in one pass
holocomp6u roundtrip --in image.png --out file.hc6 --quality 60 --recon out.png

# decoder robustness check
holocomp6u fuzz --in file.hc6 --iters 3000

# help
holocomp6u --help
```

Input may be PNG, JPEG, BMP, TGA or GIF. The compressed file is `.hc6`;
reconstructed images are always written as PNG, so `--out out.jpg` will not
produce a JPEG — use `--recon out.png`.

Omitting the command is the most common mistake:

```
holocomp6u --in foresta.jpg --out out.jpg --quality 60      # wrong, no command
holocomp6u roundtrip --in foresta.jpg --out foresta.hc6 \
          --quality 60 --recon rec.png                     # right
```

### Parameters

| Parameter   | Default | Description                                        |
| :---------- | :------ | :------------------------------------------------- |
| `--quality` | 50      | Rate control, 1–100. The only knob you normally need. |
| `--maxsize` | 32      | Quadtree root size (4, 8, 16 or 32).               |
| `--minsize` | 4       | Smallest leaf size.                                |
| `--lambda`  | 1.0     | Scale factor on the RD Lagrangian.                 |
| `--threads` | 0       | 0 = all cores, 1 = serial. Does not change output. |
| `--speed`   | 0       | 0 = reference quality, 1–4 progressively faster.   |
| `--slices`  | 0       | 0 = auto, N = fixed decodable bands.               |
| `--no-cclm` | off     | Disable cross-component chroma prediction.         |
| `--mmlm`    | off     | Multi-model CCLM (measured as a net loss).         |
| `--archival`| off     | Document mode: 4:4:4 + finer quant above q95.      |
| `--no-refsmooth` | off | Disable reference smoothing (on by default since v6.2.0). |
| `--doc`     | off     | `--archival` with quality 97.                      |

Unlike v1, **block size and coefficient count are not user parameters**. They are
chosen per block by the rate–distortion search, so there is no tuning to get right.

Ablation flags (`--no-angular`, `--no-dst`, `--no-richctx`, `--no-perc`,
`--no-pred`, `--no-rdoq`, `--no-deblock`, `--no-quadtree`) exist to reproduce the
paper's ablation table. All tools are enabled by default.

### Legacy v1 codec

```bash
holocomp v1 --patch 8 --k 12 --quant 10 --lowfreq 64 [--proj] [--recon]
```

`--proj` substitutes the projection for OMP; the output is byte-identical and the
encoder is an order of magnitude faster. Note that the parameter set recommended
in the original documentation (`--patch 20`) never appears on the optimal envelope
across the 2 736-configuration sweep; `--patch 8` dominates.

---

## Bitstream

`.hc6` files begin with a header — magic `HCMPv6`, flags, quadtree bounds,
dimensions, quality, slice count — followed by two length tables (luma and chroma,
one entry per slice) and then the arithmetic-coded slice payloads. Roughly 250
adaptive contexts are used; **no probability or quantisation tables are
transmitted.**

The format is **not compatible with v5**: `.hc5` files cannot be read by v6 and
vice versa.

Every decoded index and magnitude is bounds-checked, including the slice table,
and the header is validated before any allocation. The decoder distinguishes
truncated input (exit code 3) from corrupt input (exit code 1). Testing with
2,602 hostile inputs (truncations at every length, header bit flips, random
mutations, invalid parameters) produced clean rejections and **zero crashes**.

---

Reproducing the published numbers:

```bash
python3 bench/bench5.py      # 976 rate–distortion points
python3 bench/analyze5.py    # BD-rate tables
```

---

## Documentation

The current paper — `holocomp.pdf`, 8 pages — contains the full
mathematical treatment, including the formal proof of OMP/thresholding equivalence,
the comparison against JPEG, WebP and AVIF, and the per-tool ablation.

### Earlier publication (Zenodo)

The original HIC architecture is archived on Zenodo:

👉 **[Read the original paper on Zenodo](https://zenodo.org/records/20304000)**

> Rufo, D. (2026). *Holographic Image Compression via Sparse Representation and
> Orthogonal Pursuit in Transformed Spaces.* Zenodo.
> https://doi.org/10.5281/zenodo.20304000

That paper describes version 1. Its central claims — a 28:1 ratio at 35.85 dB, and
a coding gain from overcomplete sparse representation — are **not supported by the
measurements in this repository**. 28:1 is attainable, but at 22.7 dB; reaching
36 dB with the v1 design requires more than 2 bpp, i.e. a ratio below 12:1. See
Sections II and VII of the current paper.

---

## Known limitations

- AVIF remains well ahead on photographs (−43.7 % vs −13.5 % PSNR BD-rate
  against JPEG on the full Kodak set; −51.0 % vs −27.7 % in SSIM).
- Decoding is ~2.2× slower than WebP (79 ms vs 34 ms on 2.46 MP). Slices,
  deblocking and the colour-conversion pass are threaded and the hot loops use
  SSE2, but the arithmetic decoder itself is serial by construction.
- Performance is uneven across content: ahead of WebP in PSNR and behind it
  in SSIM on the Kodak average, 3–13 % behind WebP on dense foliage (earlier
  measurement), and ahead of both anchors on document scans above ~2.5 bpp
  in archival mode (PSNR; not SSIM, not OCR).
- Archival mode trades SSIM for PSNR and is off by default for that reason.
- The document corpus in the paper is synthetic (rendered pages plus scan
  effects), not real scanner output. A real-scan verification on 6 pages
  (10 December 2026) is reported in the Archival mode section above.
- SIMD is SSE2 only. No AVX2 path, no runtime dispatch.
- No progressive decode, no alpha channel.

---

## License and restrictions

holocomp is distributed as **binaries plus documentation**. The source code is
not published. Full terms in [`LICENSE.txt`](LICENSE.txt).

---

### Support my research 🚀

If you find this project useful for your benchmarks or academic evaluation,
consider supporting my independent research:

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-blue.svg)](https://paypal.me/xdanielex272)
[![Donate with BTC](https://img.shields.io/badge/Donate-Bitcoin-orange.svg)](#)
[![Donate with USDT](https://img.shields.io/badge/Donate-Tether-green.svg)](#)

* **Bitcoin (BTC):** `bc1q4l9v8welwr6mp4g6uc2t7ex0n274malynq6yqj`
* **Tether (USDT - TRC20):** `TA3m7pqk1mTgZtFQHf7KufAqnaqsN95kPh`
