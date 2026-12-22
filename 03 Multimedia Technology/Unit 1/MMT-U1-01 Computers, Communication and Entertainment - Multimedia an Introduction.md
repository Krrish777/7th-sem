---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 1
syllabus_topics:
  - "Computers, communication and entertainment"
  - "multimedia an introduction"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Computers, Communication and Entertainment - Multimedia an Introduction

> [!question] Asked: GU paper T-11682 (2025), Q1(a), 2 marks
> "Define communication technology and mention any one multimedia communication device."
> **For 2 marks write:** the definition box in section 2 (communication technology) plus one device from section 3, e.g. a video-conferencing camera or an ADSL modem.
>
> **Likely 14-mark question [predicted, not from a paper]:** "What is multimedia? Explain how computers, communication and entertainment converge in multimedia. Discuss the elements and types of multimedia with examples." (14)
> **For 7 marks write:** sections 2, 3 (with Diagram 1) and 5. **For 14 marks** add the media elements with their sizes (4), characteristics (6), the comparison table (7), advantages and applications (8, 9).

> [!info] Source
> Follows the professor's class notes sections **1.1** (computers, communication and entertainment) and **1.2** (multimedia: an introduction). The media-size figures were computed in Python. The five media elements and the "convergence" view follow Tay Vaughan, *Multimedia: Making it Work*, Ch. 1, and Koegel Buford, *Multimedia Systems*, Ch. 1 [outside prof's notes where marked].

## 1. Introduction
Until the 1980s three industries worked apart: **computers** processed numbers and text, **telecommunication** carried voice over telephone lines, and **entertainment** (film, TV, music) broadcast analogue programmes. Once every kind of information (text, sound, picture, video) could be stored as **digital bits**, the same machine could process it, the same network could carry it, and the same content could be sold to all three markets. That meeting point is **multimedia**.

## 2. Definition
> [!note] Definition: Multimedia
> **Multimedia** is the computer-controlled integration of text, graphics, drawings, still and moving images (video), animation, audio and any other media, where every type of information can be represented, stored, transmitted and processed digitally. (Prof's notes 1.2)

> [!note] Definition: Communication technology (Q1(a))
> **Communication technology** is the set of hardware, networks and protocols used to transmit information (voice, data, images, video) from a sender to a receiver over a distance, e.g. broadband networks, optical fibre, wireless links and packet switching. *One multimedia communication device:* a **video-conferencing camera/terminal**, or an **ADSL modem** that brings streaming video into a home.

**Key terms used below**
- **Medium** (plural *media*): one form of information, e.g. audio. *Example:* a song is the audio medium.
- **Digitization:** converting an analogue signal (light, sound) into numbers by sampling and quantizing. *Example:* a microphone's voltage sampled 44,100 times a second for a CD.
- **Convergence:** the merging of separate industries and devices because they now handle the same digital data. *Example:* one smartphone is a computer, a phone and a TV.

## 3. Convergence of computers, communication and entertainment
Multimedia sits at the meeting point of three industries, driven by the digitization of all media (Prof's notes 1.1).

1. **Computers** provide high-speed processing (CPUs and GPUs), random-access storage and interactive software that can handle text, graphics, audio and video at the same time. *Example:* a laptop edits a video, adds music and titles, and plays the result in real time.
2. **Communication** provides broadband networks, optical fibre, wireless protocols and packet switching, so rich media can be sent in real time and shared across the world. *Example:* a Zoom call carries live video and audio between India and the USA with less than a second of delay.
3. **Entertainment** (film, television, gaming and music) supplies high-quality content, storytelling skills and consumer demand. That demand pays for faster hardware and better compression. *Example:* the demand for HD streaming pushed the H.264 and H.265 video standards into every phone.

> [!example] Draw this (Diagram 1: three industries converge into multimedia)

```mermaid
flowchart TD
  subgraph IN ["Three industries"]
  direction TB
  C["Computers: processing,<br/>storage, software"] ~~~ N["Communication: broadband,<br/>fibre, wireless"] ~~~ E["Entertainment: film,<br/>TV, games, music"]
  end
  IN --> D["Digitization:<br/>all media as bits"]:::pro
  D --> M["Multimedia: integrated,<br/>interactive content"]:::out
  M --> X["Netflix, video calls,<br/>online games"]:::out
  class IN inp
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: three boxes on top (computers, communication, entertainment), arrows into one "digitization" box, then down to "multimedia" and its examples.

![[mmt-u1-librem5-phone-convergence-screen-keyboard-mouse.jpg|420]]
*Figure: convergence in one device: a smartphone (bottom centre) acts as the computer, driving a monitor, keyboard, mouse and headphones, while the screen shows maps, photos and web pages. Credit: Purism team, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Librem5_phone_convergence_-_screen_keyboard_mouse.jpg.*

**Why digitization made convergence possible**
- **One representation:** once text, sound and pictures are all numbers, one CPU, one disk and one network can handle all of them. *Example:* a WhatsApp message can carry text, a photo, a voice note and a video.
- **Copying without loss:** a digital copy is identical to the original. *Example:* the 100th copy of an MP3 sounds the same as the first, unlike a cassette copy.
- **Compression:** digital data can be compressed, so large media fit on networks and discs. *Example:* an MP3 is about 11 times smaller than the CD audio it came from.
- **Processing and editing:** digital media can be cut, mixed and searched by software. *Example:* removing background noise from a lecture recording in Audacity.

![[mmt-u1-multimedia-pc.jpg|420]]
*Figure: the back of a multimedia PC: the video card (DVI, S-video and VGA outputs, top row) and the sound card (coloured audio jacks for microphone, line-in and speakers, bottom row) are what let one computer handle pictures and sound. Credit: Hans Jørn Storgaard Andersen at da.wikipedia, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Multimedia-pc.jpg.*

## 4. Elements (media types) of multimedia [outside prof's notes: element list from Vaughan Ch. 1]
The prof's definition lists the media; each is explained below with its typical size, because the size decides how it is stored and sent.

```mermaid
flowchart TD
  MM["Multimedia<br/>elements"]:::inp --> L
  subgraph L ["Media types"]
  direction TB
  t["Text: titles, menus,<br/>hyperlinks"] ~~~ g["Graphics: vector<br/>drawings, charts"] ~~~ i["Images: bitmap<br/>photographs"] ~~~ a["Audio: speech,<br/>music, effects"] ~~~ v["Video: recorded<br/>moving pictures"] ~~~ an["Animation: computer-<br/>made movement"]
  end
  class L pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The six media types stacked in one column; text, graphics and images are discrete, the last three change with time.

1. **Text:** characters, headings, menus and hyperlinks; the smallest medium. *Example:* one page of about 2,000 characters takes about 2 KB.
2. **Graphics (drawings):** shapes stored as mathematical objects (lines, curves). *Example:* a company logo in SVG format.
3. **Still images (bitmaps):** a grid of pixels, each with a colour value. *Example:* a 1024 × 768 photo at 24 bits per pixel needs 2.36 MB uncompressed.
4. **Audio:** sampled sound. *Example:* CD-quality stereo (44.1 kHz, 16-bit, 2 channels) needs 1.41 Mbit/s, i.e. 10.58 MB per minute.
5. **Video:** a sequence of images (frames) shown fast enough to look continuous. *Example:* 640 × 480 colour video at 30 frames/s needs 221 Mbit/s, about 1.66 GB per minute, before compression.
6. **Animation:** movement generated by the computer from drawings or 3D models. *Example:* a moving arrow that shows blood flow in a biology tutorial.

| Medium | Example | Uncompressed size (computed) | Time-dependent? |
|---|---|---|---|
| Text | 1 page, 2,000 characters | about 2 KB | No |
| Image | 1024 × 768, 24-bit | 2.36 MB | No |
| Audio | 1 min CD stereo | 10.58 MB (1.41 Mbit/s) | Yes |
| Video | 1 min, 640 × 480, 30 fps | 1.66 GB (221 Mbit/s) | Yes |
| Video | 1 min, 1920 × 1080, 30 fps | 11.2 GB (1.49 Gbit/s) | Yes |

*Formula used:* data rate = width × height × bits per pixel × frames per second (video) or sampling rate × bits per sample × channels (audio). For CD audio: 44,100 × 16 × 2 = 1,411,200 bit/s.

## 5. Types of multimedia
### 5.1 Interactive multimedia
The end user controls **which** elements are delivered and **when**, by clicking, touching or speaking (Prof's notes 1.2). *Example:* an educational simulation where the student changes the angle of a projectile and sees the new path; a video game.

### 5.2 Hypermedia
**Hypertext** is text with links (**hyperlinks**) that jump to other text. **Hypermedia** extends hypertext: the linked items (called **nodes**) can be text, audio, video or graphics, and the user moves through them in a non-linear order. *Example:* a Wikipedia article with links to other articles, an audio pronunciation clip and an embedded video.

> [!example] Draw this (Diagram 2: hypermedia as linked nodes)

```mermaid
flowchart TD
  H["Home page<br/>text node"]:::inp --> P["Photo node"]:::pro
  H --> V["Video node"]:::pro
  P --> T["Related article<br/>text node"]:::pro
  V --> T
  T --> A["Audio clip<br/>node"]:::out
  A -.->|"link back"| H
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: a home node on top with links to a photo, an audio clip and a video; two of them link to a related article and the audio links back home; the user may follow any path.

### 5.3 Linear and non-linear multimedia
- **Linear multimedia** plays from start to end with no navigation control by the viewer. *Example:* a cinema film or a PowerPoint slide show set to auto-advance.
- **Non-linear multimedia** gives the user control over the order and progress, usually through links and menus. *Example:* a museum kiosk where visitors choose which gallery to explore; a training CD with a menu of chapters.

```mermaid
flowchart TD
  subgraph LIN ["Linear: fixed order"]
  direction TB
  l1["Scene 1"] --> l2["Scene 2"] --> l3["Scene 3"] --> l4["End"]
  end
  subgraph NON ["Non-linear: user chooses"]
  direction TB
  m["Menu"] --> c1["Chapter A"]
  m --> c2["Chapter B"]
  c2 --> q{"Quiz passed?"}
  end
  LIN ~~~ NON
  class LIN pro
  class NON out
  class q dec
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Left: one fixed path; right: a menu and a decision, so each user may follow a different path.

## 6. Characteristics of a multimedia system [outside prof's notes: Buford Ch. 1]
1. **Computer-controlled:** a computer produces, stores and presents the media. *Example:* a media player decides when each frame and sound sample is output.
2. **Integrated:** several media are combined in one presentation and kept in step. *Example:* subtitles appear in time with the spoken words of a film.
3. **Digital representation:** every medium is stored as bits, so it can be compressed, copied and sent over networks. *Example:* a song stored as an MP3 file.
4. **Interactive:** the user can steer the content. *Example:* choosing the camera angle in a sports streaming app.
5. **Mix of discrete and continuous media:** text and images do not depend on time, but audio and video must be played at a fixed rate. *Example:* video must be shown at 25 or 30 frames/s or it stutters.

## 7. Comparison: linear vs non-linear, hypertext vs hypermedia

| Basis | Linear multimedia | Non-linear multimedia |
|---|---|---|
| User control | None; plays start to end | User chooses order and pace |
| Structure | Sequence | Network of linked nodes |
| Authoring effort | Low | High (links, menus, decisions) |
| Example | Cinema film, TV advert | Video game, e-learning course, website |

| Basis | Hypertext | Hypermedia |
|---|---|---|
| Nodes contain | Text only | Text, images, audio, video, animation |
| Example | A plain-text help file with links | A website with linked videos and sound |

## 8. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Information is easier to understand when shown in several forms (picture + voice + text). *Example:* an animated heart beating with narration. | Large data sizes: video needs storage and bandwidth (1.49 Gbit/s for raw 1080p). |
| Interactivity holds attention and lets users learn at their own pace. | Needs costly hardware and skilled authors (artists, editors, programmers). |
| One digital file reaches millions through networks. | Compatibility problems between formats, codecs and players. |
| Content can be updated and reused. | Copyright and piracy risks, since digital copies are perfect. |

## 9. Applications
- **Education:** e-learning courses, virtual labs. *Example:* NPTEL video lectures with quizzes.
- **Entertainment:** games, streaming, CGI films. *Example:* Netflix, PUBG.
- **Business:** video conferencing, product demos, digital marketing. *Example:* a Teams meeting with screen sharing.
- **Public information:** touch-screen kiosks at airports and museums.
- **Medicine:** telemedicine, 3D views of CT and MRI scans.

```mermaid
flowchart TD
  MM["Multimedia<br/>applications"]:::inp --> AP
  subgraph AP ["Fields"]
  direction TB
  ed["Education:<br/>e-learning, virtual labs"] ~~~ en["Entertainment:<br/>games, streaming"] ~~~ bu["Business:<br/>video calls, marketing"] ~~~ pu["Public places:<br/>kiosks"] ~~~ me["Medicine:<br/>telemedicine, scans"]
  end
  class AP out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The five fields in one column; give one named example for each in the exam.

## 10. Conclusion
Multimedia is the computer-controlled integration of text, graphics, images, audio, video and animation, all in digital form. It became possible when computers (processing and storage), communication (broadband networks) and entertainment (content and demand) converged on the same digital data. It can be linear or non-linear, and interactive multimedia and hypermedia let the user choose what to see and when. Its main costs are data size and production effort; its gains are clearer communication and reach.

> [!tip] Remember
> - Convergence = computers + communication + entertainment, made possible by digitization.
> - Six media: text, graphics, images, audio, video, animation; the last three are time-dependent.
> - CD audio = 44,100 × 16 × 2 = 1.41 Mbit/s; raw 1080p30 video = 1.49 Gbit/s.
> - Interactive (user controls what and when), hypermedia (linked nodes of any medium), linear vs non-linear.
