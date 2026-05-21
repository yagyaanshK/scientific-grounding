# 🔬 Scientific Grounding for AI Coding Agents

> **Make your AI coding agent seek truth, not plausibility.**

A single `scientific_grounding.md` file that teaches AI coding agents to follow the scientific method — grounding every decision in observed reality rather than assumptions.

## The Problem

AI coding agents are *confidently wrong*. They:
- Make assumptions about your data and run with them
- Build generic solutions based on what *should* work, not what *does* work
- Generate plausible-looking code that embeds untested hypotheses
- Treat documentation as truth even when real data contradicts it

The popular [Karpathy guidelines](https://x.com/karpathy/status/2015883857489522876) ("Think Before Coding", "Simplicity First") address coding *style*. But they don't address the **root cause**: agents don't distinguish between what's verified and what's assumed.

## The Solution

One file. Five principles. All derived from the scientific method:

| Principle | What It Does |
|---|---|
| **1. Assumptions Are Hypotheses** | Forces the agent to name its assumptions and cite evidence |
| **2. Additive, Not Subtractive** | Build features when evidence confirms they work — don't build generic and patch when broken |
| **3. Log Everything That Surprises You** | Conflicts between prediction and reality are data, not bugs |
| **4. Every Pattern Has a Source** | If you can't point to real data, you have a guess, not a pattern |
| **5. Test Against Reality, Not Mocks** | Real files from real users are the final test, not synthetic data |

## Install

```bash
# Download to project root
curl -o scientific_grounding.md https://raw.githubusercontent.com/yagyaanshK/scientific-grounding/main/scientific_grounding.md
```

Works with **Claude Code**, **Cursor**, **Gemini**, **GitHub Copilot**, **Windsurf**, and any agent that reads project files.

## How It Relates to Karpathy Guidelines

The Karpathy guidelines are the scientific method in disguise:

| Karpathy | Scientific Method | What We Add |
|---|---|---|
| Think Before Coding | Hypothesis formation | *Name your assumptions. Cite evidence.* |
| Simplicity First | Occam's Razor | *Only build for verified cases.* |
| Surgical Changes | Controlled experiments | *Every line traces to an observation.* |
| Goal-Driven Execution | Testable predictions | *Define "correct" before implementing.* |

**This file doesn't replace Karpathy's guidelines — it provides the epistemological foundation they rest on.** Use both together.

## Customization

The principles are universal. The examples are domain-specific. See the ["Adapting to Your Project"](scientific_grounding.md#adapting-to-your-project) section for templates to add project-specific context.

**Small projects**: Add a section at the bottom of the file.
**Large projects**: Keep this file as-is, create a `docs/scientific_grounding_[project].md` for project-specific evidence tracking.

## The Core Insight

> Software engineering is applied epistemology. Every line of code embeds a claim about reality. The scientific method is how we verify those claims instead of hoping they're true.

## License

MIT

## Contributing

Found a missing principle? Have a real-world example? Open a PR or issue.
