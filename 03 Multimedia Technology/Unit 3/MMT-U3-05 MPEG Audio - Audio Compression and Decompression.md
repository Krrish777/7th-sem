---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 3
syllabus_topics:
  - "MPEG Audio"
  - "audio compression & decompression"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# MPEG Audio: Audio Compression and Decompression

> [!question] Likely 14-mark question **[predicted, not from a paper]**
> "Explain the MPEG audio compression technique. Describe the psychoacoustic model, the encoder and decoder with a block diagram, and compare MPEG audio Layers I, II and III."
>
> **For 7 marks write:** sections 2, 4 (psychoacoustic principles) and 5 (encoder with Diagram 1). **For 14 marks** add the decoder (6), the layers table (7), the worked numbers (8), advantages and limitations (9) and applications (10).

> [!info] Source
> Follows the professor's class notes section 3.7 (MPEG Audio ISO/IEC 11172-3 / 13818-3; absolute threshold of hearing; simultaneous and temporal masking; Layer I 384 kbit/s, Layer II 192–256 kbit/s, Layer III = hybrid filter bank + MDCT + Huffman, near-CD at 128 kbit/s, about 11:1). Encoder and decoder block steps, critical bands, signal-to-mask ratio, frame sizes and the numbers are [outside prof's notes], from ISO/IEC 11172-3 and Koegel Buford, *Multimedia Systems* (audio compression chapter). Numbers computed in Python.

## 1. Introduction
CD audio needs 1,411.2 kbit/s, too much for a 1990s modem, a digital radio channel or a portable player. Lossless methods shrink it only about 2:1. **MPEG audio** reaches 4:1 to 12:1 with little audible change by throwing away the parts of the sound the human ear cannot hear. This is called **perceptual coding**. MPEG (Moving Picture Experts Group) standardised it as part 3 of MPEG-1 (ISO/IEC 11172-3, 1993) and MPEG-2 (ISO/IEC 13818-3).

## 2. Definition
> [!note] Definition: MPEG audio compression
> **MPEG audio** is a family of lossy perceptual audio coding standards that split the audio into frequency bands, use a **psychoacoustic model** of human hearing to find which components are inaudible (below the threshold of hearing or masked by louder sounds), and quantize each band only finely enough to keep its noise below that masking threshold. **Compression** is this encoding; **decompression** is decoding the bit stream back to PCM samples for playback.

- **Lossy:** the decoded sound is not bit-identical to the original, but the differences are designed to be inaudible.
- **Asymmetric:** encoding (with the psychoacoustic model) is much more work than decoding.

## 3. Why compression is possible
- **Redundancy:** repeating patterns can be coded more efficiently (removed by Huffman coding, losslessly).
- **Irrelevancy:** sounds the ear cannot perceive can be removed completely (removed by the psychoacoustic model, lossily). MPEG audio gets most of its gain here.

## 4. Psychoacoustic principles
**Psychoacoustics** is the study of how humans perceive sound.

1. **Absolute threshold of hearing (ATH):** the quietest level the ear can hear at each frequency in silence. It is lowest (most sensitive) around 2–5 kHz and rises steeply at very low and very high frequencies. *Example:* a 15 kHz tone at 20 dB is inaudible to most adults, so the coder spends no bits on it.
2. **Simultaneous (frequency) masking:** a loud sound raises the threshold for quieter sounds at nearby frequencies played at the same time. *Example:* a loud 1 kHz flute note hides a soft 1.1 kHz tone, so the soft tone can be coded coarsely or dropped.
3. **Temporal masking:** a loud sound also hides quieter sounds just **after** it (post-masking, up to about 100–200 ms) and slightly **before** it (pre-masking, about 5–20 ms). *Example:* the soft echo right after a drum hit is not heard.
4. **Critical bands:** the ear analyses sound in about **25 critical bands**, narrow (about 100 Hz) at low frequencies and wide (several kHz) at high frequencies; masking spreads within and across these bands.

**Key quantity: signal-to-mask ratio (SMR)** = signal level − masking threshold in a band (dB). The coder must keep quantization noise below the mask, so a band with a high SMR needs more bits; a band whose signal is under the mask (negative SMR) gets **zero bits**.

![[mmt-u3-audio-masking-graph.jpg|420]]
*Figure: simultaneous masking: the thick curve is the threshold in quiet; the loud masker near 250 Hz raises a masking threshold (thin curve) around it, and the quieter 150 Hz 'masked sound' under that curve is inaudible, so MPEG gives it no bits. Credit: Daxx4434, Public domain, https://commons.wikimedia.org/wiki/File:Audio_Mask_Graph.jpg.*

![[mmt-u3-equal-loudness-ath.png|420]]
*Figure: absolute threshold of hearing: the bottom red curve marked 'threshold' is the quietest audible level at each frequency; it dips to about −5 dB near 3–4 kHz (most sensitive) and rises steeply below 100 Hz and above 10 kHz. Higher curves are equal-loudness contours. Credit: Lindosland, Public domain, https://commons.wikimedia.org/wiki/File:Lindos1.svg.*

```mermaid
flowchart TD
  S["Loud tone<br/>at 1 kHz"]:::inp --> M["Masking threshold rises<br/>near 1 kHz"]:::pro
  M --> Q{"Is a nearby sound<br/>below the threshold?"}:::dec
  Q -->|"yes"| D["Inaudible:<br/>spend zero bits"]:::bad
  Q -->|"no"| K["Audible: allocate bits<br/>so noise stays under mask"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The masking decision made for every band: red = discarded, green = kept with just enough bits.

## 5. MPEG audio encoder (compression)
1. **Framing:** the PCM input is cut into frames: 384 samples (Layer I) or 1,152 samples (Layers II and III).
2. **Analysis filter bank:** a polyphase filter bank splits each frame into **32 equal sub-bands** (689 Hz wide at 44.1 kHz). Layer III then applies an **MDCT** to each sub-band (hybrid filter bank) to get 576 finer frequency lines.
3. **Psychoacoustic model (in parallel):** an FFT (512 points in Layer I, 1,024 in Layers II and III) of the same frame finds tones and noise, computes the masking threshold and gives the **SMR** for each band.
4. **Bit allocation:** bits are given to bands in order of need so that noise-to-mask ratio is acceptable in every band within the target bit rate. Bands under the mask get none.
5. **Quantization and coding:** each band's samples are scaled (a **scale factor** per band) and quantized with its allocated bits. Layer III uses non-uniform quantization and **Huffman coding**, plus a **bit reservoir** that lets easy frames lend bits to hard ones.
6. **Bit-stream formatting:** a 32-bit **header** (sync word, layer, bit rate, sampling rate, mode), optional CRC, the bit-allocation and scale-factor side information and the coded samples are packed into frames.

> [!example] Draw this (Diagram 1: MPEG audio encoder)

```mermaid
flowchart TD
  PCM["PCM input:<br/>e.g. 44.1 kHz, 16-bit"]:::inp --> FB["Filter bank:<br/>32 sub-bands + MDCT"]:::pro
  PCM --> PM["Psychoacoustic model:<br/>FFT → masking, SMR"]:::dec
  FB --> BA["Bit allocation<br/>+ quantization"]:::pro
  PM --> BA
  BA --> HUF["Huffman coding<br/>(Layer III)"]:::pro
  HUF --> BS["Frame packing:<br/>header + side info + data"]:::pro
  BS --> OUT["MPEG bit stream<br/>e.g. 128 kbit/s MP3"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The two parallel paths from the input are the key: the filter bank carries the sound, the psychoacoustic model tells the quantizer how many bits each band may have.
To draw it: input at the top splitting to two boxes, both arrows meeting at "bit allocation + quantization", then a single column down to the bit stream.

![[mmt-u3-psychoacoustic-model.png|420]]
*Figure: psychoacoustic model blocks: the audio is analysed by a cochlear (ear) filter model and a tonality calculation, the masking threshold is estimated, then the absolute threshold and temporal (forward) masking are applied to give the estimated threshold used for bit allocation. Credit: Daxx4434 (vectorized), CC0, https://commons.wikimedia.org/wiki/File:Psychoacoustic_Model.svg.*

## 6. MPEG audio decoder (decompression)
1. **Frame unpacking:** find the sync word, read the header and side information.
2. **Huffman decoding** (Layer III) and **de-quantization:** use bit allocation and scale factors to rebuild the sub-band (or MDCT) values.
3. **Inverse MDCT** (Layer III) and **synthesis filter bank:** combine the 32 bands back into PCM samples.
4. **Output:** PCM to the DAC.
The decoder has **no psychoacoustic model**; all perceptual decisions were made by the encoder and are carried in the bit stream. This is why decoding is cheap enough for a phone or a 1998 MP3 player, and why encoders can improve without changing decoders.

```mermaid
flowchart TD
  IN["MPEG bit stream"]:::inp --> UNP["Unpack frame:<br/>header, side info"]:::pro
  UNP --> DQ["Huffman decode<br/>+ de-quantize"]:::pro
  DQ --> SYN["Inverse MDCT +<br/>synthesis filter bank"]:::pro
  SYN --> OUT["PCM samples<br/>to the DAC"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The decoder is the encoder run backwards, without the psychoacoustic model.

## 7. MPEG audio layers

| Basis | Layer I | Layer II (MP2) | Layer III (MP3) |
|---|---|---|---|
| Filter bank | 32-band polyphase | 32-band polyphase | Hybrid: 32 bands + MDCT (576 lines) |
| Samples per frame | 384 | 1,152 | 1,152 |
| Psychoacoustic FFT | 512 points | 1,024 points | 1,024 points |
| Entropy coding | None | None | Huffman + bit reservoir |
| Typical stereo bit rate | 384 kbit/s | 192–256 kbit/s | 128 kbit/s |
| Ratio vs CD 1,411.2 kbit/s (computed) | 3.7:1 | 7.35:1 at 192 kbit/s | 11:1 |
| Complexity | Lowest | Medium | Highest |
| Typical use | Digital Compact Cassette | DAB radio, DVB TV, Video CD | Music files, internet streaming |

Each layer can decode the layers below it. **MPEG-2 audio (13818-3)** adds lower sampling rates (16, 22.05, 24 kHz) and 5.1 multichannel; **MPEG-2/4 AAC** drops the 32-band filter for a pure MDCT and is about 30 % more efficient than MP3.

**Channel modes:** mono, dual mono, stereo, and **joint stereo**, which codes mid/side (L+R, L−R) or shares high-frequency data between channels to save bits.

## 8. Worked numbers (computed)
- **Compression ratio** = original bit rate / compressed bit rate. CD = 44,100 × 16 × 2 = 1,411.2 kbit/s.
  - Layer III at 128 kbit/s: 1,411.2 / 128 = **11.025:1**.
  - Layer II at 192 kbit/s: **7.35:1**. Layer I at 384 kbit/s: **3.675:1**.
- **File size of a 3-minute MP3 at 128 kbit/s:** 128,000 × 180 / 8 = **2,880,000 bytes = 2.88 MB**, against 31.75 MB for the CD PCM.
- **Frame duration:** Layer III, 1,152 / 44,100 = **26.12 ms**; Layer I, 384 / 44,100 = **8.71 ms**.
- **Layer III frame size** = 144 × bit rate / fs = 144 × 128,000 / 44,100 = **417.96 bytes** (frames alternate 417 and 418 bytes using the padding bit).

```mermaid
flowchart TD
  CD["CD PCM:<br/>1,411.2 kbit/s · 31.75 MB"]:::inp --> L1["Layer I 384 kbit/s<br/>3.7:1"]:::pro
  L1 --> L2["Layer II 192 kbit/s<br/>7.35:1"]:::pro
  L2 --> L3["Layer III 128 kbit/s<br/>11:1 · 2.88 MB"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Higher layers give smaller files at the cost of more encoder work; sizes are for a 3-minute stereo song.

## 9. Advantages and limitations

| Advantages | Limitations |
|---|---|
| 4:1 to 12:1 with near-CD quality | Lossy: decoded audio is never identical; repeated encoding adds damage |
| Fast, cheap decoding on any device | Encoding is slow (psychoacoustic model) |
| Open, international standard; universal support | Artefacts at low bit rates: pre-echo before sharp attacks, "swirly" highs |
| Bit rate can be chosen to suit the channel | Not suitable for archiving or further editing |

## 10. Applications
- **Music distribution and portable players:** MP3 files, internet radio, podcasts.
- **Broadcasting:** MP2 in DAB digital radio and DVB/ATSC television sound.
- **Video CD and DVD:** MPEG-1 Layer II is the VCD sound track; DVD allows MPEG-2 audio.
- **Multimedia titles and games:** background music in MP3 to save disc space.

## 11. Conclusion
MPEG audio compresses sound by removing what the ear cannot hear. A filter bank splits the signal into 32 bands (plus MDCT in Layer III), a psychoacoustic model uses the absolute threshold of hearing and simultaneous and temporal masking to compute the signal-to-mask ratio, and bits are allocated so noise stays under the mask. The decoder simply reverses the coding and needs no model. Layer I, II and III trade complexity for efficiency: at 128 kbit/s Layer III gives about 11:1 and turns a 31.75 MB CD song into a 2.88 MB MP3.
