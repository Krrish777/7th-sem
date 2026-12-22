---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 1
syllabus_topics:
  - "CD-Audio"
  - "CD-ROM"
  - "CD-I"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# CD-Audio, CD-ROM and CD-I

> [!question] Likely question [predicted, not from a paper]
> "Explain the CD-Audio, CD-ROM and CD-I standards. Compare them on their book specification, purpose and data format." (14)
> "Write short notes on (a) CD-ROM (b) CD-I." (7 + 7)
>
> **For 7 marks write:** sections 2, 4, 5 and 7 (the comparison table). **For 14 marks** add how a CD stores and reads data (3), CD-ROM/XA (6), the sector diagram, the capacity calculation (8) and advantages and limitations (9).

> [!info] Source
> Follows the professor's class notes section **1.5** (optical storage standards: CD-Audio, CD-ROM, CD-ROM/XA, CD-I). The physical working of the disc (pits, lands, laser), the sector layouts and the CD-I player details are [outside prof's notes], from Tay Vaughan, *Multimedia: Making it Work* (Ch. 7, "CD-ROM"), Koegel Buford, *Multimedia Systems* (Ch. on optical storage) and the standards IEC 60908 (Red Book) and ISO/IEC 10149 (Yellow Book). All capacities and rates were computed in Python.

## 1. Introduction
Multimedia needs a cheap way to give the same large content (music, encyclopaedias, games) to millions of users. The **Compact Disc (CD)**, developed by Philips and Sony around 1980, solved this: a 120 mm plastic disc that holds hundreds of megabytes and costs very little to press. One physical disc grew into a family of standards, each written in a coloured "book": **Red** (audio), **Yellow** (computer data), **Green** (interactive).

## 2. Definition
> [!note] Definition: Optical disc and CD standards
> An **optical disc** stores data as microscopic **pits** and flat **lands** along a spiral track, read by a laser beam. The **CD standards** are specifications that fix how bits on the same physical disc are organised and used: **CD-Audio (CD-DA)** for uncompressed stereo audio (Red Book), **CD-ROM** for computer data with stronger error correction (Yellow Book), and **CD-I** for a self-contained interactive multimedia system played on a TV (Green Book). (Prof's notes 1.5)

## 3. How a CD stores and reads data [outside prof's notes: Vaughan Ch. 7]
1. **Pits and lands:** the data surface is a spiral track about 1.6 µm wide pressed with pits (bumps seen from the laser side); the rest is land. *Example:* the track of an 80-minute CD is about 5–6 km long.
2. **Laser reading:** a 780 nm infrared laser is focused on the track. A land reflects light strongly back to a photodiode; at the edge of a pit the light is scattered, so the reflection drops.
3. **Bits from transitions:** a change (pit-to-land or land-to-pit) means **1**; no change means **0**. Data are coded with **EFM** (Eight-to-Fourteen Modulation) so that pits are never too short or too long to read.
4. **Error correction:** **CIRC** (Cross-Interleaved Reed–Solomon Code) spreads and protects data so that a scratch up to about 2.5 mm long can be corrected.
5. **Constant Linear Velocity (CLV):** the disc turns faster when reading the inner track and slower at the outer track, so data pass the laser at a constant speed (about 1.2–1.4 m/s).

> [!example] Draw this (Diagram 1: reading a CD)

```mermaid
flowchart TD
  L["Laser diode<br/>780 nm"]:::inp --> F["Lens focuses beam<br/>on spiral track"]:::pro
  F --> D{"Land or pit<br/>edge?"}:::dec
  D -->|"land"| R1["Strong reflection"]:::pro
  D -->|"pit edge"| R2["Scattered, weak<br/>reflection"]:::pro
  R1 --> P["Photodiode measures<br/>light level"]:::pro
  R2 --> P
  P --> B["Transitions = 1, flat = 0;<br/>EFM decode, CIRC correct"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: a laser shining up through a lens onto a strip of pits and lands, the reflected beam going to a photodiode; label "pit edge = 1".

![[mmt-u1-compact-disk-data-layer-2d-3d.png|360]]
*Figure: an atomic-force microscope scan of a real CD's data layer, 15 µm × 15 µm: the dark elongated marks are pits lying along parallel tracks (top: seen from above; bottom: the same area in 3D, about 120 nm deep). Credit: Valacosa and Blair Lebert., CC BY 3.0, https://commons.wikimedia.org/wiki/File:Compact_disk_data_layer_2d_3d.PNG.*

![[mmt-u1-comparison-disk-storage.png|420]]
*Figure: the Audio Compact Disc (orange, middle left) is read along one spiral track at Constant Linear Velocity (CLV); compare the hard disk and floppy, which use concentric tracks at Constant Angular Velocity (CAV). Credit: Cmglee, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Comparison_disk_storage.svg.*

## 4. CD-Audio (CD-DA, Red Book)
**CD-DA (Compact Disc Digital Audio)** stores **uncompressed stereo PCM audio** sampled at **44.1 kHz** with **16-bit** resolution, for **74–80 minutes**. (PCM, Pulse Code Modulation: each sample stored directly as a binary number.)

- **Why 44.1 kHz:** human hearing reaches about 20 kHz, and the Nyquist theorem needs a sampling rate of at least twice the highest frequency (2 × 20 kHz = 40 kHz); 44.1 kHz gives a margin. *Example:* a 15 kHz cymbal is recorded correctly.
- **Why 16 bits:** 2¹⁶ = 65,536 levels give a signal-to-noise ratio of about 96 dB, enough for concert dynamics.
- **Bit rate:** 44,100 samples/s × 16 bits × 2 channels = **1,411,200 bit/s ≈ 1.41 Mbit/s** (176,400 bytes/s).
- **Structure:** audio is grouped into **tracks** (songs) with a table of contents; data move in sectors of 2,352 bytes, **75 sectors per second** (2,352 × 75 = 176,400 bytes/s). Each sector holds 588 stereo samples.
- **Capacity:** 74 min × 60 × 176,400 = **783.2 MB** of audio (80 min = 846.7 MB).
*Example:* any music album bought on CD; it plays in a car CD player with no computer.

## 5. CD-ROM (Yellow Book)
**CD-ROM (Compact Disc Read-Only Memory)** adapts CD-DA for general computer data by adding **stronger error detection and correction (EDC/ECC)**. Music can tolerate an uncorrected error (the player hides it by interpolating), but one wrong bit can crash a program, so CD-ROM adds a second layer of protection inside each sector.

- **Mode 1 (computer data):** of the 2,352 bytes in a sector, **2,048 bytes are user data**; the other 304 bytes (12.9%) are sync, header (address), EDC (Error Detection Code) and ECC (Error Correction Code).
- **Mode 2:** 2,336 user bytes with no extra ECC, for data that tolerate errors (audio, video).
- **Capacity:** 74 min × 60 s × 75 sectors = 333,000 sectors; × 2,048 bytes = 681,984,000 bytes = **650 MiB** (80 min: 703 MiB, sold as "700 MB").
- **Speed:** "1×" = 75 sectors/s × 2,048 bytes = **150 KiB/s (153.6 kB/s)**; a 52× drive reads up to about 8 MB/s at the outer edge.
- **File system:** ISO 9660 so any computer (Windows, Mac, Linux) can read the files.
*Example:* software installation discs, Encarta encyclopaedia, PC games of the 1990s.

> [!example] Draw this (Diagram 2: CD-ROM Mode 1 sector, 2,352 bytes)

```mermaid
flowchart TD
  S1["Sync: 12 bytes"]:::dec --> S2["Header: 4 bytes<br/>address + mode"]:::dec
  S2 --> S3["User data:<br/>2,048 bytes"]:::out
  S3 --> S4["EDC: 4 bytes<br/>error detection"]:::pro
  S4 --> S5["Zero: 8 bytes"]:::dec
  S5 --> S6["ECC: 276 bytes<br/>error correction"]:::pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: one vertical bar split into six parts; total 12 + 4 + 2,048 + 4 + 8 + 276 = 2,352 bytes. A CD-DA sector instead uses all 2,352 bytes for audio samples.

## 6. CD-ROM/XA (Yellow Book extension)
**CD-ROM/XA (eXtended Architecture)**, by Philips, Sony and Microsoft (1989), **interleaves compressed audio (ADPCM) with video and computer data sectors** so that they can be played together in step. (ADPCM, Adaptive Differential PCM: stores the change between samples with an adaptive step, giving 2–4 times less data than PCM.)
- **Mode 2 Form 1:** 2,048 user bytes with ECC, for programs and pictures.
- **Mode 2 Form 2:** 2,324 user bytes without ECC, for audio and video where a rare error is acceptable.
- Sectors of different kinds alternate on the track, so the drive reads speech and pictures together with no pause. *Example:* a talking encyclopaedia showing an image while narrating; Kodak Photo CD and Video CD were built on XA.

```mermaid
flowchart TD
  T["Spiral track read<br/>in order"]:::inp --> a1["Sector: ADPCM audio<br/>Form 2"]:::pro
  a1 --> v1["Sector: image or<br/>video data, Form 1"]:::pro
  v1 --> a2["Sector: ADPCM audio<br/>Form 2"]:::pro
  a2 --> c1["Sector: program<br/>data, Form 1"]:::pro
  c1 --> O["Player separates them:<br/>sound + picture in sync"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Interleaving in CD-ROM/XA: audio, image and program sectors alternate along the track, so one continuous read feeds all of them.

## 7. CD-I (Compact Disc Interactive, Green Book)
**CD-I** is a **self-contained consumer multimedia system** that integrates audio, video, text and graphics on a **dedicated player connected to a TV**. Defined by Philips and Sony (1986) and sold from 1991. [Player details outside prof's notes: Buford]
- **Hardware:** the player has its own CPU (Motorola 68000 family), memory, audio and video decoders; the user controls it with a remote or a thumb-stick pad. No PC is needed.
- **Operating system:** **CD-RTOS** (Compact Disc Real-Time OS, based on OS-9) is built into the player, so every disc runs on every CD-I player.
- **Media formats:** ADPCM audio at several quality levels, several image codings for natural and drawn pictures, and full-motion MPEG-1 video with an add-on cartridge.
- **Interactivity:** the user navigates menus, games and lessons on the TV.
*Example:* CD-I titles included interactive children's games, golf tutorials and museum tours; the Philips CD-i 910/220 players.
- **Outcome:** CD-I failed commercially against PCs with CD-ROM drives and game consoles, but its ideas (interleaved audio/video, interactive TV menus) passed into Video CD and DVD.

```mermaid
flowchart TD
  D["CD-I disc:<br/>audio, video,<br/>text, graphics"]:::inp --> P["CD-I player:<br/>68000 CPU + CD-RTOS<br/>+ decoders"]:::pro
  R["Remote or<br/>thumb-stick pad"]:::inp --> P
  P --> TV["Television:<br/>picture and sound"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
CD-I is a closed system: disc + dedicated player + TV, with the user's remote as the only input.

![[mmt-u1-cd-i-910-console-set.jpg|420]]
*Figure: the Philips CDI 910 CD-Interactive player with its thumb-stick game pad: a stand-alone box that plays CD-I discs on a TV, with no PC needed; the label also shows CD-Audio and Photo CD compatibility. Credit: Evan-Amos, Public domain, https://commons.wikimedia.org/wiki/File:CD-i-910-Console-Set.jpg.*

## 8. Comparison of CD standards

| Basis | CD-Audio (CD-DA) | CD-ROM | CD-ROM/XA | CD-I |
|---|---|---|---|---|
| Book | Red Book | Yellow Book | Yellow Book extension | Green Book |
| Purpose | Music | Computer data and software | Synchronized audio + video + data | Interactive multimedia on a TV |
| User bytes per sector | 2,352 (audio) | 2,048 (Mode 1) | 2,048 (Form 1) / 2,324 (Form 2) | Uses XA-style Form 1/Form 2 sectors |
| Error correction | CIRC only | CIRC + EDC/ECC | ECC in Form 1 only | As XA |
| Capacity (74 min) | 783 MB audio | 650 MiB | Up to about 738 MiB in Form 2 | Similar to XA |
| Playback device | Audio CD player | PC CD-ROM drive | PC drive with XA support | Dedicated CD-I player + TV |
| Example | Music album | Software installer | Photo CD, talking encyclopaedia | CD-I games and tutorials |

```mermaid
flowchart TD
  CD["Compact Disc<br/>physical disc"]:::inp --> R["Red Book:<br/>CD-DA audio"]:::pro
  R --> Y["Yellow Book:<br/>CD-ROM data"]:::pro
  Y --> X["Yellow Book ext:<br/>CD-ROM/XA"]:::pro
  X --> G["Green Book:<br/>CD-I interactive"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The family as a chain: each standard builds on the one above it, adding data protection (ROM), interleaving (XA) and a full player system (CD-I).

## 9. Advantages and limitations of CD media

| Advantages | Limitations |
|---|---|
| Large capacity for its time (650–700 MB). *Example:* a whole encyclopaedia on one disc. | Read-only (pressed discs); writable CD-R/RW came later |
| Very cheap to press in volume | Slow: 1× = 150 KiB/s, and seek times of about 100 ms |
| Standard format readable worldwide | Small by today's standards (one DVD = about 7 CDs) |
| Durable; no wear when read (no contact) | Scratches and poor storage can cause unreadable sectors |
| Random access to any track | Displaced by downloads and streaming |

## 10. Applications
Music distribution (CD-DA), software and game distribution, multimedia encyclopaedias and training (CD-ROM), photo archives and Video CDs (XA), interactive TV entertainment and education (CD-I), and archives of documents and catalogues.

## 11. Conclusion
The CD family uses one physical disc with pits and lands read by a laser, but organises the bits differently for each purpose. CD-Audio (Red Book) stores 44.1 kHz, 16-bit stereo PCM at 1.41 Mbit/s for 74–80 minutes. CD-ROM (Yellow Book) keeps 2,048 bytes per sector for data and adds EDC/ECC, giving 650 MiB. CD-ROM/XA interleaves ADPCM audio with images and data for synchronized playback, and CD-I (Green Book) wraps all of this in a dedicated player connected to a TV.

> [!tip] Remember
> - Red = CD-DA audio, Yellow = CD-ROM data, Yellow ext = CD-ROM/XA, Green = CD-I.
> - 44,100 × 16 × 2 = 1.41 Mbit/s; 75 sectors/s × 2,352 bytes.
> - Mode 1: 2,048 user bytes of 2,352 → 650 MiB on 74 min; 1× = 150 KiB/s.
> - XA interleaves ADPCM audio with data; CD-I = disc + own player (CD-RTOS) + TV.
