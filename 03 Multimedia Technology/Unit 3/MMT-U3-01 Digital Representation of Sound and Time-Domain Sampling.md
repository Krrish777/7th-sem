---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 3
syllabus_topics:
  - "Digital representation of sound"
  - "time domain sampled representation"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Digital Representation of Sound and Time-Domain Sampling

> [!question] Likely 14-mark question **[predicted, not from a paper]**
> "Explain the digital representation of sound. Describe time-domain sampling and quantization with the Nyquist theorem, and calculate the bit rate and storage of CD-quality audio."
>
> **For 7 marks write:** sections 2, 4 (sampling with Nyquist) and 5 (quantization). **For 14 marks** add the digitization chain (3), the worked numerical (6), characteristics (7), the comparison table (9) and applications (8).

> [!info] Source
> Follows the professor's class notes section 3.1 (sound as a pressure wave; sampling with Nyquist; quantization with 65,536 levels and about 96 dB). The digitization block chain, the anti-aliasing filter, the SQNR formula 6.02n + 1.76 dB and the telephone figures are [outside prof's notes], from Tay Vaughan, *Multimedia: Making it Work* (Ch. on sound) and Koegel Buford, *Multimedia Systems* (Ch. on digital audio). All numbers were computed in Python.

## 1. Introduction
Sound in the air is **analog**: pressure changes smoothly and can take any value at any instant. A computer can store only a finite list of numbers. **Digital representation of sound** turns the continuous wave into such a list so it can be stored on disk, edited, compressed and sent over a network. The conversion is done in the **time domain** (along the time axis) by two steps: **sampling** (when to measure) and **quantization** (how precisely to record each measurement), followed by **binary coding**.

## 2. Definition
> [!note] Definition: Digital audio
> **Digital audio** is sound represented as a sequence of numbers, each number being the **amplitude** of the sound wave measured at a regular instant of time. The **time-domain sampled representation** is this sequence x[n] = x(n·Ts), n = 0, 1, 2 …, where **Ts** is the sampling interval. Its quality is fixed by the **sampling rate** (samples per second) and the **bit depth** (bits per sample).

**Sound wave terms used below:**
- **Amplitude:** height of the pressure wave; heard as loudness, measured in decibels (dB). *Example:* normal speech is about 60 dB.
- **Frequency f:** number of cycles per second, in hertz (Hz); heard as pitch. Humans hear about **20 Hz to 20 kHz**. *Example:* the note A4 is 440 Hz.
- **Period T = 1/f:** time of one cycle. *Example:* a 1 kHz tone has T = 1 ms.

![[mmt-u3-sound-pressure-wave.png|420]]
*Figure: sound is a pressure wave: the loudspeaker pushes air into dense (compressed) and thin (rarefied) bands, and the blue curve plots that pressure against distance; its height is amplitude and the spacing of the bands is the wavelength. Credit: Pluke, CC0, https://commons.wikimedia.org/wiki/File:CPT-sound-physical-manifestation.svg.*

## 3. The digitization chain (analog to digital and back)

> [!example] Draw this (Diagram 1: the analog-to-digital chain)

```mermaid
flowchart TD
  MIC["Microphone:<br/>pressure → voltage"]:::inp --> AAF["Anti-aliasing filter:<br/>low-pass, cuts above fs/2"]:::pro
  AAF --> SH["Sample-and-hold:<br/>take value every Ts"]:::pro
  SH --> Q["Quantizer:<br/>round to 2^n levels"]:::pro
  Q --> ENC["Encoder:<br/>n-bit binary code"]:::pro
  ENC --> FILE["Digital audio:<br/>PCM stream or WAV file"]:::out
  FILE --> DAC["DAC + smoothing filter:<br/>back to analog for speaker"]:::dec
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it top to bottom: each box is one stage, and the last box shows the reverse path used at playback.
To draw it: six boxes in a single column joined by arrows; write the stage name in the box and its job under it.

1. **Transducer (microphone):** turns air pressure into a small voltage that follows the wave. *Example:* a condenser microphone in a recording studio.
2. **Anti-aliasing filter:** a low-pass filter that removes frequencies above half the sampling rate before sampling, so they cannot fold back as false tones (section 4).
3. **Sample-and-hold:** measures the voltage every Ts seconds and holds it steady while it is converted.
4. **Quantizer:** rounds each held value to the nearest of 2ⁿ allowed levels.
5. **Encoder:** writes the level number as an n-bit binary word. Together, steps 3–5 are the **ADC** (analog-to-digital converter) and the result is **PCM** (pulse code modulation).
6. **Playback:** a **DAC** (digital-to-analog converter) turns the numbers back to voltages and a smoothing (reconstruction) filter removes the staircase steps.

## 4. Sampling (time-domain discretisation)
**Sampling** is measuring the amplitude of the analog signal at uniform time intervals **Ts**. The **sampling rate fs = 1/Ts** is the number of samples per second.
- *Example:* CD audio uses fs = 44,100 Hz, so Ts = 1/44,100 s = **22.68 µs** between samples.

![[mmt-u3-signal-sampling.png|420]]
*Figure: sampling: the continuous signal S(t) (green curve) is measured at equal intervals T, giving the sample values Sᵢ (blue dots on the vertical lines); only these dots are stored. Credit: Д. Ильин (vectorization), CC0, https://commons.wikimedia.org/wiki/File:Signal_Sampling.svg.*

**Nyquist–Shannon sampling theorem.** A band-limited signal whose highest frequency is f_max can be rebuilt exactly from its samples if

**fs ≥ 2 × f_max**

- **fs** = sampling rate (Hz); **f_max** = highest frequency present in the signal (Hz); **2 f_max** = the **Nyquist rate**; **fs/2** = the **Nyquist frequency**, the highest frequency a given fs can carry.
- *Example 1:* human hearing reaches 20 kHz, so fs must be at least 40 kHz; CD audio uses **44.1 kHz** (a small margin for the filter).
- *Example 2:* telephone speech is limited to about 3.4 kHz, so **8 kHz** sampling is enough.

**Aliasing.** If fs < 2 f_max, a frequency above fs/2 is recorded as a false lower frequency, called an **alias**, and the error cannot be removed later.
- *Example (computed):* a 30 kHz tone sampled at 44.1 kHz appears as 44.1 − 30 = **14.1 kHz**, an audible whistle that was never in the room. The anti-aliasing filter prevents this by removing the 30 kHz tone first.
- Everyday picture: a car wheel in a film seems to spin backwards because 24 frames per second samples the spokes too slowly.

![[mmt-u3-aliasing-sines.png|420]]
*Figure: aliasing: the fast red sine is sampled too slowly (black dots), and the same dots fit the slow blue sine, so after sampling the high frequency is heard as a false low one. Credit: Moxfyre, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:AliasingSines.svg.*

> [!example] Draw this (Diagram 2: choosing the sampling rate)

```mermaid
flowchart TD
  F["Highest frequency<br/>in the signal: f_max"]:::inp --> C{"Is fs ≥ 2 × f_max?"}:::dec
  C -->|"yes"| OK["Exact reconstruction<br/>e.g. 44.1 kHz for 20 kHz audio"]:::out
  C -->|"no"| AL["Aliasing: false tone<br/>e.g. 30 kHz heard as 14.1 kHz"]:::bad
  AL --> FIX["Fix: raise fs or<br/>low-pass filter first"]:::pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The decision box is the Nyquist test; the red box is what happens when it fails.
To draw it: one diamond with a "yes" arrow to a green box and a "no" arrow to a red box, and the fix under the red box.

## 5. Quantization (amplitude discretisation)
**Quantization** maps each sampled amplitude, which can be any real value, to the nearest of a fixed set of **levels**. With **n bits per sample** (the **bit depth**) there are **L = 2ⁿ** levels.
- **Step size Δ = (V_max − V_min) / 2ⁿ**: the gap between two neighbouring levels.
- **Quantization error** = true value − quantized value; it lies within ±Δ/2 and is heard as a low hiss called **quantization noise**.
- **Signal-to-quantization-noise ratio (SQNR):** SQNR ≈ 20 log₁₀(2ⁿ) ≈ 6.02 n dB (6.02 n + 1.76 dB for a full-scale sine). Each extra bit adds about 6 dB.
  - *Example (computed):* 16 bits → 2¹⁶ = **65,536 levels**, 20 log₁₀(65,536) = **96.3 dB** (98.1 dB for a full-scale sine). 8 bits → 256 levels, about **48.2 dB**, which is why 8-bit audio sounds noisy.
- **Uniform vs non-uniform quantization:** uniform uses equal steps; non-uniform (μ-law in North America and Japan, A-law in Europe and India) uses small steps for quiet sounds and large steps for loud ones, so 8-bit telephone speech sounds like about 12-bit uniform audio.

**Small quantization example (computed, 3 bits, 8 levels, range −1 to +1, Δ = 0.25).** One cycle of a sine wave is sampled 8 times:

| Sample n | True value | Level (0–7) | Code | Reconstructed (level centre) | Error |
|---|---|---|---|---|---|
| 0 | 0.0000 | 4 | 100 | 0.125 | −0.125 |
| 1 | 0.7071 | 6 | 110 | 0.625 | 0.0821 |
| 2 | 1.0000 | 7 | 111 | 0.875 | 0.125 |
| 3 | 0.7071 | 6 | 110 | 0.625 | 0.0821 |
| 4 | 0.0000 | 4 | 100 | 0.125 | −0.125 |
| 5 | −0.7071 | 1 | 001 | −0.625 | −0.0821 |
| 6 | −1.0000 | 0 | 000 | −0.875 | −0.125 |
| 7 | −0.7071 | 1 | 001 | −0.625 | −0.0821 |

Every error stays within ±Δ/2 = ±0.125, as the theory says. The bit stream sent is 100 110 111 110 100 001 000 001.

![[mmt-u3-sampled-quantized-signal.png|420]]
*Figure: sampling and quantization together: the grey analog curve is sampled at t = 1 … 13 and each red sample is rounded to the nearest of 8 levels (0–7), i.e. a 3-bit code. Credit: Rbj, derivative work by wdwd, Public domain, https://commons.wikimedia.org/wiki/File:Digital.signal.discret.svg.*

> [!example] Draw this (Diagram 3: quantization of one sample)

```mermaid
flowchart TD
  S["Sampled value:<br/>0.7071 V"]:::inp --> L["3-bit quantizer:<br/>8 levels, Δ = 0.25"]:::pro
  L --> N["Nearest level:<br/>level 6, centre 0.625"]:::pro
  N --> B["Binary code: 110"]:::out
  N --> E["Error = 0.0821<br/>within ±Δ/2"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
One sample passes through the quantizer: the green box is what is stored, the red box is the noise that is lost for ever.
To draw it: a sine wave on a grid of 8 horizontal lines, dots on the samples, and each dot moved to its nearest line.

## 6. Worked numerical: CD bit rate and file size (computed)
**Data rate formula:** bit rate R = fs × n × C, where fs = sampling rate (samples/s), n = bits per sample, C = number of channels.
**File size:** S = R × t / 8 bytes, where t = duration in seconds and dividing by 8 turns bits into bytes.

**CD audio:** fs = 44,100 Hz, n = 16 bits, C = 2 (stereo).
- R = 44,100 × 16 × 2 = **1,411,200 bit/s = 1.4112 Mbit/s**.
- A 3-minute song: t = 180 s → S = 1,411,200 × 180 / 8 = **31,752,000 bytes ≈ 31.75 MB (30.28 MiB)**.
- One hour: 635.04 MB, which is why a 650 MB CD holds about 74 minutes.

**Telephone speech:** fs = 8,000 Hz, n = 8 bits, C = 1 → R = **64,000 bit/s = 64 kbit/s**, the standard ITU-T G.711 rate of one digital telephone channel.

```mermaid
flowchart TD
  P["CD parameters:<br/>44,100 Hz · 16 bits · 2 channels"]:::inp --> R["Bit rate = 44,100 × 16 × 2<br/>= 1,411,200 bit/s"]:::pro
  R --> T["× 180 s for a 3-minute song<br/>= 254,016,000 bits"]:::pro
  T --> S["÷ 8 = 31,752,000 bytes<br/>≈ 31.75 MB"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The numerical as a chain: parameters in, bit rate, total bits, bytes out.

## 7. Characteristics of the sampled representation
- **Discrete in time and amplitude:** only the values at sample instants, rounded to levels, are kept. *Example:* a CD stores 44,100 numbers per channel per second.
- **Quality set by two knobs:** sampling rate fixes the **bandwidth** (highest frequency), bit depth fixes the **dynamic range** (noise floor). *Example:* 22.05 kHz, 8-bit is "radio quality"; 44.1 kHz, 16-bit is "CD quality".
- **Size grows linearly** with each knob and with time: doubling fs doubles the file.
- **Exact copies:** numbers can be copied with no loss, unlike tape, where each copy adds hiss.

## 8. Advantages, limitations and applications

| Advantages | Limitations |
|---|---|
| Copies and transmissions are exact; no generation loss | Large files: 31.75 MB for a 3-minute CD song |
| Easy to edit, mix and process by computer | Quantization noise is added at conversion |
| Can be compressed (MP3, AAC) and error-protected | Aliasing if the filter or sampling rate is wrong |
| Same file plays on any device | Detail above fs/2 is lost for ever |

**Applications:** audio CD (44.1 kHz/16-bit); digital telephony (8 kHz/8-bit, 64 kbit/s); DVD and studio recording (48 or 96 kHz, 24-bit); voice assistants and speech recognition (16 kHz); sound effects in games and multimedia presentations (22.05 kHz to save space).

## 9. Common sampling standards (comparison)

| Use | Sampling rate | Bit depth | Channels | Bit rate (computed) |
|---|---|---|---|---|
| Telephone | 8 kHz | 8 | 1 | 64 kbit/s |
| CD audio | 44.1 kHz | 16 | 2 | 1,411.2 kbit/s |
| DVD / film sound | 48 kHz | 24 | 2 | 2,304 kbit/s |

## 10. Conclusion
Digital sound is the analog wave turned into numbers by **sampling** in time and **quantization** in amplitude, then coded in binary (PCM). The **Nyquist theorem** (fs ≥ 2 f_max) decides the sampling rate, and the **bit depth** decides the noise floor (about 6 dB per bit, 96 dB for 16 bits). For CD audio this gives 1,411,200 bit/s and about 31.75 MB for a 3-minute song, which is why compression (MPEG audio) is needed for storage and streaming.
