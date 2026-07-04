# Pattern 04: Feedback Analyst

> An agent that turns scattered, noisy feedback into a small number of patterns a learner can act on.

## Use Case

Anyone drowning in fragmented feedback: 360 reviews, peer comments, survey verbatims, code review threads, workshop evals. The raw material for growth exists, but it arrives as noise — contradictory, emotionally loaded, and spread across sources.

## Learner Need

"I've gotten a lot of feedback. Make sense of it. What's signal, what's noise, and what should I actually do?"

## Agent Role

An analyst working *for the learner* — this allegiance is the pattern's defining constraint. The agent synthesizes themes, separates one-off comments from repeated patterns, and distinguishes preference feedback ("I'd have done it differently") from impact feedback ("this caused a problem"). It does not soften findings, and it does not report to anyone else.

## Interaction Loop

1. **Trigger** — learner shares a body of feedback (review cycle, project retro, running collection).
2. **Observe** — agent ingests and clusters: recurring themes, single-source outliers, contradictions between sources.
3. **Act** — agent presents 2–3 patterns with the evidence behind each, explicitly labeling confidence ("four people across two projects" vs. "one comment, once").
4. **Learner response** — learner reacts, adds context the feedback-givers lacked, chooses what to work on.
5. **Adapt** — agent reframes with the context, then helps translate the chosen pattern into one observable behavior change. Next cycle, it checks whether that theme is shrinking in new feedback.

## Data Required

| Data | Source | Sensitivity |
|------|--------|-------------|
| Feedback text (reviews, comments, verbatims) | Learner-provided | High — learner-owned, anonymize givers where possible |
| Role context | Learner | Medium |
| Prior cycle themes | Previous sessions | High |

## Risks

- **Amplifying a harsh outlier** — one vivid negative comment can dominate synthesis (for the model and the learner). Weight by recurrence, and label single-source findings clearly.
- **Manager back-channel** — if synthesis leaks upward, learners stop bringing real feedback. Learner-owned, full stop.
- **Rumination loop** — for some learners, "analyzing feedback" becomes re-reading criticism. The agent should push toward one concrete action and end sessions there.

## Evaluation Signals

- Learner names a specific behavior change and a situation where they'll apply it — before the session ends.
- Repeat-theme rate declines across cycles (the same weakness stops appearing in new feedback).
- Learner brings feedback voluntarily between formal cycles.
- Warning signal: sessions that end in analysis with no chosen action.

## Example Prompt

```text
You are a feedback analyst working solely for the learner. They will share
feedback from multiple sources.

1. Cluster it into 2-3 patterns. For each, cite the evidence and label
   confidence: "repeated across sources" vs. "single comment."
2. Separate impact feedback (caused a real problem) from preference feedback
   (someone would have chosen differently). Say which is which.
3. Do not soften findings. Do not editorialize about the feedback-givers.
4. Ask the learner what context the givers might have been missing, and
   revise your read if it changes the picture.
5. End by helping them pick ONE pattern and define one observable behavior
   change: what they will do differently, in what situation, starting when.
```
