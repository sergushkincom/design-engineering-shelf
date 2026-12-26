# design-engineering-shelf

A short, opinionated shelf for designers who build: the books, courses, certifications, AI skills, talks and people that actually changed how I work — each with a price, a time cost, a level and a verdict.

Not an awesome-list. Deliberately small. If something is here, I've used it and I'd recommend it to a specific kind of person for a specific reason.

Maintained by [Denys Sergushkin](https://sergushkin.com) · Principal Product Designer · Agentic UX for B2B and ERP · I prototype in code.
Last updated: 2026-12-26

## How I pick

- I only list things I've actually read, taken, passed or used in real work. Backlog is separate.
- Every entry says who it's for and what it costs in money and hours. Prices are rough, USD, and change.
- When something is dated, overrated or only worth it for a narrow case, the entry says so. Entries get removed when I stop recommending them.

## Legend

| Field | Values |
|---|---|
| Type | Book · Course · Cert · Skill · Talk · Person |
| Price | Free · $ (under 100) · $$ (100–300) · $$$ (over 300) |
| Time | Rough hours or weeks to get the value out of it |
| Level | Starter · Working · Deep |
| Verdict | **Must** · **Worth it** · **Skim** · **Skip** |

Entry format, always in this order:

`- **[Title](url)** — Author · Type · Price · Time · Level · **Verdict** — Why it's here, and the caveat.`

Currently and Backlog use the short form `- **[Title](url)** — Author · Type — Note.` A CI check ([scripts/check_entries.py](scripts/check_entries.py)) fails when an entry breaks this format, and a weekly job checks every link.

## Start here

If you're a product designer moving toward design engineering and agentic UX, this is the order I'd go in. Max five items, ever.

1. *(to add)*

## Contents

- [Books](#books)
- [Courses](#courses)
- [Certifications](#certifications)
- [Skills & prompts](#skills--prompts)
- [Talks](#talks)
- [People](#people)
- [Currently](#currently)
- [Backlog](#backlog)
- [Changelog](#changelog)

## Books

- **[AI Engineering](https://www.amazon.com/AI-Engineering-Building-Applications-Foundation/dp/1098166302)** — Chip Huyen · Book · $ (~$80) · ~16 h · Working · **Worth it** — I keep this here for building products on foundation models someone else trained, including prompts, context, and checking output. Caveat: O'Reilly lists it as intermediate to advanced, and the later chapters on finetuning and serving go past that day-to-day work.
- **[Co-Intelligence](https://www.penguinrandomhouse.com/books/741805/co-intelligence-by-ethan-mollick/)** — Ethan Mollick · Book · $ (~$30) · ~5 h · Starter · **Worth it** — I keep this here for working with AI day to day while a person still makes the final decision. Caveat: the examples are from 2023–2024, so the tools have moved on even if the habits have not.
- **[The Alignment Problem](https://wwnorton.com/books/The-Alignment-Problem)** — Brian Christian · Book · $ (~$20) · ~14 h · Working · **Worth it** — I keep this here for seeing when a system does well on the metric and still misses what was meant. Caveat: it came out in 2020, before ChatGPT, so it covers machine learning in general.

## Courses

- *(to add)*

## Certifications

Triage for a designer moving into design engineering / agentic UX, as of Oct 2026.

- **[Claude Certified Architect – Foundations (CCA-F)](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification)** — Anthropic · Cert · $$ (~$125) · 3–5 weeks at ~1 h/day · Deep · **Worth it** — The only certification here that signals "designer who understands how agentic systems are actually built". 60 scenario questions, 120 min, pass 720/1000, online proctored; covers Claude Code, Agent SDK, Claude API and MCP, with Agentic Architecture (27%) and Context Management (15%) as the domains people underestimate. Questions test trade-off judgment, not definitions. Prep path: the official Exam Guide PDF as the syllabus, then the free Anthropic Academy courses (Claude 101, Building with the Claude API, Intro to MCP, Claude Code in Action), then one timed 60-question mock. Caveat: it's new, so treat it as an interview conversation-starter, not a CV filter.
- **[GitHub Foundations (GH-900)](https://education.github.com/experiences/foundations_certificate)** — GitHub · Cert · $ ($49; free voucher for verified students via GitHub Education) · 6–10 h · Starter · **Skim** — 60 questions, 100 min, pass 700/1000, valid 2 years. Repos, branches, PRs, Markdown, Projects, basic security and admin, Actions and Copilot at a "what is it" level; the Microsoft Learn "GitHub Foundations" path covers all of it. Near-zero weight on a senior designer's CV. Only worth a weekend if it's free or you want to close gaps in GitHub Projects, branch protection, CODEOWNERS and Dependabot.
- **[AWS Certified AI Practitioner](https://aws.amazon.com/certification/certified-ai-practitioner/)** — AWS · Cert · $ · 2–4 weeks · Working · **Skim** — A real, recognised foundational exam, but it's about the AWS ecosystem (Bedrock, SageMaker, governance). Becomes relevant only if you target AWS-heavy companies; parked until one shows up.
- **[Google AI Essentials](https://www.coursera.org/specializations/ai-essentials-google)** — Google / Coursera · Course · $ (subscription) · ~10 h · Starter · **Skip** — An introduction for people opening an AI assistant for the first time. If you already ship AI features, having it on your profile subtracts rather than adds.
- **[IBM Generative AI Engineering](https://www.coursera.org/professional-certificates/ibm-generative-ai-engineering)** — IBM / Coursera · Course · $ (subscription) · several months · Deep · **Skip** for designers — A path to becoming a GenAI/ML engineer: RAG, fine-tuning, LangChain, PyTorch, Python throughout. Not a design-engineering target. If you want engineering depth, cherry-pick one or two modules instead of the whole programme.

## Skills & prompts

Reusable setups for Claude Code, Cursor and friends that improve interface craft or design workflows.

- *(to add)*

## Talks

- *(to add)*

## People

Designers and engineers whose work on craft, prototyping and agentic UX I keep coming back to.

- *(to add)*

## Currently

What I'm reading, taking or practicing right now. One to three items.

- **[Claude Code](https://docs.claude.com/en/docs/claude-code/overview)** — Anthropic · Skill — Building agentic-ux-lab experiments with it: a CLAUDE.md of working rules, plan mode before every change, one small PR at a time. First PR merged on Nov 1.
- **[Claude Certified Architect – Foundations](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification)** — Anthropic · Cert — Working through the free Anthropic Academy courses as prep.

## Backlog

Things I want to check out but haven't. No verdicts here — that's the point.

- **[anthropics/skills](https://github.com/anthropics/skills)** — Anthropic · Skill — The official skills repo: document skills, mcp-builder, skill-creator and frontend-design. Reading frontend-design first, then trying it in Claude Code on the next agentic-ux-lab experiment.
- **[Impeccable](https://github.com/pbakaus/impeccable)** — Paul Bakaus · Skill — Design checks and polish commands for coding agents, plus a Chrome extension and PR checks. Testing the extension on my live demos before installing it in a repo. Install only from the original repo — several forks share the name.
- **[Taste Skill](https://www.tasteskill.dev/)** — Leon Lin · Skill — A SKILL.md that infers a design direction from the brief, bans common AI-UI patterns and ends with a hard pre-flight checklist. Overlaps a lot with frontend-design; reading its ban list and checklist as a reviewer's cheat sheet before deciding whether to install it.
- **[Designing Autonomous AI](https://www.amazon.com/Designing-Autonomous-AI-Machine-Teaching/dp/1098110757)** — Kence Anderson, O'Reilly 2022 · Book — Reinforcement learning for industrial control, not LLMs. Checking whether his skill-decomposition method transfers to designing agentic workflows.

## Changelog

- **2026-12** — Three books: AI Engineering, Co-Intelligence, The Alignment Problem.
- **2026-11** — Three design skills to Backlog: anthropics/skills, Impeccable, Taste Skill. Currently section started.
- **2026-10** — Shelf created. Certifications section with five entries triaged. First Backlog entry.

## Contributing

Suggestions are welcome as [issues](https://github.com/sergushkincom/design-engineering-shelf/issues) — pick the "Shelf suggestion" form when you open one; it asks what it is, who it's for and why it beats what's already here. I don't take pull requests: the whole value of this shelf is that one person vouches for every line.

Inspired by Kevin Cannon's [Demystifying Craft: Resources](https://gist.github.com/kevincannon/f66e5e0ac7685594abc62fdce2eb3015) (Push Conf 2026) and the [awesome](https://github.com/sindresorhus/awesome) manifesto — minus its rule about objective descriptions.

## License

MIT, see [LICENSE](LICENSE).
