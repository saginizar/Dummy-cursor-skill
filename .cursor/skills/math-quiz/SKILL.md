---
name: math-quiz
description: >-
  Runs a 5-question 9th grade math quiz, scores it, and logs the result to a
  local history file so past scores can be reviewed later, including by day.
  Use when the user asks for a math quiz, to be quizzed on math, to test their
  math skills, or asks to see past quiz results/scores.
---

# Math Quiz

## Running a quiz

When the user asks for a math quiz (e.g. "quiz me", "give me a math quiz",
"test my math"):

1. Generate 5 original questions appropriate for a 9th grader. Pick topics at
   random from: linear equations (solve for x), exponents/powers, basic
   geometry (area, perimeter, Pythagorean theorem), fractions/percentages,
   and simple word problems. Vary topics across the 5 questions — don't
   repeat the same topic twice.
2. Ask the questions **one at a time**, waiting for the user's answer before
   revealing whether it was correct or moving to the next question.
3. After each answer, briefly say whether it was correct. If wrong, show the
   correct answer, then continue to the next question.
4. After all 5 questions, report the final score as "X/5" plus a short
   comment (e.g. encouraging if low, congratulatory if high).
5. Save the result using the logging steps below.

## Logging results

Results are stored in [quiz-log.jsonl](quiz-log.jsonl), one JSON object per
line:

```json
{"date": "2026-07-23", "time": "12:05", "score": 4, "total": 5, "questions": [{"question": "Solve for x: 2x + 3 = 11", "answer": "4", "correct_answer": "4", "correct": true}]}
```

After scoring a completed quiz, append one line to `quiz-log.jsonl` (create
the file first if it doesn't exist) with the current date (`YYYY-MM-DD`) and
time (`HH:MM`, 24h), the score, total (always 5), and the full list of
questions asked with the user's answer, the correct answer, and whether it
was correct.

## Viewing past results

When the user asks to see past scores/results (e.g. "show my quiz results",
"how did I do today", "show my scores for July 20"):

1. Read `quiz-log.jsonl`. If it doesn't exist or is empty, say no quizzes
   have been taken yet.
2. Filter entries by the requested day if one was specified; otherwise show
   all entries grouped by date.
3. Present each day's attempts with their scores, and the average score for
   that day if there were multiple attempts.
