---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 3
syllabus_topics:
  - "audio synthesis"
  - "musical instrument digital interface"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Audio Synthesis and MIDI

> [!question] Likely 14-mark question **[predicted, not from a paper]**
> "What is MIDI? Explain MIDI messages, the MIDI system and its advantages over digital audio. Describe the main audio synthesis techniques used by MIDI synthesizers."
>
> **For 7 marks write:** sections 2, 5 (MIDI system with Diagram 2), 6 (messages) and the MIDI vs digital audio table (8). **For 14 marks** add synthesis techniques (3, 4), the worked numbers (7), advantages and limitations (9) and applications (10).

> [!info] Source
> Follows the professor's class notes section 3.9 (FM synthesis with carrier and modulator, wavetable synthesis looping recorded samples, additive and subtractive synthesis; MIDI as a protocol of performance events (Note On, Note Off, Pitch Bend, Velocity, Program Change) over 16 channels at 31.25 kbit/s). The ADSR envelope, General MIDI, the byte format, connectors, MIDI files and the numbers are [outside prof's notes], from Tay Vaughan, *Multimedia: Making it Work* (sound chapter: MIDI vs digital audio), Koegel Buford, *Multimedia Systems* and the MIDI 1.0 Detailed Specification (MIDI Manufacturers Association). Numbers computed in Python.

## 1. Introduction
There are two ways to put music into a computer. **Digital audio** records the sound itself as samples (a CD song is 31.75 MB). **MIDI** records only the **instructions** for playing it: which key, how hard, for how long, on which instrument. A **synthesizer** then creates the sound from these instructions using an **audio synthesis** technique. The pair works like a pianist (MIDI) and a piano (synthesizer): the sheet of actions is tiny, and the instrument makes the sound.

## 2. Definitions
> [!note] Definitions
> - **Audio synthesis:** the electronic generation of sound signals from mathematical models or stored waveforms, rather than by recording an acoustic source.
> - **MIDI (Musical Instrument Digital Interface):** a standard communication protocol, hardware interface and file format (1983) that lets electronic musical instruments, computers and controllers exchange **performance event messages** (such as Note On, Note Off, Program Change) instead of audio. MIDI carries **no sound**; the receiving synthesizer generates it.

## 3. Sound parameters a synthesizer controls
- **Pitch:** the frequency of the note. MIDI note number n gives f = 440 × 2^((n − 69)/12) Hz. *Example (computed):* note 60 (middle C) = 261.63 Hz; note 69 (A4) = 440 Hz; note 72 (C5) = 523.25 Hz.
- **Timbre:** tone colour that makes a violin and a flute differ at the same pitch; set by the harmonics in the waveform.
- **Loudness:** set by MIDI **velocity** (how hard the key is struck, 0–127).
- **Envelope (ADSR):** how loudness changes over the life of a note:
  - **Attack:** time to rise from silence to peak when the key is pressed (short for a piano, long for strings);
  - **Decay:** time to fall from peak to the sustain level;
  - **Sustain:** the level held while the key stays down;
  - **Release:** time to fade to silence after the key is released.

![[mmt-u3-adsr-envelope.png|420]]
*Figure: ADSR envelope: Attack (rise after key pressed), Decay (fall to the sustain level), Sustain (level held while the key is down) and Release (fade after key released). Credit: Abdull, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:ADSR_parameter.svg.*

## 4. Audio synthesis techniques
1. **FM (frequency modulation) synthesis:** a **modulator** sine wave varies the frequency of a **carrier** sine wave: y(t) = A sin(2π f_c t + I sin(2π f_m t)), where A = amplitude, f_c = carrier frequency (the pitch heard), f_m = modulator frequency, I = **modulation index** (how much the frequency is pushed; larger I = brighter sound). The output contains **sidebands** at f_c ± k f_m. *Example (computed):* f_c = 440 Hz, f_m = 110 Hz → components at 110, 220, 330, 440, 550, 660, 770 Hz: a rich harmonic tone from just two oscillators. Used in the Yamaha DX7 and the Yamaha OPL chips of AdLib and Sound Blaster cards.
2. **Wavetable (sample-based) synthesis:** short **recordings** of real instruments are stored in memory; the synthesizer plays them back, re-pitched for each note and **looped** in the steady part so a short sample can sustain for any length. *Example:* General MIDI sound fonts in Windows (Microsoft GS Wavetable Synth), Sound Blaster AWE32. Most realistic sound, needs more memory.
3. **Additive synthesis:** builds a sound by adding many sine waves (harmonics), each with its own frequency, amplitude and envelope, following the Fourier idea. *Example:* an organ tone from fundamental + 2nd + 3rd harmonics; Hammond organ drawbars do this mechanically.
4. **Subtractive synthesis:** starts from a harmonically rich wave (sawtooth, square or noise) from an **oscillator** and removes frequencies with a **filter**, then shapes loudness with an **amplifier** and ADSR envelope. *Example:* Moog and analog synthesizers; a sawtooth through a sweeping low-pass filter gives the classic "wah" bass.

> [!example] Draw this (Diagram 1: subtractive synthesizer voice, with FM as an alternative source)

```mermaid
flowchart TD
  KEY["MIDI Note On:<br/>note 60, velocity 100"]:::inp --> OSC["Oscillator: sawtooth<br/>at 261.63 Hz"]:::pro
  FM["Alternative source: FM pair<br/>carrier + modulator"]:::dec -.-> OSC
  OSC --> FIL["Filter: low-pass<br/>removes harmonics"]:::pro
  FIL --> AMP["Amplifier with<br/>ADSR envelope"]:::pro
  AMP --> OUT["Audio out:<br/>the note is heard"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
One synthesizer voice: the MIDI message only chooses the pitch and loudness; the oscillator–filter–amplifier chain makes the sound.
To draw it: a column of four boxes from key to speaker; draw a small ADSR shape (rise, fall, flat, fall) next to the amplifier.

![[mmt-u3-subtractive-synth.png|420]]
*Figure: subtractive synthesizer: two oscillators (OSC A, OSC B, wobbled by an LFO) are mixed, the voltage-controlled filter (VCF) removes harmonics and the voltage-controlled amplifier (VCA), shaped by the envelope generator (EG, the ADSR), sets loudness. Credit: Shape, Public domain, https://commons.wikimedia.org/wiki/File:Subtractive_synth_diagram.svg.*

| Technique | How sound is made | Sound quality | Memory / cost | Example |
|---|---|---|---|---|
| FM | Carrier modulated by modulator | Bright, metallic; good bells, electric piano | Very low | Yamaha DX7, OPL3 sound cards |
| Wavetable | Plays looped recordings | Most realistic acoustic instruments | High (sample memory) | GM sound banks, AWE32 |
| Additive | Sum of many sines | Precise, organ-like | High computation | Hammond organ, Kawai K5 |
| Subtractive | Rich wave minus filtered parts | Warm, classic synth | Low | Moog, Roland analog synths |

## 5. MIDI system: hardware and configuration
- **MIDI controller:** an instrument that sends messages, usually a keyboard with no sound of its own. *Example:* a 49-key USB MIDI keyboard.
- **Synthesizer / sound module:** receives messages and produces sound (hardware module or software synth in the PC).
- **Sequencer:** records, edits and plays back MIDI messages with their timing (hardware or software such as a DAW). *Example:* FL Studio, Cubase.
- **Interface and ports:** the classic connection is a **5-pin DIN** cable with **MIDI IN** (receives), **MIDI OUT** (sends) and **MIDI THRU** (passes on a copy of IN for daisy-chaining). It is a serial, opto-isolated current loop at **31.25 kbit/s**. Today USB-MIDI and Bluetooth MIDI carry the same messages.
- **Channels:** one cable carries **16 channels**; each receiving instrument listens on its own channel, so one keyboard can play 16 different instrument parts.

![[mmt-u3-midi-ports-cable.jpg|420]]
*Figure: MIDI hardware: the three 5-pin DIN sockets THRU, OUT and IN on the back of an instrument, and a MIDI cable plug above them. Credit: Pretzelpaws, CC BY-SA 3.0, https://commons.wikimedia.org/wiki/File:Midi_ports_and_cable.jpg.*

> [!example] Draw this (Diagram 2: a MIDI setup with daisy chain)

```mermaid
flowchart TD
  KB["MIDI keyboard<br/>controller"]:::inp -->|"MIDI OUT → IN"| PC["Computer sequencer:<br/>records, edits, plays"]:::pro
  PC -->|"MIDI OUT → IN"| S1["Synth module 1:<br/>listens on channel 1, piano"]:::out
  S1 -->|"MIDI THRU → IN"| S2["Synth module 2:<br/>listens on channel 10, drums"]:::out
  S2 --> SPK["Audio outputs<br/>to mixer and speakers"]:::dec
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Messages travel OUT → IN and are copied on through THRU; each module plays only its own channel. Audio only appears after the synthesizers.
To draw it: boxes for the devices with labelled IN/OUT/THRU sockets and arrows from OUT to IN.

## 6. MIDI messages
A MIDI message is a **status byte** (first bit 1: message type in the high 4 bits, channel number 0–15 in the low 4 bits) followed by one or two **data bytes** (first bit 0, values 0–127).

**Channel voice messages:**
- **Note On (9n):** start a note: note number + velocity. *Example:* bytes **90 3C 64** (hex) = Note On, channel 1, note 60 (middle C), velocity 100.
- **Note Off (8n):** stop a note (or Note On with velocity 0).
- **Program Change (Cn):** choose the instrument (patch) on a channel. In **General MIDI (GM)** the 128 programs are fixed: 1 = Acoustic Grand Piano, 41 = Violin, 74 = Flute; channel 10 is always drums. So a file sounds roughly the same on any GM device.
- **Control Change (Bn):** move a controller: volume (7), pan (10), sustain pedal (64), modulation wheel (1).
- **Pitch Bend (En):** bend the pitch up or down smoothly using a 14-bit value.
- **Aftertouch (An, Dn):** pressure on a key after it is struck.

> [!example] Draw this (Diagram 3: anatomy of a Note On message)

```mermaid
flowchart TD
  MSG["Note On message:<br/>90 3C 64 in hex"]:::inp --> ST["Status byte 90 = 1001 0000:<br/>type 9 = Note On, channel 1"]:::dec
  ST --> D1["Data byte 1: 3C = 60<br/>middle C, 261.63 Hz"]:::pro
  D1 --> D2["Data byte 2: 64 = 100<br/>velocity: fairly loud"]:::pro
  D2 --> T["Sent in 30 bits<br/>= 0.96 ms at 31.25 kbit/s"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read the bytes top to bottom: one status byte that says what and on which channel, then two data bytes that say which note and how hard.
To draw it: three boxes in a row labelled status, data 1, data 2, with the bit pattern 1001 0000 written under the status box.

**System messages:** timing clock, start/stop for synchronising sequencers and drum machines, and **System Exclusive (SysEx)** for manufacturer-specific data such as patch dumps.

**Standard MIDI File (.mid):** stores messages with **delta times** (ticks since the previous event). Type 0 = one track, Type 1 = several parallel tracks.

## 7. Worked numbers (computed)
- **Speed of MIDI 1.0:** 31,250 bit/s, 10 bits per byte (start + 8 data + stop) → **3,125 bytes/s**. A 3-byte Note On takes 30 / 31,250 s = **0.96 ms**, so a 10-note chord is spread over about 9.6 ms.
- **Size compared with audio:** a 3-minute song with about 6,000 note events × 3 bytes = **18,000 bytes ≈ 18 KB** of MIDI data, against **31.75 MB** for the same 3 minutes as CD audio: over 1,700 times smaller.

## 8. MIDI vs digital audio

| Basis | MIDI | Digital audio (WAV, MP3) |
|---|---|---|
| What is stored | Performance instructions (notes, timing) | Sampled sound waveform |
| Size for 3 minutes | About 18 KB | 31.75 MB (CD) or 2.88 MB (MP3) |
| Sound depends on | The playback synthesizer | Only the recording; same everywhere |
| Editing | Change any note, tempo or instrument easily | Edit waveform only; cannot change one note in a chord |
| Can carry speech or vocals | No | Yes |
| Typical use | Composition, background music, games | Speech, vocals, sound effects, final music |

## 9. Advantages and limitations of MIDI
| Advantages | Limitations |
|---|---|
| Files are very small; good for web pages and games | Cannot record speech, vocals or real acoustic sound |
| Fully editable: tempo, key, instrument changed without re-recording | Sound quality depends on the playback device's synthesizer |
| One controller can drive many instruments over 16 channels | Serial 31.25 kbit/s can delay dense chords slightly |
| Synchronises instruments, lights and video in performances | Needs musical knowledge to create content |

## 10. Applications
- **Music composition and production:** composers sequence parts on a keyboard and edit them in a DAW before recording final audio.
- **Multimedia and games:** small MIDI background tracks in early games, ringtones on early mobile phones, e-learning titles.
- **Live performance:** one keyboard triggers synth modules, drum machines and lighting cues in sync.
- **Music education:** notation software plays back a score; keyboards light up the keys to teach songs.
- **Karaoke:** MIDI backing tracks with lyrics as text events.

## 11. Conclusion
Audio synthesis creates sound electronically: FM from a carrier and a modulator (sidebands at f_c ± k f_m), wavetable from looped recordings, additive from summed sines, and subtractive from filtering a rich waveform, each shaped by an ADSR envelope. MIDI is the language that tells a synthesizer what to play: 3-byte messages such as Note On 90 3C 64 on 16 channels at 31.25 kbit/s. Because it stores instructions rather than sound, a 3-minute MIDI file is about 18 KB against 31.75 MB of CD audio, but its sound depends on the synthesizer and it cannot carry speech.
