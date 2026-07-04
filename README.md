# Agentic Learning Patterns

A pattern library for designing AI coaches, tutors, copilots, and reflective agents for workplace learning.

---

## I. Overview

This repo collects reusable design patterns for **agentic learning systems** — learning experiences where an AI agent plays an active role: diagnosing, coaching, simulating, questioning, or measuring.

Each pattern is a self-contained brief you can hand to a designer, an engineer, or an LLM. It names the learner need, the agent's role, the interaction loop, the data required, the risks, and the signals that tell you whether it's working.

**Who this is for:** learning designers, people scientists, L&D strategists, and engineers building AI-enabled learning inside organizations.

## II. What "Agentic Learning" Means

An agentic learning system is not a chatbot bolted onto a course. It is a system where the AI holds a defined role in a learning loop — it observes something about the learner, acts on that observation, and adapts based on the result. The unit of design is the **loop**, not the conversation.

The distinction matters because most "AI in learning" today is content generation: faster courses, more quizzes. These patterns aim at something different — behavior change in the flow of real work.

## III. The Patterns

| # | Pattern | Core learner need |
|---|---------|-------------------|
| 01 | [Diagnostic Coach](patterns/01-diagnostic-coach.md) | "Where am I actually weak?" |
| 02 | [Socratic Tutor](patterns/02-socratic-tutor.md) | "Help me think, don't tell me the answer." |
| 03 | [Practice Simulator](patterns/03-practice-simulator.md) | "Let me rehearse before it counts." |
| 04 | [Feedback Analyst](patterns/04-feedback-analyst.md) | "Make sense of the feedback I'm getting." |
| 05 | [Manager Coaching Copilot](patterns/05-manager-coaching-copilot.md) | "Help me have better coaching conversations." |
| 06 | [Reflection Journal Agent](patterns/06-reflection-journal-agent.md) | "Help me notice what I'm learning." |
| 07 | [Skill Transfer Agent](patterns/07-skill-transfer-agent.md) | "Help me use this in my actual work." |
| 08 | [Learning Measurement Agent](patterns/08-learning-measurement-agent.md) | "Tell us whether any of this changed behavior." |

## IV. How to Use the Patterns

1. **Start from the learner need, not the technology.** Pick the pattern whose "core learner need" matches your problem.
2. **Adapt the interaction loop** to your context — the loops are deliberately concrete so you can see what to change.
3. **Check the data requirements early.** Most agentic learning projects fail on data access, not model capability.
4. **Steal the evaluation signals.** Every pattern ships with signals that indicate behavior change, not just engagement.
5. **Use the example prompt as a starting point** for prototyping in any capable LLM, then harden it.

To propose a new pattern, copy [`templates/pattern-template.md`](templates/pattern-template.md) and open a pull request.

## V. Why Behavior-Change Measurement Matters

Completion data tells you something happened. It cannot tell you whether capability changed, whether behavior transferred to real work, or whether the work improved. Every pattern in this library therefore includes **evaluation signals** — observable evidence, in the flow of work, that the loop is producing change. If you can't name the signal, you're not ready to build the agent.

## VI. Roadmap

- [ ] Add worked examples (transcripts) for the three most-used patterns
- [ ] Add an anti-patterns file: common agentic learning failures
- [ ] Add evaluation rubrics that pair with [learning-measurement-playbook](https://github.com/richardsonchrisj/learning-measurement-playbook)

## VII. License

MIT — use these patterns anywhere. Attribution appreciated, not required.

---

Chris Richardson — [chrisrichardson.dev](https://chrisrichardson.dev) · [LinkedIn](https://linkedin.com/in/richardsonchrisj)
