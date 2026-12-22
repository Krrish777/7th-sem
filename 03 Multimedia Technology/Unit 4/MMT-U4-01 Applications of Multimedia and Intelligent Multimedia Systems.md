---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Multimedia Technology"
unit: 4
syllabus_topics:
  - "Applications of multimedia"
  - "intelligent multimedia system"
tags:
  - "exam"
  - "7th-sem"
  - "multimedia-technology"
---

# Applications of Multimedia and Intelligent Multimedia Systems

> [!question] Most likely 14-mark question **[predicted, not from a paper]**
> "Discuss the applications of multimedia in various fields. What is an intelligent multimedia system? Explain its architecture, the AI techniques it uses and give examples."
>
> **For 7 marks write** (if only applications are asked): sections 2 and 3 with Diagram 1. **For 7 marks** (if only intelligent multimedia is asked): sections 2, 5 (architecture with Diagram 2), 6 and 7. **For 14 marks** write the whole note.

> [!info] Source
> Follows the professor's class notes sections 4.1 (applications of multimedia in education and training, business, entertainment and publishing, public places and medicine) and 4.2 (an intelligent multimedia system integrates AI techniques such as knowledge representation, natural language processing, computer vision and machine learning with multimedia interfaces to adapt to user intent, context and preferences; e.g. intelligent tutoring systems and multimodal conversational agents). The architecture (media analysis, fusion, dialogue manager, user model, presentation planner, media generation), the working cycle and the comparison table are [outside prof's notes], from Tay Vaughan, *Multimedia: Making it Work* (chapter on where multimedia is used), Koegel Buford, *Multimedia Systems*, and M. Maybury (ed.), *Intelligent Multimedia Interfaces* (AAAI Press, 1993).

## 1. Introduction
**Multimedia** is the computer-controlled integration of text, graphics, images, audio, video and animation, in which every type of information is represented, stored, transmitted and processed digitally. Because one digital system can now carry all media, multimedia is used in almost every field where information must be taught, sold, shown or explained. The next step is to make such systems **intelligent**: instead of playing the same fixed content to every user, they understand what the user says, shows or needs, and choose and arrange the media themselves.

## 2. Definitions
> [!note] Definitions
> - **Multimedia application:** a program or service that uses two or more integrated media (text, graphics, audio, video, animation), usually interactively, for a purpose such as teaching, business communication, entertainment or information.
> - **Intelligent multimedia system:** a multimedia system that integrates artificial intelligence (AI) techniques, such as knowledge representation, natural language processing, computer vision and machine learning, with multimedia interfaces so that it adapts dynamically to the user's intent, context and preferences. *Examples:* intelligent tutoring systems, multimodal conversational agents.
> - **Multimodal:** using several **modes** of communication at once, e.g. speech + gesture + touch for input and speech + graphics + text for output.

## 3. Applications of multimedia

### 3.1 Education and training
- **Interactive e-learning modules:** lessons combine text, narration, animation and quizzes; the learner controls the pace. *Example:* an online course with video lectures and animated diagrams.
- **Virtual laboratories:** experiments simulated on screen, safe and repeatable. *Example:* a physics lab for studying projectile motion.
- **Flight and surgical simulators:** trainees practise skills in realistic simulated situations before the real task.
- **Language learning platforms:** native-speaker audio, video dialogues and speech recognition to check pronunciation.

### 3.2 Business and corporate
- **Video conferencing:** live audio and video meetings between offices, saving travel time and cost.
- **Interactive product catalogues:** photographs, 360° views and videos of products. *Example:* an online shop that lets the buyer rotate a shoe and zoom in.
- **Data visualisation dashboards:** charts, maps and animations that show sales or performance at a glance.
- **Digital marketing and presentations:** video ads, animated presentations and corporate training videos.

![[mmt-u4-video-conference-room.jpg|420]]
*Figure: a corporate video-conferencing room: the camera on top of the large display captures the room, the star-shaped speakerphone on the table picks up and plays audio, and the codec box (front left of the table) compresses and sends the audio and video over the network. Credit: Mike Beltzner, CC BY-SA 2.0, https://commons.wikimedia.org/wiki/File:Video_conference_room_(3570807285).jpg.*

### 3.3 Entertainment and publishing
- **3D video games:** real-time graphics, sound, music and interaction.
- **CGI cinema:** computer-generated imagery and animation in films.
- **Interactive e-books:** text with embedded audio, video and animations. *Example:* a children's e-book that reads the story aloud and animates pictures when touched.
- **Streaming platforms:** music and video on demand.
- **Digital art installations:** projection and sound works that react to visitors' movements.

### 3.4 Public places
- **Touchscreen information kiosks** in museums, airports, railway stations and malls: maps, timetables, exhibit information with audio and video. *Example:* a railway station kiosk that shows train times and platform maps.
- **Digital signage:** screens showing announcements and advertisements.

### 3.5 Medicine
- **Telemedicine:** a specialist examines a distant patient over a live audio-video link and sees reports and scans at the same time.
- **3D diagnostic imaging:** MRI and CT scans shown as 3D models that doctors can rotate and slice.
- **Patient education:** animations that explain an operation to the patient.

![[mmt-u4-telemedicine-consult.jpg|420]]
*Figure: a telemedicine consultation: the doctor sees the remote patient and local doctor on the video screen (centre), the patient's ECG on the left monitor and a live ultrasound of the heart on the top monitor, while the camera above the right-hand screen sends the doctor's picture back. Credit: Intel Free Press, CC BY-SA 2.0, https://commons.wikimedia.org/wiki/File:Telemedicine_Consult.jpg.*

> [!example] Draw this (Diagram 1: applications of multimedia)

```mermaid
flowchart TD
  M["Applications of<br/>multimedia"]:::inp --> A
  subgraph A ["Fields"]
  direction TB
  e["Education and training:<br/>e-learning, virtual labs, simulators"] ~~~ b["Business:<br/>video conferencing, catalogues"] ~~~ n["Entertainment, publishing:<br/>games, CGI, e-books, streaming"] ~~~ p["Public places:<br/>kiosks, digital signage"] ~~~ d["Medicine: telemedicine,<br/>3D MRI/CT imaging"]
  end
  class A out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
One box per field from the professor's notes, each with two examples; write them as headings in the exam.
To draw it: a title box at the top and five stacked boxes beneath it, one per field.

## 4. Why intelligent multimedia is needed
- **Information overload:** a conventional system shows every user the same large amount of material; an intelligent one selects what this user needs.
- **Different users:** a beginner and an expert need different explanations and media. *Example:* a beginner gets an animation, an expert gets a short table.
- **Natural interaction:** people want to speak, point and show, not only click menus.
- **Context:** the right output depends on the situation. *Example:* a car navigation system speaks directions instead of showing text while the car is moving.

## 5. Architecture of an intelligent multimedia system [outside prof's notes]
1. **Multimodal input devices:** microphone, camera, touch screen, keyboard, sensors.
2. **Media analysis:** each input is interpreted by an AI technique: speech recognition and **natural language processing (NLP)** for speech and text, **computer vision** for images and gestures.
3. **Multimodal fusion:** the interpretations are combined into one meaning. *Example:* the words "put that there" + two pointing gestures = "move this file to that folder".
4. **Dialogue manager:** decides how to respond, using the **knowledge base** (facts and rules of the domain, stored by **knowledge representation**) and the **user model**.
5. **User model:** what the system knows about this user: goals, knowledge level, preferences, history; updated by **machine learning**.
6. **Presentation planner (media allocation):** chooses the content and which media to use for each part (speech, text, picture, video, animation) and how to lay them out and synchronise them.
7. **Media generation and output:** text generation, speech synthesis, graphics and animation, played in step on the screen and speakers.

> [!example] Draw this (Diagram 2: architecture of an intelligent multimedia system)

```mermaid
flowchart TD
  I["Multimodal input:<br/>speech, gesture, touch"]:::inp --> A["Media analysis:<br/>NLP, computer vision"]:::pro
  A --> F["Multimodal fusion:<br/>one meaning"]:::pro
  F --> D["Dialogue manager"]:::pro
  K["Knowledge base +<br/>user model"]:::inp --> D
  D --> P["Presentation planner:<br/>content + media choice"]:::pro
  P --> G["Media generation:<br/>text, speech, graphics"]:::pro
  G --> O["Coordinated multimedia<br/>output to user"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
The input chain (top) and output chain (bottom) meet at the dialogue manager, which uses the knowledge base and the user model (yellow side box) to decide.
To draw it: a vertical chain of seven boxes with one side box (knowledge base and user model) feeding the dialogue manager.

## 6. AI techniques used and their role

| AI technique | Role in intelligent multimedia | Example |
|---|---|---|
| Knowledge representation | Stores domain facts and rules the system reasons with | A tutoring system's rules about algebra |
| Natural language processing | Understands and generates spoken or written language | A voice assistant understanding "show me flights to Delhi tomorrow" |
| Computer vision | Recognises faces, gestures, objects and scenes in images and video | A smart TV that pauses when the viewer walks away |
| Machine learning | Learns user preferences and improves recognition from data | A streaming service recommending films from viewing history |
| Speech recognition and synthesis | Turns speech into text and text into speech | A screen reader for visually impaired users |
| Content-based retrieval | Finds images, audio or video by their content | Searching a photo library for "beach" pictures |

```mermaid
flowchart TD
  E["Environment<br/>and user"]:::inp --> S["Perceive: camera,<br/>microphone, touch"]:::pro
  S --> R["Reason: knowledge<br/>base + user model"]:::pro
  R --> Q{"Which media<br/>suit this user?"}:::dec
  Q --> O["Act: present speech,<br/>text, video"]:::out
  O --> E
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Diagram 3 shows an intelligent multimedia system as an agent: it perceives the user, reasons, chooses media and acts, then perceives the reaction.

![[mmt-u4-ai-agent-percepts-actions.png|380]]
*Figure: the general agent model behind intelligent systems: the agent receives percepts from the environment through sensors, decides ("?") and changes the environment through effectors. An intelligent multimedia system is such an agent whose sensors are cameras and microphones and whose effectors are multimedia presentations. Credit: Tcharon, CC0, https://commons.wikimedia.org/wiki/File:Artificial_Intelligent_Agent.png.*

## 7. Examples of intelligent multimedia systems
- **Intelligent tutoring systems (ITS):** model what the student knows, choose the next lesson, explain with animation or text depending on the student, and give hints after wrong answers. *Example:* a maths tutor that notices repeated sign errors and shows a short animated explanation.
- **Multimodal conversational agents:** on-screen characters or voice assistants that understand speech and gestures and answer with speech, pictures and video. *Example:* a smart display that answers "how do I make tea?" with spoken steps and a recipe video.
- **Personalised media services:** recommendation of music, news and films from the user's history.
- **Smart video surveillance:** computer vision detects unusual events and alerts staff with the relevant clip.
- **Automatic captioning and translation:** speech recognition creates subtitles for videos in several languages.
- **Intelligent multimedia retrieval:** searching image and video databases by content (colour, shape, faces, spoken words) instead of file names.

```mermaid
flowchart TD
  St["Student answers<br/>a problem"]:::inp --> C["Check answer with<br/>domain knowledge"]:::pro
  C --> Q{"Correct?"}:::dec
  Q -->|"yes"| N["Harder problem<br/>next"]:::out
  Q -->|"no"| H["Diagnose error,<br/>show hint"]:::bad
  H --> U["Update student<br/>model"]:::pro
  N --> U
  U --> X["Present next task in<br/>chosen media"]:::pro
  X --> St
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef pro fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Diagram 4 is the working cycle of an intelligent tutoring system: every answer updates the student model and decides the next media and task.

## 8. Characteristics of intelligent multimedia systems
- **Adaptive:** content and presentation change with the user and context.
- **Multimodal:** accept and produce several media at once.
- **Knowledge-based:** reason with stored domain knowledge.
- **Learning:** improve from data and user feedback.
- **Interactive and conversational:** support a dialogue, not just playback.
- **Coordinated presentation:** media are chosen and synchronised to fit together (e.g. speech that refers to a highlighted part of a picture).

## 9. Conventional vs intelligent multimedia

| Basis | Conventional multimedia system | Intelligent multimedia system |
|---|---|---|
| Content | Fixed, pre-authored | Selected and generated for each user |
| Input | Mouse, keyboard, touch | Speech, gesture, gaze, touch, camera |
| Media choice | Decided by the author in advance | Decided by the system at run time |
| User knowledge | None | User model of goals, level and preferences |
| Interaction | Menus and links | Natural dialogue |
| Example | A fixed CD-ROM encyclopaedia | A voice assistant with a screen |

## 10. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Personalised content improves learning and engagement | Complex and costly to design and build |
| Natural speech and gesture input help non-technical and disabled users | Recognition errors (speech, gesture) frustrate users |
| Saves user time by selecting only relevant information | Needs large amounts of data and processing power |
| Works in many contexts (car, home, classroom) | Collecting user data raises privacy concerns |
| Can explain the same idea in different media | Decisions of learned models can be hard to explain |

## 11. Conclusion
Multimedia is used in education and training (e-learning, virtual labs, simulators), business (video conferencing, product catalogues, dashboards), entertainment and publishing (games, CGI, e-books, streaming), public places (kiosks, signage) and medicine (telemedicine, 3D imaging). An intelligent multimedia system adds AI (knowledge representation, NLP, computer vision and machine learning) to such interfaces: it analyses multimodal input, fuses it, reasons with a knowledge base and a user model, plans which media to present and generates a coordinated output, so that it adapts to the user's intent, context and preferences, as in intelligent tutoring systems and multimodal conversational agents.
