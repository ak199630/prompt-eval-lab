# prompt-eval-lab

> Learn prompt engineering and evals by doing — one mini project at a time.

---

## What this is

Most prompt engineering tutorials show you what good prompts look like. This repo makes you **find out for yourself** — by writing variants, running them, and scoring them against a rubric you define.

You write 4 prompts for a real task. You run them. You score the outputs. You reflect on why one won. That loop, repeated across different concepts, is how intuition actually forms.

No web app. No heavy infrastructure. Python, your terminal, and an Anthropic API key.

**One concept. One real task. One script. Under 30 minutes.**

---

## Who this is for

- Developers who want to move beyond guessing at prompts
- Anyone building LLM-powered features who needs a repeatable testing method
- People preparing for consulting or technical interviews where prompt engineering comes up
- Solo learners who prefer doing over watching

No ML background required. If you can write Python and use a terminal, you're ready.

---

## Concepts you'll learn

| Tutorial | Concept | Why it matters |
|----------|---------|----------------|
| 01 | Prompt variants + scoring | Changing a single sentence changes the output — learn to measure that |
| 02 | Structured output reliability | JSON, tables, and lists break in subtle ways; learn to engineer for parsability |
| 03 | Chunking strategies | Long documents need to be sliced correctly before the model can reason over them |
| 04 | Chain-of-thought prompting | Asking the model to reason step-by-step produces different answers — sometimes much better ones |

Each concept is taught through a real task, not a toy example. You'll see *why* it matters, not just what the pattern looks like.

---

## Prerequisites

**Install dependencies:**

```bash
pip install anthropic rich
```

**Set your API key:**

```bash
# macOS / Linux
export ANTHROPIC_API_KEY=your_key_here

# Windows (PowerShell)
$env:ANTHROPIC_API_KEY = "your_key_here"
```

Get a key at [console.anthropic.com](https://console.anthropic.com). A full tutorial run costs around $0.01–0.02 using the default Haiku model.

**Python version:** 3.9 or higher.

---

## How the learning loop works

Every tutorial follows the same six steps:

```
Read the task → Write 4 prompt variants → Define your rubric → Run the eval → Score outputs → Reflect
```

**Why this exact loop:**

1. **Read first** — You understand the input before you touch any prompts. No skipping.
2. **Write 4 variants** — Each variant pulls a different lever (role, format, constraints, few-shot). Forced variation produces insight.
3. **Define the rubric before running** — You decide what "good" means *before* you see the output. This prevents post-hoc rationalisation ("I'll just call this one the winner because I like it"). It's the same discipline as writing tests before writing code.
4. **Run the eval** — One command calls the API 4 times and saves all outputs.
5. **Score and compare** — Claude scores Claude's outputs against your rubric. You see a ranked table.
6. **Reflect** — You write down why the winner won. This is where the learning actually sticks.

---

## Prompt levers (the 4 variant pattern)

Every tutorial asks you to write 4 variants, each pulling a different lever:

| Variant | Lever | What it tests |
|---------|-------|--------------|
| 1 | Minimal — just the task, nothing else | How does the model interpret an open prompt? |
| 2 | Role — "You are a senior PM..." | Does framing change relevance or tone? |
| 3 | Format constraints — explicit output structure | Does forcing structure improve completeness? |
| 4 | Few-shot — one worked example before the real input | Does showing the model what you want lock in the pattern? |

You'll find that variants 3 and 4 tend to win on extraction and summarisation tasks — but discover that for yourself rather than taking it on faith.

---

## How to run a tutorial

```bash
# Step 1: read the tutorial concept and task
cat tutorials/01-jira-summarization/README.md
cat tutorials/01-jira-summarization/task.md

# Step 2: write your 4 prompt variants
# (use any editor — nano, vim, VS Code, whatever you have)
nano tutorials/01-jira-summarization/prompts/prompt_1.txt
nano tutorials/01-jira-summarization/prompts/prompt_2.txt
nano tutorials/01-jira-summarization/prompts/prompt_3.txt
nano tutorials/01-jira-summarization/prompts/prompt_4.txt

# Step 3: edit your rubric (define what "good" means before running)
nano tutorials/01-jira-summarization/rubrics/rubric.json

# Step 4: run the eval (calls the API 4 times, saves outputs)
python scripts/run_eval.py --tutorial 01-jira-summarization

# Step 5: score and compare
python scripts/compare.py --tutorial 01-jira-summarization

# Step 6: write your reflection
nano tutorials/01-jira-summarization/reflection.md
```

All commands run from the repo root.

---

## The two scripts

### `run_eval.py`

```bash
python scripts/run_eval.py --tutorial 01-jira-summarization
```

What it does:
- Loads `task.md` as the input data
- Loads all `prompt_N.txt` files from `prompts/`
- Substitutes the `{{TICKET}}` or `{{INPUT}}` placeholder with the actual task content
- Calls the Claude API once per variant
- Saves each response to `outputs/output_1.txt` through `output_4.txt`
- Prints a live preview panel as each variant completes
- Saves a `run_summary.json` with word counts

**Flags:**
- `--model claude-sonnet-4-6` — override to a more capable model for harder tasks (costs more)

Default model is `claude-haiku-4-5-20251001` — fast and cheap, around $0.003 per tutorial run.

### `compare.py`

```bash
python scripts/compare.py --tutorial 01-jira-summarization
```

What it does:
- Loads your `rubric.json` and all output files
- Scores each output against each rubric criterion
- Prints a Rich-formatted comparison table ranked by total score
- Prints one-sentence reasoning per variant
- Highlights the winner
- Saves scores to `outputs/scores.json`

**Flags:**
- `--no-ai` — manual scoring mode; prompts you in the terminal for each criterion (useful offline or if you want to score yourself)

---

## What the output looks like

```
prompt-eval-lab — Tutorial: 01-jira-summarization

╭─ Variant 1 — output_1.txt ──────────────────────────────────────╮
│ The ticket describes a silent payment failure for inter-operator  │
│ transfers when the operator balance drops below a threshold...    │
╰──────────────────────────────────────────────────────────────────╯
  Words: 87

[... variants 2, 3, 4 ...]

✓ 4 outputs previewed.

Next step: python scripts/compare.py --tutorial 01-jira-summarization
```

```
╭──────────────────── Prompt Variant Comparison ─────────────────────╮
│ Rank │ Variant   │ Accuracy │ Completeness │ Conciseness │ Total   │
│  1   │ Variant 3 │    5     │      5       │      4      │ 14/15   │ ← winner
│  2   │ Variant 4 │    5     │      4       │      5      │ 14/15   │
│  3   │ Variant 2 │    4     │      5       │      3      │ 12/15   │
│  4   │ Variant 1 │    3     │      3       │      4      │ 10/15   │
╰────────────────────────────────────────────────────────────────────╯

Scoring rationale:
  Variant 3: Structured format forced completeness; slightly verbose on impact.
  Variant 4: Few-shot example locked in the right style; slight over-fitting.
  Variant 2: Role-play improved tone but added unnecessary detail.
  Variant 1: Too open-ended; model chose its own structure.
```

---

## Tutorial guide

### Tutorial 01 — Prompt Variants + Scoring

**Concept:** The same task described differently produces wildly different outputs. This tutorial makes that concrete.

**Task:** Summarise a Jira bug ticket (a real backend payment failure) for two audiences — a non-technical stakeholder and a developer picking it up.

**Why this task:** The two audiences need genuinely different information. A non-technical reader wants impact and urgency. A developer wants the reproduction steps and acceptance criteria. A prompt that serves one audience often fails the other. This makes the 4 variants behave meaningfully differently rather than producing near-identical outputs.

**What you'll discover:**
- A minimal prompt lets the model choose its own structure — sometimes fine, often not
- Adding a role shifts tone but doesn't guarantee the right content
- Forcing an explicit output format (Problem / Impact / Fix / AC) often wins on completeness
- A few-shot example locks in style but can over-fit to the example

**Rubric to start with:**
```json
{
  "criteria": [
    { "name": "accuracy", "description": "Does it correctly capture what the bug is?", "max_score": 5 },
    { "name": "completeness", "description": "Does it include impact and fix needed?", "max_score": 5 },
    { "name": "conciseness", "description": "Is it under 100 words with no fluff?", "max_score": 5 }
  ]
}
```

**Time:** ~20 minutes | **Cost:** ~$0.01

---

### Tutorial 02 — Structured Output Reliability

**Concept:** Getting a model to return clean, parseable JSON sounds trivial. It isn't.

**Task:** Extract all key dates from a project brief into a JSON array. Each entry needs `event`, `date` (ISO 8601), and `type`.

**Why this task:** The document has 8 dates in different formats — "next Thursday", "Q2 deadline", "2024-11-14". A naive prompt will return some dates with natural-language formatting, miss others, or wrap the JSON in markdown fences your parser doesn't expect. The variants explore exactly where these failures come from.

**What you'll discover:**
- Just asking for JSON doesn't guarantee valid JSON
- Showing the exact schema reduces missing fields
- Telling the model what NOT to do (no markdown, no explanation) is often more effective than telling it what to do
- A single few-shot example of one correct entry dramatically improves format consistency

**Rubric to start with:**
```json
{
  "criteria": [
    { "name": "parseable", "description": "Is the output valid JSON with no extra text?", "max_score": 5 },
    { "name": "completeness", "description": "How many of the 8 dates did it find?", "max_score": 5 },
    { "name": "format_accuracy", "description": "Are all dates in ISO 8601 (YYYY-MM-DD)?", "max_score": 5 },
    { "name": "no_hallucination", "description": "Did it invent any dates not in the document?", "max_score": 5 }
  ]
}
```

**Time:** ~25 minutes | **Cost:** ~$0.02

---

## Repo structure

```
prompt-eval-lab/
├── README.md                        ← you are here
├── scripts/
│   ├── run_eval.py                  ← previews generated outputs
│   └── compare.py                   ← displays scoring comparison table
├── templates/
│   ├── new_tutorial.md              ← guide to adding a tutorial
│   └── rubric_template.json         ← starter rubric to copy
└── tutorials/
    ├── 01-jira-summarization/
    │   ├── README.md                ← concept + step-by-step instructions
    │   ├── task.md                  ← the input (read this first)
    │   ├── prompts/
    │   │   ├── prompt_1.txt         ← your variant 1 (edit this)
    │   │   ├── prompt_2.txt
    │   │   ├── prompt_3.txt
    │   │   └── prompt_4.txt
    │   ├── rubrics/
    │   │   └── rubric.json          ← your scoring criteria (edit before running)
    │   └── outputs/                 ← auto-generated, gitignored
    └── 02-date-extraction/
        └── ...
```

Each tutorial folder is self-contained. The scripts work the same way for every tutorial — only `--tutorial` changes.

---

## Adding your own tutorial

```bash
cp -r templates/new_tutorial tutorials/05-your-concept
```

Follow the instructions in `templates/new_tutorial.md`. The only requirements: a real-world task, 4 starter prompts with a placeholder, and a rubric.

---

## Suggested learning order

Work through them in sequence — each concept builds on the previous one:

1. **Tutorial 01** — Learn the basic loop. Understand how variant design works.
2. **Tutorial 02** — Apply the same loop to structured output, where failures are measurable (JSON is either valid or not).
3. **Add your own** — Take a task from your own work. Write the rubric. Run the eval. This is where the skill becomes portable.

---

## Tips

**On writing variants:** Don't write 4 minimal prompts that differ by one word. Make each one genuinely different. If variants 1 and 2 produce nearly identical output, you didn't pull a different lever — you just rephrased.

**On rubrics:** Write rubric criteria that would produce different scores across your 4 variants. A criterion that every variant satisfies at 5/5 tells you nothing. A criterion that only the best variant satisfies is information.

**On reflection:** The reflection step is not optional if you want the learning to stick. Write at least two sentences: which prompt won and *why the mechanism worked*. "Variant 3 won because the explicit format forced the model to address each section" is a useful insight. "Variant 3 was best" is not.

**On cost:** Default Haiku model runs cost around $0.01 per tutorial. You can run the full loop 50 times for the price of a coffee. Don't let API cost be a reason to run fewer experiments.
