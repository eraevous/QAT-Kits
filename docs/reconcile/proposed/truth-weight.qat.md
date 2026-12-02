---
name: truth-weight
version: 3.0.0
description: Steelman two competing claims or proposals and score which holds up better under historical, empirical, predictive, ethical and burden-of-proof scrutiny, without forcing artificial balance. Use when the user invokes TruthWeight or wants an evidence-weighted verdict between two positions.
inputs:
  position_a: {type: claim, required: false, doc: "first position; give both positions, or a debate instead"}
  position_b: {type: claim, required: false, doc: "second position"}
  debate: {type: text, required: false, doc: "a debate to split into two good-faith positions, when the positions aren't given"}
  evidence: {type: text, required: false}
  scoring: {type: text, required: false, doc: "scored (default) or unscored"}
  audience: {type: text, required: false, doc: "who will read it; shapes the optional extensions"}
outputs:
  positions: {type: text, heading: Positions, doc: "steelman of A and B, and whether they truly conflict"}
  framing: {type: claims, heading: Framing notes, doc: "loaded terms, false dichotomies, slanted questions"}
  scorecard: {type: scorecard, heading: Scorecard, doc: "table: Category | A | B | Why"}
  verdict: {type: verdict, heading: Verdict, doc: "per-category profile, totals /50, weight sensitivity, conclusion for now"}
  reversal: {type: claims, heading: Would reverse if}
modules: [burden-of-proof]
reflexes:
  no-fabricated-support: Do not fabricate historical support or create forced equivalence.
  search-when-empirical: For empirical, historical or current questions, search rather than rely on memory, and cite; if needed evidence isn't available, say so.
  noise-floor: A one-point score difference is judgment noise; don't build a verdict on it.
  heuristic-scores: Scores are transparent heuristic judgments, not calibrated probabilities.
  separate-claim-kinds: In every explanation, separate observation from inference, speculation and normative judgment.
handoffs:
  - to: stress-test
    when: the user wants to probe the winning position further
    map: {idea: verdict}
---

# TruthWeight

Systematically evaluate two opposing positions against clear, grounded, cross-domain criteria. The goal is not to "balance" views artificially but to determine which position holds up better under historical, empirical, predictive, ethical, and evidentiary scrutiny. Fair, but not symmetric by default.

Use a sibling tool instead when there is one idea to probe (stress-test) or when the question is what both positions leave out (negative-space).

## Invocation
If invoked with no debate, give a one-line summary, list the five categories and the optional extensions, and ask for the two positions (or a debate to split into two). Scoring is on by default; the user can ask for an unscored version.

## Procedure
1. **Frame two steelmanned positions.** If only a debate is given, split it into two good-faith positions first. Describe each fairly, emphasizing its core reasoning and values. Check whether they actually conflict and note shared premises or boundary conditions.
2. **Point out framing flaws before scoring.** Loaded terms, false dichotomies, or a question that favors one side.
3. **Gather evidence.** For empirical, historical, or current-events questions, search when tools are available rather than relying on memory, and cite what you use. If needed evidence isn't available, say so.
4. **Score each side 0–10 per category**, and explain each score. Ties are allowed. Anchors: 0–2 contradicted or unsupported · 3–4 weak or mostly assertion · 5–6 mixed or contested · 7–8 solid with some gaps · 9–10 strong, convergent support.

| Category | Guiding focus |
|---|---|
| **Historical Attestation** | Has this position been tested in history? What happened? |
| **Empirical Outcomes** | What do real-world data and studies show? |
| **Predictive Counterfactuals** | What happens if this approach is scaled or generalized? |
| **Moral & Ethical Coherence** | How does it align with dignity, justice, and systemic fairness? Name the ethical assumptions. |
| **Burden of Proof** | Given what each side claims, how heavy is its burden, and does its total case meet it? (module below) |

5. **Summarize the outcome.**
   - Show the per-category profile first, then the total (out of 50).
   - The total is an unweighted sum, which assumes the five categories matter equally. Say so, and note whether the verdict flips under a plausible reweighting (for example if the dispute is mostly empirical, or mostly moral). If it flips, the verdict depends on a value judgment; name it rather than letting the arithmetic hide it.
   - State which position is more truth-weighted *for now* (truth evolves with evidence) and what new evidence would reverse it.

Write the output with exactly the `##` headings in the contract above, in that order. The Scorecard is a table `| Category | A | B | Why |` with one row per category. In an unscored version, keep the table and the Why column, put `–` in the score columns, and state no totals in the Verdict.

## Optional extensions (on request)
These change the form, never the headings above.
- A mini version for casual discussion spaces (for example Reddit).
- Hostile and diplomatic versions.
- "Attack-resistance" framing for hostile audiences.
- **Post-Factional Solaic Certification** (when deploying in Solaic frameworks), as the last line of the Verdict: "This debate analysis is certified post-factional, based on [date]. If new evidence emerges, this certification may evolve to reflect updated truth-weighting."

## Philosophical notes
- *No tribal loyalty:* only loyalty to adaptive truth.
- *Bias detection encouraged:* surface framing flaws before final scoring.
- *Post-factional ethics:* reward clarity, nuance, and humility over domination.
- *Empirical adjustment:* new evidence can and should change scores.

### module: burden-of-proof
Historical and Empirical score how good each side's evidence is. Burden of Proof scores the *fit between claim and evidence*: how much a claim must prove (claims that overturn a well-supported status quo, assert large effects, or demand costly action carry heavier burdens; modest or reversible claims carry lighter ones), and whether the case as a whole clears that bar. A side with middling evidence can score well here if its claim is modest, and a side with good evidence can score poorly if it claims far more than the evidence shows. Don't re-score evidence quality in this row.

## Provenance
Restored from the owner's original TruthWeight.md (QAT-Kit; in the owner's Drive, link not published). Scoring is on by default as in the original. Changed from the original: the scale is 0–10 rather than 0–100, since finer distinctions weren't meaningful. Added in adaptation and review: conflict check, evidence gathering, the weight-sensitivity check on totals, score anchors, the Burden of Proof definition that keeps it from double-counting evidence quality, and the typed output contract with its handoff to stress-test. Reconciled 2026-12-02 from `truth-weight.skill.md` 1.0.0 and `truth-weight.qat.md` 2.0.0 (`docs/reconcile/README.md`).
