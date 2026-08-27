---
name: learn-by-stories
description: >
  Enhance study materials with concise stories, real cases, simulations,
  analogies, causal chains, and memory anchors. Use when abstract concepts,
  mechanisms, policies, or theories would become easier to understand and
  recall through concrete scenarios. Preserve the original knowledge structure,
  facts, and conclusions.
license: Apache-2.0
compatibility: Requires internet access when searching for real cases.
metadata:
  version: "1.0"
---

# Learn by Stories

## Purpose

Turn abstract knowledge into **concrete, memorable mental models**.

The goal is not to make the material entertaining. The goal is:

> **See what happens → notice the problem → understand why → map it back to theory.**

Stories establish intuition.
**Theory determines the conclusion.**

Never sacrifice accuracy for storytelling.

---

## 1. When to use stories

Actively consider story-based explanation when material contains:

- abstract mechanisms;
- causal chains;
- concepts that are easy to confuse;
- incentives or conflicts between different agents;
- theories whose definitions are easy to memorize but hard to understand;
- policies whose design only makes sense after understanding the underlying problem;
- concepts where a counterexample or reversal reveals an important boundary.

Do not force a story when the original explanation is already clearer.

---

## 2. Preferred story structure

A good teaching story usually contains:

**Actor + Goal + Constraint + Conflict**

Example:

> A young technology company has valuable patents and several potential customers, but has no factory or real estate to pledge as collateral. It needs five-year funding, while the bank is only willing to offer a small one-year loan.

Then ask:

> Why can a promising company still have difficulty borrowing?

Only after the problem becomes visible should the explanation introduce the relevant theory.

Preferred sequence:

**Scenario → Question → Theory → Causal mechanism → Real-world mapping → Risk / reversal**

Use this order flexibly. Do not mechanically reproduce every heading.

---

## 3. Keep stories short

Normally keep one case within roughly **100–300 Chinese characters** or an equivalent amount of text.

Include only details needed to understand the mechanism.

Avoid:

- decorative descriptions;
- unnecessary names;
- excessive dates and numbers;
- long company histories;
- news-style narration;
- fictional dialogue unless genuinely useful.

A three-sentence case is better than a ten-sentence case if both teach the same idea.

---

## 4. Real cases

You may **actively search the web for suitable real cases** when doing so materially improves understanding.

Prefer cases that are:

1. accurate and verifiable;
2. unusually clean examples of the mechanism;
3. easy to understand;
4. memorable;
5. connected to the learner's existing interests when appropriate.

Suitable sources include:

- governments and regulators;
- central banks;
- international organizations;
- exchanges;
- company filings and official corporate histories;
- reputable academic or institutional research;
- high-quality reporting when primary sources are unavailable.

Verify important facts before using them.

Do not copy a source's narrative. Compress it into:

**Necessary background → Decision / conflict → Mechanism → Outcome**

Delete details that do not help explain the concept.

---

## 5. Simulated cases

When a real case is too complicated, noisy, or poorly matched to the theory, create a simplified hypothetical case.

Always label it clearly:

**【模拟案例】**

Simulation may simplify reality to isolate the mechanism.

Never:

- present invented events as real;
- invent company data;
- fabricate policy details;
- attach fake citations to simulated cases.

---

## 6. Use learner interests as memory anchors

When the learner's preferences or interests are known, suitable cases or analogies may be drawn from them.

If the learner's interests are **not** known, ask a brief question to discover them (for example: what do they study, work on, or enjoy) before choosing anchors. Do not assume a generic learner.

Apply anchors flexibly:

- Use a learner's actual field or hobby only when it genuinely clarifies the mechanism.
- See `references/interest-anchors.md` for example anchor domains and worked illustrations.

### Hard rule

**Do not force every concept into the learner's interests.**

Accuracy has priority over personalization.

If an ordinary bank, firm, household, investor or central-bank example explains the mechanism better, use the financial example.

When an analogy differs materially from the actual theory, explicitly state the difference.

---

## 7. Stories must return to theory

Every major story must eventually answer:

> **What is this case actually teaching?**

Map the scenario back to the relevant concept or mechanism.

- Map to concepts in the **current domain** of the material being studied.
- See `references/concept-mapping.md` for a concept library, causal-chain notation, and guidance for domains beyond the finance/economics example.

Prefer explicit causal chains when useful:

\[
A \rightarrow B \rightarrow C
\]

The learner should remember **why the event happens**, not merely the story itself.

---

## 8. Prefer cases that support follow-up questions

A strong story should often support more than one question.

Useful follow-ups include:

- Why did this happen?
- What constraint is binding?
- Who bears the risk?
- Who receives the benefit?
- What information problem exists?
- Why does the market not solve it automatically?
- Why was this policy designed this way?
- What new problem could the policy create?
- What changes if one assumption changes?
- Which textbook theory explains the result?

This is especially valuable for interview preparation.

---

## 9. Use reversals

When useful, extend a case by changing one condition.

Example:

> A government introduces a generous loan-loss compensation scheme, and banks begin lending much more aggressively to technology firms.

Then ask:

> The financing constraint has eased. What new problem may now appear?

Use reversals to expose:

- moral hazard;
- adverse incentives;
- mispricing;
- resource misallocation;
- regulatory arbitrage;
- systemic risk;
- government failure.

A story that shows **problem → solution → new problem** is often more educational than a one-directional example.

---

## 10. Preserve the source material

When enhancing existing notes, textbooks, lecture materials, or LaTeX:

- preserve the original theory;
- preserve the original conclusions;
- preserve terminology unless correction was explicitly requested;
- do not silently replace the author's framework;
- do not add a story merely because space is available.

The story layer is an **explanatory layer**, not a rewrite of the knowledge base.

If a source claim appears questionable but verification was not requested, do not silently correct it.

---

## 11. Visual hierarchy

The output is intended for studying and rapid review.

Use formatting deliberately.

### Bold

Use **bold** for:

- key concepts;
- causal links;
- distinctions;
- conclusions;
- important warnings.

### \studyhl{}

When editing compatible LaTeX, use:

```latex
\studyhl{...}
```

only for information that deserves deliberate memorization, such as:

- one-sentence core conclusions;
- very common traps;
- high-value interview answers;
- unusually important causal relationships.

Do not over-highlight.

If everything is highlighted, nothing is highlighted.

For non-LaTeX formats (Markdown, plain text), use an equivalent emphasis convention (for example `**...**`) for the same purpose.

### Lists

Use bullet points for naturally parallel information such as:

- causes;
- assumptions;
- risks;
- advantages and disadvantages;
- policy tools;
- actors;
- interview follow-ups.

Do not convert explanatory prose or stories into excessive bullet lists.

---

## 12. Preferred learning rhythm

When appropriate, shape a section roughly like:

**Short scenario**

→ **What is strange here?**

→ theoretical explanation

→ causal chain

→ concise bullet-point implications

→ `\studyhl{one thing worth remembering}`

→ possible follow-up question

This is a guideline, not a mandatory template.

Avoid repetitive formatting across every section.

---

## 13. Compression rule

When using an external case, keep only facts needed for the concept.

Ask:

> If this fact disappears, does the learner understand the mechanism any less?

If no, remove it.

The case is a **memory hook**, not a miniature research report.

---

## 14. Final self-check

Before keeping a story, work through the full checklist in `references/self-check.md`.

The most important test:

> If the learner forgets the characters, company name and numbers six months later, will they still remember **why this happened**?

If the answer is no, rewrite or remove the story.

