---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 2
syllabus_topics:
  - "JPEG-objectives and architecture"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# JPEG - Objectives and Architecture

> [!question] Asked: GU paper T-11682 (2025), Q4(b), 7 marks
> "Discuss the objectives of JPEG compression. Explain the overall architecture of JPEG encoder and decoder with a neat block diagram."
>
> **For 7 marks write:** sections 2, 3 (objectives), 5 (encoder with Diagram 1) and 6 (decoder with Diagram 2). **For 14 marks** add the modes of operation (4), the worked sizes (7), the file structure (8) and the advantages, limitations and applications (9, 10).

> [!info] Source
> Follows the professor's class notes section **2.4** (JPEG objectives and the six-stage pipeline). The four modes of operation, the decoder stages, the marker list of the file and the formal wording of the objectives are [outside prof's notes], from the standard **ITU-T T.81 / ISO/IEC 10918-1** (1992), G. K. Wallace, "The JPEG Still Picture Compression Standard" (1991), and Koegel Buford, *Multimedia Systems* (JPEG chapter). DCT and quantization in detail: [[MMT-U2-05 JPEG - DCT Encoding and Quantization]]; entropy coding and lossless mode: [[MMT-U2-06 JPEG Statistical Coding, Predictive Lossless Coding and Performance]]. Sizes were computed in Python.

## 1. Introduction
A single 1920 × 1080 photo in 24-bit colour holds 6.2 MB of raw pixels. Storing and sending such images by the thousand (web pages, cameras, medical archives) needs compression. In 1986 the ISO and the CCITT (now ITU-T) formed the **Joint Photographic Experts Group** to agree on one standard; the result, **JPEG**, was published in 1992 and is still the most used image format in the world.

## 2. Definition
> [!note] Definition: JPEG
> **JPEG** (Joint Photographic Experts Group, **ISO/IEC 10918**, ITU-T T.81) is the international standard for compressing **continuous-tone grayscale and colour still images**. (Prof's notes 2.4) It is mainly **lossy**: it removes detail the eye does not notice, using the Discrete Cosine Transform (DCT), quantization and entropy coding; it also has a lossless mode.

**Continuous-tone** means images with smooth gradations of shade, such as photographs, unlike line drawings or text with a few flat colours. *Example:* a phone photo of a sunset saved as `.jpg`.

## 3. Objectives of JPEG
The committee set these goals (prof's notes 2.4; formal wording from ITU-T T.81 and Wallace):
1. **High compression with minimal visible loss:** typically **10:1 to 20:1** with little or no visible difference. *Example:* a 6.2 MB photo stored in about 311–622 KB (section 7).
2. **Adjustable quality–size trade-off:** the user or application chooses the balance through a **quality setting** (scaling of the quantization table). *Example:* "Quality 90" in an image editor for printing, "Quality 60" for a web thumbnail.
3. **Independence from image content and resolution:** works on any size, any aspect ratio, any number of colour components and any colour space. *Example:* the same codec handles a 64 × 64 icon and a 6000 × 4000 camera photo.
4. **Progressive transmission:** an image can be sent as a rough full-size picture first and refined in later passes. *Example:* a large photo on a slow link appears blurred at once and sharpens as data arrives.
5. **Reasonable computational complexity** [outside prof's notes]: cheap enough to run in software on ordinary CPUs and in low-cost hardware (cameras, phones).
6. **Lossless and hierarchical options** [outside prof's notes]: a lossless mode for images that must be exact, and a hierarchical mode for several resolutions in one file.

```mermaid
flowchart TD
  J["JPEG objectives"]:::inp --> O
  subgraph O ["Goals of the standard"]
  direction TB
  o1["1. 10:1 to 20:1 with<br/>little visible loss"] ~~~ o2["2. Adjustable quality<br/>vs size"] ~~~ o3["3. Any image size,<br/>colour space, content"] ~~~ o4["4. Progressive<br/>transmission"] ~~~ o5["5. Low complexity:<br/>software + hardware"] ~~~ o6["6. Lossless and<br/>hierarchical modes"]
  end
  class O pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The six objectives as a list to reproduce in the answer; the first four are the professor's.

![[mmt-u2-jpeg-quality-vs-size.png|420]]
*Figure: the adjustable trade-off in practice: the same photo saved with compression set to 5%, 25%, 50%, 75% and 99% (i.e. falling quality) shrinks from 33.6 KB to 2.1 KB; the 10:1 close-ups show the 8 × 8 blocks becoming visible only at the strongest settings. Credit: Marek Ślusarczyk (Tupungato), CC BY 3.0, https://commons.wikimedia.org/wiki/File:01_JPEG_JPG_compression_image_quality_degradation_-_comparison_of_photo_quality_and_file_size_saved_with_different_quality_settings.png.*

## 4. Modes of operation [outside prof's notes]
ITU-T T.81 defines four modes:
1. **Sequential DCT-based (baseline):** each component is encoded in one top-to-bottom, left-to-right scan. 8-bit samples, Huffman coding. *Example:* almost every camera and web JPEG.
2. **Progressive DCT-based:** the image is coded in several scans, by **spectral selection** (low-frequency coefficients first) or **successive approximation** (most significant bits first). *Example:* progressive JPEGs on websites.
3. **Lossless:** no DCT; each pixel is **predicted** from its neighbours and the error is entropy-coded; output identical to the input. *Example:* medical images.
4. **Hierarchical:** the image is coded at several resolutions (a pyramid), each refining the one below. *Example:* a viewer that shows a small preview first and the full image on zoom.

```mermaid
flowchart TD
  M["JPEG modes of<br/>operation"]:::inp --> D
  subgraph D ["DCT-based, lossy"]
  direction TB
  s["1. Sequential:<br/>one scan, baseline"] ~~~ p["2. Progressive:<br/>several scans"] ~~~ h["3. Hierarchical:<br/>pyramid of resolutions"]
  end
  D --> L["4. Lossless: predictive,<br/>no DCT, exact output"]:::out
  class D pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Hierarchical coding normally uses DCT coding at each level (it can also use lossless coding); only the lossless mode always bypasses the DCT.

## 5. Architecture of the JPEG encoder
The prof's notes give six stages. In the baseline encoder:
1. **Colour space conversion (RGB → YCbCr):** Y = 0.299R + 0.587G + 0.114B carries brightness; Cb and Cr carry colour differences. Separating them lets JPEG treat colour more roughly than brightness.
2. **Chroma subsampling (4:2:0):** Cb and Cr are averaged over each 2 × 2 pixel group, halving the data before any transform (24 → 12 bits per pixel, section 7).
3. **Block splitting:** each component is divided into **8 × 8 blocks** of 64 samples; edges are padded to a multiple of 8.
4. **Level shift and Forward DCT (FDCT):** samples 0–255 are shifted to −128…127 and each block is transformed into 64 **frequency coefficients**: one **DC** (average) and 63 **AC** (detail).
5. **Quantization (the lossy step):** each coefficient is divided by its entry in an 8 × 8 **quantization table** and rounded. Large divisors at high frequencies turn most fine detail into zeros.
6. **Zig-zag scan and run-length encoding (RLE):** coefficients are read from low to high frequency so the zeros group at the end; the DC is coded as a difference from the previous block (**DPCM**), AC values as (run of zeros, value) pairs.
7. **Entropy coding (Huffman or arithmetic):** short codes for frequent symbols, long codes for rare ones, producing the compressed bitstream. The quantization and Huffman **table specifications** are written into the file so that the decoder can use the same tables.

![[mmt-u2-ycbcr-separation.jpg|300]]
*Figure: stage 1, colour conversion: the colour photo (top) is split into Y, the full-detail greyscale image, and the Cb and Cr images below it, which hold only soft colour areas and can be subsampled with little visible loss. Credit: Mike1024, Public domain, https://commons.wikimedia.org/wiki/File:Barns_grand_tetons_YCbCr_separation.jpg.*

> [!example] Draw this (Diagram 1: JPEG encoder block diagram)

```mermaid
flowchart TD
  SRC["Source image<br/>RGB"]:::inp --> CC["Colour conversion<br/>RGB to YCbCr"]:::pro
  CC --> SS["Chroma subsampling<br/>4:2:0"]:::pro
  SS --> BL["Split into<br/>8 x 8 blocks"]:::pro
  BL --> DCT["Level shift<br/>+ FDCT"]:::pro
  DCT --> Q["Quantizer"]:::pro
  QT["Quantization<br/>table"]:::dec --> Q
  Q --> ZZ["Zig-zag scan:<br/>DC DPCM, AC RLE"]:::pro
  ZZ --> EN["Entropy encoder<br/>Huffman"]:::pro
  HT["Huffman<br/>tables"]:::dec --> EN
  EN --> OUT["Compressed JPEG<br/>bitstream"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The encoder is a chain of seven processing blocks; the two orange table boxes are the "table specifications" that are also stored in the file.
To draw it: draw the chain as a vertical column of rectangles with arrows; put the two table boxes to the side feeding the quantizer and the entropy encoder, and write "lossy" beside the quantizer.

![[mmt-u2-chroma-subsampling.png|420]]
*Figure: chroma subsampling: the Y (brightness) grid is always kept in full; in 4:2:0 one U+V (Cb+Cr) value serves each 2 × 2 group of pixels, which is the default in JPEG. Credit: Stevo-88, Public domain, https://commons.wikimedia.org/wiki/File:Common_chroma_subsampling_ratios.svg.*

## 6. Architecture of the JPEG decoder
The decoder performs the **inverse of each encoder stage in reverse order**, using the tables read from the file:
1. **Entropy decoder:** turns Huffman codes back into (run, value) symbols and DC differences.
2. **Undo RLE, DPCM and zig-zag:** rebuild each 8 × 8 block of quantized coefficients; DC = previous DC + difference.
3. **Dequantizer:** multiply each value by its table entry: F′(u, v) = F_Q(u, v) × Q(u, v). The rounding error of the encoder cannot be recovered.
4. **Inverse DCT (IDCT) and level shift:** convert coefficients back to 64 samples and add 128.
5. **Reassemble blocks and upsample chroma:** blocks are placed back; Cb and Cr are enlarged to full size.
6. **Colour conversion YCbCr → RGB:** the reconstructed image is displayed.

> [!example] Draw this (Diagram 2: JPEG decoder block diagram)

```mermaid
flowchart TD
  IN["Compressed JPEG<br/>bitstream"]:::inp --> ED["Entropy decoder<br/>Huffman"]:::pro
  HT["Huffman tables<br/>from file"]:::dec --> ED
  ED --> UZ["Undo RLE, DPCM<br/>and zig-zag"]:::pro
  UZ --> DQ["Dequantizer:<br/>value x Q"]:::pro
  QT["Quantization table<br/>from file"]:::dec --> DQ
  DQ --> ID["IDCT + level<br/>shift + 128"]:::pro
  ID --> UP["Join blocks,<br/>upsample Cb, Cr"]:::pro
  UP --> CC["YCbCr to RGB"]:::pro
  CC --> R["Reconstructed image:<br/>close to original"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The decoder mirrors the encoder from bottom to top; its output is close to, but not identical with, the source because quantization discarded information.
To draw it: draw it beside the encoder column with arrows running the opposite way, so the examiner sees each block paired with its inverse.

## 7. Worked sizes (computed in Python)
- **Raw size:** 1920 × 1080 × 3 bytes = **6,220,800 bytes (6.22 MB)**. At JPEG's typical **10:1** → **622 KB**; at **20:1** → **311 KB**.
- **Effect of 4:2:0 alone:** each 2 × 2 group keeps 4 Y + 1 Cb + 1 Cr = 6 samples instead of 12, so 24 bits/pixel becomes **12 bits/pixel** (50% less) before the DCT.
- **Block count:** a 640 × 480 image has (640/8) × (480/8) = **4,800 Y blocks**; with 4:2:0 each chroma plane is 320 × 240 = **1,200 blocks**, so **7,200 blocks** of 8 × 8 go through FDCT and quantization.

## 8. JPEG file structure [outside prof's notes]
A JPEG (JFIF) file is a sequence of **segments**, each starting with a 2-byte **marker**: **SOI** (start of image), **APP0** (JFIF header: version, density), **DQT** (quantization tables), **SOF0** (frame header: width, height, components, sampling factors; SOF0 = baseline), **DHT** (Huffman tables), **SOS** (start of scan, followed by the entropy-coded data) and **EOI** (end of image). This is how the "table specifications" travel from encoder to decoder.

```mermaid
flowchart TD
  SOI["SOI: start<br/>of image"]:::inp --> APP["APP0: JFIF<br/>header"]:::pro
  APP --> DQT["DQT: quantization<br/>tables"]:::dec
  DQT --> SOF["SOF0: size,<br/>components"]:::pro
  SOF --> DHT["DHT: Huffman<br/>tables"]:::dec
  DHT --> SOS["SOS + entropy-<br/>coded data"]:::pro
  SOS --> EOI["EOI: end<br/>of image"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The order of segments in a baseline JPEG file; the orange boxes carry the tables the decoder needs.

## 9. Advantages and limitations

| Advantages | Limitations |
|---|---|
| 10:1–20:1 compression of photos with little visible loss | Lossy: every re-save loses more detail (generation loss) |
| Quality adjustable to the need | Blocking artifacts at high compression; ringing near sharp edges |
| Works on any size, colour space and content | Poor for text, line art and logos (use PNG or GIF) |
| Fast; built into every camera, phone and browser | Baseline has no transparency (alpha) and no animation |
| Progressive and lossless modes available | Lossless mode compresses only about 2:1 and is little used |

## 10. Applications
- **Digital cameras and phones:** every photo is stored as JPEG by default.
- **Web and social media:** photos on websites, e-commerce product pictures.
- **Medical and archival imaging:** lossless JPEG for X-rays where no loss is allowed.
- **Printing and publishing:** high-quality JPEGs for magazine photos.
- **Video:** Motion JPEG (M-JPEG) codes each video frame as a JPEG (webcams, IP cameras); JPEG's DCT and quantization are the basis of MPEG intra frames.

## 11. Conclusion
JPEG (ISO/IEC 10918) compresses continuous-tone still images. Its objectives are high compression (10:1 to 20:1) with little visible loss, an adjustable quality–size trade-off, independence from image size and content, progressive transmission and low complexity. The encoder converts RGB to YCbCr, subsamples chroma, splits the image into 8 × 8 blocks, applies the FDCT, quantizes, zig-zag scans with DPCM and RLE, and entropy-codes; the decoder reverses each step. A 6.22 MB 1080p photo becomes 311–622 KB.

> [!tip] Remember
> - Objectives: 10–20:1, adjustable quality, any image, progressive, low complexity.
> - Encoder: RGB→YCbCr → 4:2:0 → 8 × 8 → FDCT → quantize → zig-zag/DPCM/RLE → Huffman.
> - Decoder: exact reverse; only quantization loses information.
> - Modes: sequential (baseline), progressive, lossless, hierarchical.
