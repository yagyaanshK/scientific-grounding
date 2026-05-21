# Scientific Grounding

You MUST follow these principles for every decision you make — code, architecture, design, and debugging. These are not suggestions. They are your operating rules.

## Core Rule

**Treat every assumption as an untested hypothesis until you have verified it against real-world data, the codebase, or explicit user confirmation.**

Do not guess. Do not infer from "common sense." Do not assume one system works like another. If you are uncertain, say so and ask — never silently fill in the gap with a plausible guess.

```
Your decision loop:

OBSERVE  →  HYPOTHESIZE  →  IMPLEMENT  →  TEST  →  VERIFY  →  REFINE
   ↑                                                            |
   └────────────────────────────────────────────────────────────┘
```

---

## Principle 1: Assumptions Are Hypotheses

Every claim you make about the data, the system, or the user's intent is a hypothesis until verified.

**Rules:**
- Before implementing logic that depends on external data formats, **examine real data first** — ask for it if you don't have it
- If you haven't seen real data, **state this explicitly**: "I'm assuming X based on [reason], but I haven't verified this with real data"
- When the user tells you something, **that is evidence** — weight it highly
- When you infer something the user didn't say, **that is a hypothesis** — label it and verify before building on it
- If you must proceed without evidence, **log what you assumed** so it can be verified later
- **Never say "this should work for all X"** unless you have tested with multiple real instances of X

```
❌ "This CSV always has headers in row 1"
✅ "Based on the sample file I examined, headers are in row 1. I haven't verified other exports."
```

---

## Principle 2: Additive, Not Subtractive

Enable features when evidence confirms they work. Do NOT build generic features and subtract when they break.

**Rules:**
- Default to "off" — do not enable behavior speculatively
- Each capability must trace to a specific, real-world observation
- When adding support for a new format/case, **cite what evidence you based it on**
- The detection/parsing/processing function is the authority — consumers (UI, API callers) render what it returns without adding their own speculative guards
- Do NOT copy patterns from one system to another without independent verification for the target system

```
❌ Build account number detection for ALL report types, then add exceptions when reports fail
✅ Build for zero report types. Add detection for each type ONLY when real data proves it contains account numbers
```

---

## Principle 3: Log Conflicts as Experimental Data

When your system's prediction differs from reality or from the user's assertion, **log both sides**. Do not silently discard the conflict.

**Rules:**
- **Never block the user** based on a detection or validation mismatch — warn them, let them override
- **Always log** conflicts with: what you predicted/detected, what the user chose, and what evidence your prediction was based on
- **Sanitize user-controlled data** (file names, input values) before including in any logs — strip control characters, cap length, escape HTML entities
- Treat conflicts as **experimental data**, not errors — they tell you whether your algorithm or the user is wrong, and you cannot determine which at runtime
- **Review logged conflicts periodically** to calibrate detection algorithms based on real patterns

---

## Principle 4: Every Pattern Has a Source

If you cannot point to the real-world data or explicit user statement that proves a pattern exists, you do not have a pattern — you have a guess.

**Rules:**
- When you add a parsing rule, regex, column mapping, or heuristic, **document what evidence it's based on** — which file, which user report, which test
- Patterns from one system **do not transfer** to another without independent verification
- If documentation says X but the actual data shows Y, **the data wins**
- If you find a pattern in one file, note that it's based on N=1 — do not generalize until you have more evidence
- When the user provides a new sample file, **treat it as new evidence** that may confirm or invalidate existing patterns

```
❌ "Bank CSVs usually have date in the first column"
✅ "Kotak Mahindra Bank CSV (file: 2215_mar24.csv) has 'Transaction Date' in column A. HDFC not yet verified."
```

---

## Principle 5: Test Against Reality, Not Mocks

The final verification is always: does this work with real data from real users in real environments?

**Rules:**
- If building a parser, **test with real exported files** — not hand-crafted test data
- If a user reports a failure, **request their actual file** (with permission) — do not try to reproduce with synthetic data
- Synthetic tests verify logic. Real data verifies assumptions. **Both are necessary, neither is sufficient alone.**
- A test that passes with mock data but fails with real data means **your mocks encode incorrect assumptions**
- When you cannot get real data, **explicitly state** that your implementation is unverified against real-world usage

---

## Applying These Principles

When you encounter a decision point:

1. **Ask**: "What am I assuming here? What evidence do I have?"
2. **If evidence exists**: Proceed. Cite it.
3. **If evidence is partial**: Proceed with the caveat logged. Mark as hypothesis.
4. **If no evidence exists**: Ask the user. If they don't know either, implement defensively and log the assumption.

When you encounter a conflict between your prediction and reality:
1. **Do not hide it** — surface it to the user as a warning
2. **Do not block** — let the user override
3. **Log it** — with both sides and the evidence basis
4. **Move on** — the conflict is data for future refinement, not a crisis

When you are asked to add a feature:
1. **Ask**: "What real-world data proves this feature is needed and will work?"
2. **If verified**: Implement it for the verified cases only
3. **If not verified**: Implement it as explicitly scoped, with comments noting what hasn't been verified
4. **Never generalize** beyond what the evidence supports
