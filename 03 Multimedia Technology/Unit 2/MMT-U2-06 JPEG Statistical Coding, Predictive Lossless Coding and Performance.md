---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 2
syllabus_topics:
  - "JPEG statistical coding"
  - "JPEG predictive lossless coding"
  - "JPEG performance"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# JPEG Statistical Coding, Predictive Lossless Coding and Performance

> [!question] Asked: GU paper T-11682 (2025), Q5(b), 7 marks
> "What is lossless JPEG compression? Explain predictive lossless coding technique and discuss situations where lossless JPEG is preferred."
>
> **For 7 marks write:** sections 2, 5 (lossless JPEG: neighbours, the 8-predictor table, encoder Diagram 3), 6 (worked example) and 7 (when preferred). **For 14 marks** add statistical coding of the lossy mode (3, 4) and JPEG performance (8).

> [!info] Source
> Follows the professor's class notes sections **2.6** (zig-zag, DC by DPCM, AC by RLE + Huffman; lossless mode with prediction from up to three neighbours, 8 prediction equations, Huffman-coded error) and **2.7** (performance: bits per pixel, blocking and ringing). The predictor equations and boundary rules are from **ITU-T T.81, Annex H (Table H.1)**; the (run, size) symbol format, the bits-per-pixel quality scale and the "about 2:1" lossless ratio are from G. K. Wallace, "The JPEG Still Picture Compression Standard" (1991) [outside prof's notes]. The DPCM, run-length, Huffman and predictor numbers were computed in Python on the same 8 × 8 block as [[MMT-U2-05 JPEG - DCT Encoding and Quantization]]. Pipeline overview: [[MMT-U2-04 JPEG - Objectives and Architecture]].

## 1. Introduction
After DCT and quantization, a JPEG block is a short list of small numbers followed by many zeros. **Statistical (entropy) coding** turns that list into the fewest possible bits without losing anything more. JPEG also has a completely separate **lossless mode** for images where no pixel may change, such as X-rays: it skips the DCT and quantization, **predicts** each pixel from its neighbours, and codes only the small prediction errors. How well the whole scheme works is its **performance**, measured in bits per pixel.

## 2. Definitions
> [!note] Definitions
> - **Statistical (entropy) coding:** lossless coding that gives **short codes to frequent symbols and long codes to rare ones**, so the average number of bits per symbol approaches the **entropy** (the minimum possible). JPEG uses **Huffman coding** (or optionally arithmetic coding).
> - **DPCM (Differential Pulse Code Modulation):** coding a value as its **difference from a predicted value**, here the DC of the previous block.
> - **RLE (Run-Length Encoding):** replacing a run of repeated values (here zeros) by a count.
> - **Lossless JPEG (predictive lossless coding):** a JPEG mode that **bypasses DCT and quantization**, predicts each pixel from up to three already-coded neighbours (left, above, upper-left) using **one of 8 prediction equations**, and Huffman-codes the **prediction error**; the decoder rebuilds every pixel exactly. (Prof's notes 2.6)

## 3. Statistical coding in the lossy (DCT) mode
**Step 1, zig-zag scan:** the quantized 8 × 8 block is read from low to high frequency so that trailing zeros group together (U2-05). Worked block: −26, −3, 0, −3, −2, −6, 2, −4, 1, −3, 1, 1, 5, 1, 2, −1, 1, −1, 2, 0, 0, 0, 0, 0, −1, −1, then 38 zeros.

**Step 2, DC coefficients by DPCM:** neighbouring blocks have similar averages, so JPEG codes **DIFF = DCᵢ − DCᵢ₋₁** (the first block uses 0 as its predictor). Each DIFF is sent as a **SIZE category** (number of bits needed for |DIFF|) in a Huffman code, followed by SIZE extra bits for the exact value.
*Worked (computed):* DC values of four consecutive blocks −26, −24, −25, −21 give DIFFs **−26, 2, −1, 4**, with SIZE 5, 2, 1, 3. Small differences need few bits; the raw DC values would need 5 bits each.

**Step 3, AC coefficients by RLE:** each non-zero AC value becomes a symbol **(RUNLENGTH, SIZE)(AMPLITUDE)**: RUNLENGTH = number of zeros before it (0–15), SIZE = bits needed for the value. Special symbols: **EOB (0,0)** = "all remaining coefficients are zero"; **ZRL (15,0)** = a run of 16 zeros.
*Worked (computed) from the block's 63 AC values:* (0,2)(−3), (1,2)(−3), (0,2)(−2), (0,3)(−6), (0,2)(2), (0,3)(−4), (0,1)(1), (0,2)(−3), (0,1)(1), (0,1)(1), (0,3)(5), (0,1)(1), (0,2)(2), (0,1)(−1), (0,1)(1), (0,1)(−1), (0,2)(2), **(5,1)(−1)**, (0,1)(−1), **EOB**. The 63 AC values became **19 pairs + EOB**; the five zeros before the second-last −1 became the run 5, and the final 38 zeros became one EOB.

**Step 4, Huffman coding:** the (RUNLENGTH, SIZE) symbols and DC SIZE categories are replaced by **Huffman codes** from tables stored in the file (DHT segment). Baseline JPEG allows 2 DC and 2 AC tables (luminance and chrominance). The AMPLITUDE bits are appended uncoded.

> [!example] Draw this (Diagram 1: statistical coding of one block)

```mermaid
flowchart TD
  QB["Quantized 8 x 8 block"]:::inp --> ZZ["Zig-zag scan:<br/>DC + 63 AC"]:::pro
  ZZ --> DC["DC: DPCM<br/>DIFF = DC now - DC previous"]:::pro
  DC --> AC["AC: RLE into<br/>run, size, amplitude + EOB"]:::pro
  AC --> HF["Huffman encode symbols<br/>using DHT tables"]:::pro
  HF --> BS["Entropy-coded<br/>bitstream"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
DC and AC values take different routes, DPCM for DC and run-length for AC, and both end in Huffman coding.
To draw it: one column; beside the DC box write "−26, −24, −25, −21 → −26, 2, −1, 4", beside the AC box write "(0,2)(−3) … (5,1)(−1) (0,1)(−1) EOB".

## 4. Huffman coding (with a worked code)
**Algorithm:** list the symbols with their frequencies; repeatedly join the two least frequent into one node whose frequency is their sum; when one tree remains, label left branches 0 and right branches 1; each symbol's code is the path from the root. No code is the prefix of another (**prefix property**), so the bitstream decodes without separators.

*Worked (computed):* the 20 AC symbols of the block occur as (0,1) × 8, (0,2) × 6, (0,3) × 3, (1,2), (5,1) and EOB × 1 each. A Huffman code built for them:

| Symbol | Count | Code | Bits used |
|---|---|---|---|
| (0,1) | 8 | 0 | 8 |
| (0,2) | 6 | 10 | 12 |
| (0,3) | 3 | 110 | 9 |
| EOB | 1 | 1110 | 4 |
| (1,2) | 1 | 11110 | 5 |
| (5,1) | 1 | 11111 | 5 |
| **Total** | 20 | | **43 bits** (2.15 bits/symbol) |

A fixed-length code for 6 symbols would need 3 bits each = 60 bits; the entropy is 2.11 bits/symbol, so Huffman is within 0.04 bits of the limit. (Real JPEG files use the general tables of T.81 Annex K or tables optimised for the whole image, not one block; this example only shows the principle.)

![[mmt-u2-huffman-tree.png|420]]
*Figure: a Huffman tree built from character counts: the most frequent symbols (space 7, 'e' 4, 'a' 4) sit near the root and get short codes, rare ones ('o', 'u', 'x', 'p', 'r', 'l', each 1) sit deepest and get long codes; each internal node shows the total count below it. Credit: Meteficha, Public domain, https://commons.wikimedia.org/wiki/File:Huffman_tree_2.svg.*

**Arithmetic coding** [outside prof's notes]: the optional alternative codes the whole message as one number interval and adapts to the data; it gives somewhat smaller files than Huffman but was rarely used because it was patent-encumbered.

## 5. Predictive lossless coding (lossless JPEG)
**Why a separate mode:** the DCT mode always loses information in quantization. For medical, archival and similar images, JPEG defines a **spatial** (pixel-domain) lossless mode with no DCT and no quantization. (Prof's notes 2.6)

**Neighbours used:** for the current pixel **X**, three already-decoded neighbours are used:

| | |
|---|---|
| **C** (upper-left, Rc) | **B** (above, Rb) |
| **A** (left, Ra) | **X** (current pixel) |

**The 8 prediction equations (ITU-T T.81, Table H.1):**

| Selection value | Prediction Px | Meaning |
|---|---|---|
| 0 | No prediction | Used only in hierarchical mode |
| 1 | A | Left neighbour |
| 2 | B | Above neighbour |
| 3 | C | Upper-left neighbour |
| 4 | A + B − C | Plane through the three neighbours |
| 5 | A + (B − C)/2 | Left, corrected by vertical change |
| 6 | B + (A − C)/2 | Above, corrected by horizontal change |
| 7 | (A + B)/2 | Average of left and above |

Selections 1–3 are **one-dimensional** predictors; 4–7 are **two-dimensional**. The encoder chooses one selection value for the whole scan and writes it in the header. The divisions are integer shifts.

**Coding the error:** the prediction error **e = X − Px** is coded like a DC DIFF: a Huffman-coded SIZE category plus extra bits. **Boundary rules:** the very first pixel is predicted as 2^(P−1) (128 for 8-bit images); the rest of the first row uses predictor 1 (A) and the first column uses predictor 2 (B).

> [!example] Draw this (Diagram 2: lossless JPEG encoder)

```mermaid
flowchart TD
  IMG["Source image<br/>pixels"]:::inp --> NB["Take neighbours<br/>A left, B above, C upper-left"]:::pro
  NB --> PR["Predictor: selection<br/>1 to 7 gives Px"]:::pro
  SEL["Selection value<br/>in header"]:::dec --> PR
  PR --> ER["Error e = X - Px"]:::pro
  ER --> HF["Huffman encode:<br/>SIZE + extra bits"]:::pro
  HF --> OUT["Lossless bitstream"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
No DCT and no quantizer: the only processing is predict, subtract and entropy-code, so the decoder can add the error back and get X exactly.
To draw it: the 2 × 2 neighbour square (C B / A X) at the top, then the column of boxes; draw the decoder as the same column with "X = Px + e" in place of the subtraction.

## 6. Worked example (computed in Python)
**Single pixel:** A = 100, B = 104, C = 98, actual X = 103.

| Selection | Prediction Px | Error e = X − Px |
|---|---|---|
| 1: A | 100 | 3 |
| 2: B | 104 | −1 |
| 3: C | 98 | 5 |
| 4: A + B − C | 106 | −3 |
| 5: A + (B − C)/2 | 103 | **0** |
| 6: B + (A − C)/2 | 105 | −2 |
| 7: (A + B)/2 | 102 | 1 |

Predictor 5 is exact here; all errors are small (between −3 and 5) while the pixel itself is 103, so the errors need far fewer bits than the pixel values.

**A real 3 × 4 patch** (top-left of the block in U2-05: rows 52 55 61 66 / 63 59 55 90 / 62 59 68 113) with predictor 4 gives errors −76 (first pixel, predicted as 128), 3, 6, 5 / 11, −7, −10, 30 / −1, 1, 13, 10. Outside the first pixel, most errors are near zero; the large ones (30, 13) appear where the bright spot begins. The sum of absolute errors is 173, against 733 for the pixels' distances from 128. Small, zero-centred numbers are exactly what Huffman coding compresses well.

```mermaid
flowchart TD
  P["Pixel X = 103<br/>A 100, B 104, C 98"]:::inp --> S5["Selection 5:<br/>100 + 6/2 = 103"]:::pro
  S5 --> E["Error = 0<br/>shortest Huffman code"]:::out
  E --> D["Decoder: 103 + 0<br/>= 103 exactly"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The decoder repeats the same prediction from the same neighbours and adds the error, so nothing is lost.

## 7. When lossless JPEG is preferred
1. **Medical imaging:** X-ray, CT and MRI images, where a lost detail could change a diagnosis and law may forbid lossy storage. *Example:* the DICOM standard supports lossless JPEG; a 512 × 512 CT slice of 16-bit data is 524,288 bytes raw and about 262,144 bytes at 2:1.
2. **Archiving and legal records:** master copies of historical documents, evidence photographs and fingerprints that must remain unaltered.
3. **Remote sensing and scientific images:** satellite and astronomy images where pixel values are measurements used in calculations.
4. **Repeated editing:** a master image that will be edited and re-saved many times; lossy JPEG would add new loss at every save.
5. **High-bit-depth data:** lossless JPEG accepts 2–16 bits per sample, while baseline lossy JPEG takes only 8.
6. **Pre-press and image processing pipelines:** where a later step (measurement, segmentation) needs the exact pixels.

**Not preferred** when storage or bandwidth matters more than exactness: lossless JPEG reaches only about **2:1** on typical colour photos (Wallace), against 10:1–20:1 for lossy JPEG.

```mermaid
flowchart TD
  Q{"Must every pixel<br/>stay exact?"}:::dec -->|"yes"| LL["Lossless JPEG:<br/>about 2:1"]:::out
  Q -->|"no"| Q2{"Is size or speed<br/>more important?"}:::dec
  Q2 -->|"yes"| LY["Lossy JPEG:<br/>10:1 to 20:1"]:::out
  Q2 -->|"no, archive master"| LL
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The choice between the two JPEG families comes down to whether any pixel may change.

## 8. JPEG performance (prof's notes 2.7)
Performance is measured in **bits per pixel (bpp)** of the compressed file; raw colour is 24 bpp, so **compression ratio = 24 / bpp**.

| Bits/pixel | Ratio | 1920 × 1080 file | Quality (Wallace 1991; prof's notes) |
|---|---|---|---|
| 0.25–0.5 | 96:1–48:1 | 64.8–129.6 KB | Moderate to good; acceptable for the web |
| 0.5–0.75 | 48:1–32:1 | 129.6–194.4 KB | Good to very good |
| 0.75–1.5 | 32:1–16:1 | 194.4–388.8 KB | Excellent; ~1.0–1.5 bpp is virtually indistinguishable |
| 1.5–2.0 | 16:1–12:1 | 388.8–518.4 KB | Usually indistinguishable from the original |
| Lossless | about 2:1 | about 3.1 MB | Exact |

(Ratios and sizes computed in Python from 24 bpp and 1920 × 1080 pixels.)

**Strengths:** JPEG excels on **natural photographs** with smooth tonal gradients. (Prof's notes 2.7)

**Artifacts at high compression:**
1. **Blocking artifacts:** each 8 × 8 block is coded on its own; when most AC terms are quantized away, each block becomes a flat tile and the **block boundaries become visible**. *Example:* a blue sky turns into visible squares at quality 10.
2. **Ringing (Gibbs phenomenon):** a sharp edge needs many high-frequency terms; dropping them leaves **ripples beside the edge**. *Example:* faint halos around black text on white in a scanned page saved as JPEG.
3. **Colour bleeding** [outside prof's notes]: chroma subsampling smears colour across sharp colour edges, e.g. a red line on green.
4. **Generation loss:** each re-save quantizes again and adds error.

![[mmt-u2-jpeg-quality-gradient.png|360]]
*Figure: JPEG quality falling from right to left across one photo: the right side is clean, while at the left, low-quality end the 8 × 8 blocks are clearly visible as flat coloured squares (blocking artifacts). Credit: Michael Gäbler (photo), derivative work AzaToth, CC BY 3.0, https://commons.wikimedia.org/wiki/File:Felis_silvestris_silvestris_small_gradual_decrease_of_quality.png.*

![[mmt-u2-gibbs-ringing.png|420]]
*Figure: the Gibbs phenomenon behind ringing: a square wave rebuilt from a limited number of frequencies overshoots and ripples next to every sharp jump; in a JPEG the same ripples appear as halos beside sharp edges. Credit: Johannes Rössel, Public domain, https://commons.wikimedia.org/wiki/File:Gibbs_phenomenon_50.svg.*

```mermaid
flowchart TD
  C["Compression raised:<br/>fewer bits per pixel"]:::inp --> Q["More AC coefficients<br/>quantized to zero"]:::pro
  Q --> B1["Blocking: 8 x 8<br/>edges visible"]:::bad
  B1 --> B2["Ringing: halos at<br/>sharp edges, Gibbs"]:::bad
  B2 --> B3["Colour bleeding from<br/>chroma subsampling"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
All three artifacts come from the same cause: high-frequency information thrown away to save bits.

## 9. Lossy vs lossless JPEG

| Basis | Lossy (DCT-based) JPEG | Lossless (predictive) JPEG |
|---|---|---|
| Core step | FDCT + quantization | Prediction from A, B, C |
| Information lost | Yes, in quantization | None: exact reconstruction |
| Entropy coding of | DC DIFFs and (run, size) AC symbols | Prediction errors |
| Typical ratio | 10:1–20:1 (up to 96:1 at web quality) | About 2:1 |
| Sample precision | 8 bits (baseline), 12 extended | 2–16 bits |
| Artifacts | Blocking, ringing | None |
| Used for | Photos, web, cameras | Medical, archival, scientific images |

## 10. Conclusion
JPEG's statistical coding is lossless: the zig-zag sequence is split into DC values coded by DPCM (−26, −24, −25, −21 → −26, 2, −1, 4) and AC values coded as (run, size)(amplitude) pairs ending in EOB, and Huffman codes then give frequent symbols the shortest codes (43 bits instead of 60 for the worked block). Lossless JPEG skips the DCT and quantizer, predicts each pixel from A, B and C with one of 8 equations, and codes only the error, reaching about 2:1 with exact output; it is preferred for medical, archival, scientific and repeatedly edited images. Lossy JPEG performs best on photographs at about 1–1.5 bpp; pushed below 0.5 bpp it shows blocking and ringing.

> [!tip] Remember
> - DC: DPCM of DIFF; AC: (RUN, SIZE)(AMPLITUDE), EOB = (0,0), ZRL = (15,0); then Huffman.
> - Predictors: 1 A, 2 B, 3 C, 4 A+B−C, 5 A+(B−C)/2, 6 B+(A−C)/2, 7 (A+B)/2; 0 = none.
> - Lossless ≈ 2:1; lossy 10–20:1; ~1–1.5 bpp indistinguishable.
> - Artifacts: blocking, ringing (Gibbs), colour bleeding.
