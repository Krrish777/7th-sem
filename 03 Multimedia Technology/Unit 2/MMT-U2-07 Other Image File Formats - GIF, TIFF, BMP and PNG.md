---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 2
syllabus_topics:
  - "overview of other image file formats as GIF, TIFF, BMP, PNG etc."
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Other Image File Formats - GIF, TIFF, BMP and PNG

> [!question] Asked: GU paper T-11682 (2025), Q5(a), 7 marks
> "Compare GIF, TIFF, BMP and PNG formats based on their compression methods, supported color depths, transparency features and use cases."
>
> **For 7 marks write:** section 2, one short paragraph per format from sections 3–6, and the comparison table in section 7. **For 14 marks** add the LZW worked example (Diagram 1), the PNG filter + DEFLATE pipeline (Diagram 2), the file-size calculations (8), the choice diagram (9) and the conclusion.

> [!info] Source
> Follows the professor's class notes section **2.8** (the table of GIF, PNG, TIFF and BMP: compression, colour depth, key features, best uses). The file structures, the LZW algorithm, the PNG filters, the TIFF tags and the BMP header and padding rules are [outside prof's notes], from Tay Vaughan, *Multimedia: Making it Work* (Ch. 3, image file formats), Koegel Buford, *Multimedia Systems*, and the format specifications: GIF89a (CompuServe, 1990), PNG (ISO/IEC 15948, W3C), TIFF 6.0 (Adobe/Aldus, 1992) and Microsoft's BMP (DIB) documentation. The LZW codes and file sizes were computed in Python. JPEG itself: [[MMT-U2-04 JPEG - Objectives and Architecture]].

## 1. Introduction
An **image file format** decides how pixels, colours and extra information are laid out in a file: whether the data is compressed, how many colours are allowed, whether parts can be transparent, and whether several images can share one file. JPEG suits photographs, but logos need sharp edges, web graphics need transparency, printers need CMYK and lossless masters, and simple programs need a format that is trivial to read. GIF, PNG, TIFF and BMP fill these roles.

## 2. Definitions
> [!note] Definitions
> - **Image file format:** a standard arrangement of a header (size, colour type, compression), optional colour table and the pixel data of an image.
> - **Lossless compression:** the decoded pixels are identical to the original (LZW, DEFLATE, RLE). **Uncompressed:** pixels stored as they are.
> - **Colour depth:** bits per pixel; n bits give 2ⁿ colours (8-bit = 256; 24-bit = 16,777,216).
> - **Transparency:** **binary (1-bit)** = a pixel is either fully transparent or fully opaque; **alpha channel** = an extra value per pixel, e.g. 8 bits = 256 levels of opacity, for smooth edges and shadows.
> - **Interlacing:** storing rows in a different order so that a rough version of the whole image appears early during a slow download.

```mermaid
flowchart TD
  F["Raster image<br/>formats"]:::inp --> L
  subgraph L ["Lossless, compressed"]
  direction TB
  g["GIF: LZW,<br/>8-bit palette"] ~~~ p["PNG: DEFLATE,<br/>up to 64-bit RGBA"] ~~~ t["TIFF: none, LZW, ZIP,<br/>1 to 64-bit"]
  end
  L --> U["Uncompressed or simple RLE:<br/>BMP, 1 to 32-bit"]:::bad
  U --> J["For contrast, lossy:<br/>JPEG, 24-bit photos"]:::dec
  class L out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The four formats sorted by compression; JPEG is shown only as the lossy reference point.

## 3. GIF (Graphics Interchange Format)
- **Origin:** CompuServe, 1987 (GIF87a), extended in **GIF89a** (1989).
- **Compression:** **lossless LZW** (Lempel–Ziv–Welch): repeated strings of pixel indices are replaced by codes from a dictionary built while coding. (Prof's notes 2.8)
- **Colour depth:** **up to 8 bits per pixel = 256 colours** from a palette (global colour table, or a local table per frame). Photos must be reduced to 256 colours, usually with **dithering**.
- **Transparency:** **binary**: one palette index can be marked transparent (GIF89a Graphic Control Extension). No partial transparency, so anti-aliased edges show a "halo" on a different background.
- **Interlacing:** 4-pass (every 8th row, then the rows between…).
- **Animation:** several frames in one file with delay times and looping. *Example:* animated stickers, loading spinners.
- **Structure** [outside prof's notes]: Header "GIF89a" → Logical Screen Descriptor → Global Colour Table → (Extension blocks → Image Descriptor → LZW image data) per frame → Trailer (0x3B).
- **Best for:** simple icons, logos with few flat colours, short animations. (Prof's notes 2.8)
- **Note:** the LZW patent (Unisys) caused licence fees in the 1990s; this led to PNG.

**LZW worked example (computed):** input string ABABABA (7 symbols; A = 65, B = 66; new codes start at 256).

> [!example] Draw this (Diagram 1: LZW coding of ABABABA)

```mermaid
flowchart TD
  S["Input: A B A B A B A<br/>start dictionary A=65, B=66"]:::inp --> O1["Read A, next B:<br/>output 65, add AB = 256"]:::pro
  O1 --> O2["Read B, next A:<br/>output 66, add BA = 257"]:::pro
  O2 --> O3["AB is known, next A:<br/>output 256, add ABA = 258"]:::pro
  O3 --> O4["ABA is known, input ends:<br/>output 258"]:::pro
  O4 --> R["Output 65, 66, 256, 258:<br/>7 symbols in 4 codes"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
LZW learns longer and longer repeated strings as it goes, so repetitive images (flat colour areas) compress well; the decoder rebuilds the same dictionary itself, so the dictionary is never stored.
To draw it: a three-column table (current string | output | new dictionary entry) with the four rows above.

![[mmt-u2-dither-256-colours.png|300]]
*Figure: the 256-colour limit of GIF: a full-colour photo reduced to a 256-colour palette with dithering; the magnified inset shows the speckled dots used to imitate the missing colours. Credit: uploaded by Jamelan (no author named in the file data), CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Dithering_example_dithered_256color.png.*

![[mmt-u2-gif-animation-frame.png|260]]
*Figure: one frame of an animated GIF of the rotating Earth; the file holds many such frames, each limited to 256 colours, played in a loop with set delays. Credit: Marvel, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Rotating_earth_(large).gif.*

## 4. PNG (Portable Network Graphics)
- **Origin:** 1996, created as a **patent-free replacement for GIF**; a W3C Recommendation and ISO/IEC 15948. (Prof's notes 2.8)
- **Compression:** **lossless DEFLATE** (LZ77 + Huffman, the same as ZIP), preceded by a **filter** on each row that predicts each byte from its neighbours: None, **Sub** (left), **Up** (above), **Average**, **Paeth** (picks whichever of left, above or upper-left is closest to left + above − upper-left). This is the same idea as lossless JPEG prediction.
- **Colour depth:** greyscale 1–16 bits, indexed (palette) 1–8 bits, truecolour **24 or 48 bits**, greyscale + alpha, and **RGBA 32 or 64 bits**. (Prof's notes: up to 48-bit RGB / 64-bit RGBA)
- **Transparency:** **full alpha channel** (8 or 16 bits per pixel), so soft shadows and anti-aliased edges blend onto any background; palette images can also give alpha per palette entry (tRNS chunk).
- **Other features:** **gamma correction** (gAMA chunk) so brightness looks the same on different systems; **Adam7** 7-pass interlacing; a **CRC** checksum on every chunk to detect corruption.
- **Structure** [outside prof's notes]: 8-byte signature → **IHDR** (width, height, bit depth, colour type) → PLTE (palette, if indexed) → **IDAT** (compressed data) → **IEND**.
- **Limits:** no CMYK (not for print separations); no animation in the core standard (APNG is an extension); photographs are several times larger than the same photo saved as JPEG.
- **Best for:** web graphics, logos, screenshots, diagrams, images needing transparency.

> [!example] Draw this (Diagram 2: how PNG compresses)

```mermaid
flowchart TD
  PX["Pixel rows<br/>RGB or RGBA"]:::inp --> FI{"Filter per row:<br/>None, Sub, Up,<br/>Average, Paeth"}:::dec
  FI --> RS["Residuals: small numbers<br/>near zero"]:::pro
  RS --> LZ["DEFLATE part 1: LZ77<br/>replaces repeats"]:::pro
  LZ --> HU["DEFLATE part 2:<br/>Huffman codes"]:::pro
  HU --> CH["IDAT chunks + CRC<br/>after IHDR, PLTE"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Prediction first, then dictionary coding, then Huffman: three lossless steps, so PNG never changes a pixel.
To draw it: a vertical column; write "Paeth: predict from left, above, upper-left" beside the filter diamond.

![[mmt-u2-png-transparency.png|380]]
*Figure: PNG alpha transparency: the dice image has an 8-bit alpha channel, so the soft, semi-transparent edges and shadows show the page background through them; GIF's on/off transparency cannot do this. Credit: POV-Ray source code; versions by Daniel G. and Ed g2s, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:PNG_transparency_demonstration_1.png.*

## 5. TIFF (Tagged Image File Format)
- **Origin:** Aldus, 1986; now maintained by Adobe (TIFF 6.0, 1992).
- **Tag-based container:** after an 8-byte header ("II" for little-endian or "MM" for big-endian, then the number 42 and the offset of the first directory), each image has an **IFD** (Image File Directory): a list of **tags** such as ImageWidth (256), ImageLength (257), BitsPerSample (258), Compression (259) and PhotometricInterpretation (262), pointing to the pixel data. Unknown tags can be skipped, so the format is very **extensible**.
- **Compression:** **uncompressed**, or lossless **LZW**, **ZIP/Deflate** or **PackBits** (RLE); **CCITT Group 3/4** for black-and-white fax; JPEG compression is also allowed inside TIFF. (Prof's notes 2.8)
- **Colour depth:** **1-bit to 64-bit**; colour spaces **RGB, CMYK**, greyscale, Lab, YCbCr. (Prof's notes 2.8)
- **Transparency:** alpha channel through extra samples (ExtraSamples tag); supported by professional software.
- **Multiple pages:** several IFDs chained in one file. *Example:* a 20-page scanned contract as one TIFF.
- **Best for:** **print publishing** (CMYK), high-quality scanning, archival masters, fax, GeoTIFF maps.
- **Limits:** large files; browsers do not display it; so many options that not every reader supports every TIFF.

```mermaid
flowchart TD
  H["Header: II or MM,<br/>42, offset of IFD"]:::inp --> IFD["IFD 1: list of tags<br/>width, bits, compression"]:::pro
  IFD --> D1["Strips or tiles of<br/>page 1 pixel data"]:::out
  IFD --> N["Offset of next IFD"]:::dec
  N --> IFD2["IFD 2: page 2 tags<br/>and data"]:::pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Each IFD describes one image and points to the next, which is how TIFF holds multiple pages and any colour space.

## 6. BMP (Windows Bitmap, DIB)
- **Origin:** Microsoft Windows and OS/2; also called DIB (device-independent bitmap).
- **Compression:** normally **uncompressed**; optional simple **RLE** (RLE8 for 8-bit, RLE4 for 4-bit images). (Prof's notes 2.8)
- **Colour depth:** **1, 4, 8, 16, 24 and 32 bits**; 1–8-bit images have a colour table (palette) of 4-byte entries.
- **Transparency:** none in the common version; 32-bit BMPs with the newer V4/V5 headers can hold an alpha channel, but many programs ignore it.
- **Structure** [outside prof's notes]: 14-byte **file header** ("BM", file size, offset to pixels) + 40-byte **info header** (width, height, bit depth, compression) = **54 bytes**, then the colour table (if any), then pixel rows stored **bottom-up**, each row **padded to a multiple of 4 bytes**.
- **Best for:** Windows system graphics, temporary or intermediate images, simple programs that need direct pixel access. Fast to read and write, but **very large files**. (Prof's notes 2.8)

## 7. Comparison of GIF, TIFF, BMP and PNG

| Basis | GIF | TIFF | BMP | PNG |
|---|---|---|---|---|
| Developer, year | CompuServe, 1987/1989 | Aldus/Adobe, 1986 | Microsoft (Windows) | PNG group / W3C, 1996 |
| Compression | Lossless LZW | None, or lossless LZW, ZIP, PackBits, CCITT (also JPEG) | None, or simple RLE | Lossless DEFLATE with row filters |
| Colour depth | Up to 8-bit (256 colours, palette) | 1- to 64-bit; RGB, CMYK, Lab | 1, 4, 8, 16, 24, 32-bit | Up to 48-bit RGB / 64-bit RGBA; palette 1–8 bit |
| Transparency | Binary: one colour fully transparent | Alpha channel (extra samples) | None (alpha only in 32-bit V4/V5, poorly supported) | Full 8/16-bit alpha channel |
| Animation | Yes | No (multiple pages instead) | No | No (APNG extension) |
| Special features | Interlacing, animation | Tags, multi-page, CMYK | Simple, fast, bottom-up rows | Gamma correction, Adam7 interlacing, CRC checks |
| File size | Small for simple graphics | Large | Largest | Small to medium |
| Web support | Yes | No | Partial | Yes |
| Best use | Icons, simple logos, short animations | Print publishing, scanning, archives | Windows graphics, raw intermediate images | Web graphics, logos, screenshots, transparency |

## 8. File sizes (computed in Python)
- **BMP, 640 × 480, 24-bit:** 640 × 480 × 3 = 921,600 bytes + 54-byte headers = **921,654 bytes**.
- **BMP, 640 × 480, 8-bit:** 307,200 bytes + 54 + palette 256 × 4 = 1,024 → **308,278 bytes**.
- **GIF global colour table:** 256 × 3 bytes = **768 bytes**; pixel indices are then LZW-compressed below 307,200 bytes.
- **BMP row padding:** a 101-pixel-wide 24-bit row is 303 bytes, padded to **304** (next multiple of 4).

```mermaid
flowchart TD
  W["640 x 480 pixels"]:::inp --> B24["BMP 24-bit:<br/>921,654 bytes"]:::bad
  B24 --> B8["BMP 8-bit + palette:<br/>308,278 bytes"]:::pro
  B8 --> GP["GIF / PNG: same pixels<br/>compressed losslessly"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Going from 24-bit to an 8-bit palette cuts the BMP to one-third; GIF and PNG then compress what is left without loss.

## 9. Choosing a format

```mermaid
flowchart TD
  Q1{"Photograph,<br/>loss allowed?"}:::dec -->|"yes"| JP["JPEG"]:::out
  Q1 -->|"no"| Q2{"For print, CMYK<br/>or multi-page?"}:::dec
  Q2 -->|"yes"| TI["TIFF"]:::out
  Q2 -->|"no"| Q3{"Animation with<br/>256 colours enough?"}:::dec
  Q3 -->|"yes"| GI["GIF"]:::out
  Q3 -->|"no"| Q4{"Web or needs<br/>transparency?"}:::dec
  Q4 -->|"yes"| PN["PNG"]:::out
  Q4 -->|"no, raw for Windows"| BM["BMP"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
A decision chain for picking the format; in the exam the same logic answers any "which format would you use" part.

*Examples:* a magazine cover photo → TIFF (CMYK, lossless); a website logo with a soft shadow → PNG; a "typing…" animated icon → GIF; a Windows desktop wallpaper or a quick screen dump → BMP.

## 10. Advantages and limitations

| Format | Advantages | Limitations |
|---|---|---|
| GIF | Small files for flat graphics; animation; universal support | Only 256 colours; binary transparency; poor for photos |
| PNG | Lossless; full alpha; up to 48-bit colour; patent-free | No CMYK; no core animation; large for photos |
| TIFF | Any depth and colour space; multi-page; lossless; extensible | Large files; not shown in browsers; incompatible variants |
| BMP | Very simple; fast read/write; widely supported on Windows | Huge files; little compression; poor transparency |

## 11. Conclusion
GIF compresses with lossless LZW but is limited to a 256-colour palette with on/off transparency, and supports animation; PNG, its patent-free successor, uses filtered DEFLATE, supports up to 48-bit colour and a full alpha channel with gamma correction; TIFF is a flexible tag-based container with 1- to 64-bit depth, CMYK and multiple pages, the standard of print and archiving; BMP stores pixels uncompressed or with simple RLE, so it is simple and fast but large (921,654 bytes for a 640 × 480 24-bit image). The choice depends on the content, the need for transparency or animation, and whether the image goes to the web, to print or to an archive.

> [!tip] Remember
> - GIF: LZW, 8-bit palette, binary transparency, animation.
> - PNG: DEFLATE + filters (Paeth), 48-bit RGB / 64-bit RGBA, full alpha, gamma.
> - TIFF: tags (IFD), none/LZW/ZIP/CCITT, 1–64-bit, CMYK, multi-page, print.
> - BMP: 54-byte header, uncompressed or RLE, rows bottom-up padded to 4 bytes.
