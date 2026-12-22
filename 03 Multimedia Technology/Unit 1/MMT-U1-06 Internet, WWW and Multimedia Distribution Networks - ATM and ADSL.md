---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 1
syllabus_topics:
  - "internet"
  - "World Wide Web & multimedia distribution network-ATM & ADSL"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Internet, WWW and Multimedia Distribution Networks - ATM and ADSL

> [!question] Likely question [predicted, not from a paper]
> "Explain the role of the Internet and WWW in multimedia distribution. Describe ATM and ADSL as multimedia distribution networks, with the ATM cell format and the ADSL frequency division." (14)
> "Write short notes on (a) ATM (b) ADSL." (7 + 7)
>
> **For 7 marks write:** sections 2, 4 (ATM with the cell diagram) and 5 (ADSL with its frequency diagram). **For 14 marks** add the Internet/WWW protocols and adaptive streaming (3), the comparison table (6), advantages and limitations (7) and applications (8).

> [!info] Source
> Follows the professor's class notes section **1.10** (Internet and WWW protocols, ATM, ADSL). The ATM header fields, ATM layers and service classes, and the ADSL frequency plan, DMT modulation, splitter and DSLAM are [outside prof's notes], from Koegel Buford, *Multimedia Systems* (networks chapter), ITU-T I.361 (ATM cell) and ITU-T G.992.1/G.992.5 (ADSL, ADSL2+). Times and overheads were computed in Python.

## 1. Introduction
A LAN serves one building; to reach homes and other cities, multimedia needs **wide-area distribution networks**. Three pieces do the job: the **Internet and WWW** give a worldwide platform and protocols; **ATM** gave telecom backbones a fast switching method with guaranteed quality; and **ADSL** brought megabits into homes over the existing telephone wire, which made video streaming to households practical.

## 2. Definitions
> [!note] Definitions
> - The **Internet** is the global network of interconnected networks that exchange packets using the TCP/IP protocol suite.
> - The **World Wide Web (WWW)** is a system of linked hypermedia documents on the Internet, identified by URLs and fetched with HTTP.
> - A **multimedia distribution network** is a network designed to deliver audio, video and other media from servers to many users with enough bandwidth and quality of service.
> - **ATM (Asynchronous Transfer Mode)** is a high-speed, connection-oriented, cell-switching network technology using fixed-size 53-byte cells (5-byte header + 48-byte payload). (Prof's notes 1.10)
> - **ADSL (Asymmetric Digital Subscriber Line)** transmits high-speed digital data over existing copper twisted-pair telephone lines, with downstream much faster than upstream. (Prof's notes 1.10)

## 3. Internet and WWW protocols for multimedia (Prof's notes 1.10)
1. **HTTP/HTTPS (HyperText Transfer Protocol, Secure):** fetches web pages, images and media files; HTTPS adds encryption. *Example:* loading a news page with photos and an embedded video.
2. **RTP/RTCP over UDP:** RTP (Real-time Transport Protocol) adds sequence numbers and timestamps to media packets; RTCP (RTP Control Protocol) reports loss and jitter back to the sender; UDP avoids TCP's slow retransmissions. *Example:* WebRTC video calls in Google Meet.
3. **RTSP (Real-Time Streaming Protocol):** a "remote control" for streams: PLAY, PAUSE, TEARDOWN, seek. *Example:* an IP security camera viewed in VLC with an rtsp:// address.
4. **Adaptive streaming (HLS, DASH):** the video is stored in several qualities, cut into segments of a few seconds; the player measures its bandwidth and fetches each next segment at the best quality that fits. **HLS** = HTTP Live Streaming (Apple); **DASH** = Dynamic Adaptive Streaming over HTTP (MPEG standard). *Example:* YouTube drops from 1080p to 480p when the Wi-Fi weakens, instead of stopping.

> [!example] Draw this (Diagram 1: adaptive streaming over HTTP)

```mermaid
flowchart TD
  SV["Server: same video at<br/>1080p, 720p, 480p,<br/>2 to 10 s segments"]:::inp --> M["Manifest file lists<br/>qualities and segments"]:::pro
  M --> PL["Player measures<br/>download speed"]:::pro
  PL --> D{"Bandwidth<br/>high?"}:::dec
  D -->|"yes"| H["Fetch next segment<br/>in 1080p"]:::out
  D -->|"no"| L["Fetch next segment<br/>in 480p"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: server with three quality ladders, a manifest, and the player's decision before each segment.

![[mmt-u1-adaptive-streaming-overview-bit-rates-2011-07-28.png|420]]
*Figure: adaptive streaming in action: the black line is the available bandwidth over time; the player switches between the high, medium and low bit-rate versions as it rises and falls, and drops to low during network congestion instead of stopping. Credit: Daseddon, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Adaptive_streaming_overview_bit_rates_2011_07_28.png.*

```mermaid
flowchart TD
  A["Web and media<br/>apps"]:::out --> H1["HTTP, HLS,<br/>DASH"]:::pro
  A --> R1["RTSP +<br/>RTP/RTCP"]:::pro
  H1 --> T["TCP"]:::pro
  R1 --> U["UDP"]:::pro
  T --> IP["IP: the<br/>Internet"]:::inp
  U --> IP
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Two routes through the Internet stack: on-demand web video uses HTTP over TCP; live, interactive media uses RTP over UDP.

## 4. ATM (Asynchronous Transfer Mode)
### 4.1 Working
- **Cells, not variable packets:** all data (voice, video, files) are cut into **fixed 53-byte cells**: 5-byte header + 48-byte payload.
- **Connection-oriented:** before sending, a **virtual circuit** is set up from source to destination; each cell's header carries a short label (**VPI/VCI**: Virtual Path Identifier / Virtual Channel Identifier) instead of a full address, and switches forward cells by looking the label up in a table.
- **Asynchronous:** cells are sent whenever there is data, not in fixed time slots as in older telephone multiplexing (that is the "asynchronous" in the name).
- **Why fixed small cells help multimedia:** switching a fixed size is fast and can be done in hardware, and a voice cell never waits behind a long data packet. *Example (computed):* on a 155.52 Mbit/s ATM link one cell takes 2.73 µs to send, but a 1,500-byte packet would block the link for 77.2 µs. Short, equal waits mean **low delay and low jitter**.
- **Built-in QoS:** when the circuit is set up, the user states its traffic and quality needs, and the network accepts it only if it can meet them.

> [!example] Draw this (Diagram 2: ATM cell, 53 bytes)

```mermaid
flowchart TD
  GF["GFC: 4 bits<br/>flow control"]:::dec --> VP["VPI: 8 bits<br/>virtual path"]:::dec
  VP --> VC["VCI: 16 bits<br/>virtual channel"]:::dec
  VC --> PT["PT: 3 bits payload type<br/>CLP: 1 bit loss priority"]:::dec
  PT --> HE["HEC: 8 bits<br/>header error check"]:::dec
  HE --> PL["Payload: 48 bytes<br/>voice, video or data"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: a vertical bar, the top 5 bytes (orange) split into the header fields of the user-network interface (4 + 8 + 16 + 3 + 1 + 8 = 40 bits), and the 48-byte payload (green) below.

- **Overhead:** 5 / 53 = **9.43%** of every cell is header; payload efficiency 90.57%. *Example:* a 1,500-byte IP packet needs ceil(1500 / 48) = 32 cells.

### 4.2 ATM layers and service classes [outside prof's notes: Buford; ITU-T I.361]
- **Physical layer:** carries cells on fibre, e.g. SONET/SDH at 155.52 Mbit/s (OC-3) or 622 Mbit/s (OC-12).
- **ATM layer:** adds and reads the 5-byte header; switching and multiplexing.
- **AAL (ATM Adaptation Layer):** cuts user data into 48-byte pieces and rebuilds them; **AAL1** for constant-rate voice and video, **AAL5** for data and IP.
- **Service classes:** **CBR** (Constant Bit Rate: telephone calls, uncompressed video), **VBR-rt** (real-time Variable Bit Rate: compressed video), **VBR-nrt**, **ABR** (Available Bit Rate) and **UBR** (Unspecified Bit Rate: e-mail, file transfer).

```mermaid
flowchart TD
  SRC["Video source"]:::inp --> AAL["AAL: cut into<br/>48-byte pieces"]:::pro
  AAL --> ATMl["ATM layer: add 5-byte<br/>header with VPI/VCI"]:::pro
  ATMl --> SW["ATM switches forward by<br/>VPI/VCI table lookup"]:::pro
  SW --> DST["Receiver AAL<br/>rebuilds the video"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
One cell's journey: the AAL cuts, the ATM layer labels, switches forward by label, the far AAL reassembles.

![[mmt-u1-ibm-turboways-atm-155.jpg|420]]
*Figure: an IBM Turboways ATM network card for a PC (PCI slot): the black fibre-optic connector on the left links it to an ATM switch at 155 Mbit/s; the chips segment data into 53-byte cells in hardware. Credit: Rjamorim at English Wikipedia, Public domain, https://commons.wikimedia.org/wiki/File:IBM_Turboways_ATM_155.jpg.*

## 5. ADSL (Asymmetric Digital Subscriber Line)
### 5.1 Working
- **Uses the existing phone line:** the copper pair already in every home carries voice only up to about 4 kHz, but the wire can carry frequencies up to about 1.1 MHz over short distances. ADSL uses this unused upper band for data.
- **Frequency division [outside prof's notes: ITU-T G.992.1]:** voice 0–4 kHz; **upstream** about 25–138 kHz; **downstream** about 138 kHz–1.1 MHz (ADSL2+ extends to 2.2 MHz). So the phone and the internet work at the same time.
- **Asymmetric:** the downstream band is much wider, so downstream (to the user, e.g. 8–24 Mbit/s) is much faster than upstream (from the user, about 1–3 Mbit/s). Home users mostly download (web pages, video), so this suits them. *Example (computed):* a 100 MB file downloads in 100 s at 8 Mbit/s, but uploading it at 1 Mbit/s takes 800 s.
- **DMT modulation [outside]:** Discrete Multi-Tone splits the band into 256 sub-channels of 4.3125 kHz; each carries as many bits as its noise allows.
- **Equipment:** a **splitter** (filter) at home separates voice from data; an **ADSL modem** connects the computer; at the telephone exchange a **DSLAM** (DSL Access Multiplexer) gathers many subscriber lines onto the ISP's network.
- **Distance limit:** speed falls with line length; ADSL works up to about 5 km from the exchange.

> [!example] Draw this (Diagram 3: ADSL frequency bands)

```mermaid
flowchart TD
  F0["0 to 4 kHz:<br/>telephone voice"]:::inp --> F1["about 25 to 138 kHz:<br/>upstream data, narrow"]:::pro
  F1 --> F2["about 138 kHz to 1.1 MHz:<br/>downstream data, wide"]:::out
  F2 --> R["Wide downstream band =<br/>8 to 24 Mbit/s down,<br/>1 to 3 Mbit/s up"]:::dec
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: a horizontal frequency axis with three blocks of increasing width (voice, upstream, downstream); the width shows why downstream is faster.

```mermaid
flowchart TD
  PC["PC / Smart TV"]:::inp --> MO["ADSL modem"]:::pro
  PH["Telephone"]:::inp --> SP["Splitter"]:::pro
  MO --> SP
  SP --> CU["Copper twisted pair<br/>up to about 5 km"]:::pro
  CU --> DS["Exchange: DSLAM<br/>+ voice switch"]:::pro
  DS --> ISP["ISP and Internet"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The ADSL connection: phone and modem share one copper pair through a splitter; the DSLAM at the exchange separates data to the Internet.

![[mmt-u1-adsl-frequency-plan.png|420]]
*Figure: the ADSL frequency plan on one telephone line: telephone voice (PSTN) 0–4 kHz, upstream 25.875–138 kHz, and the much wider downstream band 138–1104 kHz, which is why downloads are faster than uploads. Credit: Biot (assumed author), CC BY 2.5, https://commons.wikimedia.org/wiki/File:ADSL_frequency_plan.svg.*

## 6. ATM vs ADSL

| Basis | ATM | ADSL |
|---|---|---|
| Type | Switching and transport technology (backbone) | Access ("last mile") technology to homes |
| Medium | Mainly optical fibre (SONET/SDH) | Existing copper telephone pair |
| Unit of data | Fixed 53-byte cell | Bit stream on DMT sub-carriers |
| Speed | 155 Mbit/s, 622 Mbit/s and more, symmetric | 8–24 Mbit/s down, 1–3 Mbit/s up |
| Connection | Connection-oriented virtual circuits | Always-on point-to-point line to the exchange |
| QoS | Built-in classes (CBR, VBR, ABR, UBR) | No end-to-end QoS of its own |
| Role in multimedia | Carries many video and voice streams between exchanges | Brings streaming video into the home |

The two worked together: in many early broadband networks, ADSL lines ended at a DSLAM that sent the traffic onwards over ATM.

## 7. Advantages and limitations

| | Advantages | Limitations |
|---|---|---|
| Internet/WWW | Worldwide reach; open standards; adaptive streaming copes with changing bandwidth | Best-effort; no guaranteed delay |
| ATM | Guaranteed QoS; low jitter from fixed cells; very high speed | 9.43% header overhead ("cell tax"); complex and costly; replaced by IP/MPLS and Ethernet |
| ADSL | Reuses existing phone lines; voice and data together; cheap | Speed falls with distance; slow upstream hurts uploads and video calls; being replaced by fibre |

## 8. Applications
- **Video streaming and VoD to homes over ADSL.** *Example:* early IPTV services delivered TV channels over ADSL2+.
- **Telecom backbones and video-conferencing over ATM.** *Example:* carriers used ATM to carry telephone trunks and broadband traffic in the 1990s and 2000s.
- **Web-based multimedia:** e-learning portals, online radio, social video, all over HTTP.
- **Live events:** RTP/WebRTC for calls; HLS for live sports to millions.

## 9. Conclusion
The Internet and WWW deliver multimedia with HTTP/HTTPS for web content, RTP/RTCP over UDP for real-time streams, RTSP for playback control and HLS/DASH for adaptive streaming. ATM is a connection-oriented cell-switching network with fixed 53-byte cells whose small, equal size keeps delay and jitter low and allows QoS guarantees. ADSL carries high-speed data over the ordinary telephone wire, with a wide downstream band (8–24 Mbit/s) and a narrow upstream band (1–3 Mbit/s), which fits households that mostly watch and download.

> [!tip] Remember
> - Protocols: HTTP/HTTPS, RTP/RTCP over UDP, RTSP, HLS/DASH.
> - ATM: 53-byte cell = 5 header + 48 payload; VPI/VCI; overhead 9.43%; low jitter, QoS.
> - ADSL: voice 0–4 kHz, upstream to 138 kHz, downstream to 1.1 MHz; 8–24 down, 1–3 up; splitter + DSLAM.
