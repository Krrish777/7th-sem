---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 1
syllabus_topics:
  - "shading"
  - "anti-aliasing"
  - "morphing"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Shading, Anti-aliasing and Morphing

> [!question] Asked: GU paper T-11682 (2025), Q1(b), 2 marks
> "Why is anti-aliasing needed in digital graphics?"
> **For 2 marks write:** the box "Why anti-aliasing is needed" in section 4.2: a pixel grid cannot show a slanted edge exactly, so edges look jagged ("jaggies"); anti-aliasing blends edge pixels with the background so edges look smooth.
>
> **Likely 14-mark question [predicted, not from a paper]:** "Explain flat, Gouraud and Phong shading. What is aliasing and how is it removed by anti-aliasing? Describe the process of morphing with an example." (14)
> **For 7 marks write** any one technique fully: shading (3), anti-aliasing (4) or morphing (5). **For 14 marks** write all three with the worked numbers and the comparison tables.

> [!info] Source
> Follows the professor's class notes section **1.12** (shading: flat, Gouraud, Phong; anti-aliasing: blending edge pixels, SSAA, MSAA; morphing: mesh warping plus cross-dissolving). The Phong reflection formula, the Gouraud interpolation example, the causes of aliasing and the morphing formulas are [outside prof's notes], from Hearn & Baker, *Computer Graphics* and Tay Vaughan, *Multimedia: Making it Work* (Ch. 5, morphing). All numbers were computed in Python.

## 1. Introduction
Three rendering problems decide whether computer graphics look real. A 3D object with one colour everywhere looks flat, so the computer must work out how bright each point is under the lights (**shading**). A slanted edge drawn on a grid of square pixels looks like a staircase, so its edge pixels must be blended (**anti-aliasing**). And to turn one image smoothly into another, as in film special effects, shapes must be warped and colours blended together (**morphing**).

## 2. Definitions
> [!note] Definitions
> - **Shading** calculates the colour and brightness of a surface from the light sources and the **surface normals** (unit vectors perpendicular to the surface). Common models: flat, Gouraud and Phong shading. (Prof's notes 1.12)
> - **Anti-aliasing** is a signal-processing technique that removes jagged stair-step edges ("jaggies") on diagonal lines and curves by blending edge-pixel colours with the background colour, e.g. supersampling (SSAA) and multisampling (MSAA). (Prof's notes 1.12)
> - **Morphing** is a special-effects transformation that smoothly changes one image or 3D shape into another by combining geometric **warping** (aligning corresponding control points) with colour **cross-dissolving**. (Prof's notes 1.12)

## 3. Shading
### 3.1 Light-reflection model behind shading [outside prof's notes: Hearn & Baker]
Brightness at a point is computed with the **Phong reflection model**:

**I = kₐIₐ + I_L [k_d (N·L) + k_s (R·V)ⁿ]**

- **I**: brightness of the point (0 to 1).
- **kₐIₐ**: **ambient** part: kₐ is the surface's ambient coefficient, Iₐ the background light, so no point is pure black.
- **I_L**: intensity of the light source.
- **k_d (N·L)**: **diffuse** part (Lambert's law): N is the surface normal, L the direction to the light; N·L = cos θ, so a surface facing the light is brightest.
- **k_s (R·V)ⁿ**: **specular** part (the shiny highlight): R is the reflected light direction, V the direction to the viewer, n the shininess (large n = small, sharp highlight).

**Worked example (computed):** kₐ = 0.1, Iₐ = 1, I_L = 1, k_d = 0.6, k_s = 0.3, n = 20; light at 30° from the normal (N·L = cos 30° = 0.866); viewer 10° from the reflected ray (R·V = cos 10°).
I = 0.1 + 0.6 × 0.866 + 0.3 × (cos 10°)²⁰ = 0.1 + 0.520 + 0.221 = **0.840**. If the viewer moves to 25° from R, the specular term falls to 0.3 × (cos 25°)²⁰ = **0.042**: the highlight almost disappears, which is why highlights are small bright spots.

```mermaid
flowchart TD
  S["Light source shines<br/>on point with normal N"]:::inp --> A["Ambient: ka Ia,<br/>even background light"]:::pro
  A -->|"plus"| D["Diffuse: kd N·L,<br/>depends on angle to light"]:::pro
  D -->|"plus"| SP["Specular: ks R·V^n,<br/>shiny highlight"]:::pro
  SP --> I["Brightness I =<br/>sum of the three"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The three parts of the reflection model add up to the brightness of one point.

![[mmt-u1-phong-components-version-4.png|420]]
*Figure: the Phong reflection model: ambient (flat dark base) + diffuse (shading by angle to the light) + specular (small white highlights) = the final shiny object. Credit: Brad Smith, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Phong_components_version_4.png.*

### 3.2 Flat shading
One colour per polygon: the brightness is computed **once**, using the polygon's single normal, and the whole face is filled with it. *Example:* a low-poly sphere looks faceted like a cut gem. Fastest; used for low-power devices and deliberately "low-poly" art.

### 3.3 Gouraud shading
Computes brightness **at each vertex** (using vertex normals averaged from neighbouring faces) and **interpolates** the intensities linearly across the polygon. *Example (computed):* along an edge from vertex A (intensity 200) to vertex B (80), the pixels at ¼, ½ and ¾ of the way get 170, 140 and 110. Smooth, fast, but a highlight that falls in the middle of a large polygon is missed or smeared, because only vertex values exist.

### 3.4 Phong shading
**Interpolates the surface normals** across the polygon and computes the reflection model **at every pixel**. *Example:* a shiny teapot shows a crisp round specular highlight even if the highlight falls inside a single polygon. Most realistic of the three; more computation per pixel (standard on modern GPUs).

> [!example] Draw this (Diagram 1: flat vs Gouraud vs Phong)

```mermaid
flowchart TD
  M["Polygon mesh<br/>+ lights"]:::inp --> F["Flat: 1 normal per face,<br/>1 colour per polygon;<br/>faceted look"]:::bad
  F -->|"more realistic"| G["Gouraud: light at vertices,<br/>interpolate colours;<br/>smooth, weak highlights"]:::dec
  G -->|"more realistic"| PH["Phong: interpolate normals,<br/>light every pixel;<br/>sharp highlights"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: three spheres side by side: one with visible facets, one smooth with a blurred highlight, one smooth with a sharp white highlight.

![[mmt-u1-d3d-shading-modes.png|380]]
*Figure: the same cylinder with flat shading (left: each polygon one shade, visible vertical bands) and Gouraud shading (right: intensities interpolated, so the surface looks smooth). Credit: Lukáš Buričin, Public domain, https://commons.wikimedia.org/wiki/File:D3D_Shading_Modes.png.*

| Basis | Flat | Gouraud | Phong |
|---|---|---|---|
| Lighting computed | Once per polygon | At each vertex | At each pixel |
| Interpolated | Nothing | Colour (intensity) | Surface normal |
| Look | Faceted | Smooth; highlights weak or smeared | Smooth with crisp highlights |
| Cost | Lowest | Low | Highest |
| Use | Low-poly art, previews | Older games, real-time on weak hardware | Modern games, film rendering |

## 4. Anti-aliasing
### 4.1 What aliasing is [outside prof's notes: Hearn & Baker]
**Aliasing** is the distortion that appears when a continuous signal is sampled too coarsely. A screen samples a continuous image once per pixel; a slanted edge falls partly across some pixels, but each pixel can only be "in" or "out", so the edge becomes a **staircase**. In sampling terms, the edge contains detail finer than half the pixel rate (the Nyquist limit), and that detail shows up as false patterns. Forms of aliasing:
- **Jaggies:** stair-steps on lines and curves. *Example:* a diagonal line in MS Paint.
- **Moiré patterns:** false wavy patterns in fine textures. *Example:* a striped shirt on TV.
- **Temporal aliasing:** wrong motion between frames. *Example:* car wheels that seem to spin backwards on video.

![[mmt-u1-aliased.png|260]]
*Figure: aliasing: a checkerboard receding into the distance, drawn with one sample per pixel; far away the squares become false wavy (moiré) patterns and jagged edges. Credit: Loisel at English Wikipedia, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Aliased.png.*

![[mmt-u1-antialiased.png|260]]
*Figure: the same checkerboard with anti-aliasing: distant squares blend smoothly into grey instead of forming false patterns. Credit: Loisel, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Antialiased.png.*

### 4.2 Why anti-aliasing is needed (Q1(b))
> [!note] Why anti-aliasing is needed
> A pixel grid cannot show a slanted or curved edge exactly, so edges, text and thin lines look jagged and flicker as they move. Anti-aliasing is needed to make them look smooth and natural, keep small text readable and remove shimmering in moving images, by giving each edge pixel a colour between the object and the background in proportion to how much of the pixel the object covers.

### 4.3 Techniques
1. **Area sampling (coverage blending):** colour each edge pixel by the fraction of it the shape covers. *Example (computed):* a black line covering 40% of a white pixel gives 0.4 × 0 + 0.6 × 255 = **153** (mid-grey).
2. **Supersampling (SSAA):** render the image at a higher resolution, e.g. 4 samples per pixel, then average each group of samples to one pixel. Best quality, highest cost. *Example (computed):* 4× SSAA at 1920 × 1080 computes 8,294,400 samples per frame instead of 2,073,600.
3. **Multisampling (MSAA):** takes several coverage samples per pixel but runs the expensive shading **once per pixel**; only edge pixels get extra work. Nearly SSAA quality at much lower cost; standard in games.
4. **Post-process filters [outside prof's notes]:** FXAA and similar blur detected edges in the finished image; cheap but slightly soft.

> [!example] Draw this (Diagram 2: supersampling one pixel)

```mermaid
flowchart TD
  E["Slanted edge over<br/>a pixel"]:::inp --> S["Take 4 samples<br/>inside the pixel"]:::pro
  S --> C["Count samples inside<br/>the shape: e.g. 2 of 4"]:::pro
  C --> A["Average: pixel = 50%<br/>object + 50% background"]:::pro
  A --> R["Smooth grey edge<br/>instead of a step"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: a square pixel with 4 dots in a 2 × 2 grid, a diagonal edge passing through it, two dots shaded; the pixel coloured grey.

![[mmt-u1-supersampling.png|380]]
*Figure: supersampling one pixel: four sample positions inside the pixel (top) pick up background, yellow and brown; the four sampled colours (middle) are averaged to the colour displayed (bottom). Credit: Parcly Taxel, FAL, https://commons.wikimedia.org/wiki/File:Supersampling.svg.*

| Basis | Supersampling (SSAA) | Multisampling (MSAA) | Area sampling |
|---|---|---|---|
| Samples per pixel | Several, all fully shaded | Several coverage samples, one shade | Exact covered fraction |
| Quality | Best (also smooths textures) | Very good on edges | Good for lines and text |
| Cost | Highest (4× SSAA = 4× work) | Moderate | Low for simple shapes |
| Use | Offline rendering, screenshots | Real-time games | Font and line rendering |

## 5. Morphing
### 5.1 Process
1. **Choose source and target:** image A (start) and image B (end). *Example:* a man's face (A) and a lion's face (B).
2. **Mark corresponding control points (or feature lines):** eye corners, nose tip, mouth corners on both images, so the software knows which feature becomes which.
3. **Warp (geometric mesh warping):** for each in-between frame at time t (0 → 1), move every control point to the intermediate position **P(t) = (1 − t)·P_A + t·P_B**, and stretch both images so their features line up at that position.
4. **Cross-dissolve:** blend the two warped images' colours: **C(t) = (1 − t)·C_A + t·C_B**.
5. **Repeat for all frames** and play them as a sequence.

**Worked example (computed):** an eye corner moves from x = 100 in A to x = 140 in B, and a pixel's grey value goes from 50 to 250. At t = 0.25: x = 0.75 × 100 + 0.25 × 140 = **110**, grey = 0.75 × 50 + 0.25 × 250 = **100**; at t = 0.5: x = 120, grey = 150. A 2-second morph at 25 fps needs 50 frames.

> [!example] Draw this (Diagram 3: morphing pipeline)

```mermaid
flowchart TD
  A["Image A: source"]:::inp --> CP["Mark matching<br/>control points"]:::pro
  B["Image B: target"]:::inp --> CP
  CP --> W["Warp both to<br/>P = 1-t PA + t PB"]:::pro
  W --> X["Cross-dissolve colours<br/>C = 1-t CA + t CB"]:::pro
  X --> F["Frames t = 0 to 1:<br/>A turns into B"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: face A and face B on top with matching dots joined by lines, then a row of three small in-between faces at t = 0.25, 0.5, 0.75.

**Why both steps are needed:** cross-dissolve alone gives a "ghost" double image (two noses visible at once); warping alone only distorts A. Together, features move into place while colours blend.

**Types:** 2D image morphing (photos, video frames) and 3D morphing (one mesh turns into another; vertices interpolated).

*Examples:* Michael Jackson's *Black or White* music video (1991), where faces morph into each other; the liquid-metal T-1000 in *Terminator 2* (1991); "age progression" apps that morph a face from young to old.

## 6. Advantages and limitations

| Technique | Advantages | Limitations |
|---|---|---|
| Shading | Gives 3D depth and realism from simple meshes | Phong per-pixel cost; realistic shadows need extra methods |
| Anti-aliasing | Smooth edges, readable text, no shimmer | Extra computation and memory; slight blurring |
| Morphing | Smooth, striking transitions; few inputs needed | Manual control-point placement; poor matches give ghosting |

## 7. Applications
- **Shading:** games, animated films, product renders, CAD visualisation.
- **Anti-aliasing:** font rendering on every screen, games, maps, charts, printing.
- **Morphing:** film and advertising special effects, music videos, face-ageing and forensic apps, educational transitions (a caterpillar into a butterfly).

## 8. Conclusion
Shading computes surface brightness from lights and normals: flat shading uses one colour per polygon, Gouraud shading interpolates vertex intensities, and Phong shading interpolates normals and lights every pixel for crisp highlights. Anti-aliasing is needed because a pixel grid turns slanted edges into jaggies; supersampling, multisampling and coverage blending give edge pixels in-between colours. Morphing changes one image into another by warping matched control points and cross-dissolving colours frame by frame.

> [!tip] Remember
> - I = kₐIₐ + I_L[k_d(N·L) + k_s(R·V)ⁿ]; example I = 0.840.
> - Flat = 1 colour/face; Gouraud = interpolate colour; Phong = interpolate normal.
> - Aliasing = undersampling → jaggies; fix with SSAA, MSAA, coverage (40% → 153).
> - Morph = warp P(t) + cross-dissolve C(t).
