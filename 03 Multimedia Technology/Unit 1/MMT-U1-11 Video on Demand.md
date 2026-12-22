---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 1
syllabus_topics:
  - "video on demand"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Video on Demand

> [!question] Likely question [predicted, not from a paper]
> "What is Video on Demand? Explain the architecture of a VoD system and compare True VoD with Near VoD." (14)
> "Write a short note on Video on Demand." (7)
>
> **For 7 marks write:** sections 2, 3 (architecture with Diagram 1), 5 and 6 (True and Near VoD) and the comparison table (8). **For 14 marks** add the working steps (4), the bandwidth calculations (5, 6), the other VoD models (7), the requirements (9) and the applications (11).

> [!info] Source
> Follows the professor's class notes section **1.13** (Video on Demand: True VoD with a dedicated stream and full VCR controls; Near VoD with staggered broadcasts). The system architecture, the working steps, the business models (SVOD, TVOD, AVOD) and the bandwidth calculations are [outside prof's notes], from Koegel Buford, *Multimedia Systems* (VoD and multimedia server chapters) and Tay Vaughan, *Multimedia: Making it Work*. All numbers were computed in Python.

## 1. Introduction
Broadcast TV decides what you watch and when: a film starts at 9 pm, and if you are late you miss the start. **Video on Demand (VoD)** reverses this: the viewer chooses the title and the start time, and can pause or rewind. It became possible when video could be compressed (MPEG), stored on large servers and sent over broadband networks (ADSL, cable, fibre). Netflix, YouTube and Hotstar are today's examples.

## 2. Definition
> [!note] Definition: Video on Demand
> **Video on Demand (VoD)** allows users to select and watch video content over a network whenever they choose, rather than at a scheduled broadcast time. Architectures include **True VoD** (a dedicated stream per user with full VCR controls: pause, rewind, fast-forward) and **Near VoD** (the same title broadcast staggered every few minutes across multiple channels). (Prof's notes 1.13)

- **VCR controls:** play, pause, stop, rewind, fast-forward and seek, as on a video cassette recorder.
- **Unicast:** one separate stream for each viewer. **Broadcast/multicast:** one stream received by many viewers.

## 3. Architecture of a VoD system [outside prof's notes: Buford]
> [!example] Draw this (Diagram 1: VoD system architecture)

```mermaid
flowchart TD
  CS["Content storage:<br/>RAID, encoded titles"]:::inp --> VS["Video server:<br/>admission control,<br/>streaming, VCR control"]:::pro
  CT["Control and billing:<br/>catalogue, login, DRM"]:::dec --> VS
  VS --> BN["Backbone network:<br/>fibre, ATM/IP"]:::pro
  BN --> AN["Access network:<br/>ADSL, cable, fibre, 4G"]:::pro
  AN --> CL["Client: set-top box,<br/>smart TV, phone"]:::pro
  CL --> U["Viewer with<br/>remote control"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: a vertical chain from storage to viewer, with the control/billing box feeding into the video server from the side.

1. **Content storage and video server:** stores the encoded films (e.g. MPEG-2, H.264) on RAID arrays and streams them with real-time scheduling and admission control. *Example:* a server farm holding 1,000 films at 4 Mbit/s, about 3.6 TB.
2. **Control, catalogue and billing:** the menu of titles, user login, payment and **DRM** (Digital Rights Management: encryption so content cannot be copied freely).
3. **Backbone network:** high-capacity links between servers and local distribution points. *Example:* fibre links carrying many streams to each city.
4. **Access network:** the last link to the home: ADSL, cable modem, fibre (FTTH) or mobile. *Example:* an 8 Mbit/s ADSL line carries one HD stream.
5. **Client device:** a **set-top box** (decoder connected to the TV), smart TV, PC or phone that decodes the stream and sends the viewer's commands upstream.

![[mmt-u1-motorola-iptv.jpg|380]]
*Figure: a set-top box (Motorola VIP1216 IPTV receiver): it decodes the video stream for the TV and sends the remote's menu, OK and arrow commands back to the VoD server. Credit: www.trek.today, CC BY 2.0, https://commons.wikimedia.org/wiki/File:Motorola_IPTV.jpg.*

## 4. Working of a VoD session
```mermaid
flowchart TD
  B["1. Browse catalogue<br/>and choose a film"]:::inp --> A["2. Login, payment,<br/>DRM licence"]:::pro
  A --> AC{"3. Server has<br/>capacity?"}:::dec
  AC -->|"no"| W["Wait or lower<br/>quality"]:::bad
  AC -->|"yes"| S["4. Stream starts;<br/>client buffers"]:::pro
  S --> V["5. VCR commands:<br/>pause, seek, rewind"]:::pro
  V --> E["6. End: release<br/>stream resources"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The life of one request: browse, authorise, admit, stream, control, release.

1. The viewer browses the menu on the set-top box and selects a title.
2. The control server checks the subscription or payment and issues a DRM key.
3. **Admission control:** the server accepts the request only if it has disk and network capacity left for one more stream.
4. The stream starts; the client keeps a few seconds in a buffer to absorb network jitter.
5. VCR commands go upstream (e.g. by RTSP), and the server changes what it sends.
6. At the end, the server frees the stream so another viewer can be admitted.

## 5. True VoD
Each viewer gets a **dedicated (unicast) stream** that starts the moment they press play and obeys **full VCR controls**. Pausing stops only that viewer's stream.
- **Bandwidth grows with viewers:** total = number of viewers × stream rate. *Example (computed):* 1,000 viewers at 4 Mbit/s need **4 Gbit/s**; 10,000 viewers of 8 Mbit/s HD need **80 Gbit/s** of server and network capacity.
- **Server load:** one disk read schedule per viewer, so large RAID arrays and real-time scheduling are needed.
*Example:* Netflix, Amazon Prime Video and YouTube work as True VoD (unicast HTTP streaming, often via content delivery networks that keep copies near the viewers).

```mermaid
flowchart TD
  SV["Video server"]:::inp --> G
  subgraph G ["One private stream per viewer"]
  direction TB
  S1["Viewer A: started 8:02,<br/>paused"] ~~~ S2["Viewer B: started 8:05,<br/>playing"] ~~~ S3["Viewer C: started 8:11,<br/>rewinding"]
  end
  G --> T["Total = viewers × rate:<br/>1,000 × 4 Mbit/s = 4 Gbit/s"]:::dec
  class G pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
True VoD: one private stream per viewer, each with its own state, so bandwidth grows with the audience.

![[mmt-u1-unicast-streaming.png|360]]
*Figure: unicast delivery as in True VoD: the server sends a separate stream to each client, so three viewers cost three streams. Credit: Andrew D White, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Unicast_streaming.svg.*

## 6. Near VoD
The same title is **broadcast on several channels, each starting a few minutes after the previous one (staggered)**. A viewer joins the next channel to start, so the wait is at most the stagger interval. 
- **Number of channels** = film length ÷ stagger interval. **Maximum wait** = interval; **average wait** = interval ÷ 2.
- **Bandwidth does not grow with viewers:** all viewers of a channel share one broadcast stream.
- **VCR emulation:** "pause" or "rewind" is done by switching to a channel that started later (in steps of the interval), so control is coarse.

**Worked example (computed), 120-minute film at 4 Mbit/s:**

| Stagger interval | Channels needed | Max wait | Average wait | Total bandwidth (any number of viewers) |
|---|---|---|---|---|
| 5 min | 24 | 5 min | 2.5 min | 96 Mbit/s |
| 10 min | 12 | 10 min | 5 min | 48 Mbit/s |
| 15 min | 8 | 15 min | 7.5 min | 32 Mbit/s |

Compare: with True VoD, 1,000 viewers of this film would need 4,000 Mbit/s; Near VoD with 10-minute stagger serves any number of viewers with 48 Mbit/s.
*Example:* hotel and in-flight "movies starting every 15 minutes", and pay-per-view cable channels.

> [!example] Draw this (Diagram 2: Near VoD staggered channels)

```mermaid
flowchart TD
  F["One 120-min film,<br/>10-min stagger"]:::inp --> C1["Channel 1:<br/>starts 8:00"]:::pro
  C1 --> C2["Channel 2:<br/>starts 8:10"]:::pro
  C2 --> C3["Channel 3:<br/>starts 8:20"]:::pro
  C3 --> CN["... Channel 12:<br/>starts 9:50"]:::pro
  CN --> V["Viewer arriving 8:13<br/>joins channel 3 at 8:20,<br/>waits 7 min"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: a time axis with 12 horizontal bars of equal length, each shifted right by 10 minutes; mark a viewer arriving between two starts.

![[mmt-u1-multicast-stream.png|360]]
*Figure: multicast/broadcast delivery as in Near VoD: the server sends one stream into a multicast-enabled network and every client on that channel receives the same copy. Credit: Andrew D White, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Multicast_stream.svg.*

## 7. Other VoD models [outside prof's notes]
- **Quasi-VoD (batching):** requests for the same title within a short window are grouped and served by one multicast stream. *Example:* five viewers asking for the same film in 2 minutes share one stream.
- **SVOD (Subscription VoD):** monthly fee, unlimited viewing. *Example:* Netflix.
- **TVOD (Transactional VoD):** pay per title or rental. *Example:* renting a new release on Apple TV.
- **AVOD (Advertising VoD):** free with adverts. *Example:* YouTube, MX Player.

## 8. True VoD vs Near VoD

| Basis | True VoD | Near VoD |
|---|---|---|
| Stream | Dedicated unicast stream per viewer | Shared broadcast, staggered channels |
| Start time | Immediately | Next start slot (wait up to the interval) |
| VCR controls | Full: pause, rewind, fast-forward, seek | Coarse: jump between channels |
| Bandwidth | Viewers × rate (1,000 × 4 Mbit/s = 4 Gbit/s) | Channels × rate, independent of viewers (12 × 4 = 48 Mbit/s) |
| Upstream channel needed | Yes, for commands | Little or none |
| Server cost | High | Low |
| Example | Netflix, YouTube | Hotel/in-flight films, pay-per-view cable |

## 9. Requirements and challenges
1. **High bandwidth** in the backbone and access network. *Example:* HD needs 5–8 Mbit/s per home.
2. **Powerful servers:** RAID storage, real-time disk scheduling, large buffers, admission control.
3. **Low start-up delay and smooth playback:** client buffering and adaptive bit-rate streaming.
4. **Interactive control** with fast response to VCR commands.
5. **Security and DRM** against piracy; billing.
6. **Scalability:** popular releases create huge peaks; content delivery networks cache copies near users.

## 10. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Watch any title at any time | High server and network cost (True VoD) |
| VCR control: pause, rewind, skip | Needs a fast, stable connection; buffering on weak links |
| Huge catalogue without physical media | Near VoD still makes the viewer wait and gives coarse control |
| Personal recommendations and pay-per-use | Piracy risk; DRM and licensing complexity |

## 11. Applications
- **Entertainment:** Netflix, Prime Video, Hotstar, YouTube.
- **Education:** recorded lectures (NPTEL, SWAYAM), MOOCs.
- **Hotels, hospitals and aircraft:** in-room and in-seat films (often Near VoD).
- **Corporate training:** on-demand training videos on the intranet.
- **News and sports:** catch-up TV and match highlights.

## 12. Conclusion
Video on Demand lets viewers choose what to watch and when. A VoD system has content storage and a video server, control and billing, a backbone and an access network, and a client such as a set-top box. True VoD gives each viewer a dedicated stream with full VCR control, so its bandwidth grows with the audience (1,000 × 4 Mbit/s = 4 Gbit/s); Near VoD broadcasts the same film on staggered channels, so 12 channels (48 Mbit/s) serve any number of viewers of a 120-minute film with at most a 10-minute wait.

> [!tip] Remember
> - True VoD = unicast per viewer + full VCR control; bandwidth = viewers × rate.
> - Near VoD = staggered broadcast; channels = length ÷ interval; max wait = interval, average = interval ÷ 2.
> - Parts: storage + server, control/billing/DRM, backbone, access network, set-top box.
