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

### 1. Self-improving loop

![Self-improving analyst workflow](hw5_workflow.png)

The analyst starts with the provided initial instructions, which are first evaluated on the check set. In each round, the analyst answers the learn set, and all mistakes with a valid numerical answer are collected. The optimizer LLM receives the current instructions, reports, questions, incorrect answers, and correct answers. Its prompt asks it to identify recurring causes of errors, compare possible interpretations against numerical evidence, confirm rules with multiple examples where possible, and preserve useful existing rules. A new instruction is accepted only if its check accuracy is strictly higher than that of the current best instruction. Empty or unchanged rewrites are rejected without evaluation. The loop stops after at most five rounds, when check accuracy reaches 100%, or when no usable learning mistakes remain. The original analyst uses one LLM call per question, returning a numerical answer in JSON format.

### 2. Experimental results

![Check accuracy across optimization rounds](hw5_check_accuracy.png)

| Stage                | Learn accuracy before rewriting | Check accuracy | Decision |
| -------------------- | ------------------------------: | -------------: | -------- |
| Initial instructions |                               — |            56% | Baseline |
| Round 1              |                           57.5% |            71% | Accepted |
| Round 2              |                           65.0% |            76% | Accepted |
| Round 3              |                           77.5% |           100% | Accepted |

The final test accuracy was 100% (100/100).
The complete run took 2.8 minutes and used 643 model calls during improvement.

### 3. Analysis of learned instructions

The final instructions are available in [best_instructions.txt](best_instructions.txt).

The first round identified percentage changes and annualized growth rates. The second round added rules for absolute changes and changes in shares, but omitted the earlier explicit rule for ordinary “change in” questions. The third round restored that rule while retaining the other conventions. This illustrates why candidate instructions must be validated rather than automatically accepted.

| Question type                              | Learned house style                                          |
| ------------------------------------------ | ------------------------------------------------------------ |
| Change in a line item                      | Signed percentage change: (later - earlier) / earlier × 100  |
| Growth over multiple years                 | Annualized compound growth rate: ((later / earlier)^(1/n) - 1) × 100, where n is the number of annual intervals |
| By how much did an item increase/decrease? | Absolute change in the table's units; a decrease is reported as a positive magnitude |
| Change in X as a share of Y                | Difference between the later and earlier shares in percentage points, rather than the relative percentage change of the shares |

The instructions also learned to use the exact rows and years, preserve the signs and units, and avoid premature rounding. They did not introduce specific new formulas for average or ratio questions; the analyst handled these correctly on the public test set.

No incorrect learned rule was observed on this run's check or test questions. However, the rules may not address every edge case.
### 4. Remaining test errors

There were no incorrect answers among the 100 questions in `results.csv`. Therefore, no remaining test error can be reported for this run.

One example of a small numerical difference is question T010, “What was the ratio of Non-U.S. DB plans to DC plans in 2019?” The analyst returned 0.2336538462, whereas the reference answer was 0.2337. The difference is approximately 0.00004615 and is consistent with rounding the model's answer to four decimal places. It falls within the scoring tolerance and is correctly classified as a correct answer, not a failure.

## Reflection

[Human-AI Collaboration — Reflection](FTEC%205660%20HW5.pdf)