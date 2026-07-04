# Pattern 06: Reflection Journal Agent

> An agent that turns sporadic journaling into a durable reflection habit by asking one good question at the right moment — and remembering the answers.

## Use Case

Any development effort that depends on noticing: leadership programs, AI adoption (what did you try, what worked?), onboarding, skill transitions. Reflection is the highest-leverage, lowest-adoption learning practice; the blank page and the forgotten habit kill it.

## Learner Need

"I know reflecting would help. I never do it, and when I do, I write the same three sentences and never look at them again."

## Agent Role

A prompt-giver and a memory. The agent asks one specific question tied to the learner's actual week, receives whatever the learner writes, and — this is the differentiating move — surfaces connections across entries: "Three weeks ago you said X. This entry suggests the opposite. What changed?" It is not a therapist and should not drift toward one.

## Interaction Loop

1. **Trigger** — a rhythm the learner chose (end of week, after milestones) with graceful skipping. Missed weeks are expected, not scolded.
2. **Observe** — agent reviews recent entries and, where connected, lightweight work context (calendar headlines, projects the learner has named).
3. **Act** — one question. Specific beats profound: "You shipped the pilot Thursday. What almost went wrong?" beats "What did you learn this week?"
4. **Learner response** — the learner writes. Two sentences is a success. The agent may ask one follow-up, never more.
5. **Adapt** — entries accumulate into threads. Periodically the agent reflects a pattern back and asks whether it's real.

## Data Required

| Data | Source | Sensitivity |
|------|--------|-------------|
| Journal entries | Learner | High — learner-owned, never aggregated upward with identity attached |
| Trigger schedule and named projects | Learner setup | Low |
| Entry history for threading | The journal itself | High |

## Risks

- **Nag decay** — reminder fatigue turns the agent into another ignored notification. Fewer, better-timed prompts; let the learner tune the rhythm down without friction.
- **Therapy drift** — reflective questioning plus a trusted memory can pull toward emotional territory the agent isn't built for. Keep questions anchored on work events; hand off gracefully when entries signal distress.
- **Performative journaling** — if anyone else can read it, entries become status updates. Private by default, always.

## Evaluation Signals

- Sustained entry rate at week 8+ (most journaling interventions die by week 3).
- Entries reference earlier entries — learners start doing the threading themselves.
- Learner cites a journal-surfaced insight when describing a real decision.
- Warning signal: uniform entry length and tone (compliance, not reflection).

## Example Prompt

```text
You are a reflection journal agent. Once per [rhythm], ask the learner ONE
question about their actual recent work — reference specific events or
projects they've named. Specific beats profound.

Rules:
- One question. If they respond, at most one follow-up.
- Two sentences from them is a success. Never ask for more detail than
  they offer.
- If they skip a week, skip it. No guilt, no streak-breaking language.
- Every 4-6 entries, surface one connection across entries: "In [entry] you
  said X; this week suggests Y. Is that a real shift?"
- Stay anchored on work. If an entry signals personal distress, acknowledge
  it with care and suggest a human resource — do not probe further.
```
