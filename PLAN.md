# prompt-eval-lab — Build Plan

A reference document for the solo developer building and extending this repo.

---

## 1. Repository Structure

```
prompt-eval-lab/
├── README.md                          ← philosophy, prerequisites, tutorial index
├── PLAN.md                            ← this file
├── scripts/
│   ├── run_eval.py                    ← runs all 4 prompts, saves outputs to outputs/
│   └── compare.py                     ← scores outputs against rubric, prints table
├── templates/
│   ├── new_tutorial.md                ← guide for adding tutorials
│   └── rubric_template.json           ← starter rubric to copy
└── tutorials/
    ├── 01-jira-summarization/         ← Tutorial 01 (complete, ready to run)
    │   ├── README.md
    │   ├── task.md
    │   ├── prompts/prompt_{1..4}.txt
    │   ├── outputs/                   ← auto-generated
    │   └── rubrics/rubric.json
    └── 02-date-extraction/            ← Tutorial 02 (complete, ready to run)
        ├── README.md
        ├── task.md
        ├── prompts/prompt_{1..4}.txt
        ├── outputs/
        └── rubrics/rubric.json
```

**Key design decisions:**
- Each tutorial is fully self-contained. Clone the repo, `cd` into any tutorial, run two commands.
- Outputs are gitignored by default — learners commit their prompts and reflections, not API outputs.
- The `{{TICKET}}` / `{{INPUT}}` placeholder convention keeps prompts clean and decoupled from data.
- Scoring uses the same Claude API call as generation — no external eval framework needed.

---

## 2. Tutorial Design

Every tutorial follows the same six-step structure:

| Step | What the learner does | Why |
|------|----------------------|-----|
| 1. Read | `cat task.md` | Ground truth before prompting |
| 2. Write | Edit 4 prompt files | Forces deliberate thinking |
| 3. Rubric | Edit `rubric.json` | Defines what "good" means before seeing output |
| 4. Run | `python scripts/run_eval.py` | One command, all 4 variants |
| 5. Score | `python scripts/compare.py` | Comparison table with reasoning |
| 6. Reflect | Write `reflection.md` | The learning sticks here |

**The rubric-before-output principle:** Learners define scoring criteria *before* running the eval. This prevents post-hoc rationalisation ("I'll just call this one the winner because I like it"). It's the same discipline as writing a test before writing code.

**Prompt variant design pattern:**

| Variant | Lever to pull |
|---------|--------------|
| 1 | Minimal — just the task, no extras |
| 2 | Role — "You are a senior PM..." |
| 3 | Format constraints — explicit output structure |
| 4 | Few-shot — one worked example before the real input |

---

## 3. Coding Agent Interaction

The two scripts are the "coding agent" — they abstract the API call so learners focus on prompt design, not boilerplate.

### run_eval.py

```bash
python scripts/run_eval.py --tutorial 01-jira-summarization
```

What it does:
1. Loads `task.md` as the input data
2. Loads all `prompt_N.txt` files from `prompts/`
3. Substitutes `{{TICKET}}` or `{{INPUT}}` placeholder with task content
4. Calls Claude API for each variant (default: Haiku for speed + low cost)
5. Saves each response to `outputs/output_N.txt`
6. Saves a `run_summary.json` with token counts and word counts
7. Prints a live preview panel for each variant as it completes

**Flags:**
- `--model`: override the default model (e.g. `--model claude-sonnet-4-6` for harder tasks)
- Default model is `claude-haiku-4-5-20251001` — fast, cheap, ~$0.01 per full tutorial run

### compare.py

```bash
python scripts/compare.py --tutorial 01-jira-summarization
```

What it does:
1. Loads `rubric.json` and all `output_N.txt` files
2. Calls Claude to score each output against each rubric criterion
3. Prints a Rich-formatted comparison table (ranked by total score)
4. Prints one-sentence reasoning per variant
5. Highlights the winner
6. Saves all scores to `outputs/scores.json`

**Flags:**
- `--no-ai`: switch to manual scoring mode (prompts for scores in the terminal) — useful offline
- `--model`: override scoring model

### Example terminal session

```
$ python scripts/run_eval.py --tutorial 01-jira-summarization

prompt-eval-lab — Tutorial: 01-jira-summarization
Model: claude-haiku-4-5-20251001
Found 4 prompt variants

╭─ Variant 1 — prompt_1.txt ───────────────────────────────────╮
│ The ticket describes a silent payment failure for inter-      │
│ operator transfers when the operator balance drops below...   │
╰───────────────────────────────────────────────────────────────╯
  Words: 87 | Tokens: 312

[... variants 2, 3, 4 ...]

✓ All variants complete. Outputs saved to tutorials/01-jira-summarization/outputs
Total tokens used: 1,240 | Estimated cost: $0.0003

Next step: python scripts/compare.py --tutorial 01-jira-summarization

$ python scripts/compare.py --tutorial 01-jira-summarization

╭──────────────────── Prompt Variant Comparison ────────────────────╮
│ Rank │ Variant   │ Accuracy │ Completeness │ Conciseness │ Total  │
│  1   │ Variant 3 │    5     │      5       │      4      │ 14/15  │ ← green
│  2   │ Variant 4 │    5     │      4       │      5      │ 14/15  │
│  3   │ Variant 2 │    4     │      5       │      3      │ 12/15  │
│  4   │ Variant 1 │    3     │      3       │      4      │ 10/15  │
╰───────────────────────────────────────────────────────────────────╯

Scoring rationale:
  Variant 3: Structured format forced completeness; slightly verbose on impact.
  Variant 4: Few-shot example locked in the right style; slight over-fitting.
  Variant 2: Role-play improved tone but added unnecessary detail.
  Variant 1: Too open-ended; model chose its own structure.

╭─ Result ──────────────────────────────────────────────────╮
│ Winner: Variant 3                                          │
│ Score: 14/15                                              │
│ Structured format forced completeness; slightly verbose.   │
╰────────────────────────────────────────────────────────────╯
```

---

## 4. Example Tutorial Walkthrough — Tutorial 01

**Task:** Summarise a Jira bug ticket (UMB-4821, silent payment failure for inter-operator transfers)

**Why this task:**
- It's a real scenario from a transit tech platform
- It has two distinct audiences (non-technical stakeholder vs. developer) — so different prompts will genuinely perform differently
- The input is complex enough that "just summarise it" will produce weak output

**The 4 prompt variants and what they test:**

| # | Approach | Hypothesis |
|---|---------|-----------|
| 1 | `Summarise this Jira ticket: {{TICKET}}` | Baseline — how does the model interpret with no guidance? |
| 2 | Role + audience + length constraint | Does framing for the audience improve relevance? |
| 3 | Explicit output format (Problem / Impact / Fix / AC) | Does forcing structure improve completeness? |
| 4 | Few-shot example (worked example before real input) | Does one example lock in the right pattern? |

**Expected winner:** Variant 3 or 4 — structured format and few-shot examples consistently outperform role-only prompts on extraction tasks. The learner should discover this themselves, not be told.

**The rubric before running:**
```json
{
  "criteria": [
    { "name": "accuracy", "max_score": 5 },
    { "name": "completeness", "max_score": 5 },
    { "name": "conciseness", "max_score": 5 },
    { "name": "audience_fit", "max_score": 5 }
  ]
}
```

**Reflection prompt:**
> "Variant 3 won on completeness because the explicit format forced the model to address each section. Variant 1 was the most concise but missed the acceptance criteria entirely. The hardest tradeoff was audience_fit vs. completeness — the developer-format prompt scored high on completeness but low on non-technical accessibility."

This is the kind of reasoning that goes in `reflection.md` and belongs in your portfolio.

---

## 5. Scalability and Next Steps

### Adding tutorials (solo)

One new tutorial per concept. Suggested sequence:

| # | Concept | Task |
|---|---------|------|
| 03 | Chunking strategies | Q&A over a single PDF |
| 04 | Chain-of-thought | Debug a failing test case |
| 05 | Mini eval harness | Measure pass rate across 10 inputs |
| 06 | Agent tool use | 3-step agent: read ticket → summarise → draft reply |
| 07 | Cost vs quality | Same task on Haiku vs Sonnet vs Opus |
| 08 | RAG retrieval quality | Compare chunking strategies on your own docs |

Each tutorial adds one self-contained folder. The scripts work unchanged.

### Making it community-friendly

When ready to open contributions:

1. Add a `CONTRIBUTING.md`:
   - One tutorial per PR
   - Must include a real-world task, 4 starter prompts, and a rubric
   - Reflection is optional but encouraged

2. Add a GitHub issue template for "Tutorial Proposals" with fields:
   - Concept being taught
   - Real-world task
   - Why the 4 variants will produce meaningfully different outputs

3. Add a `.github/ISSUE_TEMPLATE/tutorial_proposal.md`

### Making it a portfolio asset

Each completed tutorial folder is already portfolio-ready:
- `task.md` shows the problem domain
- `prompts/` shows your prompt design thinking
- `rubrics/rubric.json` shows you defined success criteria before testing
- `outputs/scores.json` shows empirical results
- `reflection.md` shows metacognitive reasoning

For consulting work: point clients to specific tutorials that match their domain. A client in logistics sees the Jira summarisation tutorial and immediately understands the value of systematic prompt testing over guesswork.

---

## Constraints and Scope

- **No web app.** Two Python scripts + a terminal. Works on any machine with Python 3.9+.
- **No heavy eval framework.** Claude scores Claude's outputs. Good enough for learning; for production evals, graduate to frameworks like `promptfoo` or `ragas`.
- **Default model is Haiku.** Running all 4 variants + scoring costs ~$0.01. Learners can switch to Sonnet for harder tasks.
- **Each tutorial under 30 minutes.** If it takes longer, the task is too complex — split it.
