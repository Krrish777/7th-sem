---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 1
syllabus_topics:
  - "multimedia servers & databases"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Multimedia Servers and Databases

> [!question] Asked: GU paper T-11682 (2025), Q3(b), 7 marks
> "What is a multimedia server? Explain its components and functionalities. Discuss how multimedia databases manage different media types."
> **For 7 marks write:** sections 2, 4 (components with Diagram 1), 5 (functionalities) and 6.1–6.3 (how an MMDBMS manages media). **For 14 marks** add the requirements (3), the EDF/SCAN-EDF and admission-control numbers (4.2, 4.4), the CBIR worked example (6.4) and the comparison table (7).

> [!info] Source
> Follows the professor's class notes section **1.11** (multimedia servers: RAID, real-time disk scheduling EDF and SCAN-EDF, RAM buffers, admission control; multimedia databases: BLOBs and content-based retrieval with colour, texture, shape and audio features). The server architecture diagram, VCR-control and transcoding functions, the per-media indexing table and the histogram distance measures are [outside prof's notes], from Koegel Buford, *Multimedia Systems* (multimedia servers and multimedia database chapters) and Tay Vaughan, *Multimedia: Making it Work*. All numbers were computed in Python.

## 1. Introduction
A video library such as Netflix or a university lecture portal stores thousands of large files and must stream many of them at once, each at a steady rate, without a single pause. An ordinary file server or database is not built for that: it serves requests "as fast as possible" with no deadlines, and it searches by exact values, not by what a picture looks like. **Multimedia servers** solve the delivery problem and **multimedia databases** solve the storage and search problem.

## 2. Definitions
> [!note] Definitions
> - A **multimedia server** is a computer system that stores large multimedia objects and delivers them as continuous, real-time streams to many concurrent clients with guaranteed quality, using high-throughput disk arrays (RAID), real-time disk scheduling, large RAM buffers and admission control. (Prof's notes 1.11)
> - A **multimedia database management system (MMDBMS)** stores, indexes and retrieves multimedia data (images, audio, video, text) held as unstructured **BLOBs (Binary Large Objects)**, and supports **content-based information retrieval** using features such as colour histograms, texture, shape and audio pitch. (Prof's notes 1.11)

## 3. Requirements: why a normal server is not enough [outside prof's notes: Buford]
1. **Continuous delivery:** each stream needs data at a fixed rate. *Example:* a 4 Mbit/s film needs 0.5 MB every second for two hours.
2. **Many concurrent clients:** 1,000 viewers at 4 Mbit/s need **4 Gbit/s** of output.
3. **Huge storage:** a 2-hour film at 4 Mbit/s is 3.6 GB; 1,000 films need 3.6 TB.
4. **Deadlines, not just speed:** a block that arrives late is useless.
5. **Interactive control:** users pause, rewind and jump.

## 4. Components of a multimedia server
> [!example] Draw this (Diagram 1: multimedia server architecture)

```mermaid
flowchart TD
  CL["Client requests<br/>a film"]:::inp --> AC{"Admission control:<br/>enough capacity?"}:::dec
  AC -->|"no"| RJ["Reject or<br/>queue request"]:::bad
  AC -->|"yes"| SC["Real-time disk scheduler:<br/>EDF / SCAN-EDF"]:::pro
  SC --> RA["RAID disk array:<br/>striped blocks"]:::pro
  RA --> BU["RAM buffers<br/>per stream"]:::pro
  BU --> NI["Network interface:<br/>steady stream"]:::pro
  NI --> OUT["Clients play<br/>without pauses"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: a vertical chain from request to clients, with the admission-control decision first and a red "reject" branch.

### 4.1 High-throughput disk arrays (RAID)
**RAID (Redundant Array of Independent Disks)** joins several disks into one. Files are **striped**: block 1 on disk 1, block 2 on disk 2, and so on, so all disks read in parallel and the throughput adds up. **RAID 5** also stores **parity** blocks spread over the disks, so if one disk fails its data can be rebuilt. *Example (computed):* five 4 TB disks in RAID 5 give 16 TB usable (one disk's worth is parity); four data disks at 150 MB/s each together feed about 1,200 streams of 4 Mbit/s.

![[mmt-u1-raid-5.png|380]]
*Figure: RAID 5 with four disks: each stripe (A, B, C, D) is spread across the disks, and one block of each stripe is parity (Ap, Bp, Cp, Dp), placed on a different disk each time; any one failed disk can be rebuilt from the others. Credit: en:User:Cburnett, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:RAID_5.svg.*

### 4.2 Real-time disk scheduling (EDF and SCAN-EDF)
A disk spends most of its time moving the head (**seek**). The order in which requests are served decides both speed and whether deadlines are met.
- **EDF (Earliest Deadline First):** always serve the request whose deadline is nearest. *Example:* stream S1 needs its next block in 30 ms, S2 in 10 ms, S3 in 20 ms → order S2, S3, S1. Meets deadlines but ignores head position, so seeks are long.
- **SCAN (elevator algorithm):** the head sweeps across the disk in one direction serving requests in track order, then returns. Short seeks but no deadlines.
- **SCAN-EDF:** serve by deadline first; among requests with the **same deadline**, serve in SCAN (track) order. It keeps EDF's deadline guarantee and gains most of SCAN's seek efficiency. *Example:* S4 (deadline 20 ms, track 900) and S3 (deadline 20 ms, track 100) with the head moving outward from track 50 → S3 before S4.

```mermaid
flowchart TD
  R["Pending block requests:<br/>S1 30 ms, S2 10 ms,<br/>S3 20 ms track 100,<br/>S4 20 ms track 900"]:::inp --> E["Sort by deadline<br/>EDF"]:::pro
  E --> T{"Same<br/>deadline?"}:::dec
  T -->|"yes"| SC["Order by track:<br/>SCAN direction"]:::pro
  T -->|"no"| K["Keep EDF order"]:::pro
  SC --> O["Serve: S2, S3, S4, S1"]:::out
  K --> O
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
SCAN-EDF in one picture: deadlines decide first, head position breaks ties.

### 4.3 Large RAM buffers
Disk reads come in bursts but playback is steady, so each stream has a RAM **buffer** that is filled in bursts and drained at the play rate. *Example (computed):* 2 seconds of a 4 Mbit/s stream = 1 MB; 400 streams need 400 MB of buffer memory. Buffers also absorb network jitter.

### 4.4 Admission control
Before accepting a new stream, the server checks that it can still meet the deadlines of **all** streams, including the new one: the sum of stream rates must not exceed disk, memory and network capacity. If not, the request is refused or queued, so existing viewers are never disturbed. *Example (computed):* a disk system giving 200 MB/s = 1,600 Mbit/s can admit at most 1,600 ÷ 4 = **400** streams of 4 Mbit/s; request 401 is rejected.

### 4.5 Network interface and stream controller [outside prof's notes]
High-speed network cards (10 Gbit/s Ethernet) and a stream controller that sends each client's packets on time (often with RTP). *Example:* 4 Gbit/s for 1,000 viewers needs at least one 10 GbE port.

## 5. Functionalities of a multimedia server
1. **Storage and placement:** stores huge files across RAID, putting popular titles on the fastest disks. *Example:* new releases kept on SSD.
2. **Real-time retrieval and streaming:** delivers each stream at its play rate with no gaps.
3. **Admission control and QoS guarantee:** accepts only as many clients as it can serve well.
4. **VCR-like control [outside]:** play, pause, rewind, fast-forward, seek. *Example:* fast-forward served by sending only I-frames.
5. **Synchronization:** keeps the audio, video and subtitle streams of one title aligned.
6. **Transcoding and adaptive delivery [outside]:** provides the same title at several bit rates for different devices.
7. **Security and access control [outside]:** user login, DRM encryption, billing.
8. **Fault tolerance:** RAID parity and spare servers keep streams going when a disk fails.

```mermaid
flowchart TD
  F["Server functions"]:::inp --> L
  subgraph L ["Functions"]
  direction TB
  f1["Store and place<br/>large files"] ~~~ f2["Real-time streaming"] ~~~ f3["Admission control, QoS"] ~~~ f4["VCR control:<br/>pause, seek"] ~~~ f5["Sync audio, video,<br/>subtitles"] ~~~ f6["Transcoding, security,<br/>fault tolerance"]
  end
  class L pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The server's functions stacked as a checklist; write one example beside each.

## 6. Multimedia databases: how different media types are managed
### 6.1 Storage as BLOBs with metadata
Media are stored as **BLOBs**: the database keeps the bytes but does not understand their inside. To make them searchable it stores **metadata** beside each BLOB: descriptive (title, author, date, keywords), technical (format, resolution, duration, codec) and **content features** extracted automatically. *Example:* a photo BLOB with metadata "2024-05-10, Jaipur, 4000 × 3000, JPEG" plus its colour histogram.

### 6.2 Content-based information retrieval (CBIR)
Traditional databases answer exact queries ("name = 'Ravi'"). Media need **similarity** queries ("find pictures that look like this one"). **CBIR** extracts a **feature vector** (a list of numbers describing content) from every object and from the query, then returns the objects whose vectors are closest. This is called **query by example**.

> [!example] Draw this (Diagram 2: content-based retrieval)

```mermaid
flowchart TD
  Q["Query by example:<br/>user gives an image"]:::inp --> FX["Extract features:<br/>colour histogram,<br/>texture, shape"]:::pro
  DB["Database: features<br/>pre-extracted and indexed"]:::inp --> CMP
  FX --> CMP["Compare: distance<br/>between feature vectors"]:::pro
  CMP --> RK["Rank by similarity"]:::pro
  RK --> RES["Return most<br/>similar images"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
To draw it: the query on top-left and the indexed database on top-right both feed the comparison box; results come out ranked.

![[mmt-u1-schema-of-content-based-image-retrieval-cbir.png|420]]
*Figure: content-based image retrieval: offline, features ('signatures') are computed for every stored image; online, the same features are computed for the query photo and a comparator returns the most similar images (here, other snowy landscapes). Credit: Xiawi, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Schema_of_content-based_image_retrieval_(CBIR).png.*

### 6.3 Features and indexing per media type [outside prof's notes except the feature names]

| Media type | How stored | Features used for search | Example query |
|---|---|---|---|
| Text | Text/CLOB | Keywords, inverted index | "find lectures mentioning JPEG" |
| Image | BLOB (JPEG, PNG) | Colour histogram, texture, shape | "find photos like this sunset" |
| Audio | BLOB (WAV, MP3) | Pitch, rhythm, loudness, spectral features | Humming a tune to find the song |
| Video | BLOB, split into shots | Key-frame image features, motion, scene cuts, audio track | "find scenes with a goal celebration" |

- **Colour histogram:** counts how many pixels fall in each colour range. *Example:* a beach photo has many blue and sand-coloured pixels.
- **Texture:** patterns of repeated variation (smooth, grainy, striped). *Example:* separating grass from water.
- **Shape:** outlines of objects. *Example:* finding all images of round logos.
- **Audio pitch:** the fundamental frequency of notes. *Example:* query-by-humming apps.
- **Multidimensional indexes** (such as R-trees) store feature vectors so similar ones are found without comparing every object.

![[mmt-u1-odd-eyed-cat-histogram.png|420]]
*Figure: a colour histogram of a photograph: for each brightness level (x-axis) the height shows how many pixels have that value in the red, green and blue channels; two images with similar histograms have similar colour content. Credit: Muenteroman, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Odd-eyed_cat_histogram.png.*

### 6.4 Worked example: colour-histogram match (computed)
Histograms are normalised over 4 colour bins (red, green, blue, other). Query Q = [0.5, 0.2, 0.2, 0.1]; image A = [0.45, 0.25, 0.2, 0.1]; image B = [0.1, 0.6, 0.1, 0.2].
- **L1 distance** d = Σ|qᵢ − aᵢ|: d(Q, A) = 0.05 + 0.05 + 0 + 0 = **0.10**; d(Q, B) = 0.4 + 0.4 + 0.1 + 0.1 = **1.00**.
- **Histogram intersection** = Σ min(qᵢ, aᵢ): Q∩A = **0.95**, Q∩B = **0.50** (1 = identical).
- **Result:** A is returned first; B (mostly green) is ranked low.

## 7. Traditional DBMS vs multimedia DBMS

| Basis | Traditional (relational) DBMS | Multimedia DBMS |
|---|---|---|
| Data | Small structured records (numbers, strings) | Large unstructured BLOBs + metadata |
| Query | Exact match (SQL WHERE) | Similarity, query by example (CBIR) |
| Index | B-tree on key values | Multidimensional index on feature vectors |
| Result | Exact set | Ranked list by similarity |
| Delivery | Whole result at once | Continuous streaming with deadlines |
| Example | Bank account table | Image archive, video library |

## 8. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Many clients served with guaranteed quality (admission control) | Very high cost of storage, RAID and network |
| No pauses: real-time scheduling and buffers | Admission control refuses users at peak time |
| Search by content, not only by typed keywords | Feature similarity is not meaning (**semantic gap**): a red car and a red apple may match |
| Fault-tolerant storage with RAID parity | Feature extraction and indexing take heavy computation |

## 9. Applications
- **Video-on-demand services:** Netflix, Hotstar, YouTube.
- **Digital libraries and archives:** news footage, museum collections.
- **Medical imaging (PACS):** storing and retrieving X-rays, CT and MRI by patient and by similar cases.
- **Security:** face and number-plate search in CCTV archives.
- **E-commerce:** "search by photo" for similar products.
- **Music recognition:** Shazam-style audio fingerprint search.

## 10. Conclusion
A multimedia server delivers many continuous streams on time by combining striped RAID storage, real-time disk scheduling (EDF and SCAN-EDF), large RAM buffers and admission control; its functions include storage, streaming, QoS, VCR control, synchronization and fault tolerance. A multimedia database stores media as BLOBs with metadata and finds them by content, comparing feature vectors such as colour histograms, texture, shape and audio pitch, as the histogram example showed (distance 0.10 vs 1.00).

> [!tip] Remember
> - Server components: RAID, EDF/SCAN-EDF scheduling, RAM buffers, admission control, network interface.
> - Admission: Σ stream rates ≤ capacity (1,600 Mbit/s ÷ 4 = 400 streams).
> - MMDBMS: BLOBs + metadata + CBIR with colour histogram, texture, shape, pitch.
> - CBIR = query by example, ranked by feature-vector distance.
