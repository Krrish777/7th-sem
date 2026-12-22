---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 1
syllabus_topics:
  - "presentation devices and the user interface"
  - "multimedia presentation and authoring"
  - "professional development tools"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Presentation Devices, User Interface, Authoring and Professional Development Tools

> [!question] Likely question [predicted, not from a paper]
> "What is multimedia authoring? Explain the types of authoring tools (card/page-based, icon-based and time-based) with examples. Also discuss presentation devices and user-interface design principles." (14)
>
> **For 7 marks write:** sections 2, 5 (authoring process) and 6 (three types of authoring tools with the table). **For 14 marks** add presentation devices (3), user-interface principles (4), features of authoring tools (7) and professional development tools (8).

> [!info] Source
> Follows the professor's class notes sections **1.6** (presentation devices and user interface), **1.7** (multimedia presentation and authoring) and **1.8** (professional development tools). The authoring process stages and the features of authoring tools are [outside prof's notes], from Tay Vaughan, *Multimedia: Making it Work*, Ch. 9–10 (authoring tools) and Ch. 12 (designing and producing).

## 1. Introduction
A multimedia project has two ends. At the production end, authors combine text, pictures, sound and video into one program using **authoring tools** and **professional development tools**. At the user end, the result reaches people through **presentation devices** (screens, projectors, speakers) and a **user interface** that lets them control it. This note covers both ends.

## 2. Definitions
> [!note] Definitions
> - A **presentation device** is any output hardware that delivers multimedia content to the user's senses: displays, projectors, speakers, headphones and haptic actuators. (Prof's notes 1.6)
> - The **user interface (UI)** is the set of screens, controls and feedback through which a user operates a multimedia application.
> - **Multimedia authoring** is assembling individual media elements into a cohesive, interactive application using specialised software frameworks called **authoring tools**. (Prof's notes 1.7)

## 3. Presentation devices
1. **Monitors (LCD and OLED):** an **LCD** (Liquid Crystal Display) uses a backlight with liquid crystals that block or pass light per pixel; an **OLED** (Organic Light-Emitting Diode) pixel emits its own light, so blacks are truly black. Quality depends on resolution (e.g. 1920 × 1080), colour depth and refresh rate (60–144 Hz). *Example:* a 4K OLED monitor for colour-accurate video editing.
2. **Digital projectors (DLP and LCD):** a **DLP** (Digital Light Processing) projector uses a chip of microscopic tilting mirrors (one per pixel) and a colour wheel; an LCD projector passes light through three small LCD panels (red, green, blue). *Example:* classroom and conference-room presentations on a large screen.
3. **Speaker systems:** stereo (2 channels) or multi-channel surround such as **5.1** (five full-range speakers plus one sub-woofer). *Example:* a home theatre playing a film soundtrack.
4. **Headphones:** private, high-quality listening; also used for 3D (binaural) audio. *Example:* a language-learning app's pronunciation clips.
5. **Haptic feedback actuators:** small motors that give a sense of touch by vibration or force. *Example:* a game controller rumbling during an explosion; a phone vibrating on a key press.

```mermaid
flowchart TD
  PD["Presentation<br/>devices"]:::inp --> V
  subgraph V ["By sense"]
  direction TB
  m["Sight: LCD/OLED<br/>monitors"] ~~~ p["Sight, large: DLP/LCD<br/>projectors"] ~~~ s["Hearing: stereo and<br/>5.1 speakers"] ~~~ h["Hearing, private:<br/>headphones"] ~~~ k["Touch: haptic<br/>actuators"]
  end
  class V out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The five presentation devices grouped by the sense they serve.

![[mmt-u1-dlp-chip.jpg|420]]
*Figure: a DLP chip (Texas Instruments) next to a 1-cent coin: the rainbow-coloured rectangle is an array of microscopic tilting mirrors, one per pixel, that reflect light towards or away from the projector lens. Credit: Bautsch at German Wikipedia, Public domain, https://commons.wikimedia.org/wiki/File:DLP.Chip.jpg.*

## 4. User interface design principles
The prof lists five principles. Each one makes the application easier to learn and use.
1. **Intuitive navigation:** the user always knows where they are and how to go forward, back or home. *Example:* a menu bar and a "Back" button on every screen of an e-learning course.
2. **Consistent visual metaphors:** a **metaphor** is a familiar real-world object used as a control. The same icon must mean the same thing everywhere. *Example:* a trash can for delete, a ▶ triangle for play.
3. **Multimodal interaction:** more than one way to give input (touch, voice, gesture, mouse). *Example:* a car infotainment system that accepts a touch or a voice command.
4. **Clear feedback cues:** every action gets a visible or audible response. *Example:* a button changes colour when clicked; a progress bar shows a video loading.
5. **Minimising cognitive overload:** **cognitive load** is the mental effort a screen demands; show only what is needed, in small chunks. *Example:* a kiosk screen with four large buttons rather than thirty small links.

> [!example] Draw this (Diagram 1: five UI design principles)

```mermaid
flowchart TD
  UI["Good multimedia UI"]:::inp --> N["1. Intuitive navigation"]:::pro
  N --> C["2. Consistent metaphors"]:::pro
  C --> M["3. Multimodal input:<br/>touch, voice, gesture"]:::pro
  M --> F["4. Clear feedback cues"]:::pro
  F --> O["5. Low cognitive load"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: a vertical chain of five boxes; write one example beside each.

**Types of interface [outside prof's notes: Vaughan Ch. 12]:** menu-driven, GUI with icons (WIMP: windows, icons, menus, pointer), touch, voice and gesture interfaces. *Example:* a museum kiosk uses a touch GUI; a smart speaker uses voice.

![[mmt-u1-example-of-a-gui.png|360]]
*Figure: standard GUI controls (widgets) that a multimedia interface is built from: radio buttons, check boxes, a combo box, push button, slider, scroll bar, progress bar and hyperlinks; using the same controls everywhere is the 'consistent metaphor' principle. Credit: Sikon at English Wikipedia, GPL, https://commons.wikimedia.org/wiki/File:Example_of_a_GUI.png.*

## 5. Multimedia presentation and the authoring process [outside prof's notes: Vaughan Ch. 12]
A multimedia **presentation** is the finished, ordered delivery of the media to a user, linear (a slide show) or interactive (a kiosk). Authoring builds it in stages:

> [!example] Draw this (Diagram 2: authoring process)

```mermaid
flowchart TD
  P1["1. Plan: goal, audience,<br/>budget, storyboard"]:::inp --> P2["2. Design: navigation map,<br/>screen layouts"]:::pro
  P2 --> P3["3. Produce media: text,<br/>images, audio, video"]:::pro
  P3 --> P4["4. Assemble in an<br/>authoring tool"]:::pro
  P4 --> P5{"5. Test: works and<br/>easy to use?"}:::dec
  P5 -->|"no"| P4
  P5 -->|"yes"| P6["6. Deliver: CD, web,<br/>kiosk, app"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: six boxes down the page with a "no" loop from testing back to assembly.

- **Storyboard:** a sequence of sketches showing each screen and what happens on it. *Example:* 20 sketched screens of a quiz app.
- **Navigation map:** a diagram of how screens link (linear, hierarchical, non-linear).

## 6. Types of authoring tools (Prof's notes 1.7)
### 6.1 Card- or page-based tools
Elements are organised as **pages of a book** or **cards in a stack**. Each page holds text, pictures, buttons and sounds; scripts attached to buttons jump to other pages. *Examples:* **HyperCard** (Apple), **ToolBook** (Asymetrix). *Use:* an interactive book or catalogue in which each product is one card.

### 6.2 Icon-based (event-driven) tools
A **visual flowchart**: icons for media events (show image, play sound, wait for click) and decision branches are dragged onto a flow line; the program follows the line. *Example:* **Adobe (Macromedia) Authorware**. *Use:* a computer-based training course with quizzes and branches for right and wrong answers.

### 6.3 Time-based tools
Elements are arranged on a **timeline** of **frames**; **keyframes** mark changes, and the tool fills in between. Ideal for animation and for keeping sound and video in step. *Examples:* **Adobe Animate (Flash)**, **Macromedia Director**. *Use:* an animated advertisement with a soundtrack.

```mermaid
flowchart TD
  AT["Authoring tools"]:::inp --> G
  subgraph G ["Three families"]
  direction TB
  CP["Card/page-based: HyperCard,<br/>ToolBook; for books, catalogues"] ~~~ IB["Icon/event-based: Authorware;<br/>for training with branches"] ~~~ TB["Time-based: Animate, Director;<br/>for animation, video sync"]
  end
  class G pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The prof's three families, each with its tools (blue) and the job it suits best (green).

| Basis | Card/page-based | Icon/event-based | Time-based |
|---|---|---|---|
| Organising idea | Pages or cards | Flowchart of icons | Timeline of frames |
| Navigation | Jump between pages by links/scripts | Follows the flow line and decision icons | Plays along the timeline; can jump to labels |
| Strength | Simple; easy to browse | Easy branching logic without much coding | Precise timing, animation, sync |
| Weakness | Weak timing control | Large flowcharts become hard to read | Branching needs scripts |
| Examples | HyperCard, ToolBook | Authorware | Adobe Animate, Director |
| Best for | Hyperlinked books, catalogues | Computer-based training, tests | Cartoons, ads, video presentations |

## 7. Features of authoring tools [outside prof's notes: Vaughan Ch. 9]
1. **Editing features:** built-in text, image and sound editors. *Example:* trimming a clip inside the tool.
2. **Organising features:** flowcharts, storyboards, outline views.
3. **Programming features:** a scripting language for logic. *Example:* Lingo in Director, ActionScript in Flash.
4. **Interactivity:** buttons, hot spots, branching on user input.
5. **Performance tuning and synchronisation:** precise timing of events.
6. **Playback and delivery:** a run-time player or export to web, CD or app.
7. **Cross-platform output:** the same project runs on Windows, macOS, web. *Example:* exporting to HTML5.

## 8. Professional development tools (Prof's notes 1.8)
Production combines specialised tools across media domains. Authoring tools assemble; these tools create the individual media.

| Media domain | What it does | Tools (commercial / free) | Example job |
|---|---|---|---|
| Raster (bitmap) editing | Edits pixels: retouch, crop, layers | Adobe Photoshop / GIMP | Retouching a product photo |
| Vector illustration | Draws resolution-independent shapes | Adobe Illustrator, CorelDRAW / Inkscape | Designing a logo |
| 3D modelling and animation | Builds, textures, animates and renders 3D objects | Autodesk Maya / Blender | An animated 3D character |
| Non-linear video editing | Cuts and arranges clips in any order on a timeline | Adobe Premiere Pro, DaVinci Resolve | Editing a short film |
| Digital audio workstation (DAW) | Records, edits and mixes multi-track audio | Pro Tools / Audacity | Mixing narration with music |

![[mmt-u1-kdenlive-20-04-1.png|420]]
*Figure: a non-linear video editor (Kdenlive): the project bin of clips (top left), effects list (centre), preview monitor (top right) and the timeline with video tracks V1, V2 and audio tracks A1, A2 (bottom), where clips can be placed anywhere. Credit: AristidesQM, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Kdenlive-20.04.1.png.*

**Non-linear editing (NLE)** means any clip can be placed or changed anywhere on the timeline without re-recording the rest, unlike tape editing.

```mermaid
flowchart TD
  subgraph T ["Media tools"]
  direction TB
  R["Raster: Photoshop, GIMP"] ~~~ VE["Vector: Illustrator, CorelDRAW"] ~~~ TD["3D: Maya, Blender"] ~~~ VI["Video: Premiere, Resolve"] ~~~ AD["Audio: Pro Tools, Audacity"]
  end
  T --> AU["Authoring tool<br/>assembles all media"]:::pro
  AU --> F["Finished multimedia<br/>application"]:::out
  class T inp
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The production pipeline: five media tools feed one authoring tool, which outputs the final application.

## 9. Advantages and limitations of authoring tools

| Advantages | Limitations |
|---|---|
| Faster than writing code from scratch | Less flexible than full programming |
| Non-programmers (teachers, designers) can build interactive titles | Run-time players or plug-ins needed (Flash Player is now discontinued) |
| Built-in synchronisation and interactivity | Large projects become hard to maintain |
| Easy testing and multi-platform delivery | Licence cost of professional tools |

## 10. Applications
E-learning courses and computer-based training (Authorware, Articulate), interactive kiosks, product catalogues and presentations, animated advertisements and cartoons, games and simulations, corporate training videos. *Example:* a bank builds a training module on fraud with branching scenarios in an icon-based tool and shows it on office monitors with headphones.

## 11. Conclusion
Presentation devices (monitors, projectors, speakers, headphones and haptics) deliver multimedia to the senses, and a good user interface follows five principles: intuitive navigation, consistent metaphors, multimodal input, clear feedback and low cognitive load. Authoring assembles media into an interactive application with card/page-based, icon/event-based or time-based tools, while professional tools (Photoshop, Illustrator, Maya, Premiere, Pro Tools) create the individual media.

> [!tip] Remember
> - Presentation devices: LCD/OLED, DLP/LCD projectors, surround speakers, headphones, haptics.
> - UI: navigation, metaphors, multimodal, feedback, low cognitive load.
> - Authoring tools: card/page (HyperCard, ToolBook), icon/event (Authorware), time-based (Animate, Director).
> - Pro tools: raster, vector, 3D, NLE video, DAW audio.
