---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 1
syllabus_topics:
  - "animation techniques"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Animation Techniques

> [!question] Asked: GU paper T-11682 (2025), Q3(a), 7 marks
> "Explain different animation techniques such as computer-generated animation, cel animation and path animation. Give suitable examples."
> **For 7 marks write:** section 2 (definition and frame rate), 3 (cel animation), 4 (path animation) and 5.1 (keyframing and tweening as the core of computer-generated animation), with the comparison table in 6. **For 14 marks** add kinematics, motion capture and procedural animation (5.2–5.4) with the worked numbers, advantages and limitations (7) and applications (8).

> [!info] Source
> Follows the professor's class notes section **1.12** (animation techniques: keyframing and tweening, forward and inverse kinematics, motion capture, procedural/physics simulation). **Cel animation and path animation are asked by the paper but are not in the prof's notes; they are marked [outside prof's notes]** and follow Tay Vaughan, *Multimedia: Making it Work* (Ch. 5, "Animation": cel animation, path animation, kinematics, morphing). The frame counts, interpolated positions and the kinematics example were computed in Python.

## 1. Introduction
A cartoon, a moving logo and a game character all look as if they move, but each is only a series of still pictures shown quickly. Animation techniques differ in **who makes each picture**: an artist draws every frame (cel), the artist draws a path and the computer moves the object along it (path), or the artist sets a few key poses and the computer calculates everything in between (computer-generated).

## 2. Definition and basic principle
> [!note] Definition: Animation
> **Animation** is the creation of the illusion of motion by displaying a sequence of still images (**frames**), each slightly different from the previous one, fast enough that the eye sees continuous movement.

- **Persistence of vision:** the eye keeps an image for about 1/10 to 1/16 of a second, so frames shown faster than about 12 per second blend into motion.
- **Frame rate:** frames per second (fps). Film uses 24 fps, PAL video 25 fps, NTSC 30 fps, games 60 fps.
- *Example (computed):* a 90-minute film at 24 fps has 90 × 60 × 24 = **129,600 frames**. Hand animators often draw "on twos" (each drawing held for 2 frames, 12 drawings/s), which still needs 64,800 drawings.
- **Key frame:** a frame that marks the start or end of a movement. **In-between (tween):** a frame between two key frames.

```mermaid
flowchart TD
  D["Animation<br/>techniques"]:::inp --> G
  subgraph G ["Three techniques"]
  direction TB
  CEL["Cel: hand-drawn on transparent<br/>sheets, e.g. Snow White 1937"] ~~~ PA["Path: object follows a drawn<br/>path, e.g. plane across a map"] ~~~ CG["Computer-generated: keyframes,<br/>IK, mocap, e.g. Toy Story"]
  end
  class G pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The three techniques the paper asks for, each with one example to quote.

## 3. Cel animation [outside prof's notes: Vaughan Ch. 5]
**Cel animation** is traditional hand-drawn animation in which moving parts are drawn and painted on transparent sheets called **cels** (from celluloid), laid over a painted background and photographed one frame at a time.

**Process:**
1. **Storyboard and key drawings:** the lead animator draws the key poses (e.g. a character's arm up, then arm down).
2. **In-betweening:** assistant animators ("in-betweeners") draw the frames between the keys.
3. **Ink and paint:** each drawing is traced onto a cel and coloured on the back.
4. **Layering:** the background is painted **once**; cels for each moving part are stacked over it, held in exact position by **peg bars** (registration pins). Only the cel that changes is replaced in the next frame.
5. **Photography:** a rostrum camera photographs the stack, one frame per exposure.

*Examples:* Disney's *Snow White and the Seven Dwarfs* (1937), classic *Tom and Jerry*. Today the same idea is done digitally with layers in tools such as Toon Boom Harmony and Adobe Animate ("digital cel").

> [!example] Draw this (Diagram 1: cel layers for one frame)

```mermaid
flowchart TD
  B["Bottom: painted background<br/>drawn once, reused"]:::inp --> C1["Cel 1: character body<br/>changes rarely"]:::pro
  C1 --> C2["Cel 2: mouth<br/>changes every frame"]:::pro
  C2 --> CAM["Camera photographs<br/>the stack = 1 frame"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: three overlapping rectangles (background, body cel, mouth cel) held by peg-bar holes at the top, and a camera above them.

![[mmt-u1-animation-cells.png|360]]
*Figure: cel animation: two character cels (transparent sheets with one character each) are stacked over a painted background and photographed by the camera to give one composite frame. Credit: Garrett Albright at en.wikipedia, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Animation_cells.png.*

## 4. Path animation [outside prof's notes: Vaughan Ch. 5]
**Path animation** moves an object along a **path** (a straight line or curve) that the animator draws; the software computes the object's position on the path for every frame. The object itself need not change shape.

- **Path:** drawn as a line or Bézier curve from start to end. *Example:* a curved route across a map.
- **Timing:** start frame, end frame and speed. *Example (computed):* the object moves 240 pixels in 24 frames; at constant speed it is at 60 px in frame 6, 120 px in frame 12, 180 px in frame 18.
- **Ease-in and ease-out:** the object starts slowly, speeds up, and slows before stopping, as real objects do. *Example (computed, smooth-step curve):* positions 37.5 px at frame 6, 120 px at frame 12 and 202.5 px at frame 18.
- **Orient to path:** the object turns to face the direction of travel. *Example:* a car's nose follows the bends of the road.
- **Tools:** motion guides in Adobe Animate, motion paths in After Effects and PowerPoint.

*Examples:* an aeroplane flying along a route in a travel advert; a ball bouncing along an arc; a title sliding in along a curve; a satellite orbiting the earth in an e-learning module.

> [!example] Draw this (Diagram 2: path animation)

```mermaid
flowchart TD
  S["Start: object at<br/>frame 0, x = 0"]:::inp --> P["Animator draws path:<br/>line or curve"]:::pro
  P --> T["Set timing: 24 frames,<br/>ease-in, ease-out"]:::pro
  T --> C["Software computes<br/>position per frame"]:::pro
  C --> E["End: frame 24, x = 240;<br/>frame 12 at 120"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: a curved dashed path with the object drawn at start, middle and end, and frame numbers 0, 12 and 24 beside them.

## 5. Computer-generated animation (Prof's notes 1.12)
**Computer-generated animation** uses software to create or calculate the frames. The prof lists four techniques.

### 5.1 Keyframing and tweening
The artist sets **key frames**; the computer **interpolates** (calculates) the intermediate frames. This automatic in-betweening is called **tweening**.

**Linear interpolation:** P(f) = P_a + (P_b − P_a) × (f − f_a) / (f_b − f_a), where f is the current frame, f_a and f_b are the key frames, and P_a, P_b the values (position, angle, colour) at those keys.

| Frame | 0 (key) | 6 | 12 | 18 | 24 (key) |
|---|---|---|---|---|---|
| x position (computed) | 0 | 60 | 120 | 180 | 240 |

- **Motion tween:** position, rotation, scale. **Shape tween:** one shape turns into another (a square into a circle).
- *Example:* a bouncing logo in Adobe Animate with keys at frames 0 and 24.

```mermaid
flowchart TD
  K1["Key frame 0:<br/>x = 0, set by artist"]:::inp --> T1["Tween frame 6:<br/>x = 60"]:::pro
  T1 --> T2["Tween frame 12:<br/>x = 120"]:::pro
  T2 --> T3["Tween frame 18:<br/>x = 180"]:::pro
  T3 --> K2["Key frame 24:<br/>x = 240, set by artist"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Yellow and green are the artist's key frames; the blue frames are filled in by the computer.

### 5.2 Kinematics (forward and inverse)
A character is given a **skeleton (rig)**: bones joined at joints.
- **Forward kinematics (FK):** the animator sets each joint angle, and the computer finds where the end (hand, foot) ends up. *Example (computed):* an arm with two segments of length 1, shoulder at 30° and elbow at 45°: hand position x = cos 30° + cos 75° = **1.125**, y = sin 30° + sin 75° = **1.466**.
- **Inverse kinematics (IK):** the animator places the end (e.g. the hand on a door handle) and the computer calculates the joint angles. *Example:* given the hand at (1.125, 1.466), IK returns shoulder 30° and elbow 45°. IK keeps a walking character's feet planted on the ground.

![[mmt-u1-fwdvsinv-kinematics-highrestransp.png|380]]
*Figure: forward kinematics turns joint angles q into the end position p (x, y, z and orientation); inverse kinematics goes the other way, from a wanted end position back to the joint angles. Credit: Haendy-freak, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:FWDvsINV_Kinematics_HighResTransp.png.*

### 5.3 Motion capture
**Motion capture (mocap)** records the movement of a real actor and applies it to a digital character. Reflective or LED **markers** are fixed on the actor's joints; several infrared cameras track them; software rebuilds the 3D skeleton motion. *Examples:* Gollum in *The Lord of the Rings*, characters in *Avatar*, football players in FIFA games.

![[mmt-u1-activemarker2.png|380]]
*Figure: motion capture: the actor's movement is recorded as marker points (right), rebuilt as a moving skeleton and finally applied to a 3D character such as the robot (left). Credit: Hipocrite at English Wikipedia, Public domain, https://commons.wikimedia.org/wiki/File:Activemarker2.PNG.*

### 5.4 Procedural and physics simulation
Motion is generated by **rules or physical laws** instead of by hand: gravity, collisions, wind, fluid flow. *Examples:* a **particle system** for smoke, fire, rain; cloth and hair simulation; flocking rules for a crowd of birds; snow in Disney's *Frozen*.

```mermaid
flowchart TD
  CG["Computer-generated<br/>animation"]:::inp --> KF["Keyframing and<br/>tweening"]:::pro
  KF --> KI["Kinematics:<br/>FK and IK rigs"]:::pro
  KI --> MC["Motion capture:<br/>markers, cameras"]:::pro
  MC --> PR["Procedural / physics:<br/>particles, cloth"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The prof's four computer techniques in order of increasing automation.

## 6. Comparison of the techniques

| Basis | Cel animation | Path animation | Computer-generated (keyframe/3D) |
|---|---|---|---|
| Who makes each frame | Artists draw every frame | Software, along a drawn path | Software interpolates between keys or simulates |
| What changes | Shape and position | Mainly position and orientation | Anything: shape, pose, camera, lighting |
| Effort | Very high (64,800 drawings for 90 min on twos) | Low | Medium; heavy computing for rendering |
| Look | Flat, hand-drawn | Objects sliding along routes | 2D or realistic 3D |
| Tools | Paper, cels, rostrum camera; Toon Boom | Adobe Animate, After Effects, PowerPoint | Maya, Blender, 3ds Max |
| Example | *Snow White* (1937) | Plane along a map route | *Toy Story* (1995), games |

## 7. Advantages and limitations

| Technique | Advantages | Limitations |
|---|---|---|
| Cel | Full artistic control; distinctive style; background reused | Very labour-intensive and slow |
| Path | Quick; smooth; easy to edit the path | Limited to moving objects; no change of shape by itself |
| Keyframe/tweening | Few drawings, computer fills gaps | Linear tweens look mechanical without easing |
| Motion capture | Very realistic human motion | Costly studio; data needs cleaning |
| Procedural | Handles huge detail (millions of particles) | Hard to direct exactly; heavy computing |

## 8. Applications
- **Entertainment:** cartoons, feature films, games.
- **Education:** animated diagrams of the heart, engines, planetary motion.
- **Advertising and web:** animated logos, banners, explainer videos.
- **Engineering and medicine:** simulations of machines, crash tests, surgery training.
- **User interfaces:** smooth transitions and loading animations.

## 9. Conclusion
Animation shows a sequence of slightly different frames fast enough (24–30 fps) to look continuous. In **cel animation** artists draw each frame on transparent cels layered over a reusable background; in **path animation** an object is moved by software along a drawn path with ease-in and ease-out; and in **computer-generated animation** the computer interpolates between key frames, drives skeletons by forward and inverse kinematics, applies motion capture data, or simulates physics. The more the computer does, the less drawing is needed and the more realistic the motion can be.

> [!tip] Remember
> - 24 fps film; 90 min = 129,600 frames.
> - Cel: transparent sheets + peg bars + background drawn once (*Snow White*).
> - Path: object follows a drawn line/curve; ease-in/out; orient to path.
> - Computer: keyframe + tween (P = P_a + (P_b − P_a)(f − f_a)/(f_b − f_a)), FK/IK, mocap, procedural.
