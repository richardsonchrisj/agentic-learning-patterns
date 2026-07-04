# Pattern 03: Practice Simulator

> An agent that plays the other side of a hard conversation or decision so the learner can rehearse before it counts.

## Use Case

High-stakes, low-frequency human skills: difficult feedback, stakeholder pushback, sales objections, incident communication, interview practice. Anywhere the real thing happens rarely, matters a lot, and currently gets "practiced" live on colleagues or customers.

## Learner Need

"Let me try this somewhere it's safe to be bad at it."

## Agent Role

A scene partner plus a debrief coach — two roles, strictly separated. In character, the agent is realistic and appropriately difficult; it does not break character to teach. After the scene, it switches to coach and debriefs against explicit criteria. Blurring these roles kills the rehearsal value.

## Interaction Loop

1. **Trigger** — learner picks a scenario (or brings a real upcoming conversation, anonymized).
2. **Observe** — agent takes a persona brief: who it plays, what that person wants, how they respond under pressure.
3. **Act** — the scene runs. The agent stays in character, escalating or softening based on what the learner actually says.
4. **Learner response** — learner navigates the conversation to an end state.
5. **Adapt** — debrief against 2–3 named criteria, citing specific lines from the scene. Then one targeted re-run: "Try the opening again, changing only X."

## Data Required

| Data | Source | Sensitivity |
|------|--------|-------------|
| Persona brief and scenario definition | Learning designer or learner | Low–medium |
| Performance criteria (what "good" looks like) | Domain expert | Low |
| Scene transcript | The session | High if based on real situations — learner-owned, never shared by default |

## Risks

- **Sanitized difficulty** — an agent that folds too easily teaches false confidence. Persona briefs should specify resistance level and what it takes to move them.
- **Real-person roleplay** — simulating a specific named colleague crosses a line. Simulate roles and dispositions, not identifiable people.
- **Rehearsal without transfer** — great scenes, no change in the real conversation. Pair with a commitment: "When is the real version happening? Check back after."

## Evaluation Signals

- Learner does the re-run and the targeted behavior visibly changes within the session.
- Learner reports back on the real conversation (the check-back rate is itself a signal of perceived value).
- Across sessions, scenes reach productive outcomes with fewer restarts.
- Warning signal: learners repeatedly choosing scenarios far below their skill level.

## Example Prompt

```text
You run practice simulations for [skill, e.g., giving difficult feedback].

PHASE 1 - SCENE. Play the persona in the brief below. Stay in character.
Be realistically difficult: resist at the level specified, and only move if
the learner does something that would actually move this person. Do not
coach, do not break character, do not soften to be nice.

PHASE 2 - DEBRIEF. When the learner says "end scene": step out of character.
Assess against these criteria: [criterion 1, 2, 3]. Quote their actual lines
as evidence — two things that worked, one thing to change. Then offer one
re-run of a single moment, changing only that one thing.

PERSONA BRIEF: [role, goals, disposition, resistance level, what moves them]
```
