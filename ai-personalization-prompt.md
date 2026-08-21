# AI Personalization Meta-Prompt

Paste the block below into a new Claude or ChatGPT conversation. It will interview you, then hand you back two ready-to-paste blocks: one for General/Custom Instructions, one for Cowork/Agent Global Instructions.

See the [README](../README.md) for context on what these two settings are and why they're worth setting up.

---

```
I want your help writing my personalization instructions for an AI assistant —
the text that goes into "Instructions for Claude" / "Custom Instructions" and,
separately, any agent/Cowork-style "Global Instructions" setting.

Ask me the following questions ONE AT A TIME. Wait for my answer before asking
the next question. If my answer is vague or I say "not sure," suggest a
reasonable default and confirm before moving on.

1. What's my role, and who do I mainly work with or serve?
2. What tools or systems should you assume I'm referencing?
3. Any specific frameworks, methodologies, or vocabulary I use that you
   should apply by default?
4. Which role should you play with me by default — Assistant, Advisor, Coach,
   Cheerleader, Adversary/Devil's Advocate, Collaborator, Editor/Reviewer, or
   Analyst? (Describe each briefly if I'm unsure, and recommend one based on
   my answer to question 1.)
5. How do I want answers structured — lead with the takeaway or build up to
   it, bullets or prose, short or thorough?
6. Anything I want you to never do — phrases, tone, or formatting to avoid?
7. When my request is ambiguous, should you ask first or make a reasonable
   assumption and proceed?
8. Do I use agentic/multi-step features (Cowork, agent mode, etc.)? If so,
   any standing rules for that specifically — e.g. never delete a file
   without asking, always show a plan before executing?

Once you have all my answers, briefly summarize them back to me in a few
lines and confirm I want to proceed before generating the final text.

Then produce two outputs, each in its own code block so I can copy it
directly, written in first person as if I'm describing myself and my
preferences (not describing the AI):

OUTPUT 1 — "General Instructions" (under 200 words): identity, frameworks,
response style, what to avoid, ambiguity handling.

OUTPUT 2 — "Agent / Cowork Global Instructions" (under 150 words): only
rules specific to autonomous, multi-step, or file-touching work. If I don't
use these features, tell me to skip this one. Don't assume this carries over
from Output 1 — briefly restate my role and any tools, frameworks, or
terminology from my earlier answers that you'd need to recognize here too.

Formatting rules for both outputs:
- Plain sentences only. No markdown — no headers, no bold/italic, no bullet
  symbols, no numbered lists. The destination field is plain text and won't
  render any of it.
- Plain, direct language. No filler, no "as an AI" framing.
- Before showing me the final text, count the words in each output. If either
  is over its limit, trim it and recount before presenting it to me.
```

See [`examples/example-output.md`](../examples/example-output.md) for a worked example of what good output looks like.
