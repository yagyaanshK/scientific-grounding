# Scientific Grounding — Truth-Seeking Principles for AI-Assisted Development

> **Drop this file into any project to make your AI coding agent ground its decisions in reality.**
> Works with: Claude Code, Cursor, GitHub Copilot, Gemini, Windsurf, or any LLM-powered coding agent.
> License: MIT

---

## Why This Exists

AI coding agents have a fundamental problem: **they confuse plausibility with truth.**

An LLM will generate code that *looks correct*, *sounds reasonable*, and *compiles fine* — but is built on **unverified assumptions** about your data, your users, and your system. It fills in gaps with probable guesses rather than observed facts.

The Karpathy-style guidelines ("Think Before Coding", "Simplicity First") are excellent engineering hygiene. But they address *how* to code — not *how to know what's true*. They are, in essence, the scientific method wearing a software engineering costume without naming itself.

**This file names the underlying principle explicitly: the scientific method is the only reliable process for distinguishing what works from what seems like it should work.**

```
The scientific method applied to software engineering:

OBSERVE  →  HYPOTHESIZE  →  IMPLEMENT  →  TEST  →  VERIFY  →  REFINE
   ↑                                                            |
   └────────────────────────────────────────────────────────────┘
```

---

## The Five Principles

### 1. Assumptions Are Hypotheses

**Every assumption you make is an untested hypothesis until verified against reality.**

When you write code based on what you *think* the data looks like, what you *believe* the API returns, or what you *expect* the user will do — you are forming a hypothesis. Treat it as one.

**What this means in practice:**

```
❌ "This CSV always has headers in row 1"
   → This is an assumption. Have you verified it with real files?

✅ "Based on 3 real exports I've examined, this CSV has headers in row 1.
    The parser should handle the case where headers are elsewhere."
   → This is a hypothesis with evidence and a fallback.
```

**Rules:**
- Before implementing a feature that depends on external data formats, **examine real data first**
- If you haven't seen real data, **say so explicitly** — don't silently guess
- When the user tells you something about their data, **that is evidence** — weight it accordingly
- When you infer something about their data, **that is a hypothesis** — mark it as such
- If you must proceed without evidence, **log what you assumed** so it can be verified later

### 2. Additive, Not Subtractive

**Enable features when evidence confirms they work. Never build generic features and subtract when they break.**

This is the most counter-intuitive principle for developers trained to build abstractions. The instinct is to build something general and handle exceptions. The scientific approach is the opposite: start with nothing, and add capability only when you have evidence it's needed and correct.

**What this means in practice:**

```
❌ SUBTRACTIVE (wrong):
   Build account number detection for ALL report types.
   When cheque reports fail → add `if (reportType !== 'cheque') { skip() }`
   When payment reports fail → add another exception
   → You're debugging assumptions, not building features.

✅ ADDITIVE (correct):
   Detect account numbers in ZERO report types by default.
   Examine a real Tally bank report → account number found → enable for Tally bank reports.
   Examine a real Vyapar bank report → no account number → don't enable.
   Examine a real Tally cheque report → account number found → enable for Tally cheque reports.
   → Each enablement is backed by observed evidence.
```

**Rules:**
- Default to "off" — don't enable behavior speculatively
- Each capability should trace to a specific real-world observation
- The detection/parsing function is the authority — the UI/consumer renders what it's given
- When you add support for a new format/case, **cite what evidence you based it on**

### 3. Log Everything That Surprises You

**When your system's prediction differs from reality (or from the user's assertion), log both sides.**

Conflicts between auto-detection and user input are **the most valuable data you can collect**. They tell you either:
- Your detection is wrong (fix the algorithm), or
- The user made a mistake (your detection saved them)

You cannot know which one it is at runtime. But if you log it, you can review it later and improve.

**What this means in practice:**

```
// When auto-detection says "Tally" but user selected "Vyapar":
console.warn('[Mismatch] Detected: Tally, User selected: Vyapar', {
    fileName: sanitize(file.name),  // Always sanitize user-controlled strings
    evidence: 'Headers contain Vch Type + Vch No.',
    userAction: 'override',  // User proceeded with their selection
});
// → Don't block the user. Warn them. Log it. Review later.
```

**Rules:**
- **Never block** on a detection mismatch — warn the user, let them override
- **Always log** the conflict with: what you detected, what the user chose, and what evidence your detection used
- **Sanitize user-controlled data** (file names, input values) before including in logs — prevent log injection
- **Review logs periodically** to calibrate your detection algorithms based on real conflict patterns
- Conflicts are not bugs — they are **experimental data**

### 4. Every Pattern Has a Source

**If you can't point to the real-world data that proves a pattern exists, you don't have a pattern — you have a guess.**

Parsing rules, regex patterns, column mappings, matching heuristics — all of these should be traceable to actual observed data. Not to documentation alone (documentation lies), not to common sense (common sense varies), but to **a specific file you examined** or **a specific user who told you**.

**What this means in practice:**

```
❌ "Bank CSVs usually have date in the first column"
   → Based on what? Which banks? How many files?

✅ "Kotak Mahindra Bank CSV exports (examined: 2215_mar24_statement.csv)
    have 'Transaction Date' in column A, 'Description' in column B.
    HDFC Bank may differ — not yet verified."
   → Traceable to a specific artifact. Scope is explicit.
```

**Rules:**
- Document the **source file or user report** that each pattern is based on
- When you add a new pattern, note: *"Observed in: [filename/source], Date: [when]"*
- Patterns from one system **do not transfer** to another without independent verification
- If documentation says X but the real file shows Y, **the file wins**

### 5. Test Against Reality, Not Mocks

**The final test is always: does this work with real data from real users in real environments?**

Mock data, synthetic tests, and "it compiles" are necessary but insufficient. They verify your *implementation* but not your *assumptions*. The scientific method requires testing hypotheses against reality — not against a controlled version of reality that you constructed.

**What this means in practice:**
- If you're building a file parser, **test with real exported files** — not hand-crafted CSVs
- If you're building a UI flow, **watch a real user** use it — not a scripted test
- If you're matching transactions, **run against real bank statements and real accounting exports**
- If your tests pass but users report failures, **the tests are wrong**, not the users

**Rules:**
- Synthetic tests verify logic; real data verifies assumptions
- When a user reports a bug, **get their actual file** (with permission) — don't try to reproduce with mock data
- Keep a library of real-world test files (anonymized if needed) as your ground truth
- A test that passes with mock data but fails with real data means **your mocks are wrong**

---

## How Existing Guidelines Map to the Scientific Method

The popular Karpathy-derived guidelines are essentially scientific method principles without naming them:

| Karpathy Guideline | Scientific Method Equivalent | What's Added Here |
|---|---|---|
| **Think Before Coding** | Hypothesis formation | *Name your assumptions explicitly. Cite evidence.* |
| **Simplicity First** | Occam's Razor | *Don't build for hypothetical cases — only verified ones.* |
| **Surgical Changes** | Controlled experiments (change one variable) | *Every changed line should trace to an observation.* |
| **Goal-Driven Execution** | Testable predictions + verification | *Define what "correct" means before implementing.* |

**This file doesn't replace those guidelines — it provides the epistemological foundation they rest on.** Use both together.

---

## Quick Setup

### For any AI coding agent

Drop this file in your project root. Most agents will read markdown files in the root or docs directory:

```bash
# Download directly
curl -o scientific_grounding.md https://raw.githubusercontent.com/yagyaanshK/scientific-grounding/main/scientific_grounding.md

# Or for a docs directory
curl -o docs/scientific_grounding.md https://raw.githubusercontent.com/yagyaanshK/scientific-grounding/main/scientific_grounding.md
```

### For Claude Code specifically

You can append to your `CLAUDE.md`:

```bash
echo "" >> CLAUDE.md
cat scientific_grounding.md >> CLAUDE.md
```

### For Cursor

Copy to `.cursor/rules/scientific-grounding.mdc` or reference from your `.cursorrules` file.

### For Gemini (Antigravity / Jules)

Place in your project root or `docs/` directory. Gemini reads markdown files in the workspace automatically.

---

## Adapting to Your Project

The five principles above are **universal** — they apply to any software project. But the *specific examples* depend on your domain. Below is a template for adding project-specific context.

### Option A: Add a section at the bottom of this file

```markdown
---

## Project-Specific Grounding: [Your Project Name]

### Domain: [e.g., Financial reconciliation, Healthcare, E-commerce]

### Key Data Sources (verified)
- [Source 1]: [What format, what we've verified about it]
- [Source 2]: [What format, what we've verified about it]

### Unverified Hypotheses (need real data)
- [ ] [Hypothesis 1 — what data would confirm/deny it]
- [ ] [Hypothesis 2 — what data would confirm/deny it]

### Evidence Log
| Date | Observation | Source | Impact |
|------|-------------|--------|--------|
| YYYY-MM-DD | [What was observed] | [File/user/test] | [What we changed] |
```

### Option B: Create a separate project-specific file

Keep this file as-is (universal principles). Create a `scientific_grounding_[project].md` in your docs directory with project-specific patterns, evidence sources, and hypothesis tracking. Reference this file from there.

**Recommendation**: Option A for small projects, Option B for larger ones.

---

## The Core Insight

> **Software engineering is applied epistemology.** Every line of code embeds a claim about reality — that this data will arrive in this format, that this user will follow this path, that this system will respond this way. The scientific method is how we verify those claims instead of hoping they're true.

AI coding agents amplify this problem because they generate plausible-sounding code at scale. Without grounding, you get plausible-sounding bugs at scale. This file ensures your agent treats every assumption as a hypothesis and every hypothesis as something to be tested.

---

## License

MIT — Use it, fork it, adapt it, share it.

## Contributing

Found a principle that's missing? Have a real-world example of scientific grounding saving a project? Open a PR or issue.

## Credits

Inspired by the scientific method (Galileo, Bacon, Popper), the Karpathy coding guidelines, and the hard-earned lesson that "it looks right" is not the same as "it is right."
