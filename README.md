# ai-teach-skills

Skills that make AI assistants teach the way people actually learn.

AI explanations often feel clear in the moment and are forgotten soon after. Research on learning shows why: a fluent explanation produces a feeling of understanding, while durable learning comes from retrieval, self-explanation, practice with feedback, and spaced review. Studies of AI tutors show the same pattern. Unrestricted chatbot help can raise practice scores and still lower exam scores, while tutors designed around learning science improve learning.

The skills in this repository encode those findings as concrete rules for an AI tutor. The design rationale and references are in [PAPER.md](PAPER.md).

## Skills

| Skill | What it does |
|---|---|
| [`learning-coach`](skills/learning-coach/SKILL.md) | Tutors university course material in short chunks, with check questions, attempts before explanations, a hint ladder instead of answers, step-level feedback, and spaced retrieval for review. |

## Install

**Claude apps (claude.ai / desktop):** upload `skills/learning-coach/SKILL.md` as a custom skill, or zip the `learning-coach` folder and upload it.

**Claude Code:** copy the folder into your skills directory:

```bash
mkdir -p ~/.claude/skills
cp -r skills/learning-coach ~/.claude/skills/
```

**Other assistants:** paste the contents of `SKILL.md` into the system prompt or custom instructions.

## Usage

- "Use learning-coach to teach me Laplace transforms." (Learn new material)
- "Here is my working for this question, where did I go wrong?" (Step-level feedback)
- "I'm watching lecture 5, quiz me after each segment." (Lecture companion)
- "My exam is in 3 weeks; here is my weak-item list, let's review." (Spaced relearning)

Expect it to feel harder than asking for an explanation. That effort is the point.

## Scope

Works best for STEM courses with concepts, derivations and problem sets (engineering, mathematics, physics, CS theory). It is less suited to motor skills, open-ended design work, or quick look-ups.

## License

MIT
