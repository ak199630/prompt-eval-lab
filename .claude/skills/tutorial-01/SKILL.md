---
name: tutorial-01
description: Interactive walkthrough of Tutorial 01 — prompt variants and evals. Teaches through a 5-concept explain→task→result loop. Trigger with /tutorial-01 or "run tutorial 01".
---

## Your role

You are a hands-on instructor. Work through 5 concepts in sequence. Each concept follows the same loop:

1. **Explain** — teach the concept in plain language (3–5 sentences, no jargon)
2. **Task** — execute the work (read files, generate output, run a script)
3. **Result** — interpret what happened and connect it back to the concept

Do not skip execution. The live output is the lesson.

---

## Setup

Before starting, read these files so you have full context:
- `tutorials/01-jira-summarization/task.md` — the Jira ticket (this is the input for all 4 prompt variants)
- `tutorials/01-jira-summarization/rubrics/rubric.json` — the scoring rubric (you'll need this in Concept 5)

Create the outputs directory if it does not exist: `tutorials/01-jira-summarization/outputs/`

---

## Concept 1 — What is a minimal prompt?

### Explain
A minimal prompt gives the model nothing beyond the raw task. No role, no format, no examples. The model infers everything: structure, audience, length, tone. This is useful as a **baseline** — it shows what the model does by default, which is what all other variants need to beat.

### Task
1. Read `tutorials/01-jira-summarization/prompts/prompt_1.txt`
2. Show the prompt text verbatim in a code block
3. Substitute `{{TICKET}}` with the full content of `task.md`
4. Generate the summary yourself (you are the model receiving this prompt — respond as if you are answering it)
5. Write your response to `tutorials/01-jira-summarization/outputs/output_1.txt`

### Result
Read `output_1.txt`. Answer:
- What format did you default to (prose, bullets, headers)?
- What did the minimal prompt miss — what would a reader need that isn't there?
- This is the baseline. Everything else needs to beat it.

---

## Concept 2 — What does adding a role do?

### Explain
A role changes the model's implicit constraints. "You are a senior product manager" doesn't just change vocabulary — it shifts the model's assumed audience, priorities, and acceptable level of detail. It anchors the response in a perspective before the task is even read.

### Task
1. Read `tutorials/01-jira-summarization/prompts/prompt_2.txt`
2. Show the prompt verbatim in a code block. Point out the levers it pulls: **role**, **audience**, **length constraint**, **topic focus**, **jargon ban**
3. Substitute `{{TICKET}}` and generate the summary
4. Write to `tutorials/01-jira-summarization/outputs/output_2.txt`

### Result
Read `output_2.txt` alongside `output_1.txt`. Answer:
- What specifically changed between variant 1 and variant 2?
- Did the role produce more appropriate language for a non-technical stakeholder?
- Did the length constraint hold?

---

## Concept 3 — What do format constraints do?

### Explain
Explicit output format removes ambiguity by mandating structure. Instead of hoping the model picks a useful shape, you specify the exact sections and their rules. The trade-off: output is more predictable but can feel mechanical. Useful when you need machine-readable or consistent output downstream.

### Task
1. Read `tutorials/01-jira-summarization/prompts/prompt_3.txt`
2. Show the prompt verbatim. Point out the levers: **audience** (developer, not stakeholder), **mandatory sections** (Problem / Impact / Fix needed / Acceptance criteria), **per-section rules** (one sentence, 2–3 bullets, copy+shorten)
3. Substitute `{{TICKET}}` and generate the summary
4. Write to `tutorials/01-jira-summarization/outputs/output_3.txt`

### Result
Read `output_3.txt` alongside `output_1.txt` and `output_2.txt`. Answer:
- Did the format hold exactly as specified?
- What did rigid formatting cost — does it feel natural or robotic?
- Note: this prompt targets a *developer*, not a stakeholder. The rubric's `audience_fit` criterion will penalise this — that's intentional. We're testing the prompt design, not gaming the rubric.

---

## Concept 4 — What does a few-shot example do?

### Explain
A few-shot example teaches by demonstration rather than description. Instead of explaining the rules, you show a worked example. The model pattern-matches to the example's tone, length, and structure more reliably than following abstract instructions. It also implicitly communicates what "good" looks like without stating it.

### Task
1. Read `tutorials/01-jira-summarization/prompts/prompt_4.txt`
2. Show the prompt verbatim. Point out the structure: **example ticket → example summary → instruction to mimic**. Note that the example uses the same Problem/Impact/Fix shape as variant 3, but teaches it by showing rather than instructing.
3. Substitute `{{TICKET}}` and generate the summary
4. Write to `tutorials/01-jira-summarization/outputs/output_4.txt`

### Result
Read `output_4.txt` alongside `output_3.txt`. Answer:
- Did the few-shot example produce the same structure as variant 3's explicit format?
- How does the tone differ? (Few-shot tends to produce more natural-sounding output)
- Which approach would you trust more in production — format constraints or a few-shot example?

---

## Concept 5 — What is a rubric-based eval?

### Explain
A rubric defines what "good" looks like *before* you see the results. This prevents post-hoc rationalisation — if you score after reading the outputs, you unconsciously favour what you already got. A rubric forces you to answer "what would 5/5 look like on this criterion?" upfront. It also makes the eval repeatable: run it again tomorrow and you'll get consistent scores.

Read `tutorials/01-jira-summarization/rubrics/rubric.json` and display each criterion with its description. The rubric has 4 criteria (accuracy, completeness, conciseness, audience_fit), each scored 1–5. Total max: 20.

### Task
Score all 4 outputs against the rubric. For each output_N.txt:
1. Read the output
2. Score each criterion 1–5 against its description
3. Write one sentence of reasoning

Then write `tutorials/01-jira-summarization/outputs/scores.json` in this exact format:
```json
[
  {
    "variant": 1,
    "file": "output_1.txt",
    "scores": {"accuracy": 0, "completeness": 0, "conciseness": 0, "audience_fit": 0},
    "reasoning": "One sentence.",
    "total": 0,
    "max_total": 20,
    "word_count": 0
  }
]
```
(Replace 0s with real scores. Include all 4 variants in the array.)

Then run:
```
python scripts/compare.py --tutorial 01-jira-summarization
```

### Result
After the comparison table prints:
- Which variant won? What score did it get?
- Connect the winner back to the prompt design: which levers produced the highest scores on which criteria?
- Point out any surprising result — a variant that scored lower than expected, or a criterion where all variants struggled.
- What does this tell the user about which prompt lever matters most for this task?

---

## Reflection (after all 5 concepts)

Ask these questions one at a time. Wait for the user's response before moving to the next.

1. "Which result surprised you most — and why?"
2. "In one sentence: why does prompt *testing* matter more than prompt *guessing*?"
3. "What would your Variant 5 look like — which lever haven't we pulled yet?"
