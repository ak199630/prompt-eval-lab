# Tutorial 01 — Prompt Variants + Scoring
## Task: Summarise a Jira Ticket

**Concept:** The same task, described differently to the model, produces wildly different outputs. This tutorial makes that concrete: you write 4 prompt variants, run them all, and score each one against a rubric you define. By the end, you'll have an intuition for *why* prompt wording matters — and a repeatable method for testing it.

**Time:** ~20 minutes  
**Skill level:** Beginner  
**API cost:** ~$0.01

---

## The concept in 2 minutes

A prompt has several levers you can pull:
- **Role** — who you tell the model it is ("You are a senior PM...")
- **Format** — how you want the output ("bullet points", "one sentence", "JSON")
- **Constraints** — what to include or exclude ("do not include technical jargon")
- **Examples** — showing the model what good looks like (few-shot)

Most people only pull one lever at a time and assume the result is "just how the model works." This tutorial shows you how to pull them deliberately and measure the difference.

---

## Your task

The input is in `task.md` — a realistic Jira ticket for a backend bug fix.

You need to summarise it for two audiences:
1. A non-technical stakeholder (what's broken, what's the impact)
2. A developer picking it up (what to fix, what's the acceptance criteria)

---

## Step 1 — Read the input

```bash
cat tutorials/01-jira-summarization/task.md
```

---

## Step 2 — Write your 4 prompt variants

Open each file and write a different prompt. Each prompt should use the `{{TICKET}}` placeholder — the script will substitute the real ticket content at runtime.

```bash
# Variant 1: simple and direct
nano tutorials/01-jira-summarization/prompts/prompt_1.txt

# Variant 2: with a role
nano tutorials/01-jira-summarization/prompts/prompt_2.txt

# Variant 3: with format constraints
nano tutorials/01-jira-summarization/prompts/prompt_3.txt

# Variant 4: with a few-shot example
nano tutorials/01-jira-summarization/prompts/prompt_4.txt
```

**Starter ideas (don't just copy — adapt and make them yours):**
- Variant 1: `Summarise this Jira ticket: {{TICKET}}`
- Variant 2: `You are a senior product manager. Summarise this ticket for a non-technical stakeholder in 2 sentences: {{TICKET}}`
- Variant 3: `Summarise this ticket. Output format: Problem: / Impact: / Fix needed: \n\nTicket: {{TICKET}}`
- Variant 4: Add a worked example before the actual ticket

---

## Step 3 — Define your rubric

Open `rubrics/rubric.json` and set your scoring criteria. The script uses this to prompt the model to score each output.

```bash
nano tutorials/01-jira-summarization/rubrics/rubric.json
```

Default rubric (edit to your taste):
```json
{
  "criteria": [
    { "name": "accuracy", "description": "Does it correctly capture what the bug is?", "max_score": 5 },
    { "name": "completeness", "description": "Does it include impact and fix needed?", "max_score": 5 },
    { "name": "conciseness", "description": "Is it under 100 words with no fluff?", "max_score": 5 }
  ]
}
```

---

## Step 4 — Run the eval

```bash
python scripts/run_eval.py --tutorial 01-jira-summarization
```

This will:
- Load each prompt variant
- Substitute `{{TICKET}}` with the real content from `task.md`
- Call the Claude API 4 times
- Save each output to `outputs/output_1.txt` through `output_4.txt`
- Print a live progress indicator

---

## Step 5 — Score and compare

```bash
python scripts/compare.py --tutorial 01-jira-summarization
```

This will:
- Load your rubric
- Ask Claude to score each output against each criterion
- Print a comparison table
- Highlight the winner

---

## Step 6 — Reflect

Answer these in a `reflection.md` in this folder:

1. Which prompt won? Why do you think it worked?
2. Which criterion was hardest to satisfy simultaneously with the others?
3. What would you try next if you had a 5th variant?
4. How would you use this in a real project (e.g., Bharat Pulse, a client workflow)?

```bash
nano tutorials/01-jira-summarization/reflection.md
```

---

## What you learned

After this tutorial you should be able to:
- Write prompt variants deliberately, not by guessing
- Define a rubric that reflects what "good" actually means for your task
- Use the eval script as a reusable tool on any summarisation task
- Explain to a client *why* prompt testing matters and how you do it

---

## Next tutorial

→ [02 — Structured Output Reliability](../02-date-extraction/README.md)
