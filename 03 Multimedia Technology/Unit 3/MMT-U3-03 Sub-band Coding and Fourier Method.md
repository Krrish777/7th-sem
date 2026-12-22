---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 3
syllabus_topics:
  - "sub band coding"
  - "Fourier method"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Sub-band Coding and Fourier Method

> [!question] Likely 14-mark question **[predicted, not from a paper]**
> "What is sub-band coding? Explain its working with a block diagram. Describe the Fourier method of representing audio and its role in audio compression."
>
> **For 7 marks write:** sections 2, 3 (SBC working with Diagram 1) and 6 (Fourier method). **For 14 marks** add bit allocation (4), the worked DFT example (7), the FFT and MDCT (8), the comparison table (9) and applications (10).

> [!info] Source
> Follows the professor's class notes section 3.3 (SBC splits the spectrum with a bank of band-pass filters, quadrature mirror filters, and quantizes each band by its perceptual importance; the Fourier method uses the FFT or MDCT to move audio into the frequency domain). The DFT formula, the 8-point example, the 32-band MPEG figure, the ITU-T G.722 example and FFT operation counts are [outside prof's notes], from Koegel Buford, *Multimedia Systems* (audio compression chapter), ISO/IEC 11172-3 (MPEG-1 Audio) and ITU-T G.722. All numbers were computed in Python.

## 1. Introduction
PCM spends the same number of bits on every part of the sound. But the energy of real audio is not spread evenly: most music has strong low and middle frequencies and weak high ones, and the ear is more sensitive to some frequencies than others. Two ideas exploit this. **Sub-band coding** cuts the signal into frequency bands and gives each band only the bits it needs. The **Fourier method** describes a signal by its frequency content (its **spectrum**) instead of its sample values. Both work in the **frequency domain**, and both are inside MP3, AAC and many speech coders.

## 2. Definition
> [!note] Definition: Sub-band coding and the Fourier method
> **Sub-band coding (SBC)** is a compression technique that splits an audio signal into several narrow frequency bands (**sub-bands**) with a bank of band-pass filters, and quantizes and codes each sub-band separately, with bits allocated by the band's energy and perceptual importance.
> The **Fourier method** represents a time-domain signal as a sum of sine and cosine waves of different frequencies, amplitudes and phases. For sampled audio this is done with the **Discrete Fourier Transform (DFT)**, computed quickly by the **Fast Fourier Transform (FFT)**; audio coders use a related transform, the **Modified Discrete Cosine Transform (MDCT)**.

**Terms:**
- **Time domain:** amplitude plotted against time (what a microphone gives).
- **Frequency domain:** amplitude plotted against frequency (what the ear analyses). *Example:* a flute note shows one strong peak; a cymbal shows energy spread over many kHz.
- **Band-pass filter:** passes only frequencies between two limits. *Example:* a 0–4 kHz filter keeps the speech band.

## 3. Working of sub-band coding
**Encoder:**
1. **Analysis filter bank:** the input passes through N band-pass filters, each keeping one frequency band. Bands are often built with **Quadrature Mirror Filters (QMF)**: a pair of low-pass and high-pass filters whose responses are mirror images about fs/4, so the aliasing each creates is cancelled when the bands are recombined.
2. **Decimation (down-sampling):** each band is narrower, so by Nyquist it needs fewer samples; each band is down-sampled by N. The total number of samples stays the same as the input.
3. **Bit allocation and quantization:** each band is quantized with its own number of bits: loud or audible bands get more, quiet or masked bands get fewer or none.
4. **Multiplexing:** the coded bands and their bit allocations are packed into one bit stream.

**Decoder:** de-multiplex → de-quantize each band → **up-sample** by N → **synthesis filter bank** → add the bands to rebuild the signal.

> [!example] Draw this (Diagram 1: sub-band coder and decoder, 2 bands shown)

```mermaid
flowchart TD
  X["Audio input<br/>0–22.05 kHz"]:::inp --> LP["QMF low-pass:<br/>0–11.025 kHz"]:::pro
  X --> HP["QMF high-pass:<br/>11.025–22.05 kHz"]:::pro
  LP --> QL["Down-sample ÷2<br/>quantize: many bits"]:::pro
  HP --> QH["Down-sample ÷2<br/>quantize: few bits"]:::pro
  QL --> MUX["Multiplexer:<br/>one bit stream"]:::dec
  QH --> MUX
  MUX --> SYN["Decoder: up-sample,<br/>synthesis filters, add"]:::pro
  SYN --> Y["Rebuilt audio"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The two branches are the two sub-bands; the low band gets more bits because it holds most of the energy.
To draw it: input at the top splitting into two filter boxes, each with "↓2" and "Q", joining at the multiplexer; then the decoder mirror image under it.

![[mmt-u3-subband1.png|420]]
*Figure: two-band sub-band coding: the analysis filters h₀ (low band) and h₁ (high band) split x(n) and each band is down-sampled by 2; the synthesis side up-samples, filters with g₀, g₁ and adds; the lower graph shows the low and high bands meeting at π/2 (fs/4). Credit: Rafael C. Gonzalez, CC BY 2.0, https://commons.wikimedia.org/wiki/File:Subband1.png.*

![[mmt-u3-qmf.png|420]]
*Figure: quadrature mirror filter bank: H₀(z) and H₁(z) split x[n] into two bands, each ↓2; at the decoder ↑2 and G₀(z), G₁(z) rebuild x̂[n] with the aliasing cancelled. Credit: DaBler, Public domain, https://commons.wikimedia.org/wiki/File:QMF.svg.*

## 4. Bit allocation: why sub-band coding saves bits
- **Uneven energy:** bands with little energy need fewer bits for the same noise level. *Example:* in speech, most energy is below 1 kHz, so the 4–8 kHz band can be coded with 2 bits instead of 8.
- **Noise stays in its band:** quantization noise added in one band does not spread to others, so noise can be hidden under loud sound in the same band (**masking**, used by MPEG audio).
- **Dynamic allocation:** bits are re-allocated every frame as the music changes. *Example:* a drum hit raises the bits in low bands only for that frame.

```mermaid
flowchart TD
  B["Each sub-band<br/>in a frame"]:::inp --> E{"Band loud and<br/>audible?"}:::dec
  E -->|"yes"| M["Allocate many bits:<br/>low noise"]:::out
  E -->|"no, quiet or masked"| F["Few or zero bits:<br/>noise hidden"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The bit-allocation decision made for every band in every frame.

**Real examples of sub-band coders:**
- **ITU-T G.722 (wideband speech, 64 kbit/s):** speech sampled at 16 kHz is split by a QMF into a 0–4 kHz and a 4–8 kHz band, each coded with ADPCM; the low band gets 6 bits per sample (48 kbit/s), the high band 2 bits (16 kbit/s).
- **MPEG-1 Audio Layers I and II:** a polyphase filter bank splits the signal into **32 equal sub-bands**; at fs = 44.1 kHz each band is 22,050 / 32 = **689.06 Hz** wide (computed).

## 5. Advantages and limitations of SBC

| Advantages | Limitations |
|---|---|
| Bits go where they matter; lower bit rate for the same quality | Filter bank adds computation and delay |
| Quantization noise is confined to its own band | Imperfect filters leave small aliasing between bands |
| Fits the ear, which also analyses sound in bands | Equal-width bands do not match the ear's unequal (critical) bands |
| Each band can use a simple coder (ADPCM, PCM) | Gains are small for flat-spectrum noise-like sounds |

## 6. Fourier method
**Fourier's idea:** any periodic signal can be built by adding sine and cosine waves whose frequencies are whole multiples (**harmonics**) of a basic frequency. A non-periodic signal uses a continuous range of frequencies (the **Fourier transform**).

**DFT of N samples:**
X[k] = Σ (n = 0 to N−1) x[n] · e^(−j2πkn/N), for k = 0, 1, …, N−1

- **x[n]** = the n-th time sample; **N** = number of samples in the block; **k** = frequency index (bin);
- **X[k]** = complex number whose magnitude |X[k]| is the strength of frequency bin k and whose angle is its phase;
- **bin frequency** f_k = k × fs / N; **frequency resolution** = fs / N;
- **e^(−j2πkn/N)** = cos(2πkn/N) − j sin(2πkn/N): the test sine/cosine for bin k;
- the **inverse DFT** rebuilds x[n] from X[k], so no information is lost by the transform itself.

> [!example] Draw this (Diagram 2: time domain to frequency domain and back)

```mermaid
flowchart TD
  T["Time-domain block:<br/>N samples x n"]:::inp --> W["Window the block:<br/>smooth the edges"]:::pro
  W --> FFT["FFT or MDCT"]:::pro
  FFT --> S["Spectrum X k:<br/>strength of each frequency"]:::out
  S --> P["Process: filter, EQ,<br/>quantize by importance"]:::dec
  P --> I["Inverse transform:<br/>back to samples"]:::pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The transform pair: work is done on the spectrum, and the inverse transform returns playable samples.
To draw it: on the left a wavy time plot, an arrow labelled FFT, on the right a bar chart of frequency peaks; mark the axes "time" and "frequency".

## 7. Worked DFT example (computed)
A signal made of a **1 kHz** sine plus a **3 kHz** sine at half amplitude is sampled at fs = 8 kHz; take N = 8 samples (bin spacing fs/N = 1 kHz).

- **Samples x[n]:** 0, 1.0607, 0.5, 1.0607, 0, −1.0607, −0.5, −1.0607.
- **Magnitudes |X[k]|, k = 0 … 7:** 0, **4**, 0, **2**, 0, 2, 0, 4.
- **Reading:** peak at k = 1 → 1 kHz with height 4; peak at k = 3 → 3 kHz with height 2 (half of the first, as built). Bins 5 and 7 are mirror images (k and N − k) of a real signal. The eight jumbled time samples became two clean numbers: this is why coders work in the frequency domain.

![[mmt-u3-fft-cosine-sum.png|420]]
*Figure: the Fourier method: the top plot is a complicated time-domain signal (sum of five cosines at 10–50 Hz); the bottom plot is its spectrum from the DFT, showing exactly five peaks with heights 1 to 5. Credit: DaveSGage, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:FFT_of_Cosine_Summation_Function.png.*

## 8. FFT and MDCT
- **FFT (Fast Fourier Transform):** an algorithm (Cooley–Tukey) that computes the DFT by splitting it into halves repeatedly. Cost falls from N² to about N log₂ N operations. *Example (computed):* N = 1,024 → DFT 1,048,576 vs FFT 10,240 operations, about **102 times fewer**. MPEG-1 Layer III's psychoacoustic model uses a 1,024-point FFT.
- **MDCT (Modified Discrete Cosine Transform):** a real-valued cosine transform on **50 %-overlapping** windows. Overlap removes the "blocking" clicks at block edges, and its time-domain aliasing cancels when neighbouring blocks are added (**TDAC**). It is **critically sampled** (N new samples give N coefficients), so no extra data is created. *Example:* MP3 applies an MDCT to the output of its 32 sub-bands (18 lines each → 576 frequency lines); AAC, Vorbis and Opus use the MDCT directly.
- **Spectrogram:** a sequence of FFTs over short windows plotted as time against frequency, with colour for strength. *Example:* used in audio editors to see and remove a whistle at one frequency.

## 9. Sub-band coding vs Fourier (transform) coding

| Basis | Sub-band coding | Fourier / transform coding |
|---|---|---|
| How it splits frequency | Bank of band-pass filters | Mathematical transform (FFT, MDCT) of a block |
| Number of bands | Few (2 to 32) | Many (hundreds of lines, e.g. 576 in MP3) |
| Frequency resolution | Coarse | Fine (fs/N) |
| Time resolution | Good: short filters react fast | Poorer for long blocks (pre-echo); fixed by window switching |
| Typical coder | G.722, MPEG-1 Layers I and II | AAC, Vorbis; MP3 combines both (hybrid) |
| Delay and cost | Low | Higher (block of N samples needed) |

## 10. Applications
- **Audio compression:** MPEG-1 Layers I and II (32-band SBC), MP3 (hybrid filter bank + MDCT), AAC (MDCT) in streaming and digital radio.
- **Wideband telephony and video calls:** G.722 SBC gives 7 kHz HD voice at 64 kbit/s.
- **Equalizers and filters:** a graphic equalizer boosts or cuts chosen bands; noise reduction removes a hum at 50 Hz in the spectrum.
- **Analysis:** pitch detection, speech recognition features (MFCCs start from an FFT), spectrum analysers in music software.

## 11. Conclusion
Sub-band coding splits audio into frequency bands with a filter bank (QMF) and spends bits only where the energy and the ear's sensitivity are, as in G.722 and the 32 bands of MPEG-1 audio. The Fourier method describes the same audio as a spectrum; the FFT computes it about 100 times faster than the direct DFT for 1,024 points, and the overlapping MDCT is the transform of modern coders. In the worked example, eight time samples reduced to two spectral peaks at 1 kHz and 3 kHz, showing why compression works best in the frequency domain.
