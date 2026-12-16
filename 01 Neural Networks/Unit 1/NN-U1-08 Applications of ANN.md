---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Application of Artificial Neural Network"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit I pp. 17–18"
layout: "understand → long answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 1 · Topic 8: Applications of ANN

> [!danger] ⭐ P1. Asked in all three papers
> **T-11680 Q2 [14]:** evolution + applications of ANN. **T-11771 (2025) Q3(b) [7]:** applications in different engineering and real-world domains, at least five. **Pre-University Q3(a) [7]:** evolution + major industrial, medical and control applications.
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U1 - Quick Revision]]

**Pairs with:** [[NN-U1-07 Evolution of Neural Networks]] (other half of T-11680 Q2). **Why ANNs fit these jobs:** [[NN-U1-01 Need of ANN]].

---

## Part 1 · Understand it first

### Every application is the same pipeline
Real-world data → encode it as numbers → a trained network → an output (a class, a value, a control action) → a decision. Only two things change between applications: **what goes in** and **what the output means**.

```mermaid
flowchart LR
    A["Collect labelled data"] --> B["Pre-process: clean, scale, encode"]
    B --> C["Train the ANN (adjust weights)"]
    C --> D["Test on unseen data"]
    D --> E["Deploy on new inputs"]
    E -. "retrain when the data changes" .-> C
```

### When is an ANN the right tool?
When **data is plentiful but the rule is hard to write down**. Nobody can write an exact rule for every handwritten "7" or every fraudulent transaction, but thousands of labelled examples exist. When an exact rule *does* exist (payroll, tax), an ANN is the wrong tool.

### Read the professor's list by what the network does
The 20 areas look random (they are alphabetical) until you group them by the type of output: **control** (an action), **recognition / classification** (a label), **prediction** (a number), **pattern finding** in data, and one **creative** use.

![[u1-08-applications.svg|820]]

### The professor's own explanation of OCR, as a picture
Put a grid over the writing; each square becomes one input (1 = ink, 0 = blank); the trained network outputs the character. Photos and fingerprints use the same idea with a finer grid.

![[u1-08-ocr-grid.svg|620]]

> [!tip] In terms you already know
> In exam language: classification = "input → class", prediction = "input → value", control = "sensor readings → action". For each application, write the **input → output** pair and **one reason an ANN fits**. That is what examiners look for.

---

## Part 2 · The long answer (second half of T-11680 Q2; T-11771 Q3(b) expanded)

> [!question] T-11771 Q3(b) · 7 marks (also T-11680 Q2 second half; PU Q3(a) second half)
> Discuss the applications of ANN models in different engineering and real-world domains, explaining at least five applications.

*Page plan (about 3½ pages, 3 diagrams):* p1 §1–3 · p2 §4 · p3 §5–6 · p3½ §7–9.

### 1. Introduction
Artificial neural networks learn from examples, generalise to new inputs, tolerate noise and respond quickly. These properties make them useful wherever data is plentiful but exact rules are hard to write: in engineering, medicine, business, science and everyday life.

### 2. Definition
> [!note] Definition
> An **application of an ANN** is the use of a trained network to map real-world inputs (signals, images, records) to useful outputs (a class, a value, a decision or a control action) in a particular field, wherever a task needs pattern recognition, classification, prediction or control from complex, noisy, non-linear data.

### 3. Applications by domain ✏️ Diagram 1
Draw the tree from Part 1: APPLICATIONS OF ANN → control · recognition · medical · business and finance · prediction · data and knowledge · creative, with two or three examples under each.

The professor's 20 areas, with the input → output for each:

| # | Area | Input → Output |
|---|---|---|
| 1 | Air traffic control | Location, altitude, direction, speed of each radar blip → controller's instruction |
| 2 | Animal behaviour | Predator/prey relationships, population cycles → analysis |
| 3 | Appraisal and valuation | Property, buildings, automobiles, machinery → estimated value |
| 4 | Betting | Horse races, stock markets, sporting events → prediction |
| 5 | Criminal sentencing | Large sample of crime details → predicted sentence |
| 6 | Complex physical and chemical processes | Many process variables (formulas unknown) → modelled heuristically |
| 7 | Data mining, cleaning, validation | Records → those that suspiciously diverge from their peers |
| 8 | Direct-mail advertising | Customer database → which customers to target |
| 9 | Echo patterns | Sonar, radar, seismic, magnetic echoes → predicted target |
| 10 | Econometric modelling | Economic data → more realistic model than classical statistics |
| 11 | Employee hiring | Applicant data → predicted job performance |
| 12 | Expert consultants | Experts' intuitive expertise packaged in a net → automated service |
| 13 | Fraud detection | Past credit-card, insurance or tax fraud → fraud alert |
| 14 | Handwriting and typewriting (OCR) | Grid over the writing, each square one input → character |
| 15 | Lake water levels | Precipitation, river and dam flows → predicted level |
| 16 | Machinery control | Actions of experienced operators captured → automated control |
| 17 | Medical diagnosis | Symptoms and test results → diagnosis ("an ideal application") |
| 18 | Medical research | Research data → analysis alongside classical statistics |
| 19 | Music composition | Pitch and tempo patterns learned → the network writes music |
| 20 | Photos and fingerprints | Fine grid over the image, each square one input → identity |

### 4. Major applications explained (input → output → why an ANN fits)
1. **Air traffic control (engineering / control):** each radar blip's location, altitude, direction and speed → the controller's instruction. Fast, parallel, real-time answers for many blips.
2. **Machinery and process control (industrial):** the actions of experienced operators are captured, and the network then controls the machine; complex chemical processes with unknown formulas are modelled from data.
3. **Handwriting recognition, OCR (pattern recognition):** a grid over the writing gives the inputs; the output is the character. No exact rule covers every handwriting style; a finer grid recognises photos and fingerprints.
4. **Medical diagnosis (medical):** symptoms and test results → diagnosis; the professor calls it an ideal application. Networks also support classical statistics in medical research.
5. **Fraud detection (finance):** trained on past credit-card, insurance or tax fraud, the network flags new suspicious cases; it learns combinations (large amount + new city + 3 a.m.) that no single rule catches, and is retrained as fraud changes.
6. **Echo pattern analysis (defence / geology):** sonar, radar, seismic and magnetic echoes → the target that caused them.
7. **Prediction and forecasting (science / economics):** lake water levels from rainfall and river/dam flows; econometric models more realistic than classical statistics.
8. **Business decisions:** direct-mail targeting, appraisal of property and machinery, employee hiring, data mining and cleaning.

### 5. OCR worked out ✏️ Diagram 2
Draw the OCR figure (Part 1): a 3 × 4 grid with a "7", the 12 inputs 1 1 1 / 0 0 1 / 0 1 0 / 0 1 0, a box "trained ANN", output "7". The network is trained on many examples of each character, so it recognises styles it has never seen.

### 6. IoT and modern applications (asked in the GU solutions; useful for the IoT branch)

| IoT application | Input data | Network output | Why an ANN |
|---|---|---|---|
| Sensor anomaly detection | Temperature, vibration, current over time | Normal / abnormal | Learns "normal" and flags deviations |
| Predictive maintenance | Vibration, temperature, run hours | Service needed | Non-linear wear patterns |
| Intrusion detection | Traffic features from devices | Attack / normal | New attacks, noisy traffic |
| Smart energy | Past load, weather, time | Next-hour demand | Seasonal, non-linear load |

### 7. Why ANNs suit these applications ✏️ Diagram 3 (the pipeline)
- **Learn from past examples** (fraud, diagnosis, hiring) instead of needing rules.
- **Generalise** to new cases (a new handwriting, a new patient).
- **Handle noisy, incomplete data** (radar echoes, smudged writing).
- **Real-time answers** through parallel processing (air traffic, machinery).
- **Model non-linear relations** that classical statistics misses (econometrics, chemical processes).

Draw the pipeline from Part 1: collect → pre-process → train → test → deploy, with a "retrain" arrow.

### 8. Advantages and limitations in applications

| Advantages | Limitations |
|---|---|
| No explicit rules needed | Needs a lot of labelled data |
| Generalises to new cases | Black box: hard to explain (medicine, loans) |
| Handles noise and non-linearity | Slow, compute-heavy training |
| Fast once trained | Architecture chosen by trial and error |

**When not to use an ANN:** when exact rules exist (payroll, tax), when data is very scarce, or when every decision must be explained.

### 9. Conclusion
ANNs are applied in control (air traffic, machinery, processes), recognition (OCR, photos and fingerprints, echo patterns), medicine (diagnosis, research), finance and business (fraud, marketing, valuation, hiring), prediction (water levels, economics) and IoT (anomaly detection, predictive maintenance). In every case the network learns the input → output mapping from data instead of following written rules, which is why the list keeps growing.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q3(b): at least five applications in different domains
§1, §2, §3 tree diagram, §4 (all eight, three lines each), §5 OCR figure, §7 bullets, §9. Optional: the domain table instead of the 20-row table.

### Second half of T-11680 Q2 [14] / PU Q3(a)
T-11680: this Part 2 in full after the evolution half. PU Q3(a) ("industrial, medical and control"): §4 items 1, 2, 4, 5 and machinery control, plus §7 and §9.

### 2 marks · Likely: List any four applications of ANN
(1) **Air traffic control:** radar-blip location, altitude, direction, speed → controller's instruction. (2) **Handwriting recognition (OCR):** grid squares over the writing → character. (3) **Medical diagnosis:** symptoms and test results → disease. (4) **Fraud detection:** past credit-card, insurance and tax cases → fraud alert. Others from the professor's list: machinery control, echo patterns, lake water levels, econometrics, photos and fingerprints, music composition. In each, the network learns the mapping from examples instead of following written rules. *Draw: data → trained ANN → decision.*

### 2 marks · Likely: How is an ANN used for handwriting recognition (OCR)?
A **grid is imposed over the writing**; each square becomes **one input** (1 if it contains ink, 0 if blank). A network trained on many examples of each character outputs the character the pattern represents. It works because the network learns from examples and generalises to unseen writing styles; no exact rule exists for every "7". A finer grid recognises photos and fingerprints. *Draw the OCR grid figure.*

> [!tip] Remember
> - 20 areas A→Z: air traffic · animal behaviour · appraisal · betting · criminal sentencing · complex processes · data mining · direct mail · echo patterns · econometrics.
> - … employee hiring · expert consultants · fraud · handwriting (OCR) · lake levels · machinery control · medical diagnosis · medical research · music · photos/fingerprints.
> - Always write input → output + one reason an ANN fits.
> - Group by task: control · recognition · medical · business · prediction · data · creative.
> - Draw: domain tree + OCR grid + pipeline.

---
Previous: [[NN-U1-07 Evolution of Neural Networks]] · Next: [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]] · [[NN-U1 - Quick Revision]]
