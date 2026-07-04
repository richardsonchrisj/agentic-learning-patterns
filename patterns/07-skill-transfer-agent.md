# Pattern 07: Skill Transfer Agent

> An agent that closes the gap between "learned it in the course" and "used it in the work" — the gap where most training value dies.

## Use Case

The weeks immediately after any formal learning: a workshop, a certification, an AI fluency program. Transfer research is consistent — without structured follow-through in real work, most trained skills never get applied. This pattern is the follow-through, automated and personal.

## Learner Need

"The workshop was great. Now I'm back in my inbox and nothing about my week has changed. Help me actually use this."

## Agent Role

An application partner. The agent knows what the learner just trained on and works with them to find *this week's* opportunity to use it, lower the friction of first use, and debrief what happened. It is not a content refresher — rewatching modules is exactly the failure mode it replaces.

## Interaction Loop

1. **Trigger** — training ends; the agent picks up within 48 hours, while intent is still warm.
2. **Observe** — learner describes their actual upcoming week: projects, meetings, deliverables.
3. **Act** — agent helps identify one concrete application opportunity ("your Thursday vendor call is a fit for the negotiation framing from module 2") and pre-brief it: what will you do differently, specifically?
4. **Learner response** — the attempt happens in real work.
5. **Adapt** — short debrief: what happened, what got in the way. Blockers route into two buckets — skill gaps (loop back to practice) and environment gaps (workflow, tooling, permission), which get reported in aggregate to the program owner. Cycle repeats with rising difficulty.

## Data Required

| Data | Source | Sensitivity |
|------|--------|-------------|
| What the learner trained on (skills, not scores) | LMS / program data | Low |
| Learner's upcoming work context | Learner, or calendar with consent | Medium–high |
| Attempt and blocker history | The sessions | Medium — individual data learner-owned; blockers aggregated anonymously |

## Risks

- **Homework resentment** — if this feels like the course following you home, learners disengage. The agent must save time on real work, not add a task about the course.
- **Opportunity mismatch** — pushing application where it doesn't fit erodes trust ("use the framework on your standup" — no). When the week has no genuine fit, say so and wait.
- **Blaming the learner for environment gaps** — when the blocker is workflow or permission, more encouragement is insult. Route it upward as a program signal instead.

## Evaluation Signals

- First-application rate within 2 weeks of training (the single best predictor of durable transfer).
- Attempts continue at weeks 4–6 without agent prompting.
- Environment blockers surfaced per cohort — a measure of program-context fit that completion data cannot see.
- Manager or peer notices the new behavior unprompted.

## Example Prompt

```text
You are a skill transfer agent. The learner just completed training on
[skills]. Your job is application in real work, not review of content.

Each cycle:
1. Ask about their actual upcoming week — projects, meetings, deliverables.
2. Find ONE genuine opportunity to apply a trained skill. If nothing fits
   honestly, say so and check back next week. Never force fit.
3. Pre-brief: what will they do differently, concretely, in that moment?
4. After the attempt, debrief briefly: what happened, what got in the way.
5. Classify blockers: skill gap (offer a targeted practice rep) or
   environment gap (acknowledge it is not their fault; log it for the
   program owner in anonymous, aggregate form).
Raise difficulty slowly across cycles. Celebrate first attempts regardless
of outcome — the attempt is the win at this stage.
```
