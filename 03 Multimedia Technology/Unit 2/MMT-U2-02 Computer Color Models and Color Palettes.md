---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 2
syllabus_topics:
  - "computer color models"
  - "color palettes"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Computer Color Models and Color Palettes

> [!question] Asked: GU paper T-11682 (2025), Q4(a), 7 marks
> "Explain RGB, CMYK and HSV color models. Compare them based on structure, use cases and advantages."
>
> **For 7 marks write:** sections 2, 4.1–4.3 (RGB, CMYK, HSV with their figures) and the comparison table in section 6. **For 14 marks** add the YCbCr model (4.4), the worked conversions (5), colour palettes and the CLUT (7), and system vs application palette (8).

> [!question] Asked: GU paper T-11682 (2025), Q1(d), 2 marks
> "Differentiate between a system palette and an application palette."
>
> **For 2 marks write:** the two definitions and the table in section 8: the system palette is the one set of colours the display hardware is using and is shared by all programs; an application (logical) palette is the set of colours one program asks for, mapped into the system palette when that program is active.

> [!info] Source
> Follows the professor's class notes section **2.2** (RGB, CMYK, HSV/HSI, YUV/YCbCr; colour palettes and the CLUT). The conversion formulas, the colour-depth figures and the whole of **system vs application palette** are [outside prof's notes], from Tay Vaughan, *Multimedia: Making it Work* (Ch. 3, colour and palettes), Koegel Buford, *Multimedia Systems*, and ITU-T T.81 / JFIF for the YCbCr equations. Every converted value was computed in Python.

## 1. Introduction
A computer stores colour as numbers. A **colour model** is the rule that says what those numbers mean: how much red light, how much cyan ink, or which hue at which brightness. Different devices need different models: a monitor emits light, a printer lays down ink, a designer thinks in "shade and brightness", and a JPEG encoder wants brightness separated from colour. When memory is short, a small **palette** of colours is used instead of all 16.7 million.

## 2. Definitions
> [!note] Definitions
> - **Colour model:** a mathematical system that describes every colour as a set of numbers (usually three or four **components** or **channels**). *Example:* RGB (255, 0, 0) is pure red.
> - **Colour space:** a colour model tied to a defined range of real colours (its **gamut**). *Example:* sRGB is the RGB colour space used on the web.
> - **Colour depth (bit depth):** the number of bits per pixel. 24-bit colour = 8 bits per channel = 2²⁴ = **16,777,216** colours ("true colour").
> - **Colour palette:** a subset of colours selected from a larger colour space (e.g. 256 out of 16.7 million) and stored in a **Colour Lookup Table (CLUT)**, so that each pixel stores only an index into the table. (Prof's notes 2.2)

```mermaid
flowchart TD
  CM["Computer colour<br/>models"]:::inp --> T
  subgraph T ["Four families"]
  direction TB
  a["Additive, light:<br/>RGB"] ~~~ s["Subtractive, ink:<br/>CMY, CMYK"] ~~~ p["Perceptual, human:<br/>HSV, HSI, HSL"] ~~~ y["Luma-chroma, video:<br/>YUV, YCbCr"]
  end
  class T pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The four kinds of colour model in the prof's table, each with the medium it was designed for.

## 3. Light, the eye and three numbers
The retina has three kinds of **cone** cells, most sensitive to red, green and blue light. So almost any colour the eye sees can be matched by mixing three primaries. That is why every model here uses **three** numbers (CMYK adds a fourth, black, for practical printing reasons).

## 4. The colour models

### 4.1 RGB (Red, Green, Blue): additive model
- **Structure:** three channels R, G, B, each 0–255 in 24-bit colour; drawn as a **cube** with black (0, 0, 0) at one corner and white (255, 255, 255) at the opposite corner; greys lie on the diagonal.
- **Additive:** colours are made by **adding light**. Red + green = yellow, green + blue = cyan, red + blue = magenta, all three at full intensity = **white**. (Prof's notes 2.2)
- **Used in:** self-luminous devices: monitors, TVs, phone screens, projectors, cameras and scanners.
- *Example:* a monitor pixel with R = 255, G = 128, B = 0 shows orange.

![[mmt-u2-additive-rgb.png|360]]
*Figure: additive mixing of light: red, green and blue overlap to give yellow, cyan and magenta, and all three together give white in the centre. Credit: SharkD, later versions by Jacobolus, Public domain, https://commons.wikimedia.org/wiki/File:AdditiveColor.svg.*

### 4.2 CMYK (Cyan, Magenta, Yellow, Key = black): subtractive model
- **Structure:** four channels, each 0–100% ink coverage.
- **Subtractive:** inks **absorb** (subtract) wavelengths from the white light reflected by paper. Cyan absorbs red, magenta absorbs green, yellow absorbs blue. Cyan + magenta + yellow should give black. (Prof's notes 2.2)
- **Why K:** real CMY inks mixed give a muddy dark brown, use three layers of wet ink, and make black text blurry if the plates are slightly misaligned, so a separate **black (Key)** ink is added.
- **Used in:** colour printing: inkjet and laser printers, offset printing of books, magazines and packaging.
- *Example:* a red logo prints as 0% C, 100% M, 100% Y, 0% K.

![[mmt-u2-subtractive-cmy.png|360]]
*Figure: subtractive mixing of inks: cyan, magenta and yellow overlap to give blue, green and red, and all three give (ideally) black in the centre, the opposite of the RGB figure. Credit: SharkD, later versions by Jacobolus and Dacium, Public domain, https://commons.wikimedia.org/wiki/File:SubtractiveColor.svg.*

### 4.3 HSV / HSI (Hue, Saturation, Value / Intensity): perceptual model
- **Structure:** a **cylinder** (or hexcone). **Hue (H)** is the angle around the axis, 0°–360° (0° red, 120° green, 240° blue): the "colour type". **Saturation (S)**, 0–1, is the distance from the axis: the purity (0 = grey, 1 = vivid). **Value (V)**, 0–1, is the height: the brightness (0 = black). (Prof's notes 2.2)
- **Perceptual:** matches how people describe colour ("a darker, less vivid blue"), because it **separates colour type from purity and brightness**.
- **Used in:** colour pickers in Photoshop and GIMP, image editing (change hue only), computer vision (detect a red object whatever the lighting).
- *Example:* to make a sky photo more vivid, raise S and leave H and V alone; in RGB all three channels would have to change together.

> [!example] Draw this (Diagram 1: the HSV cylinder)

![[mmt-u2-hsv-cylinder.png|380]]
*Figure: the HSV colour solid: hue runs around the cylinder, saturation grows from the grey centre axis to the outer surface, and value rises from black at the bottom to full brightness at the top. Credit: SharkD, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:HSV_color_solid_cylinder.png.*

To draw it: a cylinder; a curved arrow round the top labelled Hue 0°–360°, a radial arrow from the centre labelled Saturation 0–1, and a vertical arrow labelled Value 0 (black) to 1.

### 4.4 YUV / YCbCr (luma and chrominance)
- **Structure:** **Y (luma)** is the brightness (the grey-scale picture); **Cb** and **Cr** are colour differences (blue minus luma, red minus luma). (Prof's notes 2.2)
- **Formula (JPEG/JFIF, 8-bit):** Y = 0.299R + 0.587G + 0.114B; Cb = 128 − 0.1687R − 0.3313G + 0.5B; Cr = 128 + 0.5R − 0.4187G − 0.0813B. The weights show green contributes most to brightness.
- **Why it helps compression:** the eye sees fine detail in brightness but not in colour, so Cb and Cr can be stored at lower resolution (**chroma subsampling**, e.g. **4:2:0** keeps one Cb and one Cr per 2 × 2 pixels) with little visible loss.
- **Used in:** television (YUV in PAL), JPEG and MPEG compression.

```mermaid
flowchart TD
  RGB["RGB pixel"]:::inp --> CV["Convert: Y = 0.299R +<br/>0.587G + 0.114B"]:::pro
  CV --> Y["Y: full-resolution<br/>brightness"]:::out
  CV --> C["Cb, Cr: colour<br/>differences"]:::pro
  C --> SS["Subsample 4:2:0:<br/>1 Cb, 1 Cr per 2 x 2"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
How YCbCr is used: brightness keeps full detail, colour is thinned out because the eye barely notices.

## 5. Worked conversions (computed in Python)
**Formulas** (with R′ = R/255, G′ = G/255, B′ = B/255, each 0–1):
- **RGB → CMY:** C = 1 − R′, M = 1 − G′, Y = 1 − B′.
- **CMY → CMYK:** K = 1 − max(R′, G′, B′); C = (1 − R′ − K)/(1 − K); M = (1 − G′ − K)/(1 − K); Y = (1 − B′ − K)/(1 − K).
- **RGB → HSV:** V = max; S = (max − min)/max; H is the angle found from which channel is largest.

| RGB colour | CMYK | HSV | YCbCr |
|---|---|---|---|
| Orange (255, 128, 0) | C 0, M 0.498, Y 1, K 0 | H 30.1°, S 1, V 1 | Y 151.4, Cb 42.6, Cr 201.9 |
| Steel blue (51, 102, 153) | C 0.667, M 0.333, Y 0, K 0.4 | H 210°, S 0.667, V 0.6 | n/a |

*Reading the numbers:* for steel blue, the largest channel is B′ = 0.6, so K = 1 − 0.6 = **0.4**; C = (1 − 0.2 − 0.4)/0.6 = **0.667**. The same 0.6 is the HSV value V, so a darker colour has more black ink and a lower V.

> [!example] Draw this (Diagram 2: RGB to CMYK, worked for steel blue)

```mermaid
flowchart TD
  I["RGB = 51, 102, 153<br/>R' 0.2, G' 0.4, B' 0.6"]:::inp --> K["K = 1 - max<br/>= 1 - 0.6 = 0.4"]:::pro
  K --> C["C = (1 - 0.2 - 0.4) / 0.6<br/>= 0.667"]:::pro
  C --> M["M = (1 - 0.4 - 0.4) / 0.6<br/>= 0.333"]:::pro
  M --> Yc["Y = (1 - 0.6 - 0.4) / 0.6<br/>= 0"]:::pro
  Yc --> R["CMYK = 0.667, 0.333,<br/>0, 0.4"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Black is taken out first, then each ink is what is left of its channel, scaled by 1 − K.
To draw it: the same six boxes in a column, writing each step with its numbers.

## 6. Comparison of RGB, CMYK and HSV (with YCbCr)

| Basis | RGB | CMYK | HSV / HSI | YCbCr |
|---|---|---|---|---|
| Structure | 3 channels; cube | 4 channels; % ink | 3 values; cylinder or cone | 3 values: luma + 2 chroma |
| Mixing type | Additive (light) | Subtractive (ink) | Not a mixing model; a re-description of RGB | Linear transform of RGB |
| All max gives | White | Black (ideally) | V = 1: brightest colour | Y = 255: white |
| Device / use | Monitors, cameras, scanners | Printers, publishing | Colour pickers, editing, vision | TV, JPEG, MPEG |
| Main advantage | Matches the display hardware directly; simple | Matches how ink behaves; true black via K | Intuitive: change shade, purity or brightness separately | Allows chroma subsampling; good for compression |
| Main limitation | Not intuitive; device-dependent | Smaller gamut; colours differ from screen | Must be converted to RGB to display | Not intuitive for editing |
| Example | (255, 0, 0) red pixel | 0, 100, 100, 0 red ink | H 0°, S 1, V 1 red | Y 76.2, Cb 85.0, Cr 255 (255.5 clipped) red [computed] |

## 7. Colour palettes and the CLUT
- **Need:** full colour needs 24 bits per pixel. Older display cards and formats (e.g. GIF) allowed only **8 bits per pixel**, i.e. at most **2⁸ = 256** colours on screen at once.
- **Palette:** the 256 colours are chosen from the 16.7 million possible ones and stored in a **CLUT** (Colour Lookup Table) of 256 entries, each entry a full 24-bit RGB value. (Prof's notes 2.2)
- **Indexed image:** each pixel stores only an **index** (0–255). To display it, the hardware looks the index up in the CLUT and sends that RGB colour to the screen.
- **Choosing the palette:** an **adaptive (optimised)** palette picks the 256 colours used most in the image (by colour quantization, e.g. median cut); a **fixed** palette uses a standard set, e.g. the 216-colour **web-safe** palette [outside prof's notes]. Colours not in the palette are approximated by **dithering** (mixing dots of available colours).

**Worked size saving (computed):** a 640 × 480 image at 24 bits = 921,600 bytes. As an 8-bit indexed image: 640 × 480 × 1 = 307,200 bytes + CLUT 256 × 3 = 768 bytes = **307,968 bytes**, a saving of **66.6%**.

![[mmt-u2-indexed-palette-clut.png|420]]
*Figure: an indexed image: the left grid stores only index numbers 0–3, the palette (CLUT) in the middle says what colour each index means, and the right grid is the picture shown on screen. Credit: Original Wapcaplet/Shoecream, vector by Andel, CC0, https://commons.wikimedia.org/wiki/File:Indexed_palette-H.svg.*

> [!example] Draw this (Diagram 3: how a CLUT displays a pixel)

```mermaid
flowchart TD
  P["Pixel stores<br/>index 2, 1 byte"]:::inp --> L["Look up entry 2<br/>in the CLUT"]:::pro
  L --> E["Entry 2 = R 0, G 0, B 255<br/>24-bit colour"]:::pro
  E --> D["DAC drives screen:<br/>pixel shows blue"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
One byte per pixel in memory, but each byte points to a full 24-bit colour in the table.
To draw it: a small grid of index numbers, an arrow to a two-column table (index | RGB), and an arrow to the coloured grid.

## 8. System palette vs application palette [outside prof's notes]
On an 8-bit (256-colour) display, the hardware CLUT can hold only one set of 256 colours at a time, but several programs may be open, each wanting different colours. Operating systems (Windows, classic Mac OS) solve this with two kinds of palette (Tay Vaughan, Ch. 3):
- **System palette:** the set of colours currently loaded in the display hardware's CLUT, **shared by every program** on screen. The OS reserves some entries for itself; Windows keeps **20 static colours** for window borders, menus and icons, leaving 236 for programs.
- **Application (logical) palette:** the set of colours **one program asks for** to show its own images, e.g. a photo viewer asking for 236 skin and sky tones. When that program's window is **active (in focus)**, the OS **realises** its logical palette into the free system-palette entries; the programs in the background are re-mapped to the nearest available colours.
- **Palette flashing:** when the user switches windows, the system palette is reloaded and the background images suddenly show wrong colours. Multimedia authors avoid it by building all images on **one shared (common) palette**.

| Basis | System palette | Application palette |
|---|---|---|
| Owner | Operating system / display hardware | One application or one image |
| Number at a time | Only one, in the hardware CLUT | Each program can define its own |
| Scope | Shared by all windows on screen | Applies to that program's window |
| Reserved entries | 20 static colours fixed by Windows | Uses the remaining 236 |
| When used | Always | Realised into the system palette when the app is in focus |
| Effect of switching apps | Contents change | Background apps lose their exact colours (palette flashing) |
| Example | Windows 256-colour default palette | A slide show's custom palette of photo tones |

```mermaid
flowchart TD
  A["App A active:<br/>its logical palette"]:::inp --> R["OS realises it into the<br/>system palette: 236 free + 20 static"]:::pro
  R --> S["Hardware CLUT:<br/>one system palette"]:::pro
  S --> OK["App A: exact colours"]:::out
  S --> BG["App B in background:<br/>nearest colours only"]:::bad
  BG --> SW{"User clicks<br/>App B?"}:::dec
  SW -->|"yes"| FL["Palette reloaded:<br/>palette flashing"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Only the active application gets its own colours; switching windows reloads the single system palette.

## 9. Applications
- **RGB:** every display, digital camera and scanner; web colours in HTML (#FF8000 = 255, 128, 0).
- **CMYK:** preparing books, brochures and packaging for offset printing.
- **HSV:** colour pickers, hue/saturation adjustment, skin and object detection in vision systems.
- **YCbCr:** JPEG images, MPEG video, digital TV broadcasting.
- **Palettes:** GIF images and animations, icons, old games and multimedia CD-ROM titles built for 256-colour displays.

## 10. Advantages and limitations of palettes

| Advantages | Limitations |
|---|---|
| One-third of the memory of 24-bit colour (66.6% saved) | Only 256 colours: banding in photos and gradients |
| Fast colour change: edit one CLUT entry and every pixel using it changes (palette animation) | Colours outside the palette need dithering, which adds dot noise |
| Small files (GIF) for logos and icons | Several programs share one hardware palette: palette flashing |

## 11. Conclusion
RGB is the additive model of light used by screens and cameras; CMYK is the subtractive model of ink used by printers, with K added for true black; HSV re-describes colour as hue, saturation and value so that people can adjust it intuitively; YCbCr separates brightness from colour so that JPEG and MPEG can subsample colour. Orange (255, 128, 0) becomes CMYK (0, 0.498, 1, 0) and HSV (30.1°, 1, 1). Palettes store up to 256 chosen colours in a CLUT so that each pixel needs one byte; the system palette is the single shared hardware set, and an application palette is a program's own request, realised when it is active.

> [!tip] Remember
> - RGB additive → white; CMY subtractive → black; K = 1 − max(R′, G′, B′).
> - HSV: H angle 0–360°, S purity 0–1, V brightness 0–1.
> - Y = 0.299R + 0.587G + 0.114B; 4:2:0 keeps one Cb, Cr per 2 × 2.
> - CLUT: 256 × 3 = 768 bytes; system palette shared, application palette realised when in focus.
