---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 4
syllabus_topics:
  - "desktop virtual reality"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Desktop Virtual Reality

> [!question] Asked: GU paper T-11682 (2025), Q8(a), 7 marks
> "Define desktop virtual reality. Describe its features, advantages, limitations and applications in various multimedia systems."
>
> **For 7 marks write:** sections 2 (definition), 5 (features), 8 (advantages and limitations) and 9 (applications), with Diagram 1. **For 14 marks** add the components (3), the working loop (4), the types of VR with the comparison table (6), the worked numbers (7) and the conclusion.

> [!info] Source
> Follows the professor's class notes section 4.3 (desktop VR = non-immersive VR: a 3D interactive virtual environment on a conventional high-resolution monitor without an HMD; navigation and manipulation with mouse, keyboard, spaceball or joystick; lower immersion but cost-effective, comfortable for long sessions; used in CAD, architectural walkthroughs and 3D gaming). The three-way classification of VR, fish-tank VR, VRML/X3D/WebXR, the component list and the numbers are [outside prof's notes], from Tay Vaughan, *Multimedia: Making it Work* (3D and VR chapter) and Koegel Buford, *Multimedia Systems* (virtual reality chapter). Numbers computed in Python.

## 1. Introduction
**Virtual reality (VR)** is a computer-generated 3D world that the user can explore and change in real time. Full VR needs a head-mounted display (HMD), trackers and a powerful computer, which are costly and tiring. **Desktop VR** brings the same 3D, interactive world to an ordinary PC: the monitor becomes a **"window on the world"**, and the mouse, keyboard or joystick move the user through it. It is the most widely used form of VR, because almost every computer can run it.

## 2. Definition
> [!note] Definition: Desktop virtual reality
> **Desktop virtual reality** (non-immersive VR) is a form of virtual reality in which a 3D, interactive virtual environment is displayed on a conventional high-resolution computer monitor, without a head-mounted display, and the user navigates through it and manipulates its 3D objects in real time using ordinary input devices such as a mouse, keyboard, spaceball or joystick.

**Non-immersive** means the user still sees the real room around the screen; the virtual world fills only part of the field of view. *Example:* walking through a 3D model of a new house on a laptop before it is built.

## 3. Components of a desktop VR system
**Hardware**
- **PC with a graphics processing unit (GPU):** draws the 3D scene 30–60 times per second. *Example:* a gaming laptop running an architectural walkthrough.
- **High-resolution monitor:** the display; optionally a **stereo monitor with shutter glasses** for a 3D depth effect.
- **Input devices:** mouse and keyboard (point, click, arrow keys to walk), **joystick or gamepad** (fly or drive), **spaceball / 3D mouse** (a cap that can be pushed, pulled and twisted in six directions to move and rotate the view at once), and sometimes a data glove.
- **Speakers or headphones** for 3D (spatial) sound.

**Software**
- **3D engine or VR toolkit:** loads the world, handles input, runs physics and renders each frame. *Example:* Unity, Unreal Engine.
- **3D model database:** the geometry, textures, lights and behaviours of the virtual world, often built in a 3D modelling program.
- **Web 3D formats and browsers:** **VRML** (Virtual Reality Modeling Language), its successor **X3D**, and today **WebGL/WebXR**, which let a virtual world run inside a web browser.

![[mmt-u4-spacenavigator-3d-mouse.jpg|420]]
*Figure: a 3D mouse (spaceball type, 3Dconnexion SpaceNavigator): the cap can be pushed, pulled, tilted and twisted, giving six degrees of freedom at once, so the user can fly through or rotate a desktop 3D model with one hand. Credit: Creative Tools from Halmstad, Sweden, CC BY 2.0, https://commons.wikimedia.org/wiki/File:CreativeTools.se_-_PackshotCreator_-_3DConnexion_SpaceNavigator_(4300648116).jpg.*

> [!example] Draw this (Diagram 1: components of desktop VR)

```mermaid
flowchart TD
  U["User"]:::inp --> I
  subgraph I ["Input devices"]
  direction TB
  m["Mouse and keyboard"] ~~~ j["Joystick or gamepad"] ~~~ s["Spaceball /<br/>3D mouse"]
  end
  I --> C["PC + GPU running<br/>3D engine and<br/>world database"]:::pro
  C --> D["Monitor: window<br/>on the 3D world"]:::out
  C --> A["Speakers:<br/>3D sound"]:::out
  class I inp
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The diagram reads top to bottom: ordinary input devices feed the PC, and the PC's only outputs are a normal monitor and speakers, which is what makes it "desktop" VR.
To draw it: a stick figure at the top, a box of three input devices, a large PC box, and the monitor and speakers at the bottom.

## 4. Working of desktop VR
Each frame (30–60 times per second) the system repeats one loop:
1. **Read input:** mouse movement, key presses, joystick or spaceball values.
2. **Update the viewpoint:** move or turn the virtual camera; e.g. the "W" key moves the camera forward 1 step.
3. **Simulate:** apply collisions (the user cannot walk through walls), gravity, animations and object behaviours.
4. **Render:** the GPU draws the scene from the camera's viewpoint (perspective projection, lighting, texture mapping).
5. **Display and sound:** the frame appears on the monitor; sounds play from their 3D positions.

```mermaid
flowchart TD
  R["Read mouse, keys,<br/>joystick"]:::inp --> V["Move or turn<br/>virtual camera"]:::pro
  V --> S["Simulate: collisions,<br/>animation, behaviour"]:::pro
  S --> G["GPU renders<br/>the frame"]:::pro
  G --> D["Frame on monitor,<br/>3D sound"]:::out
  D --> Q{"User still<br/>interacting?"}:::dec
  Q -->|"yes, next frame"| R
  Q -->|"no"| E["Exit"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Diagram 2 is the real-time loop; it repeats every 16.7 ms at 60 frames per second.

## 5. Features of desktop VR
- **Real-time 3D interaction:** the scene responds instantly to the user. *Example:* rotating a 3D engine part in a CAD viewer.
- **Navigation modes:** **walk** (stay on the floor), **fly** (move freely in 3D) and **examine** (rotate an object in front of you). *Example:* a museum tour on the web uses walk mode.
- **Object manipulation:** select, move, open, assemble or change objects. *Example:* opening a virtual door or changing a sofa's colour in a furniture showroom.
- **Window on the world:** the screen is a frame through which the user looks into the 3D world; the real room stays visible.
- **Optional stereo and head tracking ("fish-tank VR"):** shutter glasses give depth, and tracking the head lets the image change as the user leans, as if looking into a fish tank. [outside prof's notes]
- **Multimedia integration:** 3D graphics combined with audio, video textures, text labels and hyperlinks. *Example:* clicking a painting in a virtual gallery plays a narrated video about it.
- **Uses standard hardware and the web:** runs on an ordinary PC and in a browser (VRML/X3D, WebGL).
- **Single-user or shared worlds:** many users can meet as **avatars** (graphical representations of users) in an online world. *Example:* a virtual classroom in a multi-user 3D world.

![[mmt-u4-desktop-vr-surgical-simulator.jpg|420]]
*Figure: desktop VR with stereo and touch: the trainee sees a 3D ear-surgery scene on an ordinary monitor through stereo shutter glasses and holds two pen-like haptic (force-feedback) arms that act as the virtual drill and suction tool (Voxel-Man surgical simulator). Credit: M. Varoquier, C. P. Hoffmann, C. Perrenot, N. Tran, C. Parietti-Winkler, CC BY 4.0, https://commons.wikimedia.org/wiki/File:A-Experimental-design-b-first-person-view-and-c-automatic-performance-metrics-generated-by-the-Voxel-Man-TempoSurg-simul.jpg.*

## 6. Types of virtual reality and where desktop VR fits
- **Non-immersive (desktop) VR:** monitor + mouse/joystick; user sees the real room. *Example:* 3D games on a PC.
- **Semi-immersive VR:** large curved screens, power walls or projection domes, often with a real cockpit, filling much of the view. *Example:* a car-driving simulator with three wide screens.
- **Fully immersive VR:** HMD or CAVE with head tracking; the real world is shut out. *Example:* surgical training in an HMD.

> [!example] Draw this (Diagram 3: types of VR by immersion)

```mermaid
flowchart TD
  VR["Virtual reality<br/>systems"]:::inp --> T
  subgraph T ["Three types"]
  direction TB
  n["Non-immersive: desktop VR<br/>monitor + mouse, low cost"]:::out ~~~ s["Semi-immersive: large screens,<br/>simulator cockpits"]:::pro ~~~ f["Fully immersive: HMD, CAVE<br/>tracked head, real world hidden"]:::pro
  end
  T --> I["Immersion and cost<br/>rise from top to bottom"]:::dec
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Diagram 3 places desktop VR (green) at the low-immersion, low-cost end of the three types.
To draw it: one box at the top, then the three types stacked below it, each with the hardware it uses, and a note that immersion and cost rise downwards.

| Basis | Desktop (non-immersive) | Semi-immersive | Fully immersive |
|---|---|---|---|
| Display | Ordinary monitor | Large or curved screens, domes | HMD or CAVE |
| Field of view | About 48° (computed below) | 100°–180° | 90°–110° in an HMD, 360° by turning |
| Input | Mouse, keyboard, joystick, spaceball | Real controls (wheel, cockpit) | 6-DoF tracked controllers, gloves |
| Tracking | Usually none | Sometimes head | Head and hands (6-DoF) |
| Sense of presence | Low | Medium | High |
| Cost | Lowest | High | Medium to very high |
| Motion sickness | Very rare | Occasional | Common if latency is high |
| Example | Architectural walkthrough on a PC | Flight simulator | VR surgical training |

## 7. Worked numbers (computed in Python)
- **Field of view of a desktop monitor:** a 24-inch, 16:9 monitor is 53.1 cm wide. Viewed from 60 cm, horizontal FOV = 2 × tan⁻¹(26.6 / 60) = **47.8°**, compared with about **110°** in an HMD. This is why desktop VR feels like a window and not like being inside.
- **Pixel rate:** 1920 × 1080 pixels × 60 frames/s = **124.4 million pixels/s**. An HMD such as the Oculus Rift CV1 (1080 × 1200 per eye × 2 eyes × 90 Hz) needs **233.3 million pixels/s**, about **1.9 times** as much, plus head tracking. Desktop VR therefore runs on cheaper hardware.
- **Frame time:** 60 fps = **16.7 ms** per frame; desktop VR stays usable even at 30 fps (33.3 ms), while an HMD needs about 11 ms (90 Hz).

## 8. Advantages and limitations

| Advantages | Limitations |
|---|---|
| **Low cost:** uses an ordinary PC; no HMD or trackers. *Example:* a school can run virtual labs in its existing computer lab. | **Low immersion and presence:** the real room is always visible, so the user feels "outside" the world. |
| **Comfortable for long sessions:** no headset weight, no motion sickness. *Example:* an engineer can review a CAD model all day. | **Narrow field of view** (about 48°) gives no peripheral vision. |
| **Easy to use and to distribute:** familiar mouse and keyboard; can run in a web browser. | **Unnatural interaction:** walking with keys and grabbing with a mouse click is less intuitive than using hands. |
| **High image quality:** a monitor has more pixels per degree than most HMDs, so text and fine detail are sharp. | **Weak depth perception** without stereo glasses: depth comes only from perspective and shading. |
| **Shared viewing:** several people can watch one screen and discuss it. | **Limited for training physical skills** (surgery, sports), which need natural body movement. |
| **Works alongside other desktop tools** (email, documents, CAD). | The user's body is not tracked, so gestures and full-body actions are lost. |

## 9. Applications
- **Computer-aided design (CAD) and engineering:** engineers rotate, section and assemble 3D models of machines on screen. *Example:* checking that a car's engine parts fit before building a prototype.
- **Architectural walkthroughs:** clients walk through a building model, change materials and see lighting before construction. *Example:* an apartment buyer touring an unbuilt flat online.
- **3D gaming and entertainment:** first-person and open-world PC games are desktop VR worlds. *Example:* exploring a 3D game world with mouse and keyboard.
- **Education and virtual laboratories:** students run experiments in a 3D lab, explore molecules or tour the solar system. *Example:* a virtual chemistry lab where mistakes cause no harm.
- **Training and simulation:** low-cost driving, machine-operation or safety-procedure trainers on a PC. *Example:* fire-evacuation training in a 3D model of the office.
- **Medicine:** 3D anatomy atlases and viewing CT or MRI scans as 3D volumes on screen. *Example:* a surgeon rotating a 3D reconstruction of a fracture before an operation.
- **Museums, heritage and tourism:** virtual tours of museums and reconstructed monuments. *Example:* a 3D virtual tour of a historic fort on a website.
- **E-commerce and marketing:** interactive 3D product viewers and virtual showrooms. *Example:* rotating and recolouring a sofa model on a furniture website.
- **Multi-user virtual worlds and meetings:** users meet as avatars in shared 3D spaces for social events, classes or exhibitions.

![[mmt-u4-desktop-flight-simulator.jpg|420]]
*Figure: desktop VR in training: a flight simulator running on one large monitor, flown with a joystick and throttle; the real room stays visible around the screen, which is what makes it non-immersive. Credit: Elwood P. Dowd, CC0, https://commons.wikimedia.org/wiki/File:Visitors_using_a_desktop_flight_simulator_at_Hiller_Aviation_Museum.jpg.*

```mermaid
flowchart TD
  D["Desktop VR"]:::inp --> A
  subgraph A ["Application areas"]
  direction TB
  c["CAD and engineering"] ~~~ w["Architectural<br/>walkthroughs"] ~~~ g["3D games"] ~~~ e["Education,<br/>virtual labs"] ~~~ m["Medicine:<br/>3D anatomy, scans"] ~~~ h["Museums and<br/>e-commerce"]
  end
  class A out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Diagram 4 is the list of applications to write as headings in the exam; give one example under each.

## 10. Conclusion
Desktop virtual reality is non-immersive VR: a real-time, interactive 3D world shown on an ordinary monitor and controlled with a mouse, keyboard, joystick or spaceball. Its features are real-time 3D navigation and manipulation, a window-on-the-world view, optional stereo, multimedia integration and delivery over the web. It costs little, is comfortable and easy to share, but gives low immersion, a narrow field of view (about 48° against 110° in an HMD) and less natural interaction. It is therefore used where comfort and cost matter more than presence: CAD, architectural walkthroughs, 3D games, education, medicine, museums and e-commerce.
