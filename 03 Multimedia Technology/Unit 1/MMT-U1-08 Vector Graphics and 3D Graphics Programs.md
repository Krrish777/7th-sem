---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 1
syllabus_topics:
  - "vector graphics"
  - "3D graphics programs"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Vector Graphics and 3D Graphics Programs

> [!question] Likely question [predicted, not from a paper]
> "What are vector graphics? Compare vector and bitmap images. Explain how 3D graphics programs construct objects using polygon meshes, NURBS, lighting, cameras and texture mapping." (14)
>
> **For 7 marks write:** sections 2, 3 (vector primitives), 5 (resolution independence) and 6 (vector vs bitmap table). **For 14 marks** add the Bézier curve with its worked point (4) and the whole 3D section (7, 8) with the pipeline diagram.

> [!info] Source
> Follows the professor's class notes section **1.12** (vector graphics; 3D graphics programs) with the rendering methods from section **2.3**. The Bézier formula, the perspective-projection formula, mesh terms (vertex, edge, face) and the light types are [outside prof's notes], from Tay Vaughan, *Multimedia: Making it Work* (Ch. 3, images and 3D), and Hearn & Baker, *Computer Graphics* (standard graphics text). Sizes and the worked points were computed in Python.

## 1. Introduction
A computer can hold a picture in two ways: as a grid of coloured dots (**bitmap**) or as a list of shapes described by mathematics (**vector**). Logos, fonts, maps and diagrams are usually vector, because they must stay sharp at any size. When the shapes are extended into three dimensions and lit by virtual lamps and filmed by a virtual camera, we get **3D graphics**, used in games, films and product design.

## 2. Definitions
> [!note] Definitions
> - **Vector graphics** represent images using mathematical primitives (points, lines, Bézier curves, polygons) defined by equations. They are resolution-independent (scale without pixelation) and compact in file size. (Prof's notes 1.12)
> - **Bitmap (raster) graphics** store an image as a 2D grid of **pixels** (picture elements), each with a colour value.
> - **3D graphics programs** construct virtual objects in a 3D coordinate space (x, y, z) through polygon-mesh modelling, NURBS surfaces, lighting placement, camera set-up and texture mapping. (Prof's notes 1.12)

## 3. Vector graphics: primitives and attributes
1. **Point:** a position (x, y). *Example:* the centre of a circle at (50, 50).
2. **Line:** defined by two end points. *Example:* a line from (0, 0) to (100, 40).
3. **Curve (Bézier):** defined by end points and control points (section 4). *Example:* the curved outline of the letter "S" in a font.
4. **Polygon:** a closed chain of lines. *Example:* a triangle (0, 0), (60, 0), (30, 50).
5. **Shapes built from these:** rectangle, circle, ellipse. *Example:* a circle stored as "centre (50, 50), radius 40" instead of thousands of pixels.
6. **Attributes:** stroke (outline colour and width), fill (colour, gradient or pattern), and transforms (move, scale, rotate). *Example:* "fill red, stroke black 2 px".

The image file is a **display list**: a list of these objects. To show it, the program **rasterises** it, i.e. computes which pixels each shape covers at the current screen size. Common formats: SVG, AI (Illustrator), EPS, PDF, CDR (CorelDRAW).

```mermaid
flowchart TD
  VG["Vector image =<br/>list of objects"]:::inp --> L
  subgraph L ["Primitives"]
  direction TB
  p["Point: x, y"] ~~~ l["Line: two<br/>end points"] ~~~ c["Bézier curve: ends<br/>+ control points"] ~~~ g["Polygon: closed<br/>chain of lines"] ~~~ a["Attributes: stroke,<br/>fill, transform"]
  end
  class L pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The building blocks of a vector drawing, from the simplest (point) to the attributes that style them.

## 4. Bézier curves [outside prof's notes: formula from Hearn & Baker]
A **cubic Bézier curve** has two end points P₀, P₃ and two control points P₁, P₂ that pull the curve towards them without lying on it:

**B(t) = (1 − t)³P₀ + 3(1 − t)²t P₁ + 3(1 − t)t² P₂ + t³P₃, for 0 ≤ t ≤ 1**

where t is the parameter running from the start (t = 0 gives P₀) to the end (t = 1 gives P₃), and the four weights always add up to 1.

**Worked point (computed):** P₀ = (0, 0), P₁ = (1, 2), P₂ = (3, 2), P₃ = (4, 0), t = 0.5. Weights: (0.5)³ = 0.125, 3(0.5)²(0.5) = 0.375, 0.375, 0.125.
x = 0.125·0 + 0.375·1 + 0.375·3 + 0.125·4 = **2.0**; y = 0.125·0 + 0.375·2 + 0.375·2 + 0.125·0 = **1.5**. The midpoint of the curve is (2, 1.5): it rises towards the control points but never reaches their height 2.

> [!example] Draw this (Diagram 1: cubic Bézier curve)

```mermaid
flowchart TD
  P0["P0 = 0,0<br/>start point"]:::inp --> P1["P1 = 1,2<br/>control point"]:::dec
  P1 --> P2["P2 = 3,2<br/>control point"]:::dec
  P2 --> P3["P3 = 4,0<br/>end point"]:::inp
  P3 --> B["Curve passes P0 and P3;<br/>at t = 0.5 it is at 2, 1.5"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: mark the four points on x–y axes, join them with dashed lines (the control polygon), and draw a smooth arch from P₀ to P₃ through (2, 1.5).

![[mmt-u1-bezier-curve.png|380]]
*Figure: a cubic Bézier curve: it starts at P₀ and ends at P₃; the dashed control polygon through P₁ and P₂ shows how the control points pull the curve without the curve passing through them. Credit: MarianSigler, Public domain, https://commons.wikimedia.org/wiki/File:Bezier_curve.svg.*

## 5. Resolution independence and file size
- **Resolution-independent:** the equations are recomputed at every size, so a vector logo is sharp on a business card and on a billboard. A bitmap enlarged shows square pixels (**pixelation**).
- **Compact:** a vector file stores the description, not every pixel. *Example (computed):* a 1000 × 1000 bitmap at 24 bits/pixel is 3 MB uncompressed and a 4000 × 4000 one is 48 MB, but a vector circle is the same few dozen bytes at any size.
- **Easy editing:** each object stays separate and can be moved or recoloured. *Example:* changing a logo's colour from blue to red in one click.

```mermaid
flowchart TD
  D["Vector description:<br/>circle, centre, radius"]:::inp --> R1["Rasterise at<br/>100 x 100 px"]:::pro
  D --> R2["Rasterise at<br/>4000 x 4000 px"]:::pro
  R1 --> S1["Sharp small image"]:::out
  R2 --> S2["Sharp large image"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
One description rendered at two sizes: both are sharp because the pixels are recomputed each time.

![[mmt-u1-bitmap-vs-svg.png|380]]
*Figure: the same letter enlarged: the raster (bitmap) version on the left shows square pixels and jagged edges, while the vector (SVG) version on the right stays smooth because it is recomputed from its curves. Credit: Yug, modifications by Cfaerber et al., CC BY-SA 2.5, https://commons.wikimedia.org/wiki/File:Bitmap_VS_SVG.svg.*

## 6. Vector vs bitmap graphics

| Basis | Vector graphics | Bitmap (raster) graphics |
|---|---|---|
| Stored as | Mathematical objects (points, lines, curves, polygons) | Grid of pixels with colour values |
| Scaling | Resolution-independent, no pixelation | Pixelates when enlarged |
| File size | Small; depends on number of objects | Large; depends on width × height × bit depth |
| Best for | Logos, fonts, maps, diagrams, CAD | Photographs, scanned images, realistic scenes |
| Editing | Per object | Per pixel |
| Display | Must be rasterised first | Shown directly |
| Formats | SVG, AI, EPS, CDR | BMP, JPEG, PNG, GIF, TIFF |
| Tools | Illustrator, CorelDRAW, Inkscape | Photoshop, GIMP |

## 7. 3D graphics programs
### 7.1 3D coordinate space
Every object lives in a 3D space with axes **x** (left–right), **y** (up–down) and **z** (depth). A point is (x, y, z). *Example:* the corner of a virtual table at (1.2, 0.75, 0.6) metres.

### 7.2 Modelling: building the object
1. **Polygon mesh modelling:** the surface is made of flat polygons (usually triangles or quads) joined at shared corners. Terms: **vertex** (a corner point), **edge** (a line between two vertices), **face** (a polygon bounded by edges). *Example:* a cube has 8 vertices, 12 edges and 6 faces (12 triangles if each square is split). Smooth objects need many small faces: a game character may have 20,000–100,000 triangles.
2. **NURBS surfaces (Non-Uniform Rational B-Splines):** smooth mathematical surfaces controlled by a grid of control points with weights; they represent exact curves such as circles. *Example:* a car body or a yacht hull in industrial design.
3. Other methods [outside prof's notes]: **extrusion** (push a 2D shape into depth, e.g. 3D text), **lathe/revolve** (spin a profile around an axis, e.g. a wine glass), and **primitives** (cube, sphere, cylinder).

> [!example] Draw this (Diagram 2: polygon mesh hierarchy)

```mermaid
flowchart TD
  V["Vertices: corner<br/>points x, y, z"]:::inp --> E["Edges: lines joining<br/>two vertices"]:::pro
  E --> F["Faces: triangles or<br/>quads bounded by edges"]:::pro
  F --> M["Mesh: all faces form<br/>the object surface"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: a cube in perspective; label one corner "vertex", one line "edge" and one square "face".

![[mmt-u1-mesh-overview.png|420]]
*Figure: how a polygon mesh is built: vertices (points) → edges (lines) → faces (triangles) → polygons → surfaces → the finished box. Credit: Rchoetzlein at English Wikipedia (vector derivative), CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Mesh_overview.svg.*

![[mmt-u1-dolphin-triangle-mesh.png|380]]
*Figure: a real triangle mesh: the dolphin's surface is made of hundreds of flat triangles; smaller triangles are used where the shape curves sharply (snout and fins). Credit: en:User:Chrschn, Public domain, https://commons.wikimedia.org/wiki/File:Dolphin_triangle_mesh.png.*

### 7.3 Lighting placement
Virtual lights decide brightness and shadows: **point light** (a bulb shining in all directions), **directional light** (the sun: parallel rays), **spotlight** (a cone), and **ambient light** (a low, even fill so shadows are not pure black). *Example:* a product render with one key light, one fill light and a back light.

### 7.4 Camera set-up
A virtual camera has a position, a direction and a focal length (field of view). Its **perspective projection** maps 3D points to the 2D image: **x′ = f·x / z, y′ = f·y / z**, where f is the focal length and z the depth. *Example (computed):* with f = 1, the point (2, 1, 4) appears at (0.5, 0.25); moved twice as far to (2, 1, 8) it appears at (0.25, 0.125), half the size. That is why distant objects look smaller.

### 7.5 Texture mapping
A 2D image (**texture**) is wrapped onto the 3D surface. Each vertex gets **UV coordinates** saying which point of the texture belongs there. *Example:* a brick photograph wrapped on a plain box makes a brick wall without modelling each brick.

![[mmt-u1-texturedm1a2.png|380]]
*Figure: texture mapping: model 1 is the bare mesh with flat colours per part; model 2 is the same mesh with camouflage and detail images wrapped on its surfaces. Credit: Anynobody, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Texturedm1a2.png.*

### 7.6 Rendering (Prof's notes 2.3)
**Rendering** turns the 3D scene into a 2D image: **scanline rasterisation** (fast, used in games), **ray tracing** (follows light rays for reflections and shadows, used in films) and **radiosity** (diffuse light bouncing between surfaces, used for interiors).

## 8. The 3D production pipeline
```mermaid
flowchart TD
  MO["1. Model: polygon mesh<br/>or NURBS"]:::inp --> TX["2. Texture: UV map<br/>and materials"]:::pro
  TX --> LI["3. Light: point, sun,<br/>spot, ambient"]:::pro
  LI --> CA["4. Camera: position,<br/>focal length"]:::pro
  CA --> AN["5. Animate:<br/>optional"]:::pro
  AN --> RE["6. Render: scanline,<br/>ray tracing, radiosity"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The order in which a 3D program is used, from modelling to the final rendered frame.

**3D graphics programs:** Autodesk Maya and 3ds Max (film, games), Blender (free, open source), Cinema 4D (motion graphics), AutoCAD and SolidWorks (engineering, CAD).

| Basis | 2D vector graphics | 3D graphics |
|---|---|---|
| Coordinates | x, y | x, y, z |
| Objects | Lines, curves, polygons | Meshes, NURBS surfaces |
| Extra elements | Fill and stroke | Lights, camera, textures, materials |
| Output | Drawn directly | Must be rendered (seconds to hours per frame) |
| Example | Company logo | Animated film character |

## 9. Advantages and limitations

| | Advantages | Limitations |
|---|---|---|
| Vector | Sharp at any size; small files; easy to edit | Poor for photographs; must be rasterised; complex art means many objects |
| 3D | Any view from one model; realistic images; reusable assets | Heavy computation (render time); needs skilled modellers; costly software and GPUs |

## 10. Applications
- **Vector:** logos and branding, fonts (TrueType outlines are Bézier curves), maps and signage, web icons (SVG), technical diagrams.
- **3D:** games, animated films and visual effects, architectural walkthroughs, product design and CAD, medical visualisation of CT data, virtual reality.

## 11. Conclusion
Vector graphics store images as mathematical primitives (points, lines, Bézier curves, polygons), so they scale without pixelation and stay small, which suits logos and diagrams; bitmaps suit photographs. A cubic Bézier curve such as P₀(0, 0)…P₃(4, 0) passes (2, 1.5) at t = 0.5. 3D graphics programs extend this to x, y, z space: objects are modelled as polygon meshes or NURBS surfaces, then lit, viewed through a perspective camera, textured and finally rendered.

> [!tip] Remember
> - Vector = equations, resolution-independent, small; bitmap = pixels, photos.
> - Cubic Bézier: B(t) = (1−t)³P₀ + 3(1−t)²tP₁ + 3(1−t)t²P₂ + t³P₃.
> - 3D: mesh (vertex, edge, face) or NURBS → texture (UV) → lights → camera (x′ = fx/z) → render.
