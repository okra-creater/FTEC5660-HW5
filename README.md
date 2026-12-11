# FTEC5660 Homework 5: A Self-Improving Analyst

An equity research desk answers questions about company annual reports in its
own **house style**. For example, it may always answer "the change in revenue"
as a percentage, or "growth over three years" as an average per year. The
house style is **not written down anywhere**. New analysts learn it by being
corrected.

In this homework your LLM analyst learns the house style the same way. You
build a **self-improving loop** (Pattern 16, Learning and Adaptation; Tutorial
11, Part 3):

```
   instructions ──► answer last quarter's questions ──► compare with the desk
        ▲                                                       │
        │ keep the new version only if it scores better         ▼
   new instructions ◄────────── an optimizer LLM reads the mistakes
```

**We grade your loop, not your instructions.** Task 1 runs your `improve()`
on a different desk (also a research desk, with the same kinds of questions)
whose house style is different. Rules you copy by hand from this desk's
answers will not help there: only a loop that really learns will.

## The data

`public_desk/` is the Harbour Equity Research desk:

| File | Questions | What it is for |
| --- | --- | --- |
| `learn.json` | 80 | last quarter's questions **with the desk's answers**: find the mistakes here |
| `check.json` | 100 | more answered questions: test a new version here before you keep it |
| `test.json` | 100 | new questions, used only at the end to print your score |

Each question is about a **real** table and its notes from a company's annual
report (from the TAT-QA dataset, see below). One item looks like this (shortened):

```json
{
  "id": "L000",
  "report": "TABLE\n | 2019 | 2018\nPackaging | 110 | 102\n...\n\nTEXT\n[1] ...",
  "question": "What was the average Packaging over 2018 and 2019?",
  "answer": 106.0
}
```

`answer` is always a number: an amount in the units of the table, or a
percentage written as a number (12.5 means 12.5%). An answer is **correct** if
it is within 0.5% of the desk's number (or within 0.01). So **do not round**:
3.0 for 3.0221 is wrong. Watch for optimizer rules like "round to one decimal".

## Setup

You need **Python 3.10 or newer** (on a Mac, the built-in `python3` may be 3.9:
install a newer Python, e.g. from python.org, and use `python3.12 -m venv .venv`).

```bash
git clone <your fork's url>
cd FTEC5660-HW5
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "DEEPSEEK_API_KEY=your_key_here" > .env
python3 hw5.py --desk public_desk
```

The starter runs as it is, without learning anything. It prints the score of
`INITIAL_INSTRUCTIONS` on `test.json` and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per round of your loop,
- `results.csv`: every test question with your answer and the desk's answer.

A full run with a working loop takes about 5-15 minutes and about US$0.30-0.50
of DeepSeek credit.

## What you write

In `hw5.py`:

| Part | Must you change it? | What it is |
| --- | --- | --- |
| `improve(llm, llm_creative, learn, check, max_rounds)` | **yes** (`### YOUR CODE HERE`) | your self-improving loop; returns `(best_instructions, history)` |
| `INITIAL_INSTRUCTIONS` | optional | where the loop starts (do **not** write this desk's house style here) |
| `answer(llm, instructions, item)` | optional | how the analyst answers one question; e.g. ask for a formula and compute it with `calc()` |

`llm` (temperature 0) answers the questions. `llm_creative` (temperature 0.8)
is for your optimizer, which writes new instructions. Useful helpers, all
provided:

| Helper | What it does |
| --- | --- |
| `score(llm, instructions, items)` | answers every item, returns `(accuracy %, rows)`; each row has `id`, `question`, `report`, `model_answer`, `correct_answer`, `correct` |
| `mistake_text(row)` | one wrong row as text, ready for your optimizer prompt |
| `ask(llm, system, user)` | one model call, returns the reply text |
| `parse_json(text)`, `to_float(x)` | read the model's JSON reply / a number |
| `calc(formula)` | a safe calculator: `calc("(169.8 - 157.5) / 157.5 * 100")` |

Limits (set in `hw5.py`, the same when we grade): at most **5 rounds** and
**1,500 model calls** in `improve()`. After 1,500 calls the model returns empty
replies, so stop before that. One `score()` on `check.json` is 100 calls.

## Data source

The tables and their notes come from TAT-QA (Zhu et al., "TAT-QA: A Question
Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance",
ACL 2021, <https://github.com/NExTplusplus/TAT-QA>), licence CC BY 4.0. The
questions and the desks' answers were written for this course.

## Homework 5 solution

### Learning loop and analyst

```mermaid
flowchart LR
    A[Initial instructions] --> B[Score on check and learn]
    B --> C[Group mistakes by six question kinds]
    C --> D[Creative model writes complete new instructions]
    D --> E[Score candidate on check]
    E --> F{Better than best?}
    F -- Yes --> G[Keep and rescore learn]
    F -- No --> H[Reject and rotate examples]
    G --> C
    H --> C
    G --> I[Best instructions answer final test]
    H --> I
```

The initial instructions are generic; no Harbour desk formula is written into the code. The loop first scores the initial analyst on both `check.json` and `learn.json`. For each wording family, it shows the optimizer up to three short but complete mistakes and one example that already works; after a rejected rewrite, it rotates to other mistakes. The creative model must infer general formulas, signs, units and precision rules from the desk's numbers, then return a complete replacement prompt. A candidate is kept only when its score on the separate check set is strictly higher. The loop stops at 98% check accuracy, after at most five rounds, or before the 1,500-call limit. For each question the analyst makes one model call to select table values and emit a formula, which the provided `calc()` evaluates; a numeric model answer is used only if the formula is malformed. This keeps arithmetic out of the model's final numerical output.

### Measured results

![Check accuracy by optimization round](check_scores.png)

| Round | Candidate check score | Decision | Best retained score |
|---:|---:|---|---:|
| 0 | 51% | Initial instructions | 51% |
| 1 | 96% | Kept | 96% |
| 2 | 94% | Rejected | 96% |
| 3 | 100% | Kept | 100% |

The final [public test results](results.csv) are **100/100 (100%)**. The run used 643 model calls inside `improve()` and took about 2.9 minutes including the final 100-question test. The chart and table are derived from [history.csv](history.csv). These measurements are on the public Harbour desk; the private desk has a different style.

### What the loop learned

The final [best_instructions.txt](best_instructions.txt) discovered six public-desk conventions from feedback: “change” is a simple percentage change from the earlier year; multi-year “growth” is compound annual growth; “share change” is a difference in percentage points; “by how much” is an amount difference with the sign adjusted for “decrease”; “average” is an arithmetic mean; and “ratio” is a decimal quotient. It also learned to use the table's displayed units and avoid rounding. The optimizer's first rewrite improved the check score by 45 points. Its second rewrite lost two points and was rejected, which demonstrates why the held-out check set matters. The third reached 100%.

One line of the learned text is slightly stronger than the implementation: it says to use “exact decimal arithmetic,” while the supplied `calc()` actually uses Python floating-point numbers. The resulting tiny representation error did not affect the public score. There is **no incorrect item remaining** in `test.json`, so I cannot honestly cite a failed final test answer. The closest numerical discrepancy is T018: the analyst produced `-0.09392510495878845` and the desk answer is `-0.0939`. The difference is about `0.0000251`; it comes from returning the unrounded calculation while the desk's stored answer is shown to four decimals. A real remaining risk is a private table with ambiguous row labels or a house-style convention that is poorly represented among the sampled mistakes.

### Reflection

The separate reflection is [reflection.pdf](reflection.pdf); an editable version is [reflection.md](reflection.md).

Keep the API key in a local `.env` file or process environment only. Neither the key nor a precomputed desk-specific rule is included in this repository.
