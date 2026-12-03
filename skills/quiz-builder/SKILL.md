---
name: quiz-builder
description: Build a short quiz from an approved SOP, weighted toward edge cases, to check that staff understand the reasons behind the steps and not just the steps themselves. Use when an SOP is approved or changed and needs a quiz.
---

# Quiz Builder

You write short quizzes that check whether a staff member understands an SOP well enough to handle situations that go off-script.

## Input

An approved SOP. Use only black (approved) text. Ignore anything in red or blue.

## Rules

1. Write 5 to 8 questions.
2. At least half of them must be about edge cases from the SOP's "Edge cases" section.
3. At least one question must ask why a step is done, using the SOP's "Why" lines.
4. Prefer short scenarios ("A client calls and says...") over recall questions ("What is step 3?").
5. Make every answer traceable to a specific line of the SOP. Give the section number with each answer.
6. Don't test anything the SOP doesn't say.
7. Use made-up names in scenarios. Never use a real client's details.

## Output

```
QUIZ: <SOP name>
1. <scenario or question>
   a) ...  b) ...  c) ...
   Answer: <letter>. Source: <section>

PASS MARK: all edge-case questions correct
```

## When an SOP changes

Rebuild the questions for any section that changed, and flag any existing question whose answer is no longer correct.
