---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 3
syllabus_topics:
  - "method of encoding the analog signals"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Methods of Encoding Analog Signals: PCM, DPCM, DM and ADPCM

> [!question] Asked: GU paper T-11682 (2025), Q6(a), 7 marks
> "Elaborate the various methods of encoding analog signals such as PCM, DPCM and Delta Modulation. Compare their characteristics."
>
> **For 7 marks write:** sections 2, 3 (PCM), 4 (DPCM), 6 (DM) and the comparison table in section 9. **For 14 marks** add ADPCM (5), the worked example (7), advantages and limitations (8) and applications (10).

> [!question] Also asked: GU paper T-11682 (2025), Q1(e), 2 marks
> "Mention two methods used to encode analog audio signals."
> **2-mark answer:** section 2: name PCM and Delta Modulation (or DPCM/ADPCM) with a one-line meaning of each.

> [!info] Source
> Follows the professor's class notes section 3.2 (PCM = sample + quantize + binary code; DPCM codes the difference from a prediction; ADPCM adapts the step size; DM is 1-bit DPCM). Block diagrams, slope overload and granular noise, the G.711/G.726 rates and the worked sample sequence are [outside prof's notes], from Koegel Buford, *Multimedia Systems* (digital audio chapter) and ITU-T Recommendations G.711 (PCM) and G.726 (ADPCM). All numbers were computed in Python.

## 1. Introduction
A microphone gives an **analog signal**: a voltage that changes continuously. To store or transmit it digitally, the signal must be turned into bits. The basic method sends every sample in full (**PCM**). Better methods use the fact that neighbouring audio samples are very similar: they send only the **change** (**DPCM**, **DM**) or change their step size to suit the signal (**ADPCM**). These are called **waveform coding** methods because the decoder rebuilds the actual waveform.

## 2. Definition
> [!note] Definition: Encoding an analog signal
> **Encoding an analog signal** is the process of converting a continuous-time, continuous-amplitude signal into a sequence of binary code words so that it can be stored or transmitted digitally and later decoded back to an approximation of the original waveform.
> - **PCM (Pulse Code Modulation):** each sample is quantized and sent as a full n-bit code.
> - **DPCM (Differential PCM):** the difference between a sample and its predicted value is quantized and sent.
> - **DM (Delta Modulation):** 1-bit DPCM: only "up" or "down" is sent for each sample.
> - **ADPCM (Adaptive DPCM):** DPCM whose quantizer step size (and predictor) changes with the signal.

```mermaid
flowchart TD
  A["Analog signal<br/>encoding methods"]:::inp --> F
  subgraph F ["Waveform coders"]
  direction TB
  p["PCM: full n-bit<br/>code per sample"] ~~~ d["DPCM: code the<br/>difference from prediction"] ~~~ a["ADPCM: DPCM with<br/>adaptive step size"] ~~~ m["DM: 1 bit per sample,<br/>up or down"]
  end
  class F pro
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The four methods as one family: each one below PCM sends less information per sample.

## 3. Pulse Code Modulation (PCM)
PCM is the plain digital form of audio. It has three steps:
1. **Sampling:** measure the signal every Ts seconds, with fs ≥ 2 f_max (Nyquist). *Example:* speech limited to 3.4 kHz is sampled at 8 kHz.
2. **Quantization:** round each sample to one of 2ⁿ levels. *Example:* 8 bits gives 256 levels.
3. **Binary coding:** write the level number as an n-bit code word and send the words one after another. *Example:* level 100 is sent as 01100100.

**Bit rate R = fs × n.** *Example (computed):* telephone PCM, 8,000 × 8 = **64 kbit/s** (ITU-T G.711, which also uses μ-law or A-law companding: logarithmic steps so quiet speech keeps its detail).

![[mmt-u3-pcm-4bit-sine.png|420]]
*Figure: 4-bit PCM of one sine cycle: the red analog wave is sampled at equal intervals and each blue sample is rounded to one of 16 levels (0–15); the level numbers are sent as 4-bit codes. Credit: Aquegg (uploader; no author field on the file page), CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Pcm.svg.*

> [!example] Draw this (Diagram 1: PCM transmitter and receiver)

```mermaid
flowchart TD
  X["Analog input x(t)"]:::inp --> LPF["Low-pass filter<br/>band-limit to fs/2"]:::pro
  LPF --> SMP["Sampler: every Ts"]:::pro
  SMP --> QNT["Quantizer:<br/>2^n levels"]:::pro
  QNT --> ENC["Encoder: n-bit word"]:::pro
  ENC --> CH["Channel or storage:<br/>R = fs × n bit/s"]:::dec
  CH --> DEC["Decoder + DAC<br/>+ reconstruction filter"]:::pro
  DEC --> Y["Output ≈ x(t)"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The PCM chain: three transmitter steps, the channel, and the receiver that reverses them.
To draw it: one column of boxes; mark "sample → quantize → encode" as the transmitter and "decode → filter" as the receiver.

## 4. Differential PCM (DPCM)
**Idea:** audio changes slowly from one sample to the next, so the **difference** is usually much smaller than the sample. A small number needs fewer bits.

**Working:**
- **Predictor:** guesses the current sample from past reconstructed samples. The simplest predictor is the previous sample: x̂[n] = x̃[n−1].
- **Prediction error:** e[n] = x[n] − x̂[n], where x[n] is the current sample and x̂[n] the prediction.
- **Quantizer:** quantizes e[n] with fewer bits (for example 4 instead of 8) and sends it.
- **Decoder:** runs the same predictor and adds the received difference: x̃[n] = x̂[n] + ẽ[n].
- The encoder keeps a copy of the decoder inside it, so both predict from the same reconstructed values and errors do not build up.

*Example:* if the last sample was 109 and the current one is 112, DPCM sends +3 (needs 3–4 bits) instead of 112 (needs 8 bits).

> [!example] Draw this (Diagram 2: DPCM encoder)

```mermaid
flowchart TD
  XN["Input sample x n"]:::inp --> SUB["Subtractor:<br/>e = x − prediction"]:::pro
  SUB --> QE["Quantizer:<br/>few bits for e"]:::pro
  QE --> OUT["Send code<br/>for e"]:::out
  QE --> ADD["Adder: rebuild<br/>x̃ = prediction + ẽ"]:::pro
  ADD --> PRD["Predictor:<br/>previous x̃"]:::dec
  PRD --> SUB
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The feedback loop (adder → predictor → subtractor) is the decoder copy inside the encoder.
To draw it: input on top, a circle with "−" for the subtractor, the quantizer, and a loop back through adder and predictor.

![[mmt-u3-dpcm-coder.jpg|420]]
*Figure: DPCM encoder: the predictor output p is subtracted from input s to give the error e, which is quantized to e′ and entropy-coded; e′ + p rebuilds s′, which feeds the predictor for the next sample. Credit: Tradee (assumed), Public domain, https://commons.wikimedia.org/wiki/File:DPCMcoder.jpg.*

## 5. Adaptive DPCM (ADPCM)
**Problem with fixed steps:** a small step follows quiet sounds well but cannot keep up with loud, fast changes; a large step follows loud sounds but adds noise to quiet passages.

**Idea:** ADPCM **changes the quantizer step size** as it goes: smaller steps for quiet passages, larger steps for loud transients. Many coders also adapt the predictor coefficients.
- **Backward adaptation:** step size is computed from already-sent codes, so no extra data is sent; the decoder computes the same step. *Example:* ITU-T G.726 and the IMA ADPCM used in WAV files.
- **Rule of thumb:** if the last code was near the largest value, the signal is changing fast → **increase** the step; if it was near zero → **decrease** the step.
- **Result:** near-PCM quality with half the bits. *Example (computed):* telephone ADPCM at 4 bits × 8,000 = **32 kbit/s** (G.726) gives toll quality, half of 64 kbit/s PCM.

```mermaid
flowchart TD
  C["Last code sent"]:::inp --> D{"Code near its<br/>largest value?"}:::dec
  D -->|"yes: fast change"| UP["Double the step:<br/>follow loud transients"]:::pro
  D -->|"no: small change"| DN["Halve the step:<br/>fine detail when quiet"]:::pro
  UP --> N["Same rule runs<br/>in the decoder"]:::out
  DN --> N
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The step-size rule: the decoder repeats the same decision, so the step never has to be transmitted.

## 6. Delta Modulation (DM)
DM is the simplest DPCM: the difference is quantized to **one bit**.
- The encoder keeps a **staircase approximation** of the signal. At each sample it compares the input with the staircase: if the input is higher it sends **1** and the staircase goes **up by a fixed step δ**; otherwise it sends **0** and the staircase goes **down by δ**.
- **Bit rate = sampling rate** (1 bit per sample). DM therefore samples much faster than Nyquist (oversampling) to stay accurate. *Example:* 32,000 samples/s gives 32 kbit/s.
- **Slope overload distortion:** if the signal rises faster than δ per sample, the staircase cannot catch up. Condition to avoid it: δ × fs ≥ maximum slope of the signal.
- **Granular noise:** on a flat signal the staircase keeps toggling up-down by ±δ around it, producing a hiss.
- A large δ cuts slope overload but raises granular noise; a small δ does the opposite. **Adaptive DM** (for example CVSD, used in Bluetooth voice) changes δ to escape this trade-off.

![[mmt-u3-delta-modulator-block.png|420]]
*Figure: delta modulator and demodulator: the comparator (Σ) and 1-bit quantizer send up/down bits, the integrator in the feedback loop builds the staircase; the receiver is just an integrator and a low-pass filter. Credit: Katanzag, CC BY 2.5, https://commons.wikimedia.org/wiki/File:Delta1.svg.*

> [!example] Draw this (Diagram 3: delta modulator)

```mermaid
flowchart TD
  IN["Input x n"]:::inp --> CMP{"x n greater than<br/>staircase?"}:::dec
  CMP -->|"yes"| ONE["Send 1:<br/>staircase + δ"]:::pro
  CMP -->|"no"| ZERO["Send 0:<br/>staircase − δ"]:::pro
  ONE --> ACC["Accumulator:<br/>new staircase value"]:::out
  ZERO --> ACC
  ACC --> CMP
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The comparator and the accumulator are the whole delta modulator; the receiver is only the accumulator and a low-pass filter.
To draw it: a smooth curve with a staircase following it; mark one place where the staircase lags (slope overload) and one flat part where it zig-zags (granular noise).

## 7. Worked example on one sample sequence (computed)
**Input (8-bit samples):** 100, 102, 105, 109, 112, 113, 111, 108.

**PCM:** send each value as 8 bits → 8 × 8 = **64 bits**.

**DPCM (predictor = previous sample):** first sample in full, then differences 100, +2, +3, +4, +3, +1, −2, −3. All differences fit in 4 bits (−8 to +7), so bits = 8 + 7 × 4 = **36 bits**, a saving of 44 % over PCM with exact reconstruction here.

**DM (start 100, step δ = 2):**

| n | Input | Bit sent | Staircase | Error (input − staircase) |
|---|---|---|---|---|
| 1 | 102 | 1 | 102 | 0 |
| 2 | 105 | 1 | 104 | 1 |
| 3 | 109 | 1 | 106 | 3 |
| 4 | 112 | 1 | 108 | 4 |
| 5 | 113 | 1 | 110 | 3 |
| 6 | 111 | 1 | 112 | −1 |
| 7 | 108 | 0 | 110 | −2 |

Only **7 bits** are sent after the start value, but the error grows to 4 at n = 4: the input rises by 3–4 per sample while the staircase can rise only 2. This is **slope overload**.

**ADPCM (simplified rule, 3-bit codes −4 … +3, start step 1; step doubles after a code of magnitude ≥ 3, halves otherwise, minimum 1):**

| n | Input | Error e | Step | Code | Rebuilt value |
|---|---|---|---|---|---|
| 1 | 102 | 2 | 1 | +2 | 102 |
| 2 | 105 | 3 | 1 | +3 | 105 |
| 3 | 109 | 4 | 2 | +2 | 109 |
| 4 | 112 | 3 | 1 | +3 | 112 |
| 5 | 113 | 1 | 2 | 0 | 112 |
| 6 | 111 | −1 | 1 | −1 | 111 |
| 7 | 108 | −3 | 1 | −3 | 108 |

With 3 bits per sample ADPCM follows the jump of 4 at n = 3 because the step had grown to 2; the only error is 1 at n = 5. (Real G.726 uses a larger step table; the principle is the same.)

## 8. Advantages and limitations

| Method | Advantages | Limitations |
|---|---|---|
| PCM | Simple; best quality for its bits; no error build-up; standard for CD and telephone | Highest bit rate (64 kbit/s speech, 1.41 Mbit/s CD) |
| DPCM | Fewer bits per sample than PCM at similar quality | Needs a predictor; a channel error affects following samples |
| ADPCM | About half the PCM rate at near-PCM quality (32 kbit/s speech) | More complex; adaptation lags on sudden changes |
| DM | Simplest hardware: 1-bit comparator and accumulator | Slope overload and granular noise; needs very high sampling rate |

## 9. Comparison of PCM, DPCM, DM and ADPCM

| Basis | PCM | DPCM | DM | ADPCM |
|---|---|---|---|---|
| What is sent | Full sample value | Difference from prediction | 1 bit: up or down | Difference with adaptive step |
| Bits per sample | n (8–16) | Fewer than n (e.g. 4) | 1 | 2–5 (4 in G.726) |
| Sampling rate | Nyquist rate | Nyquist rate | Much higher than Nyquist | Nyquist rate |
| Speech bit rate | 64 kbit/s | about 32–48 kbit/s | 16–32 kbit/s (at 16–32 kHz) | 32 kbit/s |
| Main noise | Quantization noise | Quantization noise on the difference | Slope overload, granular noise | Small; adaptation lag |
| Complexity | Low | Medium | Lowest | Highest |
| Example use | Audio CD, WAV, G.711 telephony | Early speech codecs, lossless JPEG idea | Early voice links, CVSD in Bluetooth | DECT phones, G.726, IMA ADPCM in WAV/games |

## 10. Applications
- **PCM:** audio CDs and WAV files (44.1 kHz/16-bit), digital telephone trunks (64 kbit/s per call), HDMI audio.
- **DPCM:** speech coding and the predictive mode of lossless JPEG (same "send the difference" idea on pixels).
- **ADPCM:** cordless DECT phones, voice mail and voice recorders, sound effects in games where memory is small.
- **DM / adaptive DM:** low-cost voice links and military radios; CVSD voice in Bluetooth headsets.

## 11. Conclusion
PCM codes every sample in full and is the reference for quality and simplicity, at 64 kbit/s for speech. DPCM codes only the difference from a prediction and saves bits because audio changes slowly. ADPCM adapts the step size to quiet and loud passages and halves the PCM rate to 32 kbit/s. DM sends a single bit per sample and is the simplest, but suffers slope overload and granular noise. In the worked sequence, PCM needed 64 bits, DPCM 36 bits and DM 7 bits after the first sample, with DM paying for its saving in accuracy.
