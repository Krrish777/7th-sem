---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 2
syllabus_topics:
  - "vector drawing"
  - "3D drawing and rendering"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Vector Drawing, 3D Drawing and Rendering

> [!question] Likely question [predicted, not from a paper]
> "Explain vector drawing. Describe the stages of 3D drawing (modelling and scene composition) and explain the rendering techniques ray tracing, radiosity and scanline rendering." (14)
>
> **For 7 marks write:** sections 2, 3 (vector drawing elements with Diagram 1) and 6 (rendering methods with the comparison table). **For 14 marks** add 3D modelling types (4), scene composition with the worked transformation (5), the rendering pipeline (Diagram 3) and applications (8).

> [!info] Source
> Follows the professor's class notes section **2.3** (vector drawing with control points, paths, strokes and fills; 3D modelling as wireframe, surface and solid; scene composition; rendering by ray tracing, radiosity and scanline). The drawing-tool details, the transformation formula and the ray-count example are [outside prof's notes], from Tay Vaughan, *Multimedia: Making it Work* (Ch. 3, vector drawing and 3D) and Hearn & Baker, *Computer Graphics*. Bézier curves, polygon meshes, lights and texture mapping are covered in [[MMT-U1-08 Vector Graphics and 3D Graphics Programs]] and are not repeated here. Numbers were computed in Python.

## 1. Introduction
Not every image is captured by a camera. Logos, diagrams, maps, product designs and film characters are **drawn** inside the computer. Flat artwork is made with **vector drawing** programs (Illustrator, CorelDRAW, Inkscape). Objects that must be seen from any angle are built as **3D models** (Blender, 3ds Max, Maya), arranged in a scene with a camera and lights, and then **rendered** into an ordinary 2D bitmap that can be shown on screen or printed.

## 2. Definitions
> [!note] Definitions
> - **Vector drawing:** constructing 2D shapes from **control points (anchor points), paths, strokes and fills** in a 2D Cartesian (x, y) plane; the shapes are stored as coordinates and equations, not pixels. (Prof's notes 2.3)
> - **3D drawing (3D modelling):** building objects in a 3D (x, y, z) space as **wireframe, surface or solid** models, and composing them into a **scene** with camera projection and transformations. (Prof's notes 2.3)
> - **Rendering:** the computation-heavy process of generating a 2D (often photorealistic) image from a 3D scene, using **ray tracing, radiosity or scanline rasterization**. (Prof's notes 2.3)

*Example:* a car company draws its badge as a vector, models the whole car in 3D, and renders a glossy brochure picture of it without building or photographing a real car.

## 3. Vector drawing
**Elements of a vector drawing:**
1. **Anchor (control) points:** points with x, y coordinates that fix where a path goes. *Example:* a triangle has three anchor points.
2. **Paths:** lines or curves joining anchor points. An **open path** has two free ends (a wave line); a **closed path** returns to its start (a circle) and can be filled. Curved segments are controlled by **direction handles** (Bézier control points).
3. **Stroke:** the outline of a path, with colour, width and style. *Example:* a 2-pt black dashed border.
4. **Fill:** the inside of a closed path: solid colour, gradient or pattern. *Example:* a blue-to-white gradient sky.
5. **Objects and layers:** every shape is a separate object that can be selected, moved, grouped, ordered front-to-back or put on a layer.

**Drawing tools** [outside prof's notes]: pen (Bézier) tool for anchor points; shape tools (rectangle, ellipse, polygon, star); text tool (fonts are vector outlines); **boolean operations** (union, subtract, intersect) to build complex shapes from simple ones; and **transformations** (move, scale, rotate, skew).

**Process:** sketch → place anchor points with the pen tool → adjust handles to shape curves → close the path → apply stroke and fill → group and layer → export as SVG, EPS, AI or PDF, or **rasterize** to PNG/JPEG for the web.

> [!example] Draw this (Diagram 1: parts of a vector shape)

```mermaid
flowchart TD
  AP["Anchor points:<br/>x, y coordinates"]:::inp --> PA["Path: segments joining<br/>points, open or closed"]:::pro
  PA --> HD["Direction handles<br/>bend curved segments"]:::pro
  HD --> ST["Stroke: outline colour,<br/>width, dash"]:::pro
  ST --> FL["Fill: colour, gradient<br/>or pattern inside"]:::pro
  FL --> OB["Object on a layer:<br/>move, group, export"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
A vector shape is built bottom-up: points make a path, handles curve it, stroke and fill style it.
To draw it: a closed leaf shape with four square anchor points, one anchor showing its two handle lines, the outline labelled "stroke" and the inside shaded and labelled "fill".

## 4. 3D drawing: modelling
The prof's notes give three kinds of 3D model:
1. **Wireframe model:** only the **vertices and edges** (lines) of the object; no surfaces. Fast to draw and edit, but faces cannot be hidden, so the view can be ambiguous. *Example:* an architect's quick 3D sketch of a building frame.
2. **Surface model:** the edges are covered by **surfaces** (polygon faces or smooth NURBS patches) that can be shaded, hidden behind each other and textured, but the object has no inside. *Example:* a car body or a game character's skin.
3. **Solid model:** the object is a closed **volume** with inside and outside, so mass, volume and cross-sections can be computed. Built with **CSG (Constructive Solid Geometry)**: union, difference and intersection of primitives such as cubes, spheres and cylinders [outside prof's notes]. *Example:* a machine part in CAD (SolidWorks) with a hole made by subtracting a cylinder.

![[mmt-u2-3d-model-stages.png|420]]
*Figure: one 3D house at four stages: top left the wireframe (edges only), top right the surface model with shading, bottom left the texture image, and bottom right the textured, rendered result. Credit: Drummyfish, CC0, https://commons.wikimedia.org/wiki/File:Hand-painted_house_3D_model_stages.png.*

```mermaid
flowchart TD
  W["Wireframe:<br/>vertices + edges only"]:::inp --> W1["Fast but ambiguous:<br/>no hidden lines"]:::bad
  W1 -->|"add faces"| S["Surface model:<br/>polygons or NURBS patches"]:::pro
  S --> S1["Gives shading, texture,<br/>hidden-surface removal"]:::pro
  S1 -->|"close the volume"| SO["Solid model:<br/>inside + outside, CSG"]:::out
  SO --> SO1["Gives volume, mass,<br/>cross-sections: CAD"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Each model type adds information to the one before it; the box under each says what that information makes possible.

## 5. 3D drawing: scene composition
Once objects are modelled, they are placed in a scene (prof's notes: camera projection, transformations):
- **Transformations:** every object is moved (**translation**), turned (**rotation**) and resized (**scaling**) from its own coordinates into the shared **world coordinates**. Rotation of a point (x, y) by angle θ about the origin: **x′ = x cos θ − y sin θ, y′ = x sin θ + y cos θ**, where θ is measured anticlockwise. *Worked (computed):* rotating (2, 0) by θ = 90° gives (0, 2): the point swings from the x-axis to the y-axis. In 3D the same is done about the x, y or z axis with 4 × 4 **homogeneous matrices**.
- **Camera and projection:** a virtual camera has a position, direction and field of view. **Perspective projection** makes far objects smaller (realistic views; formula in U1-08). **Orthographic (parallel) projection** keeps sizes equal at any depth (engineering drawings: front, top and side views).
- **Lights and materials:** light sources and surface properties (colour, shininess, transparency) are set before rendering.

## 6. Rendering
Rendering decides the colour of every pixel of the final image. The three methods in the prof's notes:

### 6.1 Scanline rasterization
The scene's polygons are projected onto the screen, then the image is filled **one horizontal line (scan line) at a time**; for each pixel the nearest polygon is kept using a **depth (z-) buffer**, and its colour comes from a shading model (flat, Gouraud, Phong). Reflections and true shadows need extra tricks.
*Example:* every video game frame, 60 times a second, on a GPU.

### 6.2 Ray tracing
For every pixel, a **view (primary) ray** is fired from the camera through that pixel into the scene. At the first object it hits, **shadow rays** are sent to each light (blocked → the point is in shadow), and **reflected and refracted rays** are traced further for mirrors and glass. The colours found along the way give the pixel colour.
*Worked (computed):* a 1920 × 1080 frame needs 2,073,600 primary rays; with one shadow ray to each of 2 lights that is at least **6,220,800 rays per frame**, before any reflections. A 90-minute film at 24 frames/s has 129,600 frames, so render farms are used.
*Example:* reflections in glass and metal in animated films and product shots.

![[mmt-u2-ray-trace-diagram.png|420]]
*Figure: ray tracing: a view ray goes from the camera through one pixel of the image grid to the sphere; a shadow ray from that point to the light decides whether the point is lit; a ray hitting the floor in the sphere's shadow cannot reach the light. Credit: Henrik, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Ray_trace_diagram.svg.*

> [!example] Draw this (Diagram 2: ray-tracing algorithm for one pixel)

```mermaid
flowchart TD
  P["For each pixel"]:::inp --> V["Fire view ray from<br/>camera through pixel"]:::pro
  V --> H{"Ray hits<br/>an object?"}:::dec
  H -->|"no"| BG["Pixel = background"]:::out
  H -->|"yes"| SH["Shadow ray to each light:<br/>lit or in shadow"]:::pro
  SH --> RF["Reflected and refracted<br/>rays traced again"]:::pro
  RF --> C["Add up colours:<br/>pixel colour"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
One loop per pixel: hit test, shadow test, then recursion for mirrors and glass.
To draw it: the camera, a grid for the image plane, a sphere and a light bulb, with a red view ray through one grid cell to the sphere and a blue shadow ray from the sphere to the bulb.

![[mmt-u2-ray-traced-glasses.png|420]]
*Figure: a ray-traced still life: refraction through the glasses and liquids, reflections on the glass surfaces and the see-through blue dice are the effects ray tracing computes and scanline rendering cannot. Credit: Gilles Tran, Public domain, https://commons.wikimedia.org/wiki/File:Glasses_800_edit.png.*

### 6.3 Radiosity
Radiosity models **diffuse inter-reflection**: light that bounces from one matt surface to another. All surfaces are divided into small **patches**; the energy exchanged between every pair of patches (their **form factor**) is computed and the equations are solved until the light settles. The result does **not depend on the camera**, so once computed the scene can be viewed from any angle.
*Example:* an architectural interior where a sunlit red carpet gives the white walls a soft reddish glow and the corners have soft shadows.

![[mmt-u2-radiosity-scene.png|420]]
*Figure: a room rendered with radiosity: light from the ceiling lamps and the desk lamp bounces off the walls, so walls and corners are softly and unevenly lit and the desk lamp throws a warm glow onto the wall behind it. Credit: David Bařina, Kamil Dudka, Jakub Filák, Lukáš Hefka, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Radiosity_-_RRV,_step_79.png.*

### 6.4 Comparison of rendering methods

| Basis | Scanline | Ray tracing | Radiosity |
|---|---|---|---|
| Works by | Filling polygons line by line with a z-buffer | Tracing rays from camera into scene | Solving light exchange between surface patches |
| Light effects | Direct light; shadows need tricks | Sharp shadows, mirror reflection, refraction | Soft shadows, colour bleeding, diffuse bounce |
| Depends on viewpoint? | Yes | Yes | No (computed once for the scene) |
| Speed | Very fast, real time | Slow; GPUs now do it in real time for games | Very slow to compute, fast to view afterwards |
| Weakness | Less realistic | Poor at diffuse bounce light | No mirror reflections |
| Used in | Games, CAD previews, VR | Films, product renders | Architecture, interior lighting |

## 7. The 3D drawing-to-image pipeline

> [!example] Draw this (Diagram 3: from 3D model to rendered image)

```mermaid
flowchart TD
  M["Model: wireframe,<br/>surface or solid"]:::inp --> T["Transform into world:<br/>move, rotate, scale"]:::pro
  T --> L["Add lights and<br/>materials"]:::pro
  L --> CA["Place camera:<br/>perspective or orthographic"]:::pro
  CA --> R{"Render method?"}:::dec
  R -->|"real time"| SC["Scanline + z-buffer"]:::pro
  R -->|"photoreal"| RT["Ray tracing or<br/>radiosity"]:::pro
  SC --> IMG["2D bitmap: frame,<br/>still or print"]:::out
  RT --> IMG
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The choice of renderer is a speed-versus-realism decision taken at the end of the pipeline.
To draw it: a column of boxes with the decision diamond splitting into two boxes that rejoin at the final image.

## 8. Vector drawing vs 3D drawing

| Basis | Vector drawing | 3D drawing and rendering |
|---|---|---|
| Space | 2D: x, y | 3D: x, y, z |
| Building blocks | Anchor points, paths, strokes, fills | Vertices, edges, faces, solids |
| Viewing | One fixed view | Any camera angle |
| Output | Drawn directly at any size | Must be rendered to a bitmap |
| Computation | Light | Heavy (rays, patches) |
| Programs | Illustrator, CorelDRAW, Inkscape | Blender, 3ds Max, Maya, SolidWorks |
| Example | A company logo | A car advertisement still |

## 9. Advantages and limitations

| | Advantages | Limitations |
|---|---|---|
| Vector drawing | Sharp at any size; small files; every object stays editable | Unsuitable for photographs; complex art needs thousands of objects |
| 3D drawing | One model gives every view; realistic images without a photo shoot; models can be reused and animated | Modelling needs skill and time; rendering needs powerful hardware and hours per frame |

## 10. Applications
- **Vector drawing:** logos and branding, fonts, icons (SVG), maps, infographics, technical illustrations and printed signage.
- **3D drawing and rendering:** animated films and visual effects, video games and VR, architectural walkthroughs, product design and advertising, engineering CAD, medical visualisation.

## 11. Conclusion
Vector drawing builds 2D artwork from anchor points, paths, strokes and fills, so it stays sharp at any size and every object remains editable. 3D drawing models objects as wireframes, surfaces or solids, places them in a scene by transformations (rotating (2, 0) by 90° gives (0, 2)) and views them through a camera. Rendering then turns the scene into a bitmap: scanline for real-time speed, ray tracing for reflections, refraction and sharp shadows (at least 6.2 million rays for one 1080p frame with two lights), and radiosity for soft, bounced indoor light.

> [!tip] Remember
> - Vector: anchor points → paths (open/closed) → stroke + fill → objects/layers.
> - 3D models: wireframe (edges), surface (faces), solid (volume, CSG).
> - Rendering: scanline (fast, z-buffer), ray tracing (reflection, refraction, shadows), radiosity (diffuse bounce, view-independent).
