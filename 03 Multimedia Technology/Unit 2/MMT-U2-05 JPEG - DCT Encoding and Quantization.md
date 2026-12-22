---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 2
syllabus_topics:
  - "JPEG-DCT encoding and quantization"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# JPEG - DCT Encoding and Quantization

> [!question] Likely question [predicted, not from a paper]
> "Explain DCT encoding and quantization in JPEG. Why is quantization called the lossy step? Illustrate with an 8 × 8 block, the quantization table and the zig-zag scan." (14)
>
> **For 7 marks write:** sections 2, 3 (FDCT with its formula and Diagram 1), 5 (quantization formula and table) and the row-0 calculation in section 6. **For 14 marks** add the DC/AC meaning with the basis figure (4), the full worked block with zig-zag order (6, 7), dequantization and error (8) and the quality setting (9).

> [!info] Source
> Follows the professor's class notes section **2.5** (level shift, 2D FDCT, DC and AC coefficients, F_Q(u, v) = round(F(u, v) / Q(u, v)), larger divisors for high frequencies). The DCT formula, the standard luminance quantization table (Annex K of **ITU-T T.81**), the zig-zag order and the quality-scaling rule (Independent JPEG Group software) are [outside prof's notes]; the 8 × 8 sample block is the widely used example of the JPEG article on Wikipedia, and every number below was computed in Python from it. Pipeline overview: [[MMT-U2-04 JPEG - Objectives and Architecture]]; what happens to the zig-zag sequence next: [[MMT-U2-06 JPEG Statistical Coding, Predictive Lossless Coding and Performance]].

## 1. Introduction
Neighbouring pixels in a photograph usually have similar values, and the eye is poor at seeing fine, rapid changes of brightness. JPEG exploits both facts in two steps. The **Discrete Cosine Transform (DCT)** re-expresses each 8 × 8 block as a sum of patterns from smooth to fine, packing most of the block's energy into a few numbers. **Quantization** then divides those numbers by a table and rounds them, throwing away the fine detail the eye would not miss. These two steps produce almost all of JPEG's compression.

## 2. Definitions
> [!note] Definitions
> - **DCT encoding:** level-shifting the pixel values of each 8 × 8 block from [0, 255] to [−128, 127] and transforming the block with the 2D **Forward DCT (FDCT)** into an 8 × 8 matrix of **frequency coefficients**. (Prof's notes 2.5)
> - **DC coefficient:** the top-left coefficient F(0, 0), proportional to the **average intensity** of the block.
> - **AC coefficients:** the other 63, representing **increasing spatial frequencies** (finer horizontal, vertical and diagonal detail) towards the bottom-right.
> - **Quantization:** dividing each coefficient F(u, v) by the matching entry Q(u, v) of an 8 × 8 **quantization table** and rounding: **F_Q(u, v) = round(F(u, v) / Q(u, v))**. It is the **lossy** step. (Prof's notes 2.5)

**Spatial frequency** means how quickly brightness changes across the block: a smooth sky is low frequency; the stripes of a shirt or the edge of a letter are high frequency.

## 3. The Forward DCT
**Formula (ITU-T T.81):**

**F(u, v) = ¼ C(u) C(v) Σₓ₌₀⁷ Σᵧ₌₀⁷ f(x, y) cos[(2x + 1)uπ / 16] cos[(2y + 1)vπ / 16]**

where
- **f(x, y)** = level-shifted sample at row x, column y of the block (pixel − 128);
- **F(u, v)** = coefficient at vertical frequency u and horizontal frequency v (0–7 each);
- **C(k) = 1/√2 for k = 0, and 1 otherwise** (a normalising factor);
- the cosine terms are the **basis patterns**: the block is described as a weighted sum of 64 such patterns, and F(u, v) is the weight of pattern (u, v).

**Inverse DCT (decoder):** f(x, y) = ¼ Σᵤ Σᵥ C(u) C(v) F(u, v) cos[(2x + 1)uπ / 16] cos[(2y + 1)vπ / 16].

**Properties:**
1. **Lossless by itself:** the IDCT gives back the block exactly (apart from tiny rounding); no data is lost in the DCT.
2. **Energy compaction:** for smooth image blocks, a few low-frequency coefficients are large and most high-frequency ones are near zero.
3. **Decorrelation:** the 64 coefficients are much less related to each other than the 64 pixels, so they code more efficiently.
4. **Fast algorithms** exist (like the FFT), so the DCT is cheap in hardware.

> [!example] Draw this (Diagram 1: DCT encoding of one block)

```mermaid
flowchart TD
  B["8 x 8 block of<br/>pixels 0 to 255"]:::inp --> LS["Level shift:<br/>subtract 128"]:::pro
  LS --> F["2D FDCT on the block"]:::pro
  F --> C["8 x 8 coefficients"]:::pro
  C --> DC["DC = F 0,0:<br/>block average"]:::out
  DC --> AC["63 AC: detail, rising<br/>frequency to bottom-right"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Pixels go in, frequencies come out: one DC value for the average and 63 AC values for the detail.
To draw it: an 8 × 8 grid of pixel numbers, an arrow labelled "−128, FDCT", and an 8 × 8 grid with the top-left cell shaded "DC" and an arrow across the rest labelled "AC: low → high frequency".

![[mmt-u2-dct-8x8-basis.png|360]]
*Figure: the 64 DCT basis patterns of an 8 × 8 block: the top-left pattern is flat (the DC term), frequencies increase to the right (horizontal detail) and downwards (vertical detail), and the bottom-right is a fine checkerboard. Each coefficient says how much of its pattern is in the block. Credit: Devcore, Public domain, https://commons.wikimedia.org/wiki/File:DCT-8x8.png.*

## 4. Why low and high frequencies are treated differently
- **Low frequencies** (top-left) carry the overall shape and shading. Errors there are easily visible, so they are kept precisely.
- **High frequencies** (bottom-right) carry fine texture and noise. The human visual system is much less sensitive to them, so they can be coarsely approximated or dropped. (Prof's notes 2.5)
- *Example:* in a portrait, the face's shading is low frequency (keep), the grain of the skin is high frequency (can lose).

## 5. Quantization
**Formula:** F_Q(u, v) = round( F(u, v) / Q(u, v) ), where Q(u, v) is the step size for that frequency.
- **Large Q(u, v)** → coarse steps → small numbers, mostly zero. **Small Q(u, v)** → fine steps → precise values.
- Q rises towards the bottom-right, so most high-frequency AC coefficients become **0**. (Prof's notes 2.5)
- **Lossy:** rounding discards the fraction, and it cannot be recovered. *Example:* 27.24 / 16 = 1.70 → 2; the decoder gets 2 × 16 = 32, not 27.24.
- Separate tables are used for **luminance** (Y) and **chrominance** (Cb, Cr); the chrominance table is coarser because the eye is less sensitive to colour detail.

**Standard luminance quantization table** (ITU-T T.81, Annex K) [outside prof's notes]:

| Q | v=0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| u=0 | 16 | 11 | 10 | 16 | 24 | 40 | 51 | 61 |
| u=1 | 12 | 12 | 14 | 19 | 26 | 58 | 60 | 55 |
| u=2 | 14 | 13 | 16 | 24 | 40 | 57 | 69 | 56 |
| u=3 | 14 | 17 | 22 | 29 | 51 | 87 | 80 | 62 |
| u=4 | 18 | 22 | 37 | 56 | 68 | 109 | 103 | 77 |
| u=5 | 24 | 35 | 55 | 64 | 81 | 104 | 113 | 92 |
| u=6 | 49 | 64 | 78 | 87 | 103 | 121 | 120 | 101 |
| u=7 | 72 | 92 | 95 | 98 | 112 | 100 | 103 | 99 |

## 6. Worked example: one 8 × 8 block (computed in Python)
**Input block f (pixel values):**

| row \ col | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| 0 | 52 | 55 | 61 | 66 | 70 | 61 | 64 | 73 |
| 1 | 63 | 59 | 55 | 90 | 109 | 85 | 69 | 72 |
| 2 | 62 | 59 | 68 | 113 | 144 | 104 | 66 | 73 |
| 3 | 63 | 58 | 71 | 122 | 154 | 106 | 70 | 69 |
| 4 | 67 | 61 | 68 | 104 | 126 | 88 | 68 | 70 |
| 5 | 79 | 65 | 60 | 70 | 77 | 68 | 58 | 75 |
| 6 | 85 | 71 | 64 | 59 | 55 | 61 | 65 | 83 |
| 7 | 87 | 79 | 69 | 68 | 65 | 76 | 78 | 94 |

![[mmt-u2-jpeg-8x8-block.png|300]]
*Figure: the same 8 × 8 block shown as grey levels: a dark background with a bright spot slightly above the centre (the values 144 and 154). Credit: en:User:Cburnett, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:JPEG_example_subimage.svg.*

**Step 1, level shift:** subtract 128. Row 0 becomes −76, −73, −67, −62, −58, −67, −64, −55. The block mean is 76.08, so the shifted mean is −51.92.

**Step 2, FDCT.** The DC term needs no cosines (they are all 1): F(0, 0) = ¼ × ½ × Σ f = 8 × mean = 8 × (−51.92) = **−415.37**. All 64 coefficients:

| F | v=0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| u=0 | -415.37 | -30.19 | -61.2 | 27.24 | 56.12 | -20.1 | -2.39 | 0.46 |
| u=1 | 4.47 | -21.86 | -60.76 | 10.25 | 13.15 | -7.09 | -8.54 | 4.88 |
| u=2 | -46.83 | 7.37 | 77.13 | -24.56 | -28.91 | 9.93 | 5.42 | -5.65 |
| u=3 | -48.53 | 12.07 | 34.1 | -14.76 | -10.24 | 6.3 | 1.83 | 1.95 |
| u=4 | 12.12 | -6.55 | -13.2 | -3.95 | -1.87 | 1.75 | -2.79 | 3.14 |
| u=5 | -7.73 | 2.91 | 2.38 | -5.94 | -2.38 | 0.94 | 4.3 | 1.85 |
| u=6 | -1.03 | 0.18 | 0.42 | -2.42 | -0.88 | -3.02 | 4.12 | -0.66 |
| u=7 | -0.17 | 0.14 | -1.07 | -4.19 | -1.17 | -0.1 | 0.5 | 1.68 |

The large values sit in the top-left corner; in rows 5–7 no value is larger than 8 in size: **energy compaction**.

**Step 3, quantization of row u = 0** (the "few DCT coefficients with a table row" calculation):

| v | 0 (DC) | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| F(0, v) | −415.37 | −30.19 | −61.20 | 27.24 | 56.12 | −20.10 | −2.39 | 0.46 |
| Q(0, v) | 16 | 11 | 10 | 16 | 24 | 40 | 51 | 61 |
| F / Q | −25.96 | −2.74 | −6.12 | 1.70 | 2.34 | −0.50 | −0.05 | 0.01 |
| **F_Q(0, v)** | **−26** | **−3** | **−6** | **2** | **2** | **−1** | **0** | **0** |

> [!example] Draw this (Diagram 2: quantizing three coefficients)

```mermaid
flowchart TD
  D["F 0,0 = -415.37<br/>Q = 16"]:::inp --> D1["-415.37 / 16 = -25.96<br/>round to -26"]:::pro
  D1 --> A["F 0,3 = 27.24<br/>Q = 16"]:::inp
  A --> A1["27.24 / 16 = 1.70<br/>round to 2"]:::pro
  A1 --> H["F 0,7 = 0.46<br/>Q = 61"]:::inp
  H --> H1["0.46 / 61 = 0.008<br/>round to 0: dropped"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The same rule gives a precise DC value, a small AC value and a high-frequency coefficient wiped to zero by its large divisor.
To draw it: write the three divisions one under another with the table entry circled in each.

**All 64 quantized coefficients F_Q:**

| F_Q | v=0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| u=0 | -26 | -3 | -6 | 2 | 2 | -1 | 0 | 0 |
| u=1 | 0 | -2 | -4 | 1 | 1 | 0 | 0 | 0 |
| u=2 | -3 | 1 | 5 | -1 | -1 | 0 | 0 | 0 |
| u=3 | -3 | 1 | 2 | -1 | 0 | 0 | 0 | 0 |
| u=4 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| u=5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| u=6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| u=7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Only **20 of the 64** values are non-zero, and all of them lie in the first 5 rows and first 6 columns (the low frequencies).

## 7. Zig-zag ordering
The quantized block is read in a **zig-zag** path from the DC term to the highest frequency: (0,0) → (0,1) → (1,0) → (2,0) → (1,1) → (0,2) → (0,3) → (1,2) → (2,1) → (3,0) → … This orders coefficients from low to high frequency, so the zeros collect in one long run at the end, which run-length coding then stores in a single symbol.

**Zig-zag sequence of the worked block (computed):**
−26, −3, 0, −3, −2, −6, 2, −4, 1, −3, 1, 1, 5, 1, 2, −1, 1, −1, 2, 0, 0, 0, 0, 0, −1, −1, then **38 zeros**. The last non-zero value is at position 25 (counting from 0); everything after it becomes the single **EOB** (end-of-block) code.

![[mmt-u2-jpeg-zigzag.png|340]]
*Figure: the zig-zag scan of an 8 × 8 block: it starts at the top-left DC cell, moves right, then sweeps diagonally back and forth and ends at the bottom-right cell, visiting low frequencies before high ones. Credit: Alex Khristov, Public domain, https://commons.wikimedia.org/wiki/File:JPEG_ZigZag.svg.*

```mermaid
flowchart TD
  Q["Quantized 8 x 8:<br/>20 non-zero, 44 zero"]:::inp --> ZZ["Zig-zag read:<br/>low to high frequency"]:::pro
  ZZ --> S1["-26, -3, 0, -3, -2, -6, 2, -4,<br/>... -1, -1"]:::pro
  S1 --> S2["then 38 zeros"]:::pro
  S2 --> EOB["One EOB code<br/>replaces all 38"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Zig-zag ordering turns the scattered zeros of the matrix into one run at the end of the sequence.

## 8. Dequantization and the error introduced
The decoder multiplies back: F′(u, v) = F_Q(u, v) × Q(u, v). *Examples (computed):* DC −26 × 16 = −416 (original −415.37); F(0, 1): −3 × 11 = −33 (original −30.19); F(0, 2): −6 × 10 = −60 (original −61.20). Applying the IDCT and adding 128 gives a block whose pixels differ from the original by **4.88 on average and 15 at most** (out of 255): the bright spot and dark background are kept, fine texture is smoothed. Row 0 was 52, 55, 61, 66, 70, 61, 64, 73 and comes back as 62, 65, 57, 60, 72, 63, 60, 82.

```mermaid
flowchart TD
  FQ["F_Q from file"]:::inp --> DQ["Dequantize:<br/>F' = F_Q x Q"]:::pro
  DQ --> ID["IDCT + 128"]:::pro
  ID --> R["Reconstructed block:<br/>mean error 4.88"]:::out
  R --> L["Rounding loss can<br/>never be recovered"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The decoder can undo the division but not the rounding; that is where JPEG's loss lives.

## 9. Quality setting and the quantization table [outside prof's notes]
Image editors expose a **quality factor** q (1–100) that scales the standard table. In the widely used IJG software: scale = 5000/q for q < 50 and 200 − 2q for q ≥ 50; each entry becomes floor((Q × scale + 50) / 100) (minimum 1). *Computed for row 0:*

| Quality | Q row 0 | F_Q row 0 of the worked block |
|---|---|---|
| 25 (low) | 32, 22, 20, 32, 48, 80, 102, 122 | −13, −1, −3, 1, 1, 0, 0, 0 |
| 50 (standard) | 16, 11, 10, 16, 24, 40, 51, 61 | −26, −3, −6, 2, 2, −1, 0, 0 |
| 75 (high) | 8, 6, 5, 8, 12, 20, 26, 31 | −52, −5, −12, 3, 5, −1, 0, 0 |

Lower quality → larger divisors → smaller numbers and more zeros → smaller file and more error.

## 10. Characteristics, advantages and limitations

| Advantages | Limitations |
|---|---|
| DCT compacts energy into a few coefficients for smooth images | Works on fixed 8 × 8 blocks, so block edges can show (blocking) at low quality |
| Quantization tables match human vision: detail lost where the eye does not see it | Rounding loss is permanent; repeated saving adds more loss |
| One quality factor controls the size–quality trade-off | Sharp edges (text, line art) produce many high-frequency coefficients: ringing appears when they are quantized |
| Fast DCT algorithms and simple division suit hardware | Same table for the whole image, even where some areas need more detail |

## 11. Applications
- **JPEG photos** in cameras, phones and on the web.
- **MPEG-1/2 and H.261/H.263 video:** I-frames and motion-compensated residuals use the same 8 × 8 DCT and quantization.
- **Motion JPEG** in webcams and video editing.
- **Image search and forensics:** DCT coefficients are used to detect re-compressed or edited JPEGs.

## 12. Conclusion
DCT encoding level-shifts each 8 × 8 block and transforms it into one DC and 63 AC coefficients; it loses nothing but compacts the energy into the low frequencies, so in the worked block the DC is −415.37 and values below row 4 are near zero. Quantization divides by a table whose entries grow with frequency and rounds, which is the lossy step: row 0 became −26, −3, −6, 2, 2, −1, 0, 0, and only 20 of 64 values survived. The zig-zag scan then lines up the coefficients from low to high frequency, ending in 38 zeros that one EOB code replaces.

> [!tip] Remember
> - FDCT: F(u, v) = ¼ C(u)C(v) ΣΣ f(x, y) cos[(2x+1)uπ/16] cos[(2y+1)vπ/16]; C(0) = 1/√2.
> - DC = 8 × mean of shifted block; 63 AC = detail.
> - F_Q = round(F / Q); dequantize F′ = F_Q × Q; loss = rounding.
> - Zig-zag: (0,0) → (0,1) → (1,0) → (2,0) → (1,1) → …; trailing zeros → EOB.
