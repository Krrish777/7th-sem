---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 1
syllabus_topics:
  - "framework for multimedia systems"
  - "multimedia devices"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Framework for Multimedia Systems and Multimedia Devices

> [!question] Asked: GU paper T-11682 (2025), Q2(a), 7 marks
> "Describe the multimedia system architecture. Explain the roles of CPU, storage devices, operating system, and I/O devices in a multimedia framework."
> **For 7 marks write:** sections 2, 3 (the four layers with Diagram 1) and 4 (roles of CPU, storage, OS, I/O). **For 14 marks** add the devices (5), the data path (6), the discrete vs continuous table (7) and the requirements (8).
>
> Related 2-mark part: GU paper T-11682 (2025), Q1(c): "What is image capturing? Name one device used for image capture." **For 2 marks write:** the image-capture paragraph in section 5.1 (a digital camera with a CCD or CMOS sensor).

> [!info] Source
> Follows the professor's class notes sections **1.3** (framework for multimedia systems) and **1.4** (multimedia devices); the image-capture paragraph uses prof's section 2.1. The detailed roles of CPU, storage, OS and I/O devices are asked by the paper but only listed in the notes; they are expanded from Koegel Buford, *Multimedia Systems*, Ch. 2–4 and Tay Vaughan, *Multimedia: Making it Work*, Ch. 7 (hardware) [outside prof's notes where marked]. Data rates were computed in Python.

## 1. Introduction
A multimedia application such as a video call must capture sound and pictures, compress them, store or send them, and play them back in step, all in real time. No single component can do this; it needs a **framework**, i.e. an organised set of hardware, system software, middleware and applications, each layer serving the one above it.

## 2. Definition
> [!note] Definition: Multimedia system
> A **multimedia system** is characterised by the integrated, computer-controlled generation, manipulation, presentation, storage and communication of independent **discrete** and **continuous** media. (Prof's notes 1.3)

- **Discrete (time-independent) media:** information whose validity does not depend on time. *Example:* text, a still photo, a vector logo; showing a photo a second late does not change its meaning.
- **Continuous (time-dependent) media:** information whose meaning depends on the rate and timing of presentation. *Example:* audio, video, animation; a song played at the wrong speed or with gaps is a different, broken song.
- **Real time:** a deadline on every operation. *Example:* at 30 frames per second each frame must be ready every 1000 / 30 = 33.3 ms.

## 3. Multimedia system architecture (four layers)
The prof's framework has four layers. Each layer hides details from the layer above and offers it services.

> [!example] Draw this (Diagram 1: four-layer multimedia architecture)

```mermaid
flowchart TD
  A["4. Application and authoring layer:<br/>players, editors, authoring tools"]:::out --> M["3. Middleware and synchronization layer:<br/>lip-sync, QoS, codecs, streaming"]:::pro
  M --> O["2. Operating system and real-time kernel:<br/>scheduling, I/O, buffers"]:::pro
  O --> H["1. Hardware and device layer:<br/>sensors, codecs, GPU, disks, NIC"]:::inp
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: four stacked boxes, hardware at the bottom and applications at the top; write two examples inside each box.

1. **Hardware and device layer:** the physical devices: sensors (camera, microphone), hardware codecs, GPUs, disks, network cards, speakers and displays. *Example:* the camera sensor and audio chip inside a laptop used for a Zoom call.
2. **Operating system and real-time kernel layer:** schedules processes so continuous media meet their deadlines, manages I/O and memory buffers, and gives device drivers a common interface. *Example:* Windows gives the audio thread a high "Pro Audio" priority so sound does not crackle while a file is copied.
3. **Middleware and synchronization layer:** services shared by all applications: compression and decompression (codecs), streaming, **lip-sync** (keeping audio and video aligned) and **QoS** (Quality of Service: guaranteeing bandwidth, delay and loss limits). *Example:* DirectShow or GStreamer decodes an MP4 and keeps the sound within ±80 ms of the lips.
4. **Application and authoring layer:** the programs the user sees: media players, editors, games, authoring tools. *Example:* VLC player, Adobe Premiere, a PowerPoint presentation.

**Why layers?** Each layer can change without rewriting the others. *Example:* a new GPU (layer 1) speeds up every video player without changing the players (layer 4).

![[mmt-u1-schema-of-the-layers-of-the-graphical-user-interface.png|420]]
*Figure: a real layered stack, the same idea as the four-layer framework: hardware at the bottom, the kernel (OS) above it, the display server and window manager (middleware), and the graphical interface the user sees at the top. Credit: ScotXW, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Schema_of_the_layers_of_the_graphical_user_interface.svg.*

## 4. Roles of CPU, storage devices, operating system and I/O devices [outside prof's notes: expanded from Buford Ch. 2–4]
### 4.1 CPU (and GPU)
- **Executes compression and decompression:** turns raw media into compact codes and back. *Example:* decoding H.264 video for playback.
- **Processes media:** filtering, mixing, scaling, effects. *Example:* applying a blur to a background in a video call.
- **Coordinates timing:** runs the player's clock that decides when each frame and audio block is output.
- **Uses special instructions and helpers:** SIMD instructions (MMX, SSE) apply one operation to many pixels at once, and the **GPU** (Graphics Processing Unit) renders 3D scenes and often decodes video in hardware. *Example:* a phone plays 4K video smoothly because its hardware decoder, not the CPU, does the work.

### 4.2 Storage devices
- **Capacity:** media files are large; one minute of raw 1080p30 video is 11.2 GB. *Example:* a 1 TB SSD holds about 89 minutes of such raw video.
- **Throughput (transfer rate):** the disk must deliver data at least as fast as it is played. *Example:* CD audio needs a steady 1.41 Mbit/s.
- **Types:** hard disks (cheap, large), SSDs (fast), optical discs (CD, DVD, Blu-ray for distribution) and **RAID** arrays (several disks working together for speed and safety).
- **Random access:** jumping to any point of a film without rewinding, unlike tape.

### 4.3 Operating system
- **Real-time scheduling:** gives continuous-media tasks priority and deadlines so playback never misses a frame. *Example:* deadline-based scheduling of the video decoder thread.
- **I/O management:** moves data between disk, network, memory and devices efficiently using DMA (Direct Memory Access: device-to-memory transfer without the CPU).
- **Buffer and memory management:** keeps a few seconds of media in RAM to absorb delays. *Example:* YouTube's buffer bar.
- **Device drivers and resource management:** one interface to many cameras, sound cards and displays; shares the CPU and network fairly between applications.
- **Synchronization support:** timers and clocks used by middleware for lip-sync.

### 4.4 I/O devices
- **Input (capture) devices** turn the real world into digital data: cameras, microphones, scanners, MIDI keyboards, tablets, touchscreens.
- **Output (presentation) devices** turn data back into light, sound or touch: monitors, projectors, speakers, headphones, haptic actuators.
- **Converters at the boundary:** an **ADC** (Analog-to-Digital Converter) on input and a **DAC** (Digital-to-Analog Converter) on output. *Example:* a sound card samples the microphone (ADC) and drives the speakers (DAC).

```mermaid
flowchart TD
  OS["Operating system: schedules,<br/>buffers, drivers; controls all"]:::dec -.-> IN
  IN["Input devices:<br/>camera, mic, scanner"]:::inp --> CPU["CPU + GPU: compress,<br/>process, decode"]:::pro
  CPU --> ST["Storage: SSD, HDD,<br/>RAID, optical disc"]:::pro
  ST -->|"read back"| CPU2["CPU + GPU:<br/>decode for playback"]:::pro
  CPU2 --> OUT["Output devices: monitor,<br/>speakers, projector"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The four parts the paper asks about and how media flow between them; the OS (orange) controls the others rather than holding data.

## 5. Multimedia devices (Prof's notes 1.4)
### 5.1 Input and capture devices
- **Digital camera and camcorder:** a lens focuses light onto a **CCD** (Charge-Coupled Device) or **CMOS** (Complementary Metal-Oxide-Semiconductor) sensor, which turns light into electric charge; an ADC turns the charge into pixel values. *Example:* a phone camera producing a 12-megapixel photo.
- **Image capturing (Q1(c))** is the process of converting a real scene or document into a digital image with such a sensor. One device: a **digital camera** (or a flatbed scanner).
- **Scanners (flatbed and drum):** a light and a moving line of CCD sensors read a printed page; quality is measured in DPI (dots per inch). *Example:* scanning a certificate at 300 DPI.
- **Microphone:** turns sound pressure into a voltage that the sound card samples.
- **MIDI keyboard:** sends note events (not sound) to a computer. *Example:* recording a melody into music software.
- **Digitizing tablet and touchscreen:** capture pen or finger positions. *Example:* a Wacom tablet for drawing.

![[mmt-u1-ccd-sony-icx493aqa-sensor-side.jpg|420]]
*Figure: a CCD image sensor from a digital camera: the green-tinted rectangle is the grid of light-sensitive cells (one per pixel) that turns the focused image into electric charge; the gold pins carry the signal to the ADC. Credit: User:Andrzej_w_k_2, CC BY 4.0, https://commons.wikimedia.org/wiki/File:CCD_SONY_ICX493AQA_sensor_side.jpg.*

### 5.2 Processing and interface hardware
- **Sound card:** ADC for recording, DAC for playback, plus mixing. *Example:* a USB audio interface for podcasts.
- **Video capture card:** digitizes an analogue or HDMI video signal. *Example:* streaming a game console to YouTube.
- **Hardware codec:** dedicated chip that compresses or decompresses video. *Example:* NVIDIA NVENC.
- **GPU:** renders 3D graphics and accelerates video. *Example:* games and Blender rendering.

### 5.3 Storage devices
High-capacity hard drives, SSDs, optical discs (CD, DVD, Blu-ray) and RAID arrays. *Example:* a film studio keeps raw footage on a RAID array.

![[mmt-u1-wacom-intuos4-pen-tablet.jpg|420]]
*Figure: a digitizing (graphics) tablet: the grey active area senses the pen's position and pressure, and the buttons on the left are programmable shortcuts; an input device for drawing and handwriting. Credit: Joe Ravi, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Wacom_Intuos4_Pen_Tablet.jpg.*

```mermaid
flowchart TD
  D["Multimedia<br/>devices"]:::inp --> G
  subgraph G ["Prof's three groups"]
  direction TB
  I["Input and capture: camera,<br/>scanner, mic, MIDI, tablet"] ~~~ P["Processing: sound card,<br/>capture card, codec, GPU"] ~~~ S["Storage: HDD, SSD,<br/>optical, RAID"]
  end
  class G pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The prof's three device groups with their members; one example each is enough in the exam.

## 6. Data path through a multimedia system
> [!example] Draw this (Diagram 2: from capture to presentation)

```mermaid
flowchart TD
  C["Capture: camera<br/>and microphone"]:::inp --> A["ADC: sample<br/>and quantize"]:::pro
  A --> E["Compress:<br/>codec on CPU/GPU"]:::pro
  E --> S["Store on disk<br/>or send on network"]:::pro
  S --> Dd["Decompress"]:::pro
  Dd --> DA["DAC and<br/>display driver"]:::pro
  DA --> P["Present: screen<br/>and speakers"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: one vertical chain of seven boxes; mark where each layer of section 3 acts (hardware at both ends, OS and middleware in the middle).

## 7. Discrete vs continuous media

| Basis | Discrete media | Continuous media |
|---|---|---|
| Depends on time? | No | Yes, fixed presentation rate |
| Examples | Text, still image, vector graphic | Audio, video, animation |
| Deadline | None; can load late | Every frame/sample has a deadline (33.3 ms per frame at 30 fps) |
| Data rate | Small, one-off | Large and steady (1.41 Mbit/s CD audio; 1.49 Gbit/s raw 1080p30) |
| OS support needed | Normal file I/O | Real-time scheduling, buffering, synchronization |

## 8. Requirements of a multimedia system [outside prof's notes: Buford Ch. 2]
1. **High processing power** for compression and rendering. *Example:* real-time 4K video editing needs a GPU.
2. **Large, fast storage.** *Example:* RAID for raw video footage.
3. **High-bandwidth, low-delay networks.** *Example:* video calls need steady bandwidth with low jitter.
4. **Real-time operating system support** for deadlines.
5. **Synchronization** within one stream (steady frame rate) and between streams (lip-sync within ±80 ms).
6. **Standard formats** so files play on any device. *Example:* MP4 with H.264.

| Advantages of the layered framework | Limitations |
|---|---|
| Layers can be upgraded separately | Each layer adds some delay |
| Common services (codecs, sync) are reused by all apps | General-purpose OSs give no hard real-time guarantee |
| Hardware details hidden from applications | High cost of fast storage and GPUs |

## 9. Applications
Video conferencing (all four layers in real time), media players, game consoles, digital TV set-top boxes, and authoring workstations. *Example:* a set-top box has hardware decoders (layer 1), a small real-time OS (layer 2), middleware for the programme guide and lip-sync (layer 3) and the TV menu app (layer 4).

## 10. Conclusion
A multimedia system integrates the generation, storage, communication and presentation of discrete and continuous media under computer control. Its architecture has four layers: hardware and devices, a real-time OS, middleware for synchronization and QoS, and applications. The CPU and GPU compress and process, storage supplies capacity and steady throughput, the OS schedules and buffers to meet deadlines, and I/O devices convert between the real world and bits through ADCs and DACs.

> [!tip] Remember
> - Discrete = time-independent (text, image); continuous = time-dependent (audio, video).
> - Four layers: hardware/device → OS/real-time kernel → middleware/sync → application/authoring.
> - Devices: input/capture, processing/interface, storage.
> - 30 fps → one frame every 33.3 ms; lip-sync within ±80 ms.
