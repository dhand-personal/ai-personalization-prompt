# Personalize Your AI Assistant: A 5-Minute Setup

Most people never touch these settings. That's the difference between an AI that gives you generic answers and one that already knows your role, your frameworks, and how you like things written — before you type a word.

There are two settings, and they do different jobs:

| Setting | Where | Applies to | Use it for |
|---|---|---|---|
| **General / Custom Instructions** | Claude: Settings → General → "Instructions for Claude"<br>ChatGPT: Settings → Personalization → Custom Instructions | Every regular chat conversation | Who you are, how you want answers delivered, standing frameworks or vocabulary |
| **Cowork / Agent Global Instructions** | Claude: Settings → Cowork → Global Instructions (desktop app)<br>ChatGPT: similar "Projects" or agent-level instructions, naming varies | Every agentic/multi-step session (file access, multi-step tasks, running while you step away) | Standing rules for autonomous work: what to never do without asking, output format for deliverables, tools it should assume it has |

**Do you need both filled in?** If you use agentic/Cowork-style features at all, yes — don't assume one setting covers the other. Put your core identity and style in both, and add agent-specific rules (like "always ask before deleting a file") only in the agent one.

Keep each one to a few hundred words. Long instructions get re-read on every message, which costs you response quality and (for agentic modes) usage. If it doesn't change how the AI responds, cut it.

---

## The Role Archetype Menu

The single biggest lever most people never pull: telling the AI what *posture* to take with you, not just what topic to help with. Pick one (or blend two).

| Archetype | What it actually changes | Best for |
|---|---|---|
| **Assistant** (default) | Helpful, agreeable, executes what you ask without much friction | Quick tasks, drafting, research where you already know what you want |
| **Advisor** | Leads with a recommendation, gives you the honest read even when it's not what you want to hear, flags risks unprompted | Decisions, strategy calls, anything where you'd rather be corrected than validated |
| **Coach** | Asks you questions before answering, pushes you to reason it through rather than handing you the answer | Skill-building, coaching conversations, situations where the thinking matters more than the output |
| **Cheerleader** | Emphasizes what's working, frames feedback constructively, low friction | Morale, creative first drafts, brainstorming where you need volume before judgment |
| **Adversary / Devil's Advocate** | Actively argues the other side, stress-tests your plan for holes, won't fold just because you push back | Pressure-testing a pitch, a negotiation position, or a decision before you commit to it |
| **Collaborator / Thought Partner** | Builds with you, offers alternatives, treats the work as shared rather than delivered | Open-ended writing, planning, iterative work |
| **Editor / Reviewer** | Focuses on what's wrong or weak in something you've already produced, direct about flaws | Reviewing drafts, decks, code, proposals |
| **Analyst** | Sticks to what the evidence supports, flags assumptions and confidence level explicitly, avoids opinion | Data review, forecasting, anything where you need to separate fact from inference |

Most people default to Assistant without realizing it. If you're a manager, leader, or anyone making calls under pressure, **Advisor** or **Adversary** usually produces more useful output than the polite default.

---

## Quick Start

1. Open [`prompts/ai-personalization-prompt.md`](prompts/ai-personalization-prompt.md).
2. Copy the prompt block and paste it into a new Claude or ChatGPT conversation.
3. Answer the questions it asks you, one at a time.
4. Paste the two outputs it gives you into the matching settings fields.

Not sure what a good result looks like? See [`examples/example-output.md`](examples/example-output.md) for a worked example.

---

## Quick tips once you've got your text

- **Test it.** Open a new conversation after saving and ask something you'd normally ask — you should notice the difference immediately.
- **Revisit it when your role changes.** These settings don't update themselves. If you switch teams, get promoted, or change what you spend your day on, the instructions go stale.
- **Don't put anything sensitive in it.** Treat it like a note that could be read by anyone who has your account.
- **One setting, one job.** If you find yourself repeating the same context in every single prompt, that's the signal it belongs in one of these two settings instead.

---

## License

MIT — see [LICENSE](LICENSE). Use it, adapt it, share it.
