---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 3
syllabus_topics:
  - "transmission of digital sound"
  - "digital audio signal processing"
  - "stereophonic & quadraphonic signal processing"
  - "editing sampled sound"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Transmission of Digital Sound, Digital Audio Signal Processing, Stereo and Quadraphonic, Editing Sampled Sound

> [!question] Likely 14-mark question **[predicted, not from a paper]**
> "Explain how digital sound is transmitted. Discuss digital audio signal processing, stereophonic and quadraphonic signal processing, and the operations used in editing sampled sound."
>
> **For 7 marks write:** sections 2, 3 (transmission), 4 (DSP operations) and 5 (stereo and quadraphonic). **For 14 marks** add the network path (3.2), editing operations (6), the worked numbers (7), the comparison tables and applications (8).

> [!info] Source
> Follows the professor's class notes sections 3.4 (S/PDIF, AES/EBU, I²S, RTP/VoIP with error concealment and jitter buffers; FIR/IIR filters, dynamic range compression, reverb, echo cancellation, pitch shifting, noise reduction), 3.5 (stereo with ITD and ILD; quadraphonic FL, FR, RL, RR as the base of 5.1/7.1) and 3.6 (cut, copy, splice, trim, cross-fade, normalize, time-stretch, multitrack mix). Frame formats, the FIR equation, panning law and the numbers are [outside prof's notes], from Tay Vaughan, *Multimedia: Making it Work* (sound chapter), Koegel Buford, *Multimedia Systems*, IEC 60958 (S/PDIF), AES3 and IETF RFC 3550 (RTP). Numbers computed in Python.

## 1. Introduction
After sound is digitized (sampled and quantized), four things are done with it in a multimedia system: it is **sent** from one device to another, **processed** to change how it sounds, **spread over several loudspeakers** to give direction, and **edited** into the final track. This note covers all four, which together make up the working life of a digital audio signal.

## 2. Definitions
> [!note] Definitions
> - **Transmission of digital sound:** moving a stream of audio samples from a source to a destination over a cable, optical link or network, with framing, clocking and error handling so the samples arrive in order and on time.
> - **Digital audio signal processing (DSP):** applying mathematical operations to the sample values to change or analyse the sound (filtering, effects, noise removal).
> - **Stereophonic processing:** producing and controlling **two** channels (left and right) to create a sense of direction; **quadraphonic processing** uses **four** channels around the listener.
> - **Editing sampled sound:** changing a recorded digital waveform: cutting, joining, fading, mixing and changing level or timing.

```mermaid
flowchart TD
  S["Digitized sound:<br/>PCM samples"]:::inp --> T["Transmit:<br/>S/PDIF, AES3, RTP"]:::pro
  T --> D["Process: filters,<br/>compression, reverb"]:::pro
  D --> C["Place in space:<br/>stereo, quadraphonic"]:::pro
  C --> E["Edit: cut, fade,<br/>normalize, mix"]:::pro
  E --> O["Final track for<br/>the multimedia product"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The four topics in the order a sound passes through them.

## 3. Transmission of digital sound
### 3.1 Point-to-point digital audio interfaces
- **S/PDIF (Sony/Philips Digital Interface, IEC 60958 consumer):** carries two channels of PCM (or compressed Dolby/DTS) over a **coaxial** RCA cable or a **TOSLINK optical** fibre. Each sample travels in a 32-bit **subframe** (preamble, up to 24 audio bits, validity, user, channel-status and parity bits). Uses **biphase-mark coding**, so the clock is carried inside the data. *Example:* a DVD player sends 5.1 Dolby Digital to an AV receiver over an optical cable.
- **AES3 (AES/EBU, professional):** same frame structure but **balanced** twisted pair with **XLR** connectors and higher voltage, good for 100 m runs in studios. *Example (computed):* 2 subframes × 32 bits × 48,000 frames/s = **3.072 Mbit/s** on the cable.
- **I²S (Inter-IC Sound):** a 3-wire bus inside a device (bit clock, word select for left/right, data) linking a processor to the DAC chip. *Example:* inside a smartphone between the SoC and the headphone DAC.

![[mmt-u3-aes3-frame.png|420]]
*Figure: AES3 / S/PDIF frame structure: a block of 192 frames, each frame with two channel subframes, and each 32-bit subframe holding a 4-bit preamble, 4 auxiliary bits, a 20-bit audio sample and the V (validity), U (user), C (channel status) and P (parity) bits. Credit: Adrien Gesta-Flin, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:AES3_Block_Frame_SubFrame.svg.*

### 3.2 Transmission over networks (streaming and VoIP)
1. **Packetize:** group samples (for example 20 ms of speech) into packets.
2. **RTP (Real-time Transport Protocol) over UDP:** each packet carries a **sequence number** (to spot loss and re-order) and a **timestamp** (to play at the right moment). UDP is used because a late retransmitted packet is useless for live audio.
3. **Jitter buffer:** packets arrive with varying delay (**jitter**); the receiver holds them briefly (typically 20–100 ms) and plays them at a steady rate.
4. **Error concealment:** a lost packet is hidden by repeating the last packet, interpolating, or inserting comfort noise, instead of a click.

> [!example] Draw this (Diagram 1: VoIP / streaming audio path)

```mermaid
flowchart TD
  MIC["Microphone + ADC"]:::inp --> COD["Encoder: e.g. G.711<br/>20 ms packets"]:::pro
  COD --> RTP["RTP header:<br/>sequence no. + timestamp"]:::pro
  RTP --> NET["IP network:<br/>delay, jitter, loss"]:::bad
  NET --> JB["Jitter buffer:<br/>re-order, steady playout"]:::pro
  JB --> EC{"Packet missing?"}:::dec
  EC -->|"yes"| CON["Conceal: repeat<br/>or interpolate"]:::pro
  EC -->|"no"| DAC["Decoder + DAC<br/>to speaker"]:::out
  CON --> DAC
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The red box is the unreliable network; everything after it exists to hide its delay, jitter and loss.
To draw it: a vertical chain of boxes; mark the network box with a jagged line and the jitter buffer as a small queue of packets.

## 4. Digital audio signal processing (DSP)
DSP changes samples with arithmetic, usually in real time on a DSP chip or the CPU.
- **Digital filters:** change the strength of frequencies.
  - **FIR (finite impulse response):** y[n] = Σ (k = 0 to M) b_k · x[n − k], where x = input samples, y = output, b_k = filter coefficients, M = filter order. Always stable, can have linear phase. *Example:* a 3-tap moving average y[n] = (x[n] + x[n−1] + x[n−2]) / 3 is a simple low-pass filter that removes hiss.
  - **IIR (infinite impulse response):** also uses past outputs, y[n] = Σ b_k x[n−k] − Σ a_k y[n−k]; needs fewer coefficients but can be unstable. *Example:* the bass and treble controls of an equalizer.
- **Dynamic range compression:** reduces the gap between loud and soft parts: above a threshold the level is reduced by a ratio (e.g. 4:1). *Example:* radio and podcasts so speech stays audible in a car.
- **Reverberation and echo:** adds delayed, decaying copies of the signal to imitate a room. *Example:* y[n] = x[n] + 0.5 x[n − D] with D = 22,050 samples gives one echo 0.5 s later at 44.1 kHz.
- **Echo cancellation:** an adaptive filter estimates the far-end voice that leaks from the speaker into the microphone and subtracts it. *Example:* speakerphones and video calls.
- **Pitch shifting:** raises or lowers pitch without changing length. *Example:* auto-tune, voice changers.
- **Noise reduction:** measures the noise spectrum in a quiet part and subtracts it everywhere (spectral subtraction). *Example:* removing fan hum from a lecture recording.

![[mmt-u3-fir-filter.png|420]]
*Figure: FIR filter structure: each z⁻¹ box delays the input by one sample, each triangle multiplies by a coefficient b₀ … b_N, and the Σ circles add the products to give y[n]. Credit: BlanchardJ, Public domain, https://commons.wikimedia.org/wiki/File:FIR_Filter.svg.*

## 5. Stereophonic and quadraphonic signal processing
### 5.1 Stereophonic (2 channels)
- **Two independent channels**, left (L) and right (R), played on two speakers placed about 60° apart in front of the listener.
- The brain locates sound using two cues:
  - **Interaural Time Difference (ITD):** sound reaches the nearer ear first. Maximum about 0.215 m / 343 m/s ≈ **0.63 ms** (computed, for a head 21.5 cm wide).
  - **Interaural Level Difference (ILD):** the head shadows the far ear, so the near ear hears it louder, mainly above about 1.5 kHz.
- **Phantom image:** when L and R play the same sound equally, it seems to come from the centre between the speakers. **Panning** sets the level ratio to move the image left or right. *Example:* a singer panned centre, guitar 30 % left, piano 30 % right.
- **Mid/side processing:** M = (L + R)/2 carries the centre, S = (L − R)/2 the width; boosting S widens the stereo image. FM stereo radio sends M for mono receivers and S on a sub-carrier.

![[mmt-u3-ab-stereo.png|420]]
*Figure: A-B stereo recording: two microphones 50 cm apart pick up the left and right channels; a source off-centre reaches one microphone earlier and louder, so the recording carries the time and level differences that the ear uses for direction. Credit: Godbhaal, Public domain, https://commons.wikimedia.org/wiki/File:AB_Stereo.svg.*

### 5.2 Quadraphonic (4 channels)
- **Four discrete channels:** front-left, front-right, rear-left, rear-right, with speakers at the four corners of the room, so sound can come from **behind** and move around the listener.
- 1970s formats: **discrete** (4-track tape, CD-4 records) and **matrix** (SQ, QS) that folded 4 channels into 2 stereo tracks and recovered them with a decoder.
- It failed commercially because of competing formats, but it is the **ancestor of 5.1 and 7.1 surround** (5.1 = L, C, R, two surrounds and a low-frequency effects channel).

> [!example] Draw this (Diagram 2: speaker layouts)

```mermaid
flowchart TD
  LIS["Listener at<br/>the centre"]:::inp --> ST
  subgraph ST ["Stereo: 2 channels, front only"]
  direction TB
  l["Front-left L"] ~~~ r["Front-right R"]
  end
  ST --> QD
  subgraph QD ["Quadraphonic: 4 channels, surround"]
  direction TB
  fl["Front-left"] ~~~ fr["Front-right"] ~~~ rl["Rear-left"] ~~~ rr["Rear-right"]
  end
  QD --> SUR["Grew into 5.1 and 7.1<br/>home-theatre surround"]:::out
  class ST pro
  class QD dec
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Stereo places sound only in front; quadraphonic adds the two rear speakers.
To draw it: a top view of a room with a head in the middle; draw 2 speakers in front for stereo and 4 at the corners for quadraphonic.

| Basis | Stereophonic | Quadraphonic |
|---|---|---|
| Channels | 2 (L, R) | 4 (FL, FR, RL, RR) |
| Sound field | Front arc only | Full circle around listener |
| Data rate at 44.1 kHz/16-bit (computed) | 1.4112 Mbit/s | 2.8224 Mbit/s |
| Media | CD, FM radio, MP3 | 1970s 4-track tape, CD-4/SQ records |
| Status | Universal standard | Obsolete; led to 5.1/7.1 surround |

## 6. Editing sampled sound
Audio editors (Audacity, Adobe Audition, Pro Tools) show the waveform and let the user select samples by time. Good editors are **non-destructive**: they store an edit list and keep the original file unchanged, so any edit can be undone.
- **Cut, copy, paste and splice:** remove or move a selection, or join two clips. *Example:* delete a cough from a lecture recording. Cuts are made at **zero crossings** (where the wave crosses 0) to avoid clicks.
- **Trimming silence:** remove dead air at the start and end. *Example:* trims a 10 s voice-over to the 7.5 s of speech.
- **Fade-in / fade-out:** gain rises from 0 to 1 (or falls) over a set time so sound does not start or stop abruptly.
- **Cross-fade:** the end of clip A fades out while the start of clip B fades in over the same samples. *Example (computed):* a 10 ms cross-fade at 44.1 kHz covers **441 samples**, enough to hide the join.
- **Normalization:** scales the whole clip so its loudest peak reaches a target. *Example (computed):* a clip peaking at −6 dBFS needs +6 dB of gain, i.e. every sample × **1.995**.
- **Time-stretching:** changes duration without changing pitch (and pitch-shifting does the reverse). *Example:* fit a 32 s music bed into a 30 s advertisement.
- **Re-sampling and format conversion:** change 48 kHz to 44.1 kHz or 16 to 8 bits to fit the target medium.
- **Multitrack mixing:** voice, music and effects on separate tracks with their own level and pan, mixed down to one stereo file.

![[mmt-u3-audacity-editor.jpg|420]]
*Figure: an audio editor (Audacity): a stereo track at 44,100 Hz shown as two waveforms (L above, R below) on a timeline in seconds; regions are selected on this timeline to cut, fade, normalize or apply effects. Credit: SourceForge.net / The Audacity Team, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Audacity-Screenshot.jpg.*

> [!example] Draw this (Diagram 3: editing workflow)

```mermaid
flowchart TD
  REC["Record or import<br/>sampled sound"]:::inp --> TRIM["Trim silence,<br/>cut mistakes at zero crossings"]:::pro
  TRIM --> FX["Fades, cross-fades,<br/>noise reduction"]:::pro
  FX --> NORM["Normalize level,<br/>time-stretch to fit"]:::pro
  NORM --> MIX["Multitrack mix:<br/>voice, music, effects"]:::pro
  MIX --> EXP["Export: WAV master<br/>or MP3 for the web"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The order an editor follows: clean first, then level and fit, then mix and export.
To draw it: a waveform strip with a selected region shaded, and the five steps listed beside it as arrows.

## 7. Worked numbers (computed)

| Quantity | Calculation | Result |
|---|---|---|
| AES3 line rate, 48 kHz stereo | 2 × 32 × 48,000 | 3.072 Mbit/s |
| Quadraphonic PCM, 44.1 kHz/16-bit | 4 × 44,100 × 16 | 2.8224 Mbit/s |
| 5.1 PCM, 48 kHz/24-bit | 6 × 48,000 × 24 | 6.912 Mbit/s |
| Cross-fade length, 10 ms at 44.1 kHz | 0.010 × 44,100 | 441 samples |
| Gain to normalize a −6 dBFS peak | 10^(6/20) | × 1.995 |

## 8. Advantages, limitations and applications

| Advantages | Limitations |
|---|---|
| Digital links copy the sound exactly; no hum or hiss pickup | Network delay, jitter and loss need buffers and concealment |
| DSP can do effects no analog circuit can (exact echo cancellation) | DSP adds processing delay (latency) |
| Multichannel sound gives direction and realism | More channels multiply the data rate |
| Non-destructive editing allows unlimited undo | Heavy processing (stretching, noise removal) can add artefacts |

**Applications:** home theatre (S/PDIF to an AV receiver, 5.1 surround), VoIP and video calls (RTP, jitter buffer, echo cancellation), broadcast studios (AES3, compression), music production (multitrack editing, EQ, reverb), games and VR (positional stereo/surround sound), podcasts and e-learning (noise reduction, normalization).

## 9. Conclusion
Digital sound travels inside devices over I²S, between devices over S/PDIF or AES3, and across networks in RTP packets protected by jitter buffers and error concealment. DSP filters (FIR, IIR), compressors, reverb, echo cancellers and noise reducers change it with arithmetic. Stereo uses two channels and the ear's time and level differences to create a phantom image; quadraphonic adds two rear channels and led to 5.1 surround. Editing then cuts, fades, normalizes, stretches and mixes the samples non-destructively into the final track.
