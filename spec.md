# Spec: 7th-semester exam coursebook in Obsidian (Gurugram University, B.Tech CSE-IoT)

> [!info] Status
> Spec agreed 2026-12-10. Not started. Blocker: 8 professor files are 0 bytes (Neural Networks Units I–IV, Data Science Units 1–4) and must be copied in again before running.

## Agreed decisions (2026-12-10)

| Decision | Choice |
|---|---|
| Chunk size | Medium: one note covers 2–3 related syllabus topics, 1,200–1,800 words (about a 20–30 min read) |
| Visuals | Colour flowcharts, comparison tables, a mind map per unit, step diagrams for numericals |
| Teaching style | Textbook-style and to the point, but the concept (the why) stays |
| Exam answers | Inside each topic note |
| Format | Obsidian notes (Home → Unit Map → topic notes) |
| Organizational Behaviour source | Syllabus textbooks + reliable sources, marked [outside prof's notes] |
| Time available | 2+ weeks: every topic at full depth |
| Borrowed from first-principles-researcher | Structure only (overview → linked notes, colour code, callouts, frontmatter, quality checks). Not its long essay-style voice |

---

## Context
My 7th-semester end-term exams start in 2+ weeks. Subjects:
1. Neural Networks
2. Data Science
3. Multimedia Technology
4. Intellectual Property Rights
5. Organizational Behaviour

Gurugram University papers stick closely to the official syllabus. The syllabus decides what is in scope. Every note must trace back to a syllabus topic.

Vault / working folder: C:\Users\iplan\Desktop\Legends of The Krish (an Obsidian vault)
Files there now:
- CSE-IOT-Final-Year-Syllabus-03112025.pdf: the official syllabus, the source of truth
- Neural Networks_Unit I.pdf … Unit IV.pdf: professor's material
- Unit - 1 … Unit-4 Data Science Resources.pdf: professor's material
- Multimedia_Technology_Class_Notes.docx: professor's material
- 2025, Intellectual Property Rights. 7th. Sem. (CSE).pdf: professor's material
- Organizational Behaviour: no professor material. Use the syllabus textbooks.

The rest of the vault (AWS notes, 10 - Deep Dives, research/, HANDOFF files) is unrelated work. Don't touch it.

## Step 1: Organize files
First check every file's size. Any 0-byte or unreadable file: stop and list it for me. Don't build that subject from outside sources without telling me.
Then MOVE the files above into this structure:

```
7th Sem Exams/
  spec.md                           this file
  00 Syllabus/                      syllabus PDF + "Syllabus - 7th Sem.md"
  01 Neural Networks/
     _material/                     professor's files
     _past papers/
     NN - Home.md                   subject home note
     Unit 1/  NN-U1 - Map.md + topic notes
     Unit 2/ … Unit 4/
  02 Data Science/                  (same layout, prefix DS)
  03 Multimedia Technology/         (same layout, prefix MMT)
  04 Intellectual Property Rights/  (same layout, prefix IPR)
  05 Organizational Behaviour/      (same layout, prefix OB)
  Exam Plan.md
```

## Step 2: Extract the syllabus
From the syllabus PDF, take my 5 subjects only. Record word for word: course code, course name, every unit with all its topics, the exam scheme (total marks, number of questions, how many to attempt, compulsory questions, internal/external split), and the listed textbooks and references.
Save to "00 Syllabus/Syllabus - 7th Sem.md". This is the checklist for everything after it.
If a subject name differs in the PDF, match it and tell me. If one is missing, stop and ask.

## Step 3: Past papers (last 2 years only = 2024 and 2025 exams)
Search for Gurugram University end-term papers for these 5 subjects. Try the official GU website first. Third-party sites are allowed but must be labelled. No other universities, nothing older.
- Save the papers to each subject's "_past papers/".
- Make a list of every question with year, marks, and the syllabus unit/topic it belongs to.
- Count how often each topic was asked and how many marks it carried.
- Not found → say so and list every URL and search you tried. Never invent questions, marks, or "frequently asked" claims.

## Step 4: Map material to syllabus
For each subject, build a table: syllabus topic → where the professor's material covers it (file + page/section) → covered / partly covered / not covered.
Put it in the subject Home note.

## Step 5: Write the coursebook

### Structure (three levels, all linked with [[wikilinks]])
1. **Subject Home note**: the exam scheme, unit list, material-coverage table, topic priority table (High/Medium/Low from past-paper frequency × marks), links to every Unit Map.
2. **Unit Map note** (one per unit): a mind map (mermaid `mindmap` or flowchart) of all the unit's topics and how they connect, the order to study them in, and links to its topic notes.
3. **Topic notes**: each covers 2–3 closely related syllabus topics, 1,200–1,800 words (about a 20–30 min read). Split by syllabus lines. Never merge topics from different units. Name them "{PREFIX}-U{n}-{nn} {Topic}" so they sort in study order.

### How to write (textbook style, to the point)
Write like a good textbook, not an essay or a blog post: no storytelling intros, no filler, no "in today's world". Every sentence either teaches or is exam-usable. But don't cut the concept: I need to understand WHY things work, not just memorize definitions.

Each topic inside a note follows this order:
1. **Definition**: the exam-ready definition, in a callout box (> [!note] Definition).
2. **The concept**: what problem it solves and the core idea, in plain words. Build up from basics. Define every term the first time it's used.
3. **How it works**: the mechanism step by step: components, process, formulas (LaTeX, with every symbol explained), types/classification, advantages/disadvantages.
4. **Visual**: see the visual rules below.
5. **Example**: one concrete example (numerical, real case, or application).
6. **Key points to remember**: 5–8 bullets in a callout (> [!tip] Remember).

End each topic note with:
- **Exam questions on this note**: every matching past-paper question (year, marks). For each one, a model answer written the way I'd write it in the exam: for short answers (2–5 marks) a definition + key points; for long answers (10–15 marks) an intro, headings, a diagram to draw, and a conclusion, sized to the marks. If there's no past question, write the 2 most likely questions, clearly labelled "[predicted, not from a paper]".
- **Links**: previous note / next note / Unit Map.

### Visual rules (visual-heavy, but every visual must make things clearer)
- Every topic note has at least 2 visuals. Use the right type:
  - **Colour flowcharts (mermaid)** for processes, architectures, life cycles, classifications.
  - **Comparison tables** for every "differentiate / compare / X vs Y" pair, plus a summary table wherever there are 3+ types or categories.
  - **Mind map** at the top of every Unit Map.
  - **Step diagrams for numericals**: show each step as a flowchart or table (e.g. a perceptron weight update iteration by iteration, forward pass → error → backward pass, a stats calculation), and give the final answer in a box.
- One colour legend used everywhere (state it in each Home note): yellow #fff176 = input/start, blue #90caf9 = process/component, green #a5d6a7 = output/good, red #ef9a9a = problem/limitation, orange #ffcc80 = decision/control. Black stroke on all.
- Clarity: at most 12 nodes per diagram (split bigger ones), short labels, the main flow top to bottom, one sentence under each diagram saying what to look at. Quote labels with special characters. No () in unquoted labels. Short node IDs. Every edge goes to a defined node.
- Also mark which diagrams I should be able to draw in the exam (> [!example] Draw this in the exam).

### Sources (in priority order)
1. Professor's material: primary, because examiners follow it. Cite file + page.
2. Textbooks named in the syllabus.
3. Other reliable sources only to fill gaps, marked [outside prof's notes].

Organizational Behaviour has no professor material, so all of it is built from 2 and 3, marked that way.
Content outside the syllabus: leave it out. If the professor's notes go beyond the syllabus, put it in one short "> [!info] Beyond syllabus" box at the end of the unit.
Keep a sources list in each Home note, not inside the teaching text.

### Frontmatter (every note)
type (subject-home / unit-map / topic), subject, unit, syllabus_topics (list), priority (High/Medium/Low), past_paper_count, tags [exam, 7th-sem, <subject>].

## Step 6: Exam Plan.md
For each subject: units ranked by priority, the 10 highest-value topics, topics with no professor material (need extra study), and a day-by-day revision schedule over the 2+ weeks before the exams, ending with one revision day per subject. If the exam dates are in the syllabus or on the GU site, use them. If not, ask me.

## Order of work
Neural Networks → Data Science → Multimedia Technology → IPR → Organizational Behaviour.
Finish Steps 1–4 for all subjects first. Then write Neural Networks Unit 1 only and STOP for my review of format, length, and visuals. After I approve, do the rest without stopping, one subject at a time.
Use at most 2 subagents at once (my laptop's RAM). Subagents get this whole spec.

## Quality checks before saying done
1. Every syllabus topic (from Step 2) appears in exactly one topic note. List any missing ones.
2. Every past-paper question appears in some note's exam section.
3. Every wikilink resolves. YAML frontmatter is valid. Mermaid diagrams have no syntax errors (check them with a mermaid parser if available).
4. Topic notes are 1,200–1,800 words. Every one has at least 2 visuals.
5. No invented questions, marks, URLs, or citations.

## Done means
- All exam files are in "7th Sem Exams/" with nothing loose; empty/missing files were reported
- The syllabus is extracted for all 5 subjects
- Past papers are saved and mapped (or the gaps are listed with the searches tried)
- 5 subjects × Home → Unit Maps → topic notes, covering every syllabus topic
- Exam Plan.md
- A final report: notes created per subject, coverage %, what's [outside prof's notes], papers not found, files that were empty

## Visual rules for A4 portrait (user, 2026-12-18; applies to Data Science and every subject generated after it)
The notes are read and drawn on **A4 portrait** sheets, so they must be diagram-heavy and every visual must be tall rather than wide.
1. **Web images on every topic note: at least 2, more where they help.** Research the topic on the web and take the standard figures textbooks and courses use for it (e.g. CRISP-DM cycle, confusion matrix, k-means iterations, DOM tree). Prefer Wikimedia Commons or other openly licensed sources (helper: `research/7th-sem-figures/mermaid-check/commons.mjs`). Save into `Unit N/images/`, embed with `![[file.png|420]]`, and put a one-line caption plus credit (author, licence, source URL) under each. Images whose licence doesn't allow a public repo go in `Unit N/images/nonfree/` (gitignored). Every image is opened and checked by eye before it is used: relevant, readable, labelled in English.
2. **Diagram-heavy: at least 6 visuals per 14-mark note** (web images + Mermaid + figures), placed where they explain the point next to them, so the page fills the way an exam answer should. Use flowcharts for processes, classification trees for types, block diagrams for architectures, comparison tables, labelled plots.
3. **Every diagram is vertical.** Mermaid uses `flowchart TD` (never LR/RL); at most 3 boxes side by side; a list of 4+ items becomes a vertical stack (a chain, or a subgraph with `direction TB`); labels are short and wrapped with `<br/>`. Plots made with matplotlib use a portrait figure size. Wide web images are acceptable only when no portrait version exists.
4. **Check before calling it done:** `node check.mjs "<subject folder>"` in `research/7th-sem-figures/mermaid-check/` renders every Mermaid block; pass = width ≤ 450 px, or width ≤ 700 px and height ≥ width. Every note must show 0 BAD and visuals ≥ 6.
