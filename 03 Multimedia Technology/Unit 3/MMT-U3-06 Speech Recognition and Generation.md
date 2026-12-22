---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 3
syllabus_topics:
  - "brief survey of speech recognition and generation"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Speech Recognition and Generation

> [!question] Asked: GU paper T-11682 (2025), Q6(b), 7 marks
> "Describe the basic principles of speech recognition and text-to-speech generation. Discuss their applications."
>
> **For 7 marks write:** sections 2, 4 (recognition pipeline with Diagram 1), 6 (TTS pipeline with Diagram 2) and 9 (applications). **For 14 marks** add types of recognisers (5), synthesis methods (7), the worked numbers (4.1), the comparison table (8) and advantages and limitations (10).

> [!info] Source
> Follows the professor's class notes section 3.8 (ASR: pre-emphasis and framing → MFCC features → acoustic model with HMMs or deep neural networks → language model; TTS: text normalization, phonetic transcription, prosody, waveform generation by formant, concatenative unit-selection or neural vocoder). The speech production basics, decoder, recogniser types, word error rate, mel formula and numbers are [outside prof's notes], from Koegel Buford, *Multimedia Systems* (speech chapter), Tay Vaughan, *Multimedia: Making it Work* (sound chapter) and Jurafsky & Martin, *Speech and Language Processing*. Numbers computed in Python.

## 1. Introduction
Speech is the most natural way people communicate, so a multimedia system that can **listen** and **talk** is easier to use: a phone answers spoken questions, a car reads out directions, a screen reader speaks a web page to a blind user. Two technologies make this possible: **speech recognition** (speech in, text out) and **speech generation** or **text-to-speech** (text in, speech out). Both rest on the digital audio basics: speech is sampled (usually at 8 or 16 kHz) and processed as numbers.

## 2. Definitions
> [!note] Definitions
> - **Speech recognition (Automatic Speech Recognition, ASR):** the process by which a computer converts a spoken audio signal into the sequence of words that was said, by extracting acoustic features and matching them against acoustic and language models.
> - **Speech generation (speech synthesis, Text-to-Speech, TTS):** the process by which a computer produces intelligible, natural-sounding spoken audio from input text (or another symbolic form), by analysing the text into sounds and prosody and generating a waveform.

```mermaid
flowchart TD
  SP["Spoken audio"]:::inp --> ASR["Speech recognition:<br/>audio → text"]:::pro
  ASR --> TXT["Text / command"]:::dec
  TXT --> TTS["Speech generation:<br/>text → audio"]:::pro
  TTS --> OUT["Synthetic speech"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Recognition and generation are inverse processes; a voice assistant runs both, one after the other.

## 3. How humans produce speech (needed to understand both)
- **Source:** air from the lungs either makes the **vocal cords** vibrate (**voiced** sounds such as vowels, with a basic pitch around 85–180 Hz for men and 165–255 Hz for women) or passes as turbulent noise (**unvoiced** sounds such as "s", "f").
- **Filter:** the throat, mouth, tongue and lips (the **vocal tract**) shape the sound; its resonances are **formants** (F1, F2, F3) that identify each vowel. *Example:* "ee" has F1 ≈ 300 Hz and F2 ≈ 2,300 Hz; "aa" has F1 ≈ 700 Hz and F2 ≈ 1,100 Hz.
- **Phoneme:** the smallest unit of sound that changes meaning. *Example:* "cat" and "bat" differ in one phoneme; English has about 44.
- **Prosody:** pitch, duration and loudness patterns across a sentence. *Example:* rising pitch at the end turns "You are coming" into a question.

![[mmt-u3-spectrogram-19thc.png|420]]
*Figure: speech spectrogram of a man saying 'nineteenth century': time runs left to right, frequency upwards, colour shows energy; dark horizontal bands in vowels are the formants, and the bright high-frequency patches are the 's'/'th' noise sounds. Credit: Aquegg, Public domain, https://commons.wikimedia.org/wiki/File:Spectrogram-19thC.png.*

## 4. Speech recognition: principles and pipeline
1. **Pre-emphasis:** boosts high frequencies (y[n] = x[n] − 0.97 x[n−1]), which are weak in speech but carry consonant information.
2. **Framing and windowing:** speech changes constantly but is almost steady over 20–30 ms, so the signal is cut into short overlapping **frames** (typically 25 ms, moved by 10 ms) and each is multiplied by a Hamming window.
3. **Feature extraction (MFCCs):** for each frame: FFT → power spectrum → **mel filter bank** (bands spaced like the ear: mel = 2595 log₁₀(1 + f/700)) → logarithm → discrete cosine transform. The first 12–13 **Mel-Frequency Cepstral Coefficients** plus their changes over time (delta and delta-delta) give a vector of about **39 numbers per frame** that describes the vocal-tract shape and ignores pitch.
4. **Acoustic model:** gives the probability of each phoneme given the features. Classic systems used **Hidden Markov Models (HMMs)**: each phoneme is a chain of 3 states, each state with a Gaussian mixture model of features. Modern systems use **deep neural networks** (DNN-HMM hybrids, or end-to-end models such as RNN-T and transformer models like Whisper).
5. **Pronunciation lexicon:** maps words to phonemes. *Example:* "speech" → /s p iː tʃ/.
6. **Language model:** gives the probability of word sequences, so likely sentences win. *Example:* an n-gram model prefers "recognize speech" over the acoustically similar "wreck a nice beach".
7. **Decoder (search):** the Viterbi or beam search finds the word sequence with the highest combined score: argmax over W of P(audio | W) × P(W), where P(audio | W) comes from the acoustic model and P(W) from the language model.

> [!example] Draw this (Diagram 1: speech recognition pipeline)

```mermaid
flowchart TD
  A["Speech signal:<br/>16 kHz samples"]:::inp --> PF["Pre-emphasis +<br/>25 ms frames, 10 ms step"]:::pro
  PF --> MF["Feature extraction:<br/>MFCC, 39 per frame"]:::pro
  MF --> AM["Acoustic model:<br/>HMM or DNN → phonemes"]:::pro
  AM --> DEC["Decoder: Viterbi search<br/>with lexicon"]:::dec
  LM["Language model:<br/>likely word sequences"]:::pro --> DEC
  DEC --> W["Recognised text"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The decoder joins two kinds of knowledge: what the sound looks like (acoustic model) and what people usually say (language model).
To draw it: a vertical chain of boxes; draw the language model as a side box with an arrow into the decoder.

### 4.1 Worked numbers (computed)
- **Frames at 16 kHz:** a 25 ms frame = 0.025 × 16,000 = **400 samples**; a 10 ms step = **160 samples**; 1 second of speech gives 1 + (16,000 − 400) / 160 = **98 frames**, i.e. 98 × 39 = 3,822 feature values instead of 16,000 samples.
- **Mel scale:** 1,000 Hz → 1,000 mel; 4,000 Hz → 2,146 mel; 8,000 Hz → 2,840 mel. The top half of the frequency range (4–8 kHz) occupies only about a quarter of the mel range, matching the ear's lower resolution at high frequencies.
- **Word error rate (WER)** = (S + D + I) / N, where S = substituted, D = deleted, I = inserted words and N = words in the reference. *Example:* 2 substitutions, 1 deletion and 1 insertion in a 20-word sentence → (2 + 1 + 1) / 20 = **20 %**.

![[mmt-u3-spectrogram-i-owe-you.png|420]]
*Figure: spectrogram of 'I owe you': the curving dark bands are formants moving as the mouth changes shape; speech recognisers turn each 10 ms slice of such a picture into MFCC features. Credit: Jonas.kluk, Public domain, https://commons.wikimedia.org/wiki/File:Spectrogram_of_I_owe_you.png.*

## 5. Types of speech recognition systems
- **Speaker-dependent vs speaker-independent:** trained on one user (older dictation software needing enrolment) vs working for anyone (phone assistants).
- **Isolated-word vs continuous speech:** words spoken with pauses ("yes", "no", "one") vs natural flowing speech (dictation).
- **Small vs large vocabulary:** 10–100 words (voice dialling, IVR menus) vs 100,000+ words (dictation, search).
- **Command-and-control vs dictation:** fixed commands with a grammar vs free text.

## 6. Speech generation (TTS): principles and pipeline
**Front end (text analysis):**
1. **Text normalization:** expands numbers, abbreviations and symbols into words. *Example:* "Dr. Rao paid Rs 250 on 3/4" → "Doctor Rao paid two hundred fifty rupees on the third of April".
2. **Phonetic transcription (grapheme-to-phoneme):** converts words into phonemes using a dictionary plus letter-to-sound rules. *Example:* "read" is /riːd/ or /rɛd/ depending on tense, decided from context.
3. **Prosody modelling:** decides pitch contour, duration of each phoneme, pauses and stress. *Example:* a full stop gives falling pitch and a pause; a question mark gives rising pitch.

**Back end (waveform generation):**
4. **Waveform synthesis:** turns phonemes plus prosody into audio samples by one of the methods in section 7.

> [!example] Draw this (Diagram 2: text-to-speech pipeline)

```mermaid
flowchart TD
  T["Input text:<br/>Dr. Rao paid Rs 250"]:::inp --> N["Text normalization:<br/>Doctor Rao paid two hundred fifty rupees"]:::pro
  N --> G["Phonetic transcription:<br/>words → phonemes"]:::pro
  G --> P["Prosody model:<br/>pitch, duration, pauses"]:::dec
  P --> W["Waveform generation:<br/>formant, concatenative, neural"]:::pro
  W --> S["Speech audio<br/>to the speaker"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The front end (yellow to orange) works on text; only the last two boxes make sound.
To draw it: five boxes in a column; write the example sentence beside the first two boxes to show the change.

![[mmt-u3-tts-system.png|420]]
*Figure: a typical TTS system: text analysis turns text into words, linguistic analysis adds phrasing, intonation and duration to give phonemes, and waveform generation produces speech. Credit: Andy0101, Public domain, https://commons.wikimedia.org/wiki/File:TTS_System.svg.*

## 7. Speech synthesis methods
- **Formant synthesis (rule-based):** a source (pulse train for voiced, noise for unvoiced) passes through filters set to formant frequencies by rules. Small, fast, any voice is possible, but sounds robotic. *Example:* DECtalk, the voice used by Stephen Hawking.
- **Concatenative synthesis:** joins pieces of recorded human speech.
  - **Diphone synthesis:** one recording of every phoneme-to-phoneme transition (about 1,500 for English), pitch and length changed by signal processing.
  - **Unit selection:** a large database (hours of speech) is searched for the best-fitting units of any length, needing little modification. Very natural when a good match exists. *Example:* railway and airport announcements.
- **Neural (statistical) synthesis:** a neural network predicts a spectrogram from the phonemes and a **neural vocoder** turns it into audio. *Example:* Tacotron 2 with WaveNet; today's assistant voices. Most natural, but needs large training data and computation.

## 8. Speech recognition vs speech generation

| Basis | Speech recognition (ASR) | Speech generation (TTS) |
|---|---|---|
| Input → output | Audio → text | Text → audio |
| Main difficulty | Variation in speakers, accents, noise, homophones | Natural prosody and smooth joins |
| Key front-end step | Framing and MFCC features | Text normalization and phonemes |
| Core model | Acoustic model (HMM/DNN) + language model | Prosody model + waveform generator |
| Quality measure | Word error rate (WER) | Intelligibility and mean opinion score (MOS, 1–5) |
| Example | Google voice typing, Siri listening | Screen readers, Siri replying |

## 9. Applications
- **Voice assistants and smart speakers:** Alexa, Siri, Google Assistant use ASR to hear and TTS to reply.
- **Accessibility:** screen readers (NVDA, TalkBack) read text aloud for the visually impaired; live captions help the hearing impaired.
- **Dictation and transcription:** doctors dictating reports, automatic subtitles on YouTube and lecture videos.
- **Telephone systems (IVR):** "say your account number" menus in banks and railway enquiry.
- **Hands-free control:** in-car navigation and voice commands while driving.
- **E-learning and multimedia:** narrated lessons and language-learning pronunciation checks.
- **Announcements:** railway stations and airports generate announcements from schedules.

## 10. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Natural, hands-free and eyes-free interface | ASR accuracy drops with noise, accents and overlapping speakers |
| Gives access to people who cannot read or type | Homophones and out-of-vocabulary names cause errors |
| Fast input: speech is about 3 times faster than typing | TTS may mispronounce names and sound flat in emotion |
| TTS can speak any new text without recording | Privacy concerns with always-listening devices; large models need servers |

## 11. Conclusion
Speech recognition turns speech into text by framing the signal, extracting MFCC features (about 39 per 10 ms frame), scoring phonemes with an HMM or neural acoustic model and searching for the most likely words with a language model; its accuracy is measured by word error rate. Text-to-speech does the reverse: it normalizes the text, converts it to phonemes, adds prosody and generates a waveform by formant, concatenative or neural synthesis. Together they power voice assistants, accessibility tools, dictation, IVR systems and spoken multimedia content.
