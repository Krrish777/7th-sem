---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 3
syllabus_topics:
  - "digital video and image compression"
  - "MPEG motion video compression standard"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Digital Video and MPEG Motion Video Compression

> [!question] Asked: GU paper T-11682 (2025), Q7(a), 7 marks
> "Explain digital video compression techniques. Discuss spatial and temporal compression with examples."
>
> **For 7 marks write:** sections 2, 4 (why compress, with the computed numbers), 5 (spatial compression) and 6 (temporal compression with Diagram 3). **For 14 marks** add the MPEG frame types and GOP (7), the MPEG encoder (8), the MPEG family table (9), the comparison table (10) and applications (11).

> [!question] Also asked: GU paper T-11682 (2025), Q1(f), 2 marks
> "Name any two video compression techniques."
> **2-mark answer:** from sections 5 and 6: **spatial (intra-frame) compression** with the DCT, as in MPEG I-frames, and **temporal (inter-frame) compression** with motion compensation, as in MPEG P- and B-frames (or name two standards: MPEG-2 and H.264).

> [!info] Source
> Follows the professor's class notes section 3.10 (1080p30 needs about 1.49 Gbit/s; spatial and temporal redundancy; I-, P- and B-frames in a GOP; 16 × 16 macroblocks, motion vectors and residuals; MPEG-1, MPEG-2, MPEG-4/H.264, H.265). Video basics (frame rate, resolution, YCbCr 4:2:0), the DCT steps, the encoder loop, the GOP order, the motion-vector example and all numbers are [outside prof's notes], from Koegel Buford, *Multimedia Systems* (video compression chapter), ISO/IEC 11172-2 (MPEG-1 video), ISO/IEC 13818-2 (MPEG-2 video) and ITU-T T.81 (JPEG). Numbers computed in Python.

## 1. Introduction
Video is a sequence of still images (**frames**) shown fast enough that the eye sees continuous motion. In digital form every frame is a grid of pixels, and the data adds up very quickly: one minute of uncompressed Full HD video fills about 11.2 GB. Storage, broadcasting and streaming are possible only because video is **compressed** about 100 to 300 times. MPEG standards do this by removing two kinds of repetition: detail repeated **within** a frame (spatial) and content repeated **between** frames (temporal).

## 2. Definitions
> [!note] Definitions
> - **Digital video:** a time sequence of digital images (frames), each a 2-D array of pixels, displayed at a fixed **frame rate** (frames per second, fps), usually with synchronised digital audio.
> - **Video compression:** reducing the number of bits needed to represent digital video by removing **spatial redundancy** (similar neighbouring pixels within a frame) and **temporal redundancy** (similar content in successive frames), plus perceptual irrelevancy and coding redundancy.
> - **MPEG motion video compression standard:** the ISO/IEC family of standards (MPEG-1, MPEG-2, MPEG-4) that compress video using DCT-based intra-frame coding and motion-compensated inter-frame prediction with I-, P- and B-frames.

## 3. Digital video basics
- **Resolution:** pixels per frame. *Example:* 1920 × 1080 (Full HD), 720 × 576 (PAL DVD), 352 × 240 (SIF, used by Video CD).
- **Frame rate:** 25 fps (PAL, India), 30 fps (NTSC), 24 fps (film).
- **Colour space YCbCr:** **Y** = brightness (luma), **Cb, Cr** = colour difference (chroma). The eye sees brightness detail much better than colour detail.
- **Chroma subsampling:** colour is stored at lower resolution. **4:4:4** = full colour; **4:2:2** = half horizontal colour; **4:2:0** = a quarter of the colour samples (half in each direction), giving 12 bits per pixel instead of 24. MPEG-1/2 and H.264 consumer video use 4:2:0.
- **Interlaced vs progressive:** interlaced sends odd lines then even lines (two fields per frame, used in analog TV); progressive sends whole frames.

![[mmt-u3-chroma-subsampling.png|420]]
*Figure: chroma subsampling: brightness (Y) is kept for every pixel, while colour (U+V) is shared by 2 pixels in 4:2:2, by 4 pixels (2 × 2) in 4:2:0 and by 4 pixels in a row in 4:1:1. Credit: Stevo-88, Public domain, https://commons.wikimedia.org/wiki/File:Common_chroma_subsampling_ratios.svg.*

## 4. Why video must be compressed (computed)
**Bit rate = width × height × bits per pixel × frame rate.**
- **1080p, 30 fps, 24-bit RGB:** 1920 × 1080 × 24 × 30 = **1,492,992,000 bit/s ≈ 1.49 Gbit/s**; one minute = **11.2 GB**.
- With **4:2:0** (12 bits per pixel): **746.5 Mbit/s**; subsampling alone halves the data.
- **DVD (MPEG-2) at about 5 Mbit/s:** 1.49 Gbit/s / 5 Mbit/s ≈ **299:1** compared with raw RGB (DVD itself is 720 × 576, so this shows the scale needed for HD). **Blu-ray/streaming H.264 at about 8 Mbit/s:** ≈ **187:1**.
- **Video CD (MPEG-1):** SIF 352 × 240 × 12 bits × 30 fps = **30.4 Mbit/s** raw, coded at 1.15 Mbit/s → about **26:1**.

```mermaid
flowchart TD
  RAW["Raw 1080p30 RGB:<br/>1.49 Gbit/s"]:::bad --> SUB["4:2:0 chroma subsampling:<br/>746.5 Mbit/s"]:::pro
  SUB --> SP["Spatial compression:<br/>DCT + quantization"]:::pro
  SP --> TM["Temporal compression:<br/>motion compensation"]:::pro
  TM --> OUT["Compressed stream:<br/>5–8 Mbit/s"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Each stage removes one kind of redundancy; together they bring 1.49 Gbit/s down to a few Mbit/s.

## 5. Spatial (intra-frame) compression
Spatial compression treats each frame like a still image and uses JPEG-style coding. Neighbouring pixels in a frame are usually similar (a blue sky, a wall), so the frame can be described with far fewer numbers.
1. **Block splitting:** the frame is divided into **8 × 8 blocks** of pixels (grouped into 16 × 16 **macroblocks**: four Y blocks plus one Cb and one Cr block in 4:2:0).
2. **DCT (Discrete Cosine Transform):** converts each 8 × 8 block of pixels into 64 frequency coefficients. The top-left **DC coefficient** is the block's average brightness; the others (**AC**) are finer and finer detail. For smooth areas most energy lands in a few low-frequency coefficients.
3. **Quantization:** each coefficient is divided by a step from a **quantization matrix** and rounded. High-frequency coefficients get large steps and mostly become zero. This is the **lossy** step and the main control of quality vs size.
4. **Zig-zag scan:** reads the 64 values from low to high frequency, so the zeros collect at the end.
5. **Run-length and Huffman (variable-length) coding:** codes runs of zeros and common values with short codes. *Example:* a block that becomes "DC = 52, three small AC values, then 60 zeros" is sent as a handful of codes ending in an end-of-block code.

*Example of spatial compression:* a news-reader frame with a plain blue background: each background block becomes one DC value and an end-of-block code, so most of the frame costs almost nothing; only the face and text carry detail.

> [!example] Draw this (Diagram 1: spatial compression of one block)

```mermaid
flowchart TD
  BLK["8 × 8 pixel block<br/>from the frame"]:::inp --> DCT["DCT: 64 frequency<br/>coefficients"]:::pro
  DCT --> QN["Quantize: divide by matrix,<br/>small high-freq → 0"]:::pro
  QN --> ZZ["Zig-zag scan:<br/>low to high frequency"]:::pro
  ZZ --> VLC["Run-length + Huffman<br/>codes"]:::pro
  VLC --> BITS["Compressed block:<br/>a few bytes"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The JPEG-style chain used for every I-frame and for the residual of P- and B-frames.
To draw it: an 8 × 8 grid, an arrow "DCT" to a grid with large numbers top-left, an arrow "Q" to a grid of mostly zeros, then a zig-zag path drawn through it.

![[mmt-u3-dct-basis-8x8.png|420]]
*Figure: the 64 DCT basis patterns of an 8 × 8 block: top-left is flat (the DC average); patterns get finer to the right and downwards. Every block is coded as a weighted sum of these, and quantization drops most fine (bottom-right) weights. Credit: FelixH (assumed), Public domain, https://commons.wikimedia.org/wiki/File:Dctjpeg.png.*

## 6. Temporal (inter-frame) compression
Successive frames are very similar: at 30 fps only a small part of the scene moves in 33 ms. Temporal compression sends only what **changed**.
- **Frame differencing (simplest):** send frame 2 − frame 1. Works for a static camera but fails when the camera pans, because everything shifts.
- **Motion estimation:** the current frame is split into 16 × 16 **macroblocks**. For each macroblock, the encoder searches a window in the **reference frame** for the best-matching block, usually by the smallest **sum of absolute differences (SAD)** = Σ |current pixel − reference pixel|.
- **Motion vector (MV):** the displacement (dx, dy) from the macroblock's position to its best match. *Example:* a macroblock at (64, 32) whose best match in the previous frame is at (60, 30) has **MV = (−4, −2)**: "this block is the block 4 pixels left and 2 up in the previous frame".
- **Motion compensation:** the decoder copies the referenced block using the MV to build a **prediction**; the encoder sends the **residual** = actual − prediction, coded with DCT + quantization like section 5. A good match gives a residual near zero, costing only the MV and a few bits.
- *Example of temporal compression:* a car drives across a still street scene. The street macroblocks are coded as "skip" (copy from previous frame), the car's macroblocks are sent as one motion vector each plus a small residual, so the frame costs a small fraction of an I-frame.

> [!example] Draw this (Diagram 2: motion estimation and compensation)

```mermaid
flowchart TD
  CUR["Current frame:<br/>macroblock at 64, 32"]:::inp --> ME["Motion estimation:<br/>search reference, min SAD"]:::pro
  REF["Reference frame:<br/>best match at 60, 30"]:::inp --> ME
  ME --> MV["Motion vector<br/>= −4, −2"]:::out
  MV --> MC["Motion compensation:<br/>prediction = shifted block"]:::pro
  MC --> RES["Residual = current − prediction<br/>→ DCT, quantize, code"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Only the motion vector and the small residual are sent; the decoder rebuilds the block by copying and correcting.
To draw it: two frames side by side as rectangles, a shaded square in each, and an arrow labelled MV between the squares.

![[mmt-u3-motion-comp-original.jpg|420]]
*Figure: a frame from an animated film used to show motion compensation; compare with the next figure. Credit: Blender Foundation / Netherlands Media Art Institute, CC BY 2.5, https://commons.wikimedia.org/wiki/File:Motion_compensation_example-original.jpg.*

![[mmt-u3-motion-comp-difference.jpg|420]]
*Figure: the residual after motion compensation for the frame above: almost everything is black (near zero), only edges of moving parts remain, so very few bits are needed. Credit: Blender Foundation / Netherlands Media Art Institute, CC BY 2.5, https://commons.wikimedia.org/wiki/File:Motion_compensation_example-compensated_difference.jpg.*

## 7. MPEG frame types and the Group of Pictures (GOP)
- **I-frame (intra-coded):** coded only with spatial compression, no reference to other frames. Largest, but a **random access point** where playback, seeking and error recovery can start.
- **P-frame (predicted):** motion-compensated from the previous I- or P-frame (forward prediction). About a third to half the size of an I-frame.
- **B-frame (bidirectional):** predicted from the previous **and** the next I/P frame, or their average. Smallest, because it can use whichever reference matches better (an object uncovered later is found in the future frame). B-frames are not used as references in MPEG-1/2, so their errors do not spread.
- **GOP:** the repeating pattern from one I-frame to the next. *Example:* N = 12, M = 3 gives **I B B P B B P B B P B B** (display order). Because B-frames need the future P, the **transmission (decoding) order** is I P B B P B B …: the decoder receives the P-frame before the B-frames shown before it.

> [!example] Draw this (Diagram 3: GOP with prediction)

```mermaid
flowchart TD
  I1["I-frame 1:<br/>self-contained"]:::inp --> P4["P-frame 4:<br/>predicted from I1"]:::pro
  P4 --> P7["P-frame 7:<br/>predicted from P4"]:::pro
  I1 -.-> B23["B-frames 2, 3:<br/>from I1 and P4"]:::out
  P4 -.-> B23
  P4 -.-> B56["B-frames 5, 6:<br/>from P4 and P7"]:::out
  P7 -.-> B56
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Solid arrows are forward prediction chains (I → P → P); dotted arrows show each B-frame using a past and a future reference.
To draw it: a row of 7 boxes labelled I B B P B B P with curved arrows from I to P, P to P, and two arrows into each B (one from each side).

![[mmt-u3-i-p-b-frames.png|420]]
*Figure: I, P and B frames: the I-frame holds the whole picture; the P-frame stores only the moved dots predicted from the I-frame; the B-frame takes parts from both the previous frame and the next I-frame. Credit: Petteri Aimonen, Public domain, https://commons.wikimedia.org/wiki/File:I_P_and_B_frames.svg.*

## 8. MPEG video encoder
1. Convert to YCbCr 4:2:0 and split into macroblocks.
2. Decide the frame type (I, P or B) from the GOP pattern.
3. For P/B: motion estimation → motion vectors → prediction → residual.
4. DCT → quantization (step set by **rate control** to hit the target bit rate) → zig-zag → variable-length coding.
5. **Local decoder loop:** inverse quantization and inverse DCT rebuild the frame exactly as the decoder will, and it is stored as the next reference, so encoder and decoder never drift apart.
6. Multiplex with audio into an MPEG stream with time stamps.

```mermaid
flowchart TD
  IN["Video frames:<br/>YCbCr 4:2:0 macroblocks"]:::inp --> TY{"I-frame or<br/>P/B-frame?"}:::dec
  TY -->|"I"| DQ["DCT → quantize →<br/>VLC"]:::pro
  TY -->|"P or B"| MEC["Motion estimation +<br/>compensation → residual"]:::pro
  MEC --> DQ
  DQ --> BS["MPEG bit stream"]:::out
  DQ --> LD["Local decoder: inverse Q,<br/>inverse DCT → reference store"]:::pro
  LD --> MEC
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The loop through the local decoder keeps the encoder's reference frames identical to the decoder's.

## 9. The MPEG family

| Standard | Year | Typical resolution and rate | Key features | Use |
|---|---|---|---|---|
| MPEG-1 (11172) | 1993 | 352 × 240, about 1.5 Mbit/s total | I, P, B frames; progressive only | Video CD, early web video |
| MPEG-2 (13818) | 1995 | 720 × 576 SD to 1920 × 1080 HD, 4–20 Mbit/s | Interlaced video, profiles and levels, transport stream | DVD, digital TV (DVB, DTH) |
| MPEG-4 Part 2 / H.264 (Part 10, AVC) | 1999 / 2003 | Mobile to HD, about 50 % of MPEG-2 rate | Object-based coding (Part 2); variable block sizes, 4 × 4 integer transform, CABAC (AVC) | Blu-ray, YouTube, video calls |
| H.265 / HEVC | 2013 | 4K and 8K, about 50 % of H.264 rate | Coding tree units up to 64 × 64, better prediction | 4K streaming, UHD broadcast |

## 10. Spatial vs temporal compression

| Basis | Spatial (intra-frame) | Temporal (inter-frame) |
|---|---|---|
| Redundancy removed | Similar pixels within one frame | Similar content in successive frames |
| Main tools | DCT, quantization, zig-zag, Huffman | Motion estimation, motion vectors, residual coding |
| MPEG frames | I-frames (and the residual coding of P/B) | P- and B-frames |
| Compression gain | About 10–20:1 | Much higher; P/B frames are a fraction of I size |
| Error effect | Error stays in its frame | Error spreads until the next I-frame |
| Example | Plain sky in one frame becomes a few DC values | Moving car sent as motion vectors over a still street |

## 11. Characteristics, advantages and limitations
- **Asymmetric:** encoding (motion search) is far harder than decoding; one studio encodes, millions of cheap devices decode.
- **Lossy and adjustable:** the quantizer step trades quality for bit rate.
- **Random access** only at I-frames; a long GOP saves bits but slows seeking.

| Advantages | Limitations |
|---|---|
| 100–300:1 compression makes HD streaming and DVDs possible | Lossy: blocking and ringing artefacts at low bit rates |
| Standard decoders in every TV, phone and browser | Motion search needs heavy computation to encode |
| B-frames and motion vectors exploit motion very efficiently | Errors propagate through P/B frames until the next I-frame |
| Rate control fits any channel from 1.5 to 20+ Mbit/s | Editing needs care: cuts must respect the GOP |

## 12. Applications
DVD and Blu-ray discs (MPEG-2, H.264); satellite and cable TV, DTH services (MPEG-2/H.264 in transport streams); internet streaming such as YouTube and Netflix (H.264, HEVC); video conferencing (H.264); CCTV recorders (H.264/H.265); Video CD (MPEG-1).

## 13. Conclusion
Raw digital video is huge: 1080p at 30 fps needs 1.49 Gbit/s. MPEG compression first reduces colour data with 4:2:0 subsampling, then removes **spatial redundancy** with DCT, quantization and entropy coding inside each frame (I-frames), and **temporal redundancy** with motion estimation and compensation between frames (P- and B-frames), sending only motion vectors and small residuals. Arranged in a GOP such as I B B P B B P, this reaches 100–300:1 and makes DVD, digital TV and streaming possible, with MPEG-1, MPEG-2, H.264 and HEVC each roughly halving the bit rate of its predecessor.
