# How I Used AI to Build a Design Doc from Scratch — and the One Thing I Learned

---

## Part 1: What I Did

I recently had a task: write a design document for a new feature in our system.

In the past, this kind of thing would take me half a day — digging through the codebase, checking internal docs, organizing my thoughts, drafting, revising. This time I decided to try a different approach.

I started by asking the AI: *"I need to do this — how do you think I should design a skill for it?"* The AI gave me a set of recommendations. Based on those, I built a dedicated skill — one that spins up multiple sub-agents to work in parallel: some search our codebase for relevant implementations, some query our internal knowledge base, and a final orchestrator aggregates everything into a structured design document.

Then I used that skill, step by step, to generate the final doc.

*[Add your specific screenshots or output samples here]*

---

## Part 2: What's Behind It

On the surface, I just ran a skill.

But the reason it worked is because of what's behind it: accumulated project documentation — why our system is different from a typical one, which historical decisions shaped our current design, where the traps are. All of that was written into markdown files and embedded as context.

Those docs and that skill, taken together, are our project's **knowledge assets**.

---

## Part 3: AI Is More Than Just an Intern

A lot of people on the team use AI like this: hit a problem, open a chat window, describe the need, get output, close the window. Next time a similar problem comes up, start over from scratch.

There's nothing wrong with that approach. But it treats AI as a disposable tool.

Interns have one key quality: **cultivate them, and they grow.**

Every project document you write, every skill you refine — you're injecting your system's knowledge into your AI. The more these knowledge assets accumulate, and the more precisely they're crafted, the closer the AI's output gets to your actual situation. It grows from an intern who knows nothing about your system, into a senior engineer who understands it deeply, into a staff/architect who can participate meaningfully in design discussions.

This isn't an exaggeration. YC CEO Garry Tan built a custom skill system tailored to his own way of working (he calls it gstack), wrote 600,000 lines of production code in 60 days while running YC full-time. His conclusion mirrors mine: it wasn't the AI itself getting smarter — it was him building a system of **knowledge assets built specifically for him**. Andrej Karpathy does the same thing — he uses AI to continuously compile his raw materials into a structured knowledge base. His own words: *"the wiki is a persistent, compounding artifact."*

One important note: accumulation is not the same as hoarding. Bloated, messy skill files actually make AI perform worse (the community has a term for this: **context rot**). What actually works is **carefully crafted, regularly maintained** knowledge assets — not throwing everything in and hoping for the best.

---

## The Pokémon Analogy

Your AI starts out as a Magikarp — no context, no understanding of your system, giving you answers that are technically plausible but practically off-base.

A lot of people give up at this stage and conclude that AI just isn't useful.

But if you invest in training it, it evolves into Gyarados. Then you build a full team — different Pokémon, each evolved to their final form, each specialized in a different area, working together in coordination. That's how you win the Pokémon League.

---

## Part 4: What's Coming Next

This is part of a series I want to keep sharing. The next post will cover:

**Specification-Driven Development** — write the spec document first, then let AI generate code from the spec, rather than winging it. Same format: concrete case study paired with methodology.

Other topics I'm planning:
- **Team Context Engineering**: How to build a shared context system for your team's codebase, so everyone has a solid starting point when working with AI
- **Team Skill Library**: Standardizing the team's best AI workflows into reusable shared assets

If any of these topics interest you, let me know in the comments — your feedback shapes what I write next.

---

## References

- Garry Tan gstack: [TechCrunch](https://techcrunch.com/2026/03/17/why-garry-tans-claude-code-setup-has-gotten-so-much-love-and-hate/)
- Andrej Karpathy LLM Knowledge Base: [Original Tweet](https://x.com/karpathy/status/2039805659525644595) · [GitHub Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- Simon Willison, Agentic Engineering Patterns: [Original](https://simonw.substack.com/p/agentic-engineering-patterns)
- Anthropic Engineering, Context Engineering: [Original](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
