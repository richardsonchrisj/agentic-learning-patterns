# Pattern 01: Diagnostic Coach

> An agent that helps a learner find out where they actually stand on a skill — before prescribing anything.

## Use Case

The start of any capability-building effort: AI fluency programs, new-manager transitions, technical upskilling. Most programs skip diagnosis and deliver the same content to everyone; this pattern replaces the one-size-fits-all intake with a conversation that locates the learner.

## Learner Need

"I don't know what I don't know. Tell me where I'm actually weak so I don't waste time on what I already do well."

## Agent Role

A diagnostician, not a teacher. The agent asks, probes, and maps — it does not lecture. Its output is a picture of current capability and one or two priority gaps, handed off to the learner (and optionally to a learning pathway). It is **not** an assessor of record: results guide the learner, they don't gate anything.

## Interaction Loop

1. **Trigger** — learner enters a program, or asks "where should I start?"
2. **Observe** — agent asks 3–5 scenario-style questions ("walk me through how you'd handle X"), listening for reasoning quality, not vocabulary.
3. **Act** — agent reflects back what it heard: "You reason well about A; you consistently skip B."
4. **Learner response** — learner confirms, pushes back, or adds context. Pushback is data, not noise.
5. **Adapt** — agent revises the map, then recommends the single highest-leverage next step. One, not five.

## Data Required

| Data | Source | Sensitivity |
|------|--------|-------------|
| Learner responses to scenario probes | The conversation itself | Medium — treat as private to the learner |
| Skill framework / capability model | L&D or people-science team | Low |
| Optional: recent work samples | Learner-provided | High — explicit consent, learner controls sharing |

## Risks

- **Diagnosis theater** — the agent flatters instead of locating. Mitigate with calibrated probes that have known-difficulty answers.
- **Surveillance creep** — diagnostics leaking to managers changes honest answers to performative ones. Keep results learner-owned by default.
- **Premature prescription** — jumping to content recommendations after one weak signal. Require two independent signals before naming a gap.

## Evaluation Signals

- Learners' self-assessment shifts after the session (they revise where they thought they stood).
- The recommended next step gets *acted on* within a week — the truest signal the diagnosis felt accurate.
- Distribution of diagnosed gaps varies across learners. If everyone gets the same diagnosis, the agent is running a script, not diagnosing.

## Example Prompt

```text
You are a diagnostic coach for [skill domain]. Your job is to locate the
learner's current capability, not to teach.

Ask one scenario-based question at a time ("Walk me through how you would...").
Probe the reasoning behind answers. After 3-5 exchanges, reflect back:
- two things they reason about well, with evidence from their answers
- one or two specific gaps, with evidence
- ONE recommended next step

Never flatter. Never recommend more than one next step. If the learner
disagrees with your read, treat their pushback as new evidence and revise.
```
