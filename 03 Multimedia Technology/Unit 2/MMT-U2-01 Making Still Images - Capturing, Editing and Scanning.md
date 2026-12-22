---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 2
syllabus_topics:
  - "Making still images"
  - "editing and capturing images"
  - "scanning images"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Making Still Images - Capturing, Editing and Scanning

> [!question] Likely question [predicted, not from a paper]
> "What are still images? Explain how still images are made: capturing with a digital camera, scanning, and editing. Give the factors that decide image quality and size." (14)
>
> **For 7 marks write:** sections 2, 4 (camera capture with Diagram 1) and 5 (scanning with Diagram 2). **For 14 marks** add the bitmap vs vector point (3), editing operations (6), the size formula with worked numbers (7) and the camera vs scanner table (9).

> [!question] Asked: GU paper T-11682 (2025), Q1(c), 2 marks
> "What is image capturing? Name one device used for image capture."
>
> **For 2 marks write:** the definition of image capturing from section 2 and one device: a **digital camera** (CCD or CMOS sensor) or a **flatbed scanner**.

> [!info] Source
> Follows the professor's class notes section **2.1** (still image types, capturing, scanning, editing). The Bayer colour filter, the CCD vs CMOS comparison, the scanner types and the image-size formula are [outside prof's notes], from Tay Vaughan, *Multimedia: Making it Work* (Ch. 3, Images) and Koegel Buford, *Multimedia Systems* (Ch. on image capture). All sizes were computed in Python.

## 1. Introduction
A **still image** is a single picture that does not change with time: a photograph, a scanned page, a drawn logo. Still images are the most used medium in multimedia after text: web pages, e-books, presentations and games all need them. Making a still image has three stages: it is **captured** (by a camera) or **scanned** (from paper or film), then **edited** (cropped, corrected, filtered), and finally saved in a file format.

## 2. Definitions
> [!note] Definitions
> - **Still image:** a static visual stored as a **bitmap** (raster: a 2D grid of **pixels**, picture elements, each holding a colour value) or as a **vector drawing** (geometric primitives such as lines, curves and polygons). (Prof's notes 2.1)
> - **Image capturing:** converting light from a real scene into a digital image. A lens focuses light onto a **CCD** (Charge-Coupled Device) or **CMOS** (Complementary Metal-Oxide-Semiconductor) sensor array; each sensor cell turns photons into an electric charge, and an **ADC** (Analog-to-Digital Converter) quantizes that charge into a pixel value. (Prof's notes 2.1)
> - **Scanning:** capturing a flat physical original (photo, document, film) by lighting it and moving a **linear CCD** sensor across it, line by line.
> - **Image editing:** changing a captured image with software: cropping, resampling, brightness/contrast, colour correction, filtering, compositing.

*Example:* a phone camera capturing a classroom photo, and an office flatbed scanner digitising a printed marksheet, are both image capturing; adjusting the photo's brightness in GIMP afterwards is editing.

## 3. Types of still images: bitmap and vector
1. **Bitmap (raster) images:** a grid of pixels, e.g. 1920 × 1080 pixels. Each pixel has a colour stored in a fixed number of bits (**bit depth**). Best for **photorealistic** pictures with continuous tones. *Example:* a JPEG photo from a camera. Enlarging it shows square blocks (**pixelation**).
2. **Vector drawings:** a list of shapes described by coordinates and equations; redrawn at any size. Best for **logos, icons and illustrations**. *Example:* an SVG company logo that stays sharp on a visiting card and on a banner.

Cameras and scanners always produce **bitmaps**; vectors are drawn in software (see the Vector Drawing note).

## 4. Capturing images with a digital camera
**Working, step by step:**
1. **Lens and aperture:** the lens focuses light from the scene onto the sensor; the aperture and shutter control how much light enters and for how long (exposure).
2. **Colour filter array** [outside prof's notes]: each sensor cell sees only brightness, so a **Bayer filter** (a mosaic of red, green and blue filters) is placed over it: 50% green, 25% red, 25% blue, because the eye is most sensitive to green.
3. **Image sensor (CCD or CMOS):** each cell (photosite) collects photons and builds up an electric charge proportional to the light. A **CCD** shifts the charges row by row to one output amplifier; a **CMOS** sensor has an amplifier in every pixel and is read like memory.
4. **ADC:** converts each analog charge into a number. An 8-bit ADC gives 2⁸ = 256 levels per channel; a 10-bit ADC gives 1,024 levels.
5. **Image processor:** **demosaicing** (estimating the two missing colours at each pixel from its neighbours), white balance, noise reduction, sharpening.
6. **Compression and storage:** the result is usually saved as JPEG (or RAW) on a memory card.

*Example (computed):* a 12-megapixel camera (4000 × 3000 pixels) at 24 bits per pixel produces 4000 × 3000 × 3 = **36,000,000 bytes (36 MB)** of raw pixel data per photo, which is why cameras compress to JPEG at once.

> [!example] Draw this (Diagram 1: digital camera capture pipeline)

```mermaid
flowchart TD
  S["Scene: light"]:::inp --> L["Lens + aperture<br/>+ shutter"]:::pro
  L --> F["Bayer colour filter<br/>R, G, B mosaic"]:::pro
  F --> C["CCD or CMOS sensor:<br/>photons to charge"]:::pro
  C --> A["ADC: charge to<br/>8 to 12-bit numbers"]:::pro
  A --> P["Image processor: demosaic,<br/>white balance, noise"]:::pro
  P --> O["JPEG or RAW file<br/>on memory card"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The light-to-file chain of a camera: everything before the ADC is analog, everything after it is digital.
To draw it: six boxes in a column joined by arrows; write "analog" beside the first four and "digital" beside the last two.

![[mmt-u2-bayer-pattern-on-sensor.png|420]]
*Figure: the Bayer colour filter array over a sensor (grey grid): every cell gets one filter, and there are twice as many green cells as red or blue. The camera rebuilds full colour for each pixel by demosaicing. Credit: en:User:Cburnett, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Bayer_pattern_on_sensor.svg.*

**Other capture devices:** digital still camera, smartphone camera, webcam, video capture card (grabs a frame from video), and screen capture (a "screenshot" of the display).

## 5. Scanning images
A **scanner** captures flat originals. The common type is the **flatbed scanner**.

**Working of a flatbed scanner:**
1. The original is placed face down on a **glass plate** and the lid is closed.
2. A **scan head** carrying a bright lamp (cold-cathode or LED) moves under the glass, driven by a **stepper motor** and belt.
3. Light reflected from one thin line of the original travels through **mirrors and a lens** onto a **linear CCD** (a single row of thousands of cells, with R, G and B rows for colour). Cheaper scanners use a **CIS** (Contact Image Sensor) bar instead.
4. The **ADC** digitises the line; the motor steps forward and the next line is read.
5. The lines are assembled into a bitmap and sent to the computer through **TWAIN** or WIA drivers [outside prof's notes].

**Key metrics (prof's notes 2.1):**
- **Optical resolution (DPI, dots per inch):** how many samples per inch the sensor actually reads. *Example:* 600 dpi. **Interpolated resolution** (e.g. 4800 dpi) is computed by software and adds no real detail.
- **Bit depth:** bits per pixel, e.g. **24-bit true colour** = 8 bits each for R, G, B = 2²⁴ = 16,777,216 colours; 48-bit for professional film scanning.
- **Dynamic range** [outside prof's notes]: the range from darkest to brightest tone the sensor can separate; important for slides and negatives.

**Types of scanner** [outside prof's notes]: flatbed (photos, books), sheet-fed (multi-page documents), handheld (receipts), drum scanner (highest quality, publishing), film/slide scanner, and 3D scanner (shapes of objects).

> [!example] Draw this (Diagram 2: working of a flatbed scanner)

```mermaid
flowchart TD
  O["Original face down<br/>on glass plate"]:::inp --> LA["Lamp lights<br/>one line"]:::pro
  LA --> MI["Mirrors + lens<br/>focus the line"]:::pro
  MI --> CCD["Linear CCD: one row<br/>of R, G, B cells"]:::pro
  CCD --> ADC["ADC digitises<br/>the line"]:::pro
  ADC --> Q{"Last line<br/>of page?"}:::dec
  Q -->|"no: motor steps"| LA
  Q -->|"yes"| BM["Bitmap sent to PC<br/>via TWAIN driver"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The scan is a loop: light one line, read it, step the motor, repeat until the page ends.
To draw it: a side view of the scanner box: glass on top, a moving carriage with lamp, two mirrors, lens and CCD, and an arrow showing the carriage moving along the page.

![[mmt-u2-flatbed-scanner.jpg|380]]
*Figure: a flatbed scanner with the lid open: the original lies on the glass plate, and the bright line at the edge is the lamp of the scan head that moves under the glass. Credit: Users Boffy b, Arpingstone on en.wikipedia, Public domain, https://commons.wikimedia.org/wiki/File:Scanner.view.750pix.jpg.*

## 6. Editing images
Editing is done in **image-editing software** such as Adobe Photoshop or GIMP. The prof's notes list these operations; each has an example:
1. **Cropping:** cutting away unwanted edges. *Example:* cropping a group photo to a passport-size head shot.
2. **Resampling / scaling:** changing the pixel dimensions; enlarging must invent pixels by **interpolation** (nearest-neighbour, bilinear, bicubic), shrinking throws pixels away. *Example:* reducing a 4000 × 3000 photo to 1200 × 900 for a website.
3. **Rotation and flipping:** straightening a tilted scan by 2°.
4. **Brightness and contrast:** brightness adds a constant to every pixel; contrast stretches values away from the middle grey. *Example:* rescuing an underexposed indoor photo.
5. **Histogram equalization:** the **histogram** counts how many pixels have each grey level (0–255); equalization spreads a bunched histogram over the full range so that hidden detail appears. *Example:* a hazy landscape becomes clear (figure below).
6. **Colour correction:** adjusting white balance, hue and saturation. *Example:* removing the yellow cast of a photo taken under tube lights.
7. **Spatial filtering:** each new pixel is computed from its neighbours using a small mask (kernel). **Blurring** (averaging) removes noise; **sharpening** boosts edges. *Example:* sharpening a slightly out-of-focus scan of text.
8. **Multi-layer compositing:** stacking several images as **layers** with transparency and blend modes. *Example:* placing a product photo on a new background for an advertisement.
9. **Retouching** [outside prof's notes]: clone and healing tools remove scratches and dust from old scanned photos.

![[mmt-u2-histogram-equalization.png|420]]
*Figure: histogram equalization: the hazy original (a) has its grey levels bunched between about 120 and 200 (c); after equalization (b) they are spread over 0–255 (d) and the hills and trees show clear contrast. Credit: Phillip Capper, CC0, https://commons.wikimedia.org/wiki/File:Histogram_equalization.png.*

```mermaid
flowchart TD
  E["Image-editing<br/>operations"]:::inp --> G
  subgraph G ["Grouped by what they change"]
  direction TB
  g1["Geometry: crop,<br/>resize, rotate"] ~~~ g2["Tone: brightness, contrast,<br/>histogram equalization"] ~~~ g3["Colour: white balance,<br/>hue, saturation"] ~~~ g4["Neighbourhood filters:<br/>blur, sharpen"] ~~~ g5["Composition: layers,<br/>retouching"]
  end
  class G pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The editing operations of section 6 sorted into five families; this grouping is an easy way to structure the answer.

> [!example] Draw this (Diagram 3: typical editing workflow)

```mermaid
flowchart TD
  I["Captured or<br/>scanned bitmap"]:::inp --> CR["1. Crop and rotate"]:::pro
  CR --> TO["2. Fix tone: levels,<br/>histogram"]:::pro
  TO --> CO["3. Colour correction"]:::pro
  CO --> FI["4. Filter: remove noise,<br/>sharpen"]:::pro
  FI --> RS["5. Resample to<br/>final size"]:::pro
  RS --> SV["6. Save: JPEG, PNG<br/>or TIFF"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The usual order of editing: geometry first, sharpening and resizing last, so that no step undoes an earlier one.
To draw it: a column of six boxes; mark step 6 green as the output.

## 7. Factors that decide image size and quality
The uncompressed size of a bitmap is:

**Size (bytes) = W × H × b / 8**, where **W** and **H** are the width and height in pixels and **b** is the bit depth (bits per pixel). For a scan, W and H = page size in inches × dpi.

**Worked examples (computed in Python):**
| Image | Pixels | Bit depth | Uncompressed size |
|---|---|---|---|
| 6 × 4 inch photo scanned at 300 dpi | 1800 × 1200 | 24 | 6.48 MB |
| A4 page (8.27 × 11.69 in) at 300 dpi, colour | 2481 × 3507 | 24 | 26.1 MB |
| Same A4 page, greyscale | 2481 × 3507 | 8 | 8.7 MB |
| A4 page at 600 dpi, colour | 4961 × 7016 | 24 | 104.4 MB |

Doubling the dpi multiplies the size by **4** (both width and height double); so scan at the resolution the output needs, not the maximum. *Example:* 300 dpi for printing, about 100–150 dpi for on-screen use.

```mermaid
flowchart TD
  D["Resolution: W x H pixels<br/>= inches x dpi"]:::inp --> B["Bit depth b:<br/>1, 8, 24 or 48"]:::inp
  B --> SZ["Size = W x H x b / 8"]:::pro
  SZ --> R["A4 at 300 dpi, 24-bit<br/>= 26.1 MB"]:::out
  R --> R2["A4 at 600 dpi<br/>= 104.4 MB: 4 times"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Resolution and bit depth together fix the raw size; the red box shows why scanning at needless resolution wastes space.

## 8. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Captures real scenes and documents quickly and cheaply | Raw bitmaps are very large (36 MB per 12 MP photo) and need compression |
| Digital copies can be edited, copied and sent without loss | Bitmaps pixelate when enlarged; resolution is fixed at capture |
| Editing fixes faults (exposure, colour, scratches) after capture | Sensor noise in low light; scanner dust and moiré on printed originals |
| Scanning preserves old photos and documents (archiving) | High-resolution scans are slow and storage-hungry |

## 9. Comparisons

| Basis | Digital camera | Flatbed scanner |
|---|---|---|
| Captures | 3D scenes at a distance | Flat originals in contact with glass |
| Sensor | 2D area array (CCD/CMOS) | 1D linear CCD or CIS that moves |
| Capture time | Whole frame at once (milliseconds) | Line by line (seconds) |
| Resolution measure | Megapixels | Optical dpi |
| Lighting | Ambient or flash, uneven | Built-in lamp, even |
| Example use | Event and product photos | Documents, old prints, artwork |

| Basis | CCD sensor | CMOS sensor [outside prof's notes] |
|---|---|---|
| Read-out | Charges shifted to one output amplifier | Amplifier and read-out in every pixel |
| Image noise | Low, uniform | Higher in old designs, now similar |
| Power and cost | High | Low; made on standard chip lines |
| Speed | Slower | Fast; suits video and phones |
| Found in | Scanners, scientific cameras | Phones, DSLRs, webcams |

## 10. Applications
- **Desktop publishing and printing:** scanning photos and artwork at 300 dpi for magazines.
- **Document management:** scanning forms and records for e-office systems; OCR then turns scanned text into editable text.
- **Web and e-commerce:** product photos captured, cropped, colour-corrected and resized for online shops.
- **Archiving and heritage:** scanning old photographs, manuscripts and film at high bit depth.
- **Medicine and science:** capturing microscope and X-ray film images for diagnosis.

## 11. Conclusion
Still images are made as bitmaps by capturing a scene with a camera, whose lens, Bayer filter, CCD or CMOS sensor and ADC turn light into pixel values, or by scanning a flat original line by line with a linear CCD. Quality and size depend on resolution (dpi or megapixels) and bit depth: an A4 page at 300 dpi and 24 bits is 26.1 MB raw. Editing software then crops, resamples, corrects tone and colour, filters and composites the image before it is saved in a suitable format.

> [!tip] Remember
> - Capture chain: lens → Bayer filter → CCD/CMOS → ADC → processor → file.
> - Scanner: lamp + mirrors + linear CCD + stepper motor; metrics dpi and bit depth.
> - Size = W × H × b / 8; double the dpi → 4 × the size.
