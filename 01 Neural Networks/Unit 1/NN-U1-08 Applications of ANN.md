---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Application of Artificial Neural Network"
priority: "P1 — very high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit I · Topic 8: Applications of Artificial Neural Networks (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 2, Haykin ch. 1, Zurada ch. 1, Fausett ch. 1* · [[NN-U1 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q2 … Also explain application of ANN [14]
> - PU Q3(a) … industrial, medical and control applications [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A is the idea in 2 minutes. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3–3½ pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**.

---

## Part A — Understand it
**Builds on:** [[NN-U1-01 Need of ANN]] · [[NN-U1-07 Evolution of Neural Networks]]

**The problem.** "ANNs are used everywhere" is not an exam answer. You need a way to explain **why** a neural network suits a particular application, and to recognise when it does not.

**The core idea.** Every application is one of a few basic **tasks**: **recognition**, **classification**, **prediction**, **optimisation**, **control**, plus **association** (recalling a whole pattern from part of it). An ANN fits whenever the task has plenty of example data, a relationship that is **non-linear** and **noisy**, and no rule that anyone can write down.

**How to explain any application.** Describe it as **input → output → why an ANN fits → example**. For handwriting: the input is the image pixels, the output is the character, and an ANN fits because every person writes differently — too much variation for hand-written rules — while the network learns from examples and generalises to new writers. The same pattern covers speech, medical scans, fraud detection, robot control, echo cancelling (Adaline), route optimisation (Hopfield), language and **IoT** (sensor anomaly detection, predictive maintenance). Every one of them is built the same way: collect labelled data, prepare it, train, test on data the network has never seen, deploy, and retrain when the data changes.

**Why ANNs succeed here.** The properties from Topic 1 do the work: learning from examples, generalisation, tolerance of noise, non-linear mapping and fast parallel operation once trained. Fraud is a good example — what gives fraud away is a **combination** (a large amount, plus a new city, plus 3 a.m.) that no single rule catches.

**Where it breaks.** ANNs need a lot of data, are hard to explain (a "black box"), and give approximate answers. They are the wrong tool when exact rules exist (tax, payroll), when data is scarce, or when every decision must be justified, as in some legal and medical settings.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Real questions on this topic:** GU Q2 "Explain in detail Evolution of neural network. Also explain application of Artificial Neural Network." [14] · PU Q3(a) "Trace the historical evolution of Artificial Neural Networks from early cybernetic models to modern deep networks. Explain the major industrial, medical, and control applications of ANNs." [7].
> **(b) How it can be asked as a 14-marker, and (c) what to write in which order:**
> 1. **The GU Q2 form: evolution + applications (asked twice, most likely again).** First half (about 4 pages) from [[NN-U1-07 Evolution of Neural Networks]] Part B (phases diagram, phases, XOR, timeline). Second half (about 3-4 pages) from here: Definition → Diagram 1 (task types) → applications 1-10 in 2 lines each → industrial/medical/control table → IoT table → Diagram 5 (pipeline) → advantages/limitations → conclusion.
> 2. **"Discuss the applications of ANN in various fields" / "Explain any five applications of ANN in detail."** Write this whole Part B in order; for "any five", give five applications the full input → output → why ANN → example treatment, each with its diagram where one exists (medical: Diagram 2, control: Diagram 3, fraud: Diagram 6, IoT: Diagram 4).
> 3. **"Explain the industrial, medical and control applications of ANN"** (PU form at 14 marks). Introduction → Definition → Diagram 1 → industrial/medical/control table → medical system (Diagram 2) → control loop (Diagram 3) → IoT predictive maintenance (Diagram 4) → why ANNs fit → limitations → when not to use → conclusion.
> 4. **"Explain applications of ANN with IoT" (likely in this course).** Introduction → Definition → IoT table → Diagram 4 (edge-cloud) → Diagram 5 (pipeline) → fraud/anomaly worked example (Diagram 6) → advantages/limitations → comparison table.


**Likely questions [predicted]:** "Discuss the applications of artificial neural networks in various fields." · "Explain any five applications of ANN in detail." · Paired with evolution (Topic 7): "Trace the evolution of NNs and discuss applications." · **Asked:** "Trace the historical evolution of Artificial Neural Networks from early cybernetic models to modern deep networks. Explain the major industrial, medical, and control applications of ANNs." [Pre-University 21-11-2026, Q3(a), 7 marks] (applications half)

**Page plan**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (task types tree) |
| 2 | Applications 1–3 (pattern recognition, speech, medicine) · Diagram 2 (medical diagnosis system) |
| 3 | Applications 4–6 (finance, control, signal processing) · Diagram 3 (control loop) |
| 4 | Applications 7–10 (image, optimisation, language, association) · industrial/medical/control table |
| 5 | IoT applications table · Diagram 4 (IoT edge-cloud) · Diagram 5 (general application pipeline) |
| 6 | Worked example (fraud detection): table, Diagram 6 (network), step-by-step trace |
| 7 | Why ANNs fit · Advantages/limitations · When not to use |
| 7½–8 | Comparison table · Conclusion |

### 1. Introduction
- ANNs learn input–output relationships from examples, generalise to new inputs, tolerate noise and work in parallel (Topic 1).
- These properties make them useful in almost every field where data is plentiful but rules are hard to write.
- From early uses (Adaline echo cancellers in telephone lines, 1960s; handwritten ZIP-code readers, 1990s) they have spread to medicine, finance, industry, IoT and language.
- Every application is one of a few basic tasks — recognising, classifying, predicting, optimising or controlling.

### 2. Definition (draw a box around it)
> [!note] Definition
> **Applications of ANN** are the real-world uses of neural networks: ANNs are applied wherever a task needs **pattern recognition, prediction, classification, optimisation or control** from complex, noisy, non-linear data that resists explicit rules.

### 3. Diagram 1 — Applications by task type
> [!example] ✏️ Draw this (Diagram 1: applications by task type)
~~~
                         APPLICATIONS OF ANN
                                 │
    ┌──────────────┬─────────────┼─────────────┬──────────────┬──────────────┐
    ▼              ▼             ▼             ▼              ▼              ▼
 RECOGNITION  CLASSIFICATION  PREDICTION  OPTIMISATION     CONTROL      ASSOCIATION
 handwriting  spam / not spam  load demand  travelling     robot arm    recall a full
 face, voice  disease / not    stock price  salesman       self-driving pattern from a
 fingerprint  fraud / genuine  weather      scheduling     process ctrl noisy one
~~~

### 4. Applications in detail (write each: field → input → output → why ANN fits)
1. **Pattern recognition (handwriting, faces, fingerprints).**
   Input: image pixels. Output: which character / person. Why ANN: every person writes or looks differently; too much variation for rules; ANNs learn from examples and generalise. *Example:* reading PIN codes on postal envelopes, cheque amounts, face unlock on phones.
2. **Speech recognition.**
   Input: sound signal (features over time). Output: words or speaker identity. Why ANN: speech is noisy, varies with accent and speed; networks learn these variations. *Example:* voice assistants, voice typing, speaker verification in banking.
3. **Medical diagnosis.**
   Input: scans (X-ray, MRI), ECG/EEG signals, test results. Output: disease present / absent, risk score. Why ANN: subtle patterns learned from thousands of past cases. *Example:* detecting diabetic retinopathy from eye images; classifying abnormal heartbeats from ECG.

> [!example] ✏️ Draw this (Diagram 2: an ANN-based medical diagnosis system)
~~~
   PATIENT DATA            FEATURES               TRAINED ANN            OUTPUT
   ┌──────────────┐       ┌──────────────┐       ┌──────────────┐       ┌──────────────┐
   │ ECG signal,  │──────►│ heart rate,  │──────►│ input layer  │──────►│ normal /     │
   │ X-ray image, │       │ wave shapes, │       │ hidden layers│       │ abnormal +   │
   │ blood tests  │       │ pixel values │       │ output layer │       │ confidence   │
   └──────────────┘       └──────────────┘       └──────────────┘       └──────┬───────┘
                                                                               ▼
                                                              doctor reviews (second opinion)
~~~
Label the data source, feature extraction, the network's three layers and the doctor's final check.
4. **Finance.**
   Input: transaction details, customer history, market data. Output: fraud probability, credit score, price forecast. Why ANN: non-linear, noisy, constantly changing patterns; retrain as patterns shift. *Example:* card-fraud alerts, loan approval scoring.
5. **Control and robotics.**
   Input: sensor readings (position, speed, camera). Output: control action (motor command, steering angle). Why ANN: learns the control mapping without an exact mathematical model of the system. *Example:* robot arm grasping, self-driving car lane keeping, chemical process control.
   **How it works in the loop:** a sensor measures the actual output (say, the arm's angle); it is compared with the desired value; the ANN controller turns this error and the current state into a motor command; the arm moves and the sensor measures again. The network is trained first on recorded (state → correct action) pairs, or learns online by reducing the error each cycle. It is used when the plant's equations are unknown or change with load, wear or temperature.

> [!example] ✏️ Draw this (Diagram 3: neural network in a control loop)
~~~
   desired value ──►(+)──► ┌───────────────┐  control   ┌──────────────┐
   (e.g. arm angle)  ▲ −   │ ANN CONTROLLER│──action───►│    PLANT     │──► actual
                     │     │ (learned      │  (motor    │ (robot arm,  │    output
                     │     │  mapping)     │   command) │  vehicle)    │
                     │     └───────────────┘            └──────┬───────┘
                     │                                         │
                     └────────────── SENSOR feedback ◄─────────┘
~~~
Label the desired value, the error (+/−), the ANN controller, the plant and the sensor feedback path.
6. **Signal processing.**
   Input: noisy signal. Output: cleaned signal. Why ANN: adapts online as noise changes. *Example:* **Adaline** adaptive filters cancel echo on telephone lines and noise in headphones (Widrow, 1960s).
7. **Image processing.**
   Input: raw image. Output: compressed, denoised or enhanced image. Why ANN: learns compact representations. *Example:* image compression, removing noise from medical images.
8. **Optimisation.**
   Input: a problem with many possible solutions. Output: a good solution. Why ANN: a recurrent network settles into a low-energy state that represents a good answer. *Example:* travelling-salesman problem with a Hopfield network, job scheduling.
9. **Language.**
   Input: text. Output: translation, answer, summary, sentiment. Why ANN: language is ambiguous and context-dependent. *Example:* machine translation, chatbots, spam filters.
10. **Association / memory.**
    Input: a noisy or partial pattern. Output: the complete stored pattern. *Example:* recognising a partly hidden character (auto-associative nets, BAM — Unit IV).

**Industrial, medical and control applications (the three fields examiners name most)**

| Field | Applications | Input → output | Why an ANN |
|---|---|---|---|
| **Industrial** | Visual quality inspection, predictive maintenance, process modelling, power-load forecasting | Product image → good/defective; vibration → failure soon | Defect and wear patterns are learned from examples, not hand-set limits |
| **Medical** | Diagnosis from X-ray/MRI/CT, ECG/EEG classification, cancer-cell detection, patient-risk prediction | Scan or signal → disease present/absent, risk score | Learns subtle patterns from thousands of labelled cases; tolerates noisy signals |
| **Control** | Robot-arm control, autonomous vehicles (ALVINN, 1989), autopilots, inverted-pendulum balancing | Sensor readings → motor command / steering angle | Learns the plant's behaviour without its exact equations; adapts as conditions change |

### 5. IoT applications (always include)

| IoT application | Input data | Network output | Why ANN |
|---|---|---|---|
| **Sensor anomaly detection** | Temperature, vibration, current readings over time | Normal / abnormal | Learns "normal" behaviour, flags deviations without hand-set limits |
| **Predictive maintenance** | Machine vibration, temperature, run hours | Time to failure / service needed | Non-linear wear patterns |
| **Network intrusion detection** | Packet and traffic features from IoT devices | Attack / normal | New attack patterns; noisy traffic |
| **Smart energy** | Past load, weather, time of day | Next-hour demand | Non-linear, seasonal load forecasting |
| **Smart agriculture** | Soil moisture, weather, crop images | Irrigation decision, disease alert | Many interacting factors |
| **Edge vision** | Camera frames on a small device | Person / vehicle detected | Runs a trained network locally in real time |

**How an IoT application is split between device and cloud.** Training needs large data and much computation, so it runs in the cloud on data collected from many devices. The trained weights are then copied to a small **edge** device (a microcontroller or gateway beside the machine), which only runs the forward pass: multiply, add, activate. This gives a decision in milliseconds without sending every reading over the network, and the cloud retrains the model when the machines or their environment change.

> [!example] ✏️ Draw this (Diagram 4: IoT predictive maintenance, edge and cloud)
~~~
   MACHINE              EDGE DEVICE                    CLOUD
   ┌──────────┐ sensor ┌───────────────────┐ summaries ┌────────────────────┐
   │ motor /  │──data─►│ trained small ANN │──────────►│ store data from    │
   │ pump     │        │ forward pass only │           │ many machines      │
   └──────────┘        │ → normal / alert  │           │ retrain the ANN    │
        ▲              └─────────┬─────────┘           └─────────┬──────────┘
        │                        │ alert                         │
        └──── maintenance ◄──────┘          ◄── new weights ─────┘
~~~
Label the sensor data, the edge forward pass, the cloud retraining and the new-weights arrow back to the edge.

### 6. Diagram 5 — How an ANN application is built (general pipeline)
> [!example] ✏️ Draw this (Diagram 5: how an ANN application is built)
~~~
  ┌────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌────────────┐
  │ COLLECT    │──►│ PRE-PROCESS  │──►│ TRAIN ANN    │──►│ TEST /       │──►│ DEPLOY     │
  │ data with  │   │ clean, scale │   │ adjust       │   │ VALIDATE on  │   │ use on new │
  │ labels     │   │ features     │   │ weights      │   │ unseen data  │   │ inputs     │
  └────────────┘   └──────────────┘   └──────────────┘   └──────────────┘   └─────┬──────┘
                                              ▲                                   │
                                              └──────── retrain when data changes ┘
~~~
Explain under it (2 lines): every application follows this pipeline; the network learns from labelled data, is checked on data it never saw, and is retrained when the world changes.

**Each stage in words (what → why).**
1. **Collect labelled data:** gather many real examples with the correct answer (scans marked by doctors, transactions marked fraud/genuine). The network can only learn what the data shows, so the data must cover the cases it will meet.
2. **Pre-process:** remove faulty readings, fill gaps and scale every feature to a similar range (for example 0 to 1), so that large-valued inputs such as rupee amounts do not drown small ones.
3. **Train:** choose the architecture (inputs = features, outputs = classes or values) and adjust the weights with a learning rule until the training error is small.
4. **Test on unseen data:** keep part of the data out of training and measure accuracy on it. This checks **generalisation**, not memorisation.
5. **Deploy and monitor:** use the frozen weights on live inputs, watch accuracy, and retrain when the data drifts (new fraud tactics, a new machine, a new season).

### 7. Worked example — credit-card fraud detection

| Stage | Detail |
|---|---|
| Inputs | Amount, location, time of day, merchant type, distance from last transaction |
| Training data | Past transactions labelled fraud / genuine |
| Network | Multilayer feedforward, sigmoid output |
| Output | Fraud probability between 0 and 1 (alert above a chosen level) |
| Why ANN | Learns **combinations** (e.g., large amount + new city + 3 a.m.) that no single rule catches |
| Maintenance | Retrained on recent data as fraudsters change tactics |

> [!example] ✏️ Draw this (Diagram 6: the fraud-detection network)
~~~
   INPUTS (scaled)          HIDDEN LAYER          OUTPUT
   amount ──────────┐
   location ────────┤      ┌── ( Z₁ ) ──┐
   time of day ─────┼─────►├── ( Z₂ ) ──┼──► ( Y ) sigmoid ──► P(fraud) ∈ (0, 1)
   merchant type ───┤      └── ( Zₘ ) ──┘                          │
   distance ────────┘                                    P ≥ alert level? ──► block / ask OTP
                                                                   │ no
                                                                   ▼
                                                              approve
~~~
Label the five inputs, the hidden layer (learns combinations), the sigmoid output and the alert decision.

**Trace of one transaction (step by step).**
1. A card is used: ₹48,000 at a jewellery shop in a new city at 3 a.m., 900 km from the last purchase an hour earlier.
2. **Pre-process:** each feature is scaled to a similar range so that no single input dominates the weighted sums.
3. **Forward pass:** each hidden neuron computes its weighted sum and activation. One hidden neuron may have learned "large amount AND far from home", another "unusual hour AND new merchant type"; both become active.
4. **Output:** the sigmoid output neuron combines them into a high fraud probability.
5. **Decision:** the probability is above the bank's alert level, so the payment is held and the customer gets an OTP or a call.
6. **Feedback:** the customer's answer (genuine or fraud) becomes a new labelled example for the next retraining.
No single rule ("block if amount > X") would catch this without also blocking many genuine large purchases; the network catches the **combination**.

### 8. Why ANNs fit these applications (characteristics used)
1. **Learning from examples** — no rules needed.
2. **Generalisation** — handles new handwriting, new voices, new transactions.
3. **Non-linear mapping** — real relationships are rarely straight lines.
4. **Noise tolerance** — smudged images, noisy sensors.
5. **Adaptivity** — retrain as conditions change.
6. **Parallelism and speed once trained** — real-time decisions (fraud check in milliseconds).

### 9. Advantages and limitations in applications

| Advantages | Limitations |
|---|---|
| No explicit rules needed | Needs lots of (labelled) data |
| Generalises to new cases | Black box — hard to explain a decision (a problem in medicine, loans) |
| Fault tolerant | Slow, compute-heavy training |
| Handles noise and non-linearity | Local minima; no guarantee of the best solution |
| Fast once trained | Architecture chosen by trial and error |

### 10. When not to use an ANN
- **Exact rules exist:** payroll, tax calculation, sorting — a normal program is simpler and exact.
- **Very little data:** the network cannot learn reliably.
- **Every decision must be explained:** legal or regulatory settings may require transparent rules.
- **Errors are unacceptable and inputs fully known:** use a verified algorithm.

### 11. Comparison: application areas

| Field | Task type | Typical network | Example |
|---|---|---|---|
| Pattern recognition | Recognition | Multilayer feedforward / CNN | Handwritten digits |
| Speech | Recognition | Recurrent / deep nets | Voice assistant |
| Medicine | Classification | Multilayer feedforward | ECG abnormality |
| Finance | Classification / prediction | Multilayer feedforward | Fraud, credit score |
| Control | Control | Feedforward / recurrent | Robot arm |
| Signal processing | Filtering | Adaline | Echo cancelling |
| Optimisation | Optimisation | Hopfield (recurrent) | TSP |
| IoT | Anomaly detection / prediction | Feedforward, autoencoder | Predictive maintenance |
| Memory | Association | Auto-associative, BAM | Noisy pattern recall |

### 12. Conclusion
- ANNs are applied wherever data is plentiful but rules are hard to write: recognition, classification, prediction, optimisation, control and association.
- Major fields include pattern and speech recognition, medicine, finance, control, signal processing, language and IoT.
- They succeed because they learn, generalise, tolerate noise and handle non-linearity.
- Every application follows the same pipeline: collect labelled data, pre-process, train, test on unseen data, deploy and retrain when the data changes.
- They are not a replacement for exact algorithms; they are the right tool for pattern-based problems.

---

## Part C — The 7-mark answer (about 3.5-4 pages)

**Likely 7-mark question:** "Discuss the applications of artificial neural networks in industrial, medical, control and other fields." [predicted] · This is also the second half of [Pre-University 21-11-2026, Q3(a)] ("…Explain the major industrial, medical, and control applications of ANNs"); for its history half, see [[NN-U1-07 Evolution of Neural Networks]] Part C.

*Page plan: Page 1: introduction, definition, Diagram 1 (task types) · Page 2: applications in detail (input → output → why ANN) · Page 3: IoT table, Diagram 2 (application pipeline), Diagram 3 (control loop), fraud-detection example · Page 3½–4: advantages and limitations, when not to use, conclusion.*

### 1. Introduction
ANNs learn input–output relationships from examples, generalise to new inputs, tolerate noise and work in parallel. These properties make them useful wherever data is plentiful but rules are hard to write. From early uses (Adaline echo cancellers on telephone lines in the 1960s, ZIP-code readers in the 1990s) they have spread to industry, medicine, control, finance, IoT and language.

### 2. Definition
> [!note] Definition
> **Applications of ANN** are the real-world uses of neural networks wherever a task needs **pattern recognition, classification, prediction, optimisation, control or association** from complex, noisy, non-linear data that resists explicit rules.

### 3. Diagram 1: applications by task type
> [!example] ✏️ Draw this
~~~
                         APPLICATIONS OF ANN
    ┌────────────┬────────────┬──────┴─────┬────────────┬────────────┐
    ▼            ▼            ▼            ▼            ▼            ▼
 RECOGNITION CLASSIFICATION PREDICTION OPTIMISATION  CONTROL    ASSOCIATION
 handwriting  disease/not   load demand  travelling   robot arm  full pattern
 face, voice  fraud/genuine weather      salesman     self-drive from a noisy one
~~~

### 4. Applications in detail (field → input → output → why ANN)
1. **Industrial.** Input: camera images of products, vibration and temperature readings. Output: "good / defective", "failure likely soon", next-hour power demand. Why: defect and wear patterns are learned from examples instead of hand-set limits. *Example:* visual inspection on a bottling line; predictive maintenance of motors.
2. **Medical.** Input: X-ray/MRI/CT scans, ECG/EEG signals, test results. Output: disease present / absent, risk score. Why: subtle patterns are learned from thousands of labelled cases and noisy signals are tolerated. *Example:* diabetic retinopathy from eye images; abnormal heartbeats from ECG.
3. **Control and robotics.** Input: sensor readings (position, speed, camera). Output: motor command or steering angle. Why: the network learns the control mapping without exact equations of the system and adapts when conditions change. *Example:* robot-arm grasping; ALVINN (1989) steered a van from camera images; chemical process control. In the loop, a sensor measures the actual output, it is compared with the desired value, and the ANN controller turns the error into the next command (Diagram 3).
4. **Pattern and speech recognition.** Input: pixels or sound features. Output: character, person or word. Why: too much variation for rules. *Example:* reading cheque amounts, face unlock, voice typing.
5. **Finance.** Input: transaction and customer data. Output: fraud probability, credit score. Why: non-linear, changing patterns; retrain as they shift.
6. **Signal processing.** Input: noisy signal. Output: cleaned signal. *Example:* Adaline adaptive filters cancel echo on phone lines.
7. **Optimisation and association.** A Hopfield network settles into a low-energy state that encodes a good tour (travelling salesman); associative memories recall a full pattern from a noisy one (Unit IV).

### 5. IoT applications

| IoT application | Input data | Output | Why ANN |
|---|---|---|---|
| Sensor anomaly detection | Temperature, vibration, current over time | Normal / abnormal | Learns "normal" behaviour |
| Predictive maintenance | Vibration, temperature, run hours | Time to failure | Non-linear wear patterns |
| Network intrusion detection | Traffic features from devices | Attack / normal | New, noisy attack patterns |
| Smart energy | Past load, weather, time of day | Next-hour demand | Seasonal, non-linear load |

### 6. Diagram 2: how an ANN application is built
> [!example] ✏️ Draw this
~~~
 COLLECT ──► PRE-PROCESS ──► TRAIN ANN ──► TEST on unseen ──► DEPLOY on
 labelled    clean, scale    adjust        data               new inputs
 data        features        weights                              │
                  ▲                                               │
                  └──────────── retrain when the data changes ────┘
~~~

> [!example] ✏️ Draw this (Diagram 3: neural network in a control loop)
~~~
   desired value ──►(+)──► ┌───────────────┐  control   ┌──────────────┐
   (e.g. arm angle)  ▲ −   │ ANN CONTROLLER│──action───►│    PLANT     │──► actual
                     │     │ (learned      │  (motor    │ (robot arm,  │    output
                     │     │  mapping)     │   command) │  vehicle)    │
                     │     └───────────────┘            └──────┬───────┘
                     │                                         │
                     └────────────── SENSOR feedback ◄─────────┘
~~~
Label the desired value, the error (+/−), the ANN controller, the plant and the sensor feedback path.

**Worked example: credit-card fraud detection.** Inputs: amount, location, time of day, merchant type, distance from the last transaction. Training data: past transactions labelled fraud / genuine. Network: multilayer feedforward with a sigmoid output giving a fraud probability between 0 and 1; an alert is raised above a chosen level. Why ANN: it learns combinations (large amount + new city + 3 a.m.) that no single rule catches, and it is retrained as fraudsters change tactics.

### 7. Advantages and limitations in applications

| Advantages | Limitations |
|---|---|
| No explicit rules needed | Needs lots of labelled data |
| Generalises to new cases | Black box: hard to explain (medicine, loans) |
| Handles noise and non-linearity | Slow, compute-heavy training |
| Fast once trained (real-time control) | Errors costly in safety-critical uses |
| Can be retrained as conditions change | Architecture chosen by trial and error |

### 8. When not to use an ANN
When exact rules exist (payroll, tax), when there is very little data, when every decision must be explained by law, or when errors are unacceptable and a verified algorithm exists. In these cases a conventional program is cheaper, exact and easy to check, so the ANN adds risk without adding value.

### 9. Conclusion
ANNs are applied wherever data is plentiful but rules are hard to write: industry (inspection, maintenance), medicine (diagnosis), control (robots, vehicles), finance, signal processing and IoT. They succeed because they learn, generalise, tolerate noise and model non-linear relations, but they complement rather than replace exact algorithms.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) List any four applications of ANN.
**Definition.** An application of an ANN is a real-world task in which a trained network maps input data to a useful output by recognising patterns it learned from examples. ANNs are used wherever data is plentiful but explicit rules are hard to write.

**Explanation.** Almost every application is one of a few basic tasks: recognising, classifying, predicting, optimising, controlling or recalling patterns. The network is trained on labelled examples, tested on unseen data and then used on new inputs. Four common applications are listed below with input, output and the reason an ANN fits.

| Application | Input → output | Why an ANN |
|---|---|---|
| **Pattern recognition** | Image pixels → character or person | Too much variation for rules |
| **Medical diagnosis** | Scan or ECG → disease / normal | Subtle patterns from many past cases |
| **Fraud detection** | Transaction → fraud probability | Non-linear, changing patterns |
| **Robot / vehicle control** | Sensor readings → motor command | No exact model of the system needed |

**Key points.**
- Other applications: speech recognition, load forecasting, adaptive echo cancelling (Adaline), machine translation.
- In IoT: sensor anomaly detection and predictive maintenance.
- All rely on learning, generalisation and noise tolerance.

**Example.** Postal services use ANNs to read handwritten PIN codes on envelopes, written by people the network has never seen.

**Conclusion.** ANNs are used in recognition, medicine, finance and control, and many more fields.

### (b) How is ANN used in pattern recognition?
**Definition.** **Pattern recognition** is the task of assigning an input (an image, sound or signal) to one of several classes, such as "which digit is this?" or "whose face is this?". An ANN does this by learning the class boundaries from labelled examples.

**Explanation.** The input pattern is converted to numbers (for example, a 28 × 28 image gives 784 pixel values) and fed to the input layer. Hidden layers learn features such as strokes, edges and curves; the output layer has one neuron per class, and the neuron with the largest output gives the answer. During training, the weights are adjusted (by backpropagation) until the network classifies the training examples correctly; it then generalises to new handwriting.

~~~
  image pixels ──► [input layer] ──► [hidden: features] ──► [output: one neuron per class] ──► "7"
   (784 values)                       strokes, curves         largest output wins
~~~

**Key points.**
- No rules are written; the boundaries are learned.
- Works on noisy, smudged or slanted inputs because a few changed pixels move the weighted sums only slightly.
- Output can be read as a confidence for each class.
- Typical networks: multilayer feedforward and convolutional networks.

**Example.** Reading cheque amounts in banks; face unlock on phones; fingerprint matching.

**Conclusion.** An ANN recognises patterns by learning class boundaries from examples.

### (c) Give an application of ANN in IoT.
**Definition.** The **Internet of Things (IoT)** is a network of sensors and devices that continuously send data. An ANN can learn from this data to detect faults, predict failures or make decisions. A typical application is **predictive maintenance / sensor anomaly detection**.

**Explanation.** Sensors on a machine (vibration, temperature, current) report readings every few seconds. An ANN is trained on months of readings from healthy operation and from past failures. Once trained, it watches the live readings: if the pattern looks like the build-up to a failure, it raises an alert before the machine breaks. Unlike fixed limits ("alarm above 80 °C"), it learns combinations of readings that signal trouble.

~~~
 sensors (vibration, temperature, current) ──► gateway ──► trained ANN ──► "normal" or
                                                                           "service in 5 days"
~~~

**Key points.**
- Learns what "normal" looks like and flags deviations.
- Handles noisy sensor data.
- Small trained networks can run on the device itself (edge AI) in real time.
- Other IoT uses: network intrusion detection, smart-energy load forecasting, smart agriculture.

**Example.** A factory motor's vibration pattern slowly changes as a bearing wears; the ANN detects the change weeks before the bearing fails, so it is replaced during planned downtime.

**Conclusion.** In IoT, ANNs turn streams of sensor data into early warnings and decisions.

### (d) When should an ANN not be used?
**Definition.** An ANN should not be used when an exact, explainable or cheaper method already solves the problem, or when there is not enough data to train it. ANNs are the right tool for pattern-based problems, not for every problem.

**Explanation.** An ANN learns an approximate mapping from examples, cannot easily explain its decisions, needs a lot of data and computation, and may give a slightly wrong answer. When a rule exists and must be followed exactly (tax, payroll, sorting), a normal program is simpler, exact and easy to verify. When the law demands that every decision be explained (loan rejection, medical approval), a black-box model is a problem.

| Situation | Better choice | Reason |
|---|---|---|
| Exact rules exist | Ordinary program | Exact, simple, verifiable |
| Very little data | Rules or simple statistics | Network cannot learn reliably |
| Decisions must be explained | Transparent model | ANN is a black box |
| Errors unacceptable, inputs fully known | Verified algorithm | ANN is approximate |

**Key points.**
- Use an ANN where examples exist but rules do not.
- Its cost is data, compute and explainability.
- An ANN and a program often work together (ANN detects, program acts).

**Example.** A bank computes interest with an ordinary program but uses an ANN to flag suspicious transactions.

**Conclusion.** Do not use an ANN when a rule exists, data is scarce, or decisions must be explained.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Ten applications × 3 lines + the IoT table + two diagrams + the comparison table fill 4–5 pages.

## Check your understanding
1. Why is credit-card fraud detection a better fit for an ANN than payroll calculation, even though both use numbers about money? *Hint:* ask whether a rule can be written, and whether the pattern changes over time.
2. An IoT anomaly detector is trained on one month of "normal" readings from a machine in summer. What could go wrong in winter, and which stage of the §6 pipeline handles it? *Hint:* normal behaviour can shift with conditions.
3. A hospital wants an ANN to approve or reject insurance claims. Which limitation matters most here, and why? *Hint:* who has to justify each decision?

> [!tip] Remember (last-minute)
> - Five task types: recognition, classification, prediction, optimisation, control (+ association).
> - For each application: input → output → why ANN → example.
> - Fields: pattern, speech, medicine, finance, control, signal (Adaline), image, optimisation (Hopfield), language, **IoT**.
> - IoT: anomaly detection, predictive maintenance, intrusion detection, energy forecasting.
> - Don't use ANN for exact-rule tasks, tiny data, or must-explain decisions.

---
Previous: [[NN-U1-07 Evolution of Neural Networks]] · Next: [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]] · [[NN-U1 - Quick Revision]]
