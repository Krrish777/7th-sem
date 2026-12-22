---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 3
syllabus_topics:
  - "DVI technology"
  - "time base media representation and delivery"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# DVI Technology and Time-Based Media Representation and Delivery

> [!question] Asked: GU paper T-11682 (2025), Q7(b), 7 marks
> "What is DVI technology? Explain its features, working and role in delivering realtime multimedia content."
>
> **For 7 marks write:** sections 2, 4 (features), 5 (working with Diagram 1) and 7 (role in real-time delivery). **For 14 marks** add the components (3), PLV vs RTV with the table (6), time-based media representation (8), synchronization and delivery (9, 10), and the worked numbers (11).

> [!info] Source
> Follows the professor's class notes section 3.11 (DVI = Digital Video Interactive, an early hardware-assisted technology from RCA and Intel for real-time video decompression on ordinary PCs, with PLV (Production-Level Video, high-quality offline encoding) and RTV (Real-Time Video, lower-quality live encoding); time-based media need intra-media and inter-media (lip-sync about ±80 ms) synchronization and are delivered in containers (MP4, WebM, MPEG-TS) with PTS/DTS timestamps and adaptive bit-rate streaming). The i750 chip set, ActionMedia boards, AVSS/AVK software layers, the timeline, the quality of service terms and the numbers are [outside prof's notes], from Koegel Buford, *Multimedia Systems* (chapters on DVI and on time-based media) and Tay Vaughan, *Multimedia: Making it Work* (video chapter). Note: this DVI is not the Digital Visual Interface monitor connector, which has the same initials. Numbers computed in Python.

## 1. Introduction
In the late 1980s a PC could not play full-screen video: the CPU was too slow to decompress it and a CD-ROM delivered only 150 KB/s. **DVI (Digital Video Interactive)**, developed at RCA's David Sarnoff Research Center (shown in 1987) and later sold by **Intel** with IBM, solved this with special **video processor chips** on a plug-in board that decompressed video in real time. DVI was one of the first systems to put full-motion video, audio, stills and graphics together on a PC and a CD-ROM. Its ideas (asymmetric compression, hardware decoding, timed delivery of audio and video) are the basis of all later time-based multimedia.

## 2. Definitions
> [!note] Definitions
> - **DVI (Digital Video Interactive):** a hardware and software technology, built around Intel's i750 video processor chip set, that compresses digital video and audio for storage on CD-ROM or hard disk and decompresses and displays them in real time on a standard PC, so that full-motion video, audio, graphics and still images can be used interactively.
> - **Time-based media (continuous media):** media whose meaning depends on presenting values at specific instants in time, such as audio samples, video frames and animation; the timing is part of the content. **Representation** = how timing is recorded with the data; **delivery** = how the data is moved and played so that the timing is kept.

## 3. Components of a DVI system
- **i750 video processor chip set:**
  - **82750PB pixel processor:** a programmable processor that runs the decompression (and RTV compression) microcode and special effects on pixel data. Because it is **programmable**, new algorithms could be loaded as software.
  - **82750DB display processor:** reads the decoded frame from video memory, converts YUV to RGB, scales it and outputs it to the monitor.
- **Video RAM (VRAM):** frame buffers for decoding and display.
- **Audio processor:** a DSP that compresses and decompresses audio (ADPCM) in step with the video.
- **Capture hardware:** digitizes analog video from a camera or VCR for RTV.
- **Storage:** CD-ROM (150 KB/s) or hard disk.
- **Software:** **AVSS** (Audio Video Support System) and later **AVK** (Audio Video Kernel) under DOS, Windows and OS/2, giving programs calls to play, capture and synchronise audio and video streams.
- **Products:** Intel/IBM **ActionMedia** and **ActionMedia II** boards; the Pro750 development kit.

> [!example] Draw this (Diagram 1: DVI playback working)

```mermaid
flowchart TD
  CD["CD-ROM or disk:<br/>compressed DVI file"]:::inp --> HOST["Host PC CPU + AVSS/AVK:<br/>reads and splits streams"]:::pro
  HOST --> PIX["82750PB pixel processor:<br/>decompresses video"]:::pro
  HOST --> AUD["Audio DSP:<br/>decodes ADPCM audio"]:::pro
  PIX --> VRAM["Video RAM:<br/>frame buffers"]:::pro
  VRAM --> DISP["82750DB display processor:<br/>YUV → RGB, scale"]:::pro
  DISP --> OUT["Monitor + speakers:<br/>synchronised playback"]:::out
  AUD --> OUT
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The host only reads and splits the file; the dedicated chips do the heavy decompression, which is why a 1989 PC could play full-motion video.
To draw it: the storage box at the top, the host box, then two branches (video chips on one side, audio DSP on the other) meeting at the monitor and speakers.

## 4. Features of DVI
- **Real-time decompression in hardware:** full-motion video at up to 30 frames per second from CD-ROM data rates. *Example:* about 72 minutes of full-motion video on one CD-ROM (computed below).
- **Two compression modes:** **PLV** for best quality and **RTV** for live capture (section 6). Both are decoded by the same hardware.
- **Asymmetric compression:** PLV encoding needs a large computer, but playback needs only the DVI board.
- **Programmable processor:** algorithms are microcode, so the same board could later decode JPEG and other formats; designers were not locked into one algorithm.
- **YUV 9-bit colour format (4:1:0):** full-resolution luminance (Y) and one U and one V value per 4 × 4 block of pixels, giving 9 bits per pixel on average, using the eye's lower colour resolution.
- **Integrated media:** synchronised video, compressed audio, still images (in several resolutions) and graphics overlays with special effects (wipes, fades, scaling).
- **Interactivity:** the program can jump to any scene, branch on user choices and overlay text, because video is accessed as digital data on a random-access disc.

## 5. Working of DVI
**Authoring (compression) side:**
1. Video is captured from a camera or tape and digitized.
2. **PLV:** the frames are sent to a powerful compression facility (Intel's service on parallel computers) that compresses them offline, taking much longer than real time; or **RTV:** the DVI board compresses them itself in real time.
3. Compressed video is interleaved with ADPCM audio and stored as a file on CD-ROM or disk.

**Playback (decompression) side:**
1. The host CPU, through AVSS/AVK, reads the file at the disc data rate (about 150 KB/s for CD-ROM) and separates audio and video data into buffers.
2. The **pixel processor** decompresses each video frame into VRAM; the **audio DSP** decodes the sound.
3. The **display processor** converts YUV to RGB, scales the image and shows it at the right frame time.
4. The software checks video against audio timing and drops or repeats frames if needed, so lip-sync is kept.

```mermaid
flowchart TD
  CAP["Analog video:<br/>camera or tape"]:::inp --> DIG["Digitize frames"]:::pro
  DIG --> M{"Need best quality<br/>or live capture?"}:::dec
  M -->|"best quality"| PLV["PLV: offline encoding<br/>on a large computer"]:::pro
  M -->|"live / quick"| RTV["RTV: real-time encoding<br/>on the DVI board"]:::pro
  PLV --> FILE["DVI file on CD-ROM:<br/>video + ADPCM audio"]:::out
  RTV --> FILE
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The authoring path: the choice between PLV and RTV is made once, and both produce files that the same board plays back.

## 6. PLV vs RTV

| Basis | PLV (Production-Level Video) | RTV (Real-Time Video) |
|---|---|---|
| Where it is encoded | Offline, at a central compression facility on large parallel computers | On the PC's own DVI board, live |
| Encoding time | Much longer than real time (asymmetric) | Real time (nearly symmetric) |
| Quality | High, near VHS: full-screen, 30 fps | Lower: smaller or blockier images, lower frame rate |
| Use | Final published titles on CD-ROM | Editing previews, video mail, conferencing, quick authoring |
| Decoding | DVI board in real time | DVI board in real time |

> [!example] Draw this (Diagram 2: PLV and RTV, side by side summary)

```mermaid
flowchart TD
  V["Same source video"]:::inp --> P["PLV: offline, slow,<br/>high quality"]:::out
  V --> R["RTV: live, fast,<br/>lower quality"]:::dec
  P --> D["Both decoded in<br/>real time by i750"]:::pro
  R --> D
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The two modes differ only in how they are encoded; playback is identical.

## 7. Role of DVI in delivering real-time multimedia content
- **Made full-motion video possible on a PC:** the dedicated decoder met the 33 ms-per-frame deadline that a 1980s CPU could not.
- **Fitted video into the CD-ROM bottleneck:** compression of over 100:1 (computed below) let 150 KB/s carry full-motion video with sound.
- **Kept audio and video synchronised:** separate audio and video processors driven by the AVSS/AVK timing kept lip-sync during playback.
- **Showed the asymmetric model:** encode once with heavy computing, decode cheaply on millions of machines; MPEG and today's streaming use the same model.
- **Enabled interactive applications:** training simulations, museum kiosks, interactive encyclopaedias and the "Palenque" archaeology demo used DVI to branch instantly between video clips.
- **Path to later standards:** Intel turned RTV into the Indeo codec for software playback, and later DVI boards supported JPEG and MPEG; as CPUs grew faster, the hardware approach was replaced by software codecs and MPEG.

## 8. Time-based media representation
- **Media timeline:** each piece of time-based media is placed on a common time axis with a start time and duration. *Example:* a lesson where narration starts at 0 s, a video at 5 s and a caption at 12 s.
- **Logical units with timing:** continuous media are sequences of units (audio samples, video frames, MIDI events), each with a defined presentation time. *Example:* at 30 fps frame n is shown at n × 33.3 ms.
- **Timestamps in the stream:** MPEG uses a 90 kHz system clock. Each frame carries a **PTS (presentation time stamp:** when to show it**)** and, where B-frames reorder frames, a **DTS (decoding time stamp:** when to decode it**)**. A **program clock reference (PCR)** lets the receiver lock its clock to the sender's.
- **Containers:** a container file holds several timed tracks (video, audio, subtitles) with an index. *Example:* MP4 (ISO base media file format), WebM (Matroska), MPEG-TS (188-byte packets for broadcast).
- **Synchronization specification:** languages such as **SMIL** describe "play in parallel" or "play in sequence" relations between media objects.

![[mmt-u3-mpeg-transport-stream.png|420]]
*Figure: MPEG transport stream: audio, video and data of several programmes plus tables (PMT, EPG) are multiplexed into one timed stream, broadcast, and the receiver decodes and displays it. Credit: Daniel.Cardenas (uploader; no author field on the file page), CC BY 2.5, https://commons.wikimedia.org/wiki/File:MPEG_Transport_Stream_HL.svg.*

## 9. Synchronization requirements
- **Intra-media (intra-stream) synchronization:** keep the timing inside one stream: frames at a steady 25 or 30 fps, audio samples at a steady rate. *Example:* if frames arrive late, video judders.
- **Inter-media (inter-stream) synchronization:** keep different streams aligned. The main case is **lip-sync** between voice and lips, acceptable within about **±80 ms**. *Example (computed):* at 30 fps, 80 ms is **2.4 frames**, so a drift of more than 2 frames becomes visible.
- **Quality of service (QoS) terms:** **delay/latency** (time from source to display), **jitter** (variation in delay), **throughput** (bit rate available) and **loss rate**. Time-based media can tolerate some loss but not large jitter.

> [!example] Draw this (Diagram 3: delivering time-based media)

```mermaid
flowchart TD
  SRC["Encoded audio + video<br/>with PTS/DTS timestamps"]:::inp --> CONT["Container:<br/>MP4, WebM or MPEG-TS"]:::pro
  CONT --> NET["Network or disc:<br/>delay, jitter, varying bandwidth"]:::bad
  NET --> BUF["Client buffer:<br/>absorbs jitter"]:::pro
  BUF --> CLK["Media clock:<br/>compare PTS with clock"]:::dec
  CLK --> PLAY["Play frame and audio<br/>together: lip-sync ±80 ms"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The buffer and the clock are what turn an irregular network into regular, synchronised playback.
To draw it: one column; draw the buffer as a queue of small frame boxes and the clock as a dial.

## 10. Delivery of time-based media
- **Download-and-play:** whole file is fetched first; simple but slow start.
- **Progressive download:** playback starts once enough of the file has arrived (HTTP).
- **Streaming:** data are sent as they are played. Live and interactive streaming uses **RTP over UDP** with RTCP for feedback; broadcast TV uses **MPEG-TS**.
- **Adaptive bit-rate streaming (HLS, MPEG-DASH):** the video is encoded at several bit rates and cut into 2–10 s **segments**; a manifest file lists them, and the player chooses the next segment's quality from the measured bandwidth. *Example:* YouTube drops from 1080p to 480p when a phone moves to a weak mobile signal, instead of stopping.
- **Buffering and playout scheduling:** the player keeps a few seconds of media in a buffer so short network stalls do not interrupt playback.

![[mmt-u3-adaptive-streaming.png|420]]
*Figure: adaptive bit-rate streaming: the encoder makes several bit-rate versions (red, green, blue); the web server lists them in a manifest file, and the client requests the bit rate its current download speed can sustain. Credit: Dave Seddon, CC0, https://commons.wikimedia.org/wiki/File:Adaptive_streaming_overview_daseddon_2011_07_28.png.*

## 11. Worked numbers (computed)
- **CD-ROM capacity for DVI video:** 650 MB at 150 KB/s → 650,000,000 / 150,000 / 60 = **72.2 minutes** of full-motion video with sound (1× CD-ROM = 150 KB/s = 1.2 Mbit/s).
- **Compression needed:** raw 640 × 480, 24-bit, 30 fps = **221.2 Mbit/s**; at 1.2 Mbit/s this is **about 184:1**. Even PLV's working resolution of 256 × 240 in YUV9 (9 bits per pixel) at 30 fps is **16.6 Mbit/s** before compression, which is **13.8 times** the CD-ROM rate.
- **MPEG timestamps:** 90,000 ticks per second / 30 fps = **3,000 ticks per frame**, so frame n has PTS = PTS₀ + 3,000 n.
- **Lip-sync tolerance:** ±80 ms = **±2.4 frames** at 30 fps.

## 12. Advantages, limitations and applications

| Advantages | Limitations |
|---|---|
| First practical full-motion video on PCs and CD-ROM | Needed an expensive add-on board |
| PLV gave near-VHS quality at 1.2 Mbit/s | PLV encoding was slow, costly and done off-site |
| Programmable chips could take new algorithms | Proprietary; overtaken by MPEG standards and faster CPUs |
| Audio, video, stills and graphics synchronised in one system | RTV quality was clearly lower |

**Applications of DVI and time-based delivery:** interactive training and simulation on CD-ROM, museum and information kiosks, interactive encyclopaedias and education titles, desktop video editing previews and video mail (RTV), video conferencing; today the same delivery principles drive video on demand, IPTV, video calls and live sports streaming.

## 13. Conclusion
DVI was the RCA/Intel technology that first delivered full-motion, synchronised video and audio on ordinary PCs, using the i750 chip set (82750PB pixel processor and 82750DB display processor) to decompress in real time. Its two modes, high-quality offline PLV and live RTV, both played back on the same board, and compression of over 100:1 fitted about 72 minutes of video onto a CD-ROM. Time-based media need the same care today: timing is represented with timelines, PTS/DTS timestamps and containers, and delivery keeps intra-media and inter-media synchronization (lip-sync within ±80 ms) through buffering, clocks and adaptive bit-rate streaming.
