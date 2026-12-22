---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 4
syllabus_topics:
  - "virtual environment displays and orientation making"
  - "visually coupled system requirements"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Virtual Environment Displays, Orientation Tracking and Visually Coupled Systems

> [!question] Asked: GU paper T-11682 (2025), Q9(b), 7 marks
> "Discuss how VR hardware (HMDs, sensors, controllers) and software work together to create immersive virtual environments."
>
> **For 7 marks write:** sections 2, 3.1 (HMD with Diagram 1), 4 (tracking), 5 (controllers) and 6 (the working loop, Diagram 3). **For 14 marks** add the other displays with the table (3.2–3.4), the visually coupled system requirements (7), the worked numbers (8) and the comparison (9).

> [!info] Source
> Follows the professor's class notes sections 4.5 (virtual environment displays: HMD, CAVE, volumetric/holographic; 6-DoF orientation and position tracking) and 4.6 (visually coupled system requirements: latency under 15–20 ms, 90–120 Hz, high pixel density, 90°–110° field of view, IPD and lens-distortion calibration). The syllabus word "orientation making" is read as orientation **tracking**. The controller and software layers, optical vs video see-through, Lighthouse/Constellation/electromagnetic details, sensor fusion and the device numbers are [outside prof's notes], from Koegel Buford, *Multimedia Systems* (virtual reality chapter), Tay Vaughan, *Multimedia: Making it Work*, and the published Oculus Rift CV1 specification (1080 × 1200 per eye, 90 Hz). Numbers computed in Python.

## 1. Introduction
A **virtual environment (VE)** is a computer-generated 3D world that a user can look around and act in. To feel "present" in it, three things must happen continuously: the system must **know where the user's head and hands are** (tracking), it must **draw the world from exactly that viewpoint** (software rendering), and it must **show the picture in front of the eyes** fast enough that the brain accepts it (displays). Hardware and software are therefore one closed loop, and the **visually coupled system** requirements say how fast and how accurate that loop must be.

## 2. Definitions
> [!note] Definitions
> - **Virtual environment display:** an output device that presents computer-generated stereoscopic images of a virtual world to the user, e.g. a head-mounted display or a CAVE.
> - **Head-mounted display (HMD):** a display worn on the head with one small screen (or half a screen) and a lens per eye, so each eye sees its own image and the image moves with the head.
> - **Orientation tracking:** measuring which way the head (or a hand) is pointing as three rotations, **pitch** (nod up/down), **yaw** (turn left/right) and **roll** (tilt to the shoulder).
> - **Position tracking:** measuring where the head or hand is, as **X, Y, Z** coordinates in the room.
> - **6-DoF (six degrees of freedom):** 3 rotational + 3 translational values = the full **pose** of a tracked object.
> - **Visually coupled system (VCS):** a system that directly links the user's head and eye orientation to the image generator, so the displayed scene changes naturally as the user looks around.

## 3. Virtual environment displays

### 3.1 Head-mounted display (HMD)
- **Micro-displays:** two small LCD or OLED panels (or one panel split in two), one image per eye. *Example:* the Oculus Rift CV1 uses two 1080 × 1200 OLED panels.
- **Stereoscopic images:** the two images are rendered from two virtual cameras about one **interpupillary distance (IPD)** apart (about 63 mm in adults), so the brain fuses them into depth.
- **Collimating (magnifying) lenses:** the screen is only a few cm from the eye; lenses make it appear far away and spread it over a wide field of view (about 110° on the Rift CV1).
- **Built-in sensors:** gyroscope, accelerometer and magnetometer (an **IMU, inertial measurement unit**) for orientation, plus LEDs, photodiodes or cameras for position.
- **Audio and comfort parts:** headphones for 3D sound, head strap, IPD adjustment and a cable or wireless link to the computer.
- **Two optical designs:** **closed (immersive) HMDs** block the real world (Oculus Rift, HTC Vive); **see-through HMDs** mix the virtual image with the real world, either **optically** through a half-mirror (Microsoft HoloLens) or by **video** from outward cameras (Meta Quest 3 passthrough).

![[mmt-u4-oculus-rift-cv1-hmd.jpg|420]]
*Figure: a consumer HMD (Oculus Rift CV1): the front box holds the two OLED displays, lenses and IMU, with infrared LEDs hidden under the fabric for an external tracking camera; headphones and the adjustable head strap are built in. Credit: Evan-Amos, Public domain, https://commons.wikimedia.org/wiki/File:Oculus-Rift-CV1-Headset-Front.jpg.*

> [!example] Draw this (Diagram 1: inside an HMD, one eye)

```mermaid
flowchart TD
  G["GPU renders left and<br/>right images"]:::inp --> P["Micro-display panel<br/>LCD or OLED"]:::pro
  P --> L["Collimating lens:<br/>magnifies, pushes image far"]:::pro
  L --> E["Eye sees a wide,<br/>distant virtual image"]:::out
  S["IMU in the headset:<br/>gyro, accel, magnetometer"]:::inp --> T["Head pose sent<br/>back to computer"]:::pro
  T --> G
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The optical path runs top to bottom; the sensor branch shows that the same headset that displays the image also reports where the head points.
To draw it: a side view of a head with a box in front of the eye, the panel at the front, a convex lens between panel and eye, and an arrow from the IMU back to the computer.

### 3.2 CAVE (Cave Automatic Virtual Environment)
- A small room (about 3 m cube) whose **walls and floor are rear-projection screens**. Projectors show stereo images on each surface. [details outside prof's notes: first built in 1992 at the University of Illinois, Chicago]
- Users wear light **shutter glasses** (each lens blacks out in turn, in step with the projector, so each eye gets its own image) and one user's head is tracked to set the viewpoint.
- Several people can stand inside together and see their own bodies. *Example:* car makers review a full-size virtual car interior in a CAVE.

![[mmt-u4-cave-crayoland.jpg|420]]
*Figure: a CAVE: the user stands inside a room whose front wall, side walls and floor all show the projected virtual world (here the "Crayoland" demo), so the scene surrounds them; the cable above the head belongs to the tracked glasses. Credit: Davepape, Public domain, https://commons.wikimedia.org/wiki/File:CAVE_Crayoland.jpg.*

### 3.3 Volumetric and holographic displays
- **Volumetric displays** create light points that physically occupy a 3D volume (e.g. a fast-spinning screen lit by a projector), so viewers walk around the image without glasses.
- **Holographic / light-field displays** reproduce the light rays of a 3D scene so each eye position sees a correct view. *Example:* medical teams viewing a 3D heart model on a light-field desk display.

### 3.4 Other displays
- **Desktop (fish-tank) display:** an ordinary monitor, optionally with shutter glasses and head tracking; least immersive (see the Desktop VR note).
- **BOOM (Binocular Omni-Orientation Monitor):** a display box on a counterweighted arm that the user holds to the face; the arm's joints measure orientation. [outside prof's notes]

## 4. Orientation and position tracking (6-DoF)

![[mmt-u4-6dof-axes.jpg|420]]
*Figure: the six degrees of freedom of a rigid body: three translations (moving up/down, left/right, forward/back = X, Y, Z) and three rotations (pitch, yaw, roll). A VR tracker reports all six for the head and each controller. Credit: Horia Ionescu, Public domain, https://commons.wikimedia.org/wiki/File:6DOF_en.jpg.*

### 4.1 Orientation (3 rotational DoF) — inertial sensors
- **Gyroscope:** measures angular velocity (degrees per second) about three axes; integrating it gives orientation. Fast (often 1,000 readings per second) but its small errors add up, so orientation slowly **drifts**.
- **Accelerometer:** measures acceleration including gravity, so it knows which way is "down"; this corrects drift in **pitch and roll**.
- **Magnetometer:** a compass that measures the Earth's magnetic field; it corrects drift in **yaw**.
- **Sensor fusion:** software (a complementary or Kalman filter) combines the three: the gyro gives smooth, fast changes and the other two pull the result back to the truth. *Example:* a phone-based Google Cardboard viewer uses only this 3-DoF tracking, so the user can look around but not lean forward.

### 4.2 Position (3 translational DoF)
- **Outside-in optical:** sensors fixed in the room watch the headset. *Examples:* Oculus Constellation (a room camera sees the headset's infrared LEDs); HTC Vive **Lighthouse** (base stations sweep infrared laser beams across the room, and photodiodes on the headset time the sweeps to compute position).
- **Inside-out optical (camera SLAM):** cameras on the headset look outward; **SLAM (Simultaneous Localization and Mapping)** builds a map of room features and locates the headset in it. No external sensors. *Example:* Meta Quest, Microsoft HoloLens.
- **Electromagnetic:** a transmitter makes a magnetic field; coils in the receiver measure it to get position and orientation. Works without line of sight but is disturbed by nearby metal. *Example:* Polhemus trackers in medical simulators. [outside prof's notes]

```mermaid
flowchart TD
  P["6-DoF pose of<br/>head or hand"]:::inp --> R["3 rotational DoF:<br/>pitch, yaw, roll"]:::pro
  P --> T["3 translational DoF:<br/>X, Y, Z"]:::pro
  R --> RS
  T --> TS
  subgraph RS ["Orientation sensors"]
  direction TB
  g["Gyroscope:<br/>fast, drifts"] ~~~ a["Accelerometer:<br/>fixes pitch, roll"] ~~~ m["Magnetometer:<br/>fixes yaw"]
  end
  subgraph TS ["Position methods"]
  direction TB
  o["Outside-in:<br/>IR base stations"] ~~~ i["Inside-out:<br/>camera SLAM"] ~~~ e["Electromagnetic<br/>trackers"]
  end
  class RS out
  class TS out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Diagram 2 is the classification of tracking: one branch for orientation (inertial sensors) and one for position (optical or magnetic methods).

| Tracking method | How it works | Strength | Weakness |
|---|---|---|---|
| Inertial (IMU) | Gyro + accelerometer + magnetometer | Very fast, cheap, no line of sight | Drift; orientation only |
| Outside-in optical | Room sensors see headset LEDs or sweep lasers | Very accurate in the play area | Needs setup; occlusion |
| Inside-out camera SLAM | Headset cameras map the room | No external hardware, portable | Fails in dark or blank rooms; controllers lost behind back |
| Electromagnetic | Field from transmitter, coil receivers | No line of sight needed | Metal distorts it; short range |

## 5. Controllers and other input sensors
- **Hand controllers:** each has its own IMU and tracking LEDs or rings (so it is tracked in 6-DoF like the head), plus a **trigger, grip button, thumbstick and buttons**. *Example:* Oculus Touch, HTC Vive wands.
- **Capacitive touch sensors** on the buttons tell whether a finger is resting on them, so the virtual hand can point or make a fist.
- **Haptic (vibration) motors** give touch feedback, e.g. a buzz when the virtual hand touches a wall.
- **Data gloves and hand tracking:** gloves with bend sensors, or headset cameras that track the fingers, for natural grasping.
- **Eye trackers** inside the HMD measure gaze, used for menus and foveated rendering (drawing full detail only where the eye looks).

![[mmt-u4-oculus-touch-controllers.jpg|420]]
*Figure: a pair of tracked VR hand controllers (Oculus Touch): the ring holds infrared LEDs for position tracking; the handle has a trigger, grip button, thumbstick and buttons with touch sensors, plus a vibration motor inside. Credit: Evan-Amos, Public domain, https://commons.wikimedia.org/wiki/File:Oculus-Rift-Touch-Controllers-Pair.jpg.*

## 6. How hardware and software work together
The immersive experience is one loop that repeats every frame (90 times per second on a 90 Hz HMD):
1. **Sense:** the HMD and controller IMUs (about 1,000 Hz) and the cameras or base stations measure motion.
2. **Fuse and predict (tracking software / device drivers):** sensor fusion computes the 6-DoF pose of head and hands and predicts where the head will be when the frame is shown.
3. **Simulate (application / game engine):** the program applies user input (trigger pressed = grab), physics, animation and AI to update the virtual world.
4. **Render (GPU):** the scene is drawn twice, once from each eye's virtual camera, separated by the IPD.
5. **Correct (VR runtime / compositor):** a **barrel distortion** is applied so that the lens's pincushion distortion cancels it; a last-moment re-projection with the newest head pose hides small delays.
6. **Display and feedback:** the panels show the two images, the lenses carry them to the eyes, 3D audio plays and controllers vibrate. The user reacts, and the loop starts again.

> [!example] Draw this (Diagram 3: the VR hardware–software loop)

```mermaid
flowchart TD
  U["User moves head<br/>and hands"]:::inp --> S["Sensors: IMUs, cameras,<br/>base stations"]:::pro
  S --> F["Tracking software:<br/>fusion → 6-DoF pose"]:::pro
  F --> A["Application / engine:<br/>input, physics, AI"]:::pro
  A --> R["GPU: render left<br/>and right eye"]:::pro
  R --> C["Runtime: lens distortion,<br/>re-projection"]:::pro
  C --> D["HMD panels + lenses,<br/>audio, haptics"]:::out
  D --> U
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Every box is either hardware (sensors, GPU, HMD) or software (tracking, engine, runtime); the loop must close in under about 20 ms.
To draw it: a tall loop of seven boxes with the arrow from the last box returning to "User".

![[mmt-u4-barrel-distortion.png|300]]
*Figure: barrel distortion: straight grid lines bulge outward. VR software pre-distorts each eye's image this way so that the HMD lens, which bends lines the opposite way (pincushion), straightens it again. Credit: WolfWings, Public domain, https://commons.wikimedia.org/wiki/File:Barrel_distortion.svg.*

## 7. Visually coupled system (VCS) requirements
In a VCS the head is the "mouse": the image must follow the head so exactly that the user does not notice the computer. The requirements are:
- **Low latency:** the **motion-to-photon latency** (time from head movement to the changed image reaching the eye) must stay **under 15–20 ms**. Longer delays make the world appear to swim and cause **simulator sickness** (nausea from a mismatch between what the inner ear feels and what the eyes see). *Example:* section 8 shows that a 50 ms delay leaves the image 10° behind a quick head turn.
- **High frame rate and resolution:** at least **90–120 Hz per eye**, with high pixel density so that the gaps between pixels (the **screen-door effect**) are not visible.
- **Wide field of view (FOV):** **90°–110° horizontal** so peripheral vision is filled; a narrow FOV feels like looking through binoculars.
- **Accurate calibration:** the lens spacing and virtual camera spacing must match the user's **IPD**, and **lens distortion** must be corrected, otherwise objects look the wrong size or bend at the edges.
- **Accurate, smooth tracking** [outside prof's notes]: errors of a few millimetres or jitter make the world shake; prediction is used to cover the remaining latency.

> [!example] Draw this (Diagram 4: VCS requirements)

```mermaid
flowchart TD
  V["Visually coupled<br/>system"]:::inp --> Q
  subgraph Q ["Requirements"]
  direction TB
  l["Latency under<br/>15–20 ms"] ~~~ f["90–120 Hz,<br/>high pixel density"] ~~~ w["FOV 90°–110°"] ~~~ c["IPD and lens<br/>calibration"] ~~~ t["Accurate,<br/>predicted tracking"]
  end
  Q --> P["Presence, no<br/>simulator sickness"]:::out
  Q -.->|"if missed"| X["Lag, swimming world,<br/>nausea"]:::bad
  class Q pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Diagram 4 lists the five requirements; meeting them gives presence (green), missing them gives sickness (red).

## 8. Worked numbers (computed in Python)
- **Frame time:** at 90 Hz one frame lasts 1000 / 90 = **11.11 ms**; at 120 Hz, **8.33 ms**. All tracking, simulation and rendering for both eyes must fit inside this.
- **Image lag from latency:** angular error = head speed × latency. A quick head turn of 200°/s with 20 ms latency gives 200 × 0.020 = **4°**; with 50 ms it gives **10°**, a clearly visible lag.
- **Pixel rate of an HMD:** Rift CV1 = 1080 × 1200 pixels × 2 eyes × 90 Hz = **233.28 million pixels/s**; at 24 bits per pixel that is **5.6 Gbit/s** sent to the headset.

```mermaid
flowchart TD
  H["Head moves"]:::inp --> S1["Sensing and fusion"]:::pro
  S1 --> S2["Simulation and<br/>stereo rendering"]:::pro
  S2 --> S3["Scan-out to panel"]:::pro
  S3 --> K{"Total under<br/>20 ms?"}:::dec
  K -->|"yes"| OK["Stable world"]:::out
  K -->|"no"| BAD["Image lags head:<br/>sickness"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Diagram 5 is the motion-to-photon chain: the stage delays add up, and the sum is what the 20 ms limit applies to.

## 9. Comparison of VE displays

| Basis | HMD | CAVE | Desktop monitor |
|---|---|---|---|
| Immersion | Full (360°) | High (surrounding walls) | Low (window on a world) |
| Users | One per headset | Several at once | One or a few |
| Tracking | Head + hands, 6-DoF | Head of one user + wand | Usually none (mouse) |
| Cost and space | Low–medium, small | Very high, a whole room | Lowest |
| Sickness risk | Highest if latency high | Lower | Very low |
| Typical use | Games, training, therapy | Car and building design reviews | CAD, walkthroughs |

## 10. Conclusion
Immersion comes from a closed loop of hardware and software. HMDs (micro-displays plus collimating lenses), CAVEs and volumetric displays present stereo images; inertial sensors track orientation (pitch, yaw, roll) and optical or electromagnetic trackers add position (X, Y, Z) for 6-DoF; controllers add hand pose, buttons and haptics. Tracking software fuses and predicts the pose, the engine updates the world, the GPU renders one image per eye and the runtime corrects lens distortion. The visually coupled system requirements (latency under 15–20 ms, 90–120 Hz, 90°–110° FOV and accurate IPD and lens calibration) decide whether the user feels present or sick.
