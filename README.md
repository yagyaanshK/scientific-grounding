# 🔬 Scientific Grounding for AI Coding Agents

> **Make your AI coding agent seek truth, not plausibility.**

A single [`scientific_grounding.md`](scientific_grounding.md) file that teaches AI coding agents to follow the scientific method — grounding every decision in observed reality rather than assumptions.

## The Problem

AI coding agents are *confidently wrong*. They:
- Make assumptions about your data and run with them silently
- Build generic solutions based on what *should* work, not what *does* work
- Generate plausible-looking code that embeds untested hypotheses about formats, APIs, and user behavior
- Treat documentation and "common sense" as truth even when real data contradicts them

The popular [Karpathy guidelines](https://x.com/karpathy/status/2015883857489522876) ("Think Before Coding", "Simplicity First") are excellent engineering hygiene — but they address *how to code*, not *how to know what's true*. They are, in essence, the scientific method wearing a software engineering costume without naming itself.

**This file names the underlying principle explicitly.** The scientific method is the only reliable process for distinguishing what works from what seems like it should work.

## The Solution

One file. Five principles. All derived from the scientific method:

| # | Principle | What It Does |
|---|---|---|
| 1 | **Assumptions Are Hypotheses** | Forces the agent to name its assumptions and cite evidence |
| 2 | **Additive, Not Subtractive** | Build features when evidence confirms they work — don't build generic and patch when broken |
| 3 | **Log Conflicts as Experimental Data** | Differences between prediction and reality are data, not bugs |
| 4 | **Every Pattern Has a Source** | If you can't point to real data, you have a guess, not a pattern |
| 5 | **Test Against Reality, Not Mocks** | Real files from real users are the final test, not synthetic data |

## Install

The `scientific_grounding.md` file is written as **direct instructions for the agent** — not a human-readable document. Drop it into your project and the agent reads and follows it automatically.

```bash
# Download to your project root
curl -o scientific_grounding.md https://raw.githubusercontent.com/yagyaanshK/scientific-grounding/main/scientific_grounding.md
```

That's it. Any agent that reads project files (Claude Code, Cursor, Gemini, GitHub Copilot, Windsurf, etc.) will pick it up.

### Agent-specific notes

| Agent | Where to place the file |
|---|---|
| **Claude Code** | Project root (auto-read), or append to `CLAUDE.md` |
| **Cursor** | Project root, or copy to `.cursor/rules/scientific-grounding.mdc` |
| **Gemini / Antigravity / Jules** | Project root or `docs/` directory |
| **GitHub Copilot** | Project root (read via `@workspace` context) |
| **Windsurf** | Project root or `.windsurfrules` |

## How It Relates to Karpathy Guidelines

The Karpathy guidelines are the scientific method in disguise — excellent principles that address symptoms without naming the root cause:

| Karpathy Guideline | Scientific Method Equivalent | What We Add |
|---|---|---|
| Think Before Coding | Hypothesis formation | *Name your assumptions explicitly. Cite evidence.* |
| Simplicity First | Occam's Razor | *Only build for verified cases — not hypothetical ones.* |
| Surgical Changes | Controlled experiments | *Every changed line should trace to an observation.* |
| Goal-Driven Execution | Testable predictions + verification | *Define what "correct" means before implementing.* |

**This file doesn't replace those guidelines — it provides the epistemological foundation they rest on.** Use both together for maximum effect.

## Adapting to Your Project

The `scientific_grounding.md` principles are **universal** — they work out of the box for any project, any language, any domain.

For **project-specific** grounding (tracking which hypotheses are verified, what real data you have, domain-specific rules), create a separate file:

```markdown
# docs/scientific_grounding_[project].md

## Project: [Your Project Name]
## Domain: [e.g., Financial reconciliation, Healthcare, E-commerce]

### Verified Data Sources
- [Source 1]: [Format, what's been verified]
- [Source 2]: [Format, what's been verified]

### Unverified Hypotheses
- [ ] [Hypothesis 1 — what data would confirm/deny]
- [ ] [Hypothesis 2 — what data would confirm/deny]

### Evidence Log
| Date | Observation | Source | Impact |
|------|-------------|--------|--------|
| YYYY-MM-DD | [What was observed] | [File/user/test] | [What changed] |
```

Keep the universal `scientific_grounding.md` unchanged. Your project-specific file extends it with domain context.

## The Core Insight

> Software engineering is applied epistemology. Every line of code embeds a claim about reality — that this data will arrive in this format, that this user will follow this path, that this system will respond this way. The scientific method is how we verify those claims instead of hoping they're true.

AI coding agents amplify this problem because they generate plausible-sounding code at scale. Without grounding, you get **plausible-sounding bugs at scale**. This file ensures your agent treats every assumption as a hypothesis and every hypothesis as something to be tested.

## License

MIT — Use it, fork it, adapt it, share it.

## Contributing

Found a principle that's missing? Have a real-world example of scientific grounding saving a project? Open a PR or issue.

## Credits

Inspired by the scientific method (Galileo, Bacon, Popper), the [Karpathy coding guidelines](https://x.com/karpathy/status/2015883857489522876), and the hard-earned lesson that "it looks right" is not the same as "it is right."
