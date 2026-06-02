# How to Add a New Tutorial

## 1. Create the folder structure

```bash
mkdir -p tutorials/XX-your-tutorial-name/{prompts,outputs,rubrics}
```

## 2. Create these files

| File | Purpose |
|------|---------|
| `README.md` | Concept explanation + step-by-step instructions |
| `task.md` | The input data the model will work with |
| `prompts/prompt_1.txt` through `prompt_4.txt` | Starter prompt variants (use `{{INPUT}}` as placeholder) |
| `rubrics/rubric.json` | Scoring criteria (copy from `templates/rubric_template.json`) |

## 3. README structure

Your tutorial README should have these sections:

```markdown
# Tutorial XX — [Concept Name]
## Task: [What the model does]

**Concept:** 2-minute explanation of the concept
**Time:** ~X minutes
**API cost:** ~$X.XX

## The concept in 2 minutes
[Explain the concept simply]

## Your task
[Describe the task]

## Step 1 — Read the input
## Step 2 — Write your 4 prompt variants
## Step 3 — Define your rubric
## Step 4 — Run the eval
## Step 5 — Score and compare
## Step 6 — Reflect

## What you learned
[3–4 bullet points of takeaways]

## Next tutorial
```

## 4. Prompt variant design guide

Each of your 4 variants should test a **different lever**:

| Variant | What to vary |
|---------|-------------|
| 1 | Bare minimum prompt — just the task |
| 2 | Add a role ("You are a...") |
| 3 | Add output format constraints |
| 4 | Add a few-shot example |

## 5. Good task characteristics

A good tutorial task should be:
- **Real-world** — something you'd actually build or consult on
- **Measurable** — you can define clear criteria for good vs bad output
- **Self-contained** — the input data fits in a single file
- **Fast** — model should respond in under 10 seconds

Good examples: summarisation, extraction, classification, transformation, Q&A over a document.

## 6. Run it

```bash
python scripts/run_eval.py --tutorial XX-your-tutorial-name
python scripts/compare.py --tutorial XX-your-tutorial-name
```
