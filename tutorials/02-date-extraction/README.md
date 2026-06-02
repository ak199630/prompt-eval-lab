# Tutorial 02 — Structured Output Reliability
## Task: Extract Key Dates from a Document

**Concept:** Getting a model to return structured data (JSON, tables, lists) sounds easy — until it doesn't. The model might return extra explanation, miss a field, format a date differently, or hallucinate an event. This tutorial measures *how reliably* different prompts produce clean, parseable structured output.

**Time:** ~25 minutes  
**Skill level:** Beginner–Intermediate  
**API cost:** ~$0.02

---

## The concept in 2 minutes

Structured output reliability is about asking: if I run this prompt 10 times on similar inputs, how often does it return exactly what I asked for — in the format I asked for, with the right fields, without hallucination?

This matters whenever you're building pipelines. A broken JSON response crashes your parser. A missing field corrupts your database. A hallucinated date misleads your user.

You have two tools: **prompt design** (tell the model exactly what to return) and **output validation** (check what it returned). This tutorial focuses on prompt design.

---

## Your task

The input is a project brief with dates scattered throughout in different formats. Extract them all into a clean JSON array.

Each date entry should have:
- `event`: what happened
- `date`: in ISO 8601 format (YYYY-MM-DD)
- `type`: one of `deadline`, `milestone`, `meeting`, `review`

---

## Step 1 — Read the input

```bash
cat tutorials/02-date-extraction/task.md
```

## Step 2 — Write your 4 prompt variants

Each variant should try a different approach to getting clean JSON:
- Variant 1: Ask for JSON with no other instructions
- Variant 2: Show the exact schema you want
- Variant 3: Tell it what NOT to do (no explanation, no markdown, dates must be ISO 8601)
- Variant 4: Use a system-style instruction + few-shot example of one correct entry

## Step 3 — Define your rubric

Key criteria for this task:
- **parseable**: is the output valid JSON? (yes/no)
- **completeness**: how many of the 8 dates in the doc did it find?
- **format_accuracy**: are all dates in ISO 8601?
- **no_hallucination**: did it invent any dates not in the document?

## Step 4 — Run the eval

```bash
python scripts/run_eval.py --tutorial 02-date-extraction
```

## Step 5 — Score and compare

```bash
python scripts/compare.py --tutorial 02-date-extraction
```

## Step 6 — Reflect

1. Which variant produced the most parseable JSON?
2. Did any variant hallucinate a date?
3. What's the minimum prompt instruction set you'd use in production?
4. How would you validate this output programmatically (hint: `json.loads()` + schema check)?
