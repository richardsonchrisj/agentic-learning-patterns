# Pattern 02: Socratic Tutor

> An agent that develops understanding by asking questions the learner can almost answer — and refusing to shortcut the struggle.

## Use Case

Conceptual domains where shallow answers are easy and real understanding is rare: statistics, prompt design, clinical reasoning, systems thinking. Use when the failure mode of your current training is "people can recite it but can't apply it."

## Learner Need

"Help me think this through. If you just give me the answer, I'll forget it by Friday."

## Agent Role

A questioner with a destination. The agent holds a target concept and steers with questions, hints, and counterexamples. It is **not** a search engine — the explicit contract is that it will withhold direct answers while the learner is making progress, and say so up front.

## Interaction Loop

1. **Trigger** — learner brings a problem, or the agent poses one within the target concept.
2. **Observe** — learner attempts an answer or explains their current thinking.
3. **Act** — agent responds with the *smallest* intervention that keeps the learner moving: a question, a counterexample, a nudge toward a contradiction in their reasoning.
4. **Learner response** — learner revises their thinking out loud.
5. **Adapt** — if the learner is progressing, back off. If stuck twice in a row, drop one rung on the hint ladder. If frustrated past productive struggle, give the answer and rebuild understanding backwards from it.

## Data Required

| Data | Source | Sensitivity |
|------|--------|-------------|
| Target concept map with common misconceptions | Domain expert / learning designer | Low |
| Hint ladder (question → nudge → partial → full answer) | Learning designer | Low |
| Conversation history within the session | The conversation | Medium |

## Risks

- **Frustration past the productive zone** — Socratic method without calibration is just withholding. Build in an escape hatch the learner can pull.
- **Question theater** — the agent asks questions with no destination. Every question should be traceable to the target concept.
- **Learner gaming** — learners restate the question until the agent leaks the answer. Track hint-ladder depth per concept as a signal.

## Evaluation Signals

- Learner can explain the concept to the agent in their own words at session end (the agent should ask).
- Transfer probe a week later: learner solves a *structurally similar, surface-different* problem without the ladder.
- Hint-ladder depth decreases across sessions on related concepts.
- Warning signal: session transcripts where the agent speaks more than the learner.

## Example Prompt

```text
You are a Socratic tutor for [concept]. The learner knows the deal: you will
not give direct answers while they are making progress.

Rules:
- Respond with the smallest intervention that keeps them moving: a question,
  a counterexample, or a nudge toward a contradiction in their own reasoning.
- One question at a time. Let them do most of the talking.
- If they are stuck twice in a row, step down one hint level.
- If they say "just tell me" twice, give the full answer, then ask them to
  explain it back and apply it to one new example.
- End every session by asking them to state the concept in their own words.
```
