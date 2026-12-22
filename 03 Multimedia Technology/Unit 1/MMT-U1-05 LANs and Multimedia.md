---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 1
syllabus_topics:
  - "LANs and multimedia"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# LANs and Multimedia

> [!question] Asked: GU paper T-11682 (2025), Q2(b), 7 marks
> "Discuss how LANs support multimedia applications. Explain bandwidth requirements, protocols and challenges in multimedia transmission."
> **For 7 marks write:** sections 2, 4 (bandwidth table), 5 (four challenges) and 6 (LAN solutions). **For 14 marks** add the CSMA/CD problem (3), the protocol stack (7), the comparison table (8) and applications (9).

> [!info] Source
> Follows the professor's class notes section **1.9** (LANs and multimedia: challenges and LAN solutions). The bandwidth figures were computed in Python. Protocol details (IEEE 802.1Q tag, isochronous Ethernet channels, RTP/IGMP use on a LAN, delay limits) are [outside prof's notes], from Koegel Buford, *Multimedia Systems* (networking chapter), the IEEE 802.3, 802.5, 802.9a and 802.1Q/802.1p standards, and ITU-T G.114 (voice delay).

## 1. Introduction
Offices, campuses and hospitals run video calls, IP telephones, e-learning videos and CCTV cameras over their **local area network**. Ordinary data (e-mail, file copies) can wait a few seconds; audio and video cannot. A frame that arrives late is as useless as a frame that never arrives. So a LAN that carries multimedia must give enough bandwidth, low delay and steady timing.

## 2. Definition
> [!note] Definition: LAN and multimedia traffic
> A **Local Area Network (LAN)** is a computer network that connects devices within a limited area such as a building or campus, at high speed (10 Mbit/s to 10 Gbit/s) under one organisation's control, e.g. Ethernet (IEEE 802.3) or Token Ring (IEEE 802.5).
> **Multimedia traffic** is continuous, high-rate and time-sensitive: audio and video must arrive at a steady rate within a delay limit.

**Data traffic vs multimedia traffic**
- Data is **bursty and loss-intolerant**: it comes in bursts and every bit must be correct, but delay is acceptable. *Example:* a file download can pause for a second.
- Multimedia is **steady and delay-intolerant**, but tolerates a little loss. *Example:* a lost video packet causes a small glitch; a late one causes a freeze.

## 3. Why ordinary LANs struggle: shared Ethernet and CSMA/CD
Standard LANs such as **shared Ethernet using CSMA/CD** are **bursty and best-effort** (Prof's notes 1.9).
- **CSMA/CD (Carrier Sense Multiple Access with Collision Detection):** a station listens; if the cable is free it sends; if two stations send at once, a **collision** occurs, both stop and each waits a **random back-off** time before retrying.
- **Best-effort** means the network gives no guarantee of bandwidth or delay. Under load, collisions and random waits make delay unpredictable. *Example:* when 30 students copy files at once, a teacher's live video freezes.

> [!example] Draw this (Diagram 1: CSMA/CD and why it hurts video)

```mermaid
flowchart TD
  S["Station has a<br/>video packet"]:::inp --> L{"Cable idle?"}:::dec
  L -->|"no"| W["Wait and listen"]:::pro
  W --> L
  L -->|"yes"| T["Transmit"]:::pro
  T --> C{"Collision?"}:::dec
  C -->|"no"| OK["Delivered"]:::out
  C -->|"yes"| B["Random back-off:<br/>unpredictable delay"]:::bad
  B --> L
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: the CSMA/CD loop; the red box is the random wait that causes delay and jitter for video.

![[mmt-u1-csmacd-algorithm.png|420]]
*Figure: the full CSMA/CD algorithm: listen, transmit bit by bit, and on a collision wait a random number of slot times (rand) before retrying; after too many attempts the frame is dropped, which is unacceptable for live media. Credit: Runtux rob-nowman, renepick, Public domain, https://commons.wikimedia.org/wiki/File:CSMACD-Algorithm.svg.*

## 4. Bandwidth requirements
**Bandwidth** is the data rate a link can carry, in bit/s. A LAN supports multimedia only if the total rate of all streams fits, with headroom (about 70% load is a safe planning figure for shared links).

| Stream | Typical rate | Streams that fit in 70% of a 10 Mbit/s LAN | 100 Mbit/s | 1 Gbit/s |
|---|---|---|---|---|
| MP3 audio | 128 kbit/s | 54 | 546 | 5,468 |
| Video-conference (H.261/H.264, good quality) | 1.5 Mbit/s | 4 | 46 | 466 |
| MPEG-2 standard-definition video | 4 Mbit/s | 1 | 17 | 175 |
| HD video (H.264) | 8 Mbit/s | 0 | 8 | 87 |
| Raw 1080p30 video (uncompressed) | 1.49 Gbit/s | 0 | 0 | 0 |

*Formula:* streams = floor(0.7 × link capacity ÷ stream rate). Example: 0.7 × 100,000,000 ÷ 4,000,000 = 17.5 → **17 MPEG-2 streams** on 100 Mbit/s Ethernet. Conclusion: old 10 Mbit/s shared Ethernet carries barely one TV-quality stream; compression and switched gigabit links are essential.

```mermaid
flowchart TD
  R["Required bandwidth"]:::inp --> A["Audio: 64 kbit/s voice<br/>to 1.41 Mbit/s CD"]:::pro
  A --> V["Compressed video:<br/>1.5 to 8 Mbit/s"]:::pro
  V --> U["Raw HD video:<br/>1.49 Gbit/s"]:::bad
  U --> D["So: compress, and use<br/>switched 100M/1G LAN"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Bandwidth needs rise from voice to raw video; raw HD exceeds even gigabit Ethernet, so compression is mandatory.

## 5. Challenges in multimedia transmission over a LAN
The prof names four key challenges.
1. **High bandwidth demand:** many streams together exceed the link. *Example:* 20 HD cameras at 8 Mbit/s need 160 Mbit/s, too much for one 100 Mbit/s segment.
2. **Packet delay (latency):** the time from sender to receiver. Conversation feels natural only if one-way delay stays below about 150 ms (ITU-T G.114). *Example:* sending a 1,500-byte frame takes 1.2 ms at 10 Mbit/s but only 12 µs at 1 Gbit/s; queueing behind file transfers adds much more.
3. **Delay variation (jitter):** packets sent at equal intervals arrive at unequal intervals. *Example:* VoIP packets sent every 20 ms arrive after 18, 35 and 12 ms; the receiver must hold them in a **jitter buffer** and play them out evenly, which adds delay.
4. **Packet loss:** packets dropped by overloaded switches or collisions. Retransmission is too slow for live media. *Example:* 1% loss on a 50-packet/s voice stream loses 30 packets per minute, heard as clicks.
5. **Synchronization [outside prof's notes]:** audio and video of one call travel as separate streams and must be re-aligned (lip-sync within about ±80 ms).

> [!example] Draw this (Diagram 2: jitter and the jitter buffer)

```mermaid
flowchart TD
  S["Sender: one packet<br/>every 20 ms"]:::inp --> N["LAN: queues and<br/>collisions"]:::bad
  N --> A["Arrive unevenly:<br/>18, 35, 12 ms gaps"]:::bad
  A --> J["Jitter buffer holds<br/>a few packets"]:::pro
  J --> P["Play out evenly<br/>every 20 ms"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: evenly spaced packets at the top, bunched packets after the network, evenly spaced again after the buffer.

## 6. LAN solutions for multimedia (Prof's notes 1.9)
1. **Switched (Gigabit) Ethernet:** a **switch** gives each port its own dedicated link (full duplex), so there are no collisions, and 1 Gbit/s per port gives ample room. *Example:* each desk PC gets a private 1 Gbit/s link to the switch; a video call is no longer disturbed by a neighbour's download.
2. **Isochronous Ethernet (IEEE 802.9a):** **isochronous** means "equal time": data delivered at a fixed, regular rate. isoEthernet adds 96 channels of 64 kbit/s (6.144 Mbit/s of guaranteed, timed capacity) to normal 10 Mbit/s Ethernet on the same cable. *Example:* ISDN-style video-conferencing to every desk alongside normal data.
3. **Token Ring (IEEE 802.5):** a **token** (a special frame) circulates around the ring; only the holder may send, for a limited time. Access is **deterministic**: the worst-case wait is known, and priority bits let multimedia frames take the token first. *Example:* a 16 Mbit/s token ring in a 1990s bank carrying voice with bounded delay.
4. **Virtual LANs (VLANs, IEEE 802.1Q):** split one physical network into logical networks by a 12-bit VLAN ID (up to 4,094 VLANs), so multimedia traffic is kept apart from bulk data. *Example:* all IP phones on "VLAN 20 - Voice", PCs on "VLAN 10 - Data".
5. **IEEE 802.1p QoS prioritisation:** a 3-bit priority field in the 802.1Q tag gives 8 classes (0–7); switches send higher classes first. **QoS (Quality of Service)** is the network's guarantee on bandwidth, delay, jitter and loss. *Example:* voice marked priority 5 and video 4 leave the switch before a backup job marked 1.

```mermaid
flowchart TD
  P["Problem: bursty,<br/>best-effort LAN"]:::bad --> S1["Switched Gigabit<br/>Ethernet"]:::pro
  S1 --> S2["Isochronous Ethernet<br/>802.9a"]:::pro
  S2 --> S3["Token Ring 802.5:<br/>deterministic"]:::pro
  S3 --> S4["VLANs 802.1Q"]:::pro
  S4 --> S5["802.1p priority<br/>classes 0 to 7"]:::pro
  S5 --> G["Bandwidth, low delay,<br/>low jitter"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The prof's five LAN solutions in one column, from the problem (red) to the goal (green).

![[mmt-u1-network-switches.jpg|420]]
*Figure: Ethernet switches in a wiring rack: every cable goes to its own switch port, so each computer has a dedicated, collision-free link; this is the 'switched Ethernet' solution. Credit: ShakataGaNai, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Network_switches.jpg.*

![[mmt-u1-token-ring.png|420]]
*Figure: Token Ring wiring: (a) stations connect to a MAU (Multistation Access Unit) hub; (b) several MAUs are joined 'out' to 'in' so the red path forms one logical ring around which the token travels. Credit: Andrew28913, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Token_ring.svg.*

## 7. Protocols for multimedia on a LAN [outside prof's notes except 802.x names]
The question asks for protocols; they work in layers.

```mermaid
flowchart TD
  AP["Application: video call,<br/>IPTV, VoIP"]:::out --> RT["RTP/RTCP: timestamps,<br/>sequence numbers"]:::pro
  RT --> UD["UDP: fast, no<br/>retransmission"]:::pro
  UD --> IP["IP + IGMP multicast;<br/>RSVP/DiffServ for QoS"]:::pro
  IP --> MAC["LAN MAC: 802.3 Ethernet,<br/>802.5 Token Ring,<br/>802.1Q/p tags"]:::inp
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The protocol stack from the application down to the LAN; each layer adds one service for multimedia.

- **IEEE 802.3 (Ethernet) and 802.5 (Token Ring):** the LAN access methods.
- **IEEE 802.1Q / 802.1p:** VLAN tagging and priority.
- **UDP (User Datagram Protocol):** used instead of TCP for live media, because TCP's retransmissions add delay. *Example:* a VoIP call uses UDP.
- **RTP/RTCP (Real-time Transport Protocol / Control Protocol):** RTP adds sequence numbers (to detect loss and reorder) and timestamps (to play out at the right time and sync audio with video); RTCP reports quality back to the sender.
- **IP multicast with IGMP (Internet Group Management Protocol):** one stream is delivered to all members of a group instead of one copy per viewer. *Example:* a lecture streamed once to 200 PCs on campus.
- **RSVP / DiffServ:** reserve or mark capacity for a flow across routers.

## 8. Comparison of LAN technologies for multimedia

| Basis | Shared Ethernet (CSMA/CD) | Switched Gigabit Ethernet | Token Ring | Isochronous Ethernet |
|---|---|---|---|---|
| Access | Contention, collisions | Dedicated port, no collisions | Token passing | Ethernet + fixed time slots |
| Delay | Unpredictable | Low | Bounded (deterministic) | Guaranteed for isochronous part |
| Typical speed | 10 Mbit/s shared | 1 Gbit/s per port | 4/16 Mbit/s | 10 + 6.144 Mbit/s |
| Multimedia suitability | Poor | Very good with 802.1p | Good but slow, obsolete | Good, rarely deployed |
| Example | Old hub-based office | Modern office/campus | 1990s IBM networks | Early desktop video-conferencing |

## 9. Applications of multimedia over LANs
- **Desktop video-conferencing** within an organisation.
- **IP telephony (VoIP)** on a voice VLAN.
- **IPTV and lecture streaming** in hotels, hospitals and campuses using multicast.
- **CCTV surveillance:** IP cameras streaming to a recorder.
- **Multimedia labs and e-learning:** a teacher's screen streamed to every student PC.

| Advantages of multimedia on LANs | Limitations |
|---|---|
| High speed (1–10 Gbit/s) at low cost | Best-effort by default; QoS must be configured |
| One network for data, voice and video | Shared links congest under load |
| Under one owner, so QoS and VLANs can be enforced | Limited to a building or campus |

## 10. Conclusion
LANs support multimedia when they give enough bandwidth, low delay, low jitter and low loss. Shared Ethernet with CSMA/CD is bursty and best-effort, so a 10 Mbit/s segment carries barely one 4 Mbit/s video. Switched Gigabit Ethernet, isochronous Ethernet, deterministic Token Ring, VLANs and IEEE 802.1p priorities solve this at the LAN level, and RTP over UDP with multicast carries the streams above it.

> [!tip] Remember
> - Four challenges: bandwidth, delay (latency), jitter, packet loss.
> - Streams = 0.7 × capacity ÷ rate: 17 MPEG-2 streams on 100 Mbit/s.
> - Solutions: switched Gigabit Ethernet, isoEthernet, Token Ring, VLAN (802.1Q), priority (802.1p).
> - Protocols: RTP/RTCP over UDP, IP multicast with IGMP.
