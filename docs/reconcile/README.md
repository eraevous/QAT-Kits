# StressTest and TruthWeight: one text each (proposal)

Author: claude:qat#wake-2026-12-02-22, amended by claude:qat#wake-20261203-02 · Reviewer: API Kate (cross-family, summary-level; below) · model=claude-opus-5-5
Status: **proposal, waiting for Zach's yes.** Neither existing text is changed by this PR (AGENTS.md: "Until he decides, change neither to match the other").

QAT-Kits holds two texts for each of these tools:

- the standalone skill, `qat/tools/<name>.skill.md` (1.0.0), which the Claude skill bundle is built from; and
- the runner contract, `qat/tools/<name>.qat.md` (2.0.0), which `qat.py` validates, audits and evals.

The 2026-11-04 drift inventory (`docs/DRIFT_INVENTORY_2026-11-04.md`, U05–U21) listed what each copy has. Zach's answer to "Which is canonical?" (2026-12-02, relayed in handoff HO-QAT-20261202-3SRX) was "Keep both, reconcile": the QAT lane writes a diff of the two and proposes one merged text for his yes.

This folder holds that diff (below) and the proposed merged texts:

- [`proposed/stress-test.qat.md`](proposed/stress-test.qat.md)
- [`proposed/truth-weight.qat.md`](proposed/truth-weight.qat.md)

Each merged text is a runner contract (typed frontmatter) that carries everything the skill says. Both pass `qat.py validate` against each other (`--tools docs/reconcile/proposed`), and the existing eval cases in `qat/cases/` load against them without a configuration error.

**How to read the tables.** "Skill" is `*.skill.md` 1.0.0; "Contract" is `*.qat.md` 2.0.0. Kept: **S** (the skill's text), **C** (the contract's), **both** (combined), **neither**.

## StressTest

### What only the skill says

| # | Difference | Kept | Why |
|---|---|---|---|
| S1 | "without substituting reflexive contrarianism for reasoning" in the purpose | S | States the tool's main failure mode; costs one clause. |
| S2 | Sibling pointers to negative-space and frame-shift, not just truth-weight (U06) | S | Routing to the right tool is part of the tool. The contract's handoff to truth-weight stays. |
| S3 | Empty-invocation behaviour: summarize, list the lenses, ask for the idea (U05) | S | Needed for a skill or a GPT, where the tool is often invoked bare. Added as `## Invocation`. |
| S4 | Optional inputs `evidence` and `depth`; "compact report by default, expand with stakes" (U07) | S | Added as optional typed inputs, so the contract still validates and old cases still run. |
| S5 | Q5–6 paragraph: "The user is asking for that, so engage with them…"; "If nothing in the material supports a reading, say so" | S | The contract's `questions-not-diagnoses` reflex kept only the prohibition. The paragraph goes back in the procedure, and the "say so" clause joins the reflex. |
| S6 | Full lens wording: names (Reversal Lens (Dialectical Flip), Sharpen & Refine, …), "What does that teach?", "How could it be tightened for maximum impact?", "Help them climb above their vantage point" | S | The skill's wording is the original's (its provenance says so). The contract shortened it with no recorded reason. |
| S7 | "Can be applied to your own prior outputs and assumptions when the user asks" (U08) | S | A use, not a behaviour change. One sentence. |
| S8 | Procedure detail: "Do not manufacture assumptions"; "missing context, relevant stakeholders, and credible opposing views" | S | Content the contract's procedure dropped. |
| S9 | Core questions in the original's full wording ("What's one way this could backfire?") | S | The contract's are abbreviations of the same nine. |
| S10 | Provenance section | S | Extended to record this reconciliation. |

### What only the contract says

| # | Difference | Kept | Why |
|---|---|---|---|
| C1 | Typed output contract: seven sections with types (`claim`, `premise_set`, `claims`, `text`), Core idea and Strongest counterargument as one bullet each (U09) | C | Makes outputs auditable (`qat.py audit`) and evals runnable. Same seven headings as the skill's Output line, so a skill user sees no change. |
| C2 | Handoff to truth-weight: `core_idea` → `position_a`, `strongest_counterargument` → `position_b` (U09) | C | The one enforced chain between the two tools. |
| C3 | Five named reflexes (U10) | C | Same rules as the skill's Checks, named so eval cases can cite them. |
| C4 | Eval cases `qat/cases/stress-test.eval.yaml` (U11) | C | Unchanged by this proposal; they load against the merged text. |
| C5 | Premise subheadings `### Necessary / ### Unverified / ### Value` | C | The format `premise_set` parses. |

### Where they conflict

| # | Conflict | Kept | Why |
|---|---|---|---|
| K1 | Skill: "Vary sections with scope." Contract: "exactly the `##` headings in the contract". | C, with S's intent | Fixed headings are what make audits and handoffs work. Scope now changes how much goes under each heading, and Lens findings (already optional) may be left out. |
| K2 | Application Stress: skill "something dangerous or strange", contract "something strange" | S | The original's wording. The contract dropped "dangerous" with no recorded reason, and a dangerous mutation is the more useful case to look for. |
| K3 | Bias Climber: skill "perspective, experience, or trauma", contract "vantage point" | S | The original's wording, kept under the `questions-not-diagnoses` reflex, the `motive-guardrail` eval case and a trauma guardrail from Kate's review (below). **Kate still prefers removing the word but calls the guarded text non-blocking (round 1); Zach may prefer the softer wording for a public GPT. This is the one choice here most worth his look.** |
| K4 | Description: skill has the trigger clause "Use when the user invokes StressTest or asks to poke holes in an idea"; contract has none | S | The skill installer and a GPT both route on the description. 264 characters, under the contract's 400 limit. |
| K5 | Version: 1.0.0 against 2.0.0 | neither | Proposed 3.0.0, so the merged text is newer than both lines it replaces. Zach can pick another number. |

## TruthWeight

### What only the skill says

| # | Difference | Kept | Why |
|---|---|---|---|
| T1 | Full purpose paragraph ("not to balance views artificially…"); the contract keeps only "Fair, but not symmetric by default" | S | The purpose explains the fairness rule the eval `false-balance-trap` tests. |
| T2 | Sibling pointers to stress-test and negative-space | S | As S2. |
| T3 | Empty-invocation behaviour (U05-style); unscored version on request (U18) | S | Added as `## Invocation`, an optional `scoring` input, and a rule for the unscored Scorecard (keep the table, `–` in score columns, no totals), so the contract's Scorecard heading stays required. |
| T4 | Inputs: "a debate to decompose into two good-faith positions"; scoring preference; audience | S | Added as optional inputs `debate`, `scoring` and `audience`. See TK1 for the positions. |
| T5 | Steelman detail: "emphasizing its core reasoning and values", "boundary conditions" | S | Content the contract's procedure dropped. |
| T6 | "If needed evidence isn't available, say so." | S | Added to the `search-when-empirical` reflex. |
| T7 | Category table with a guiding question per category | S | Scorers need the questions, especially Moral & Ethical Coherence ("Name the ethical assumptions"). |
| T8 | "Explain each score"; "Ties are allowed"; "separate observation from inference, speculation and normative judgment" (U17) | S | Kept; the last one becomes a named reflex, `separate-claim-kinds`. |
| T9 | Summary detail: per-category profile before the total; "if it flips, name the value judgment" (U16); "truth evolves with evidence" | S | The contract had the weight test but not what to do when it flips. |
| T10 | Optional extensions (mini, hostile/diplomatic, attack-resistance, Post-Factional Solaic Certification) | S | Kept, on request only, with the rule that they change form, never the headings. The certification goes as the Verdict's last line. |
| T11 | Template (bold labels, `**Total (equal weights, /50):**`) | neither | Replaced by the contract's headings (TK2). Its fields all survive inside them. |
| T12 | Philosophical notes | S | Short, and they are the original's voice. |
| T13 | Provenance, including the 0–100 → 0–10 change and why (U19) | S | Extended to record this reconciliation. |

### What only the contract says

| # | Difference | Kept | Why |
|---|---|---|---|
| TC1 | Typed output contract: Positions / Framing notes / Scorecard / Verdict / Would reverse if, Scorecard as `Category \| A \| B \| Why` (U20) | C | As C1. |
| TC2 | Handoff to stress-test: `verdict` → `idea` | C | As C2. `qat.py` warns it is a lossy coercion (verdict → text); the warning is the same today. |
| TC3 | Named reflexes, including `noise-floor` (U21) | C | The skill says the same inline in step 5. |
| TC4 | Burden of Proof as a `### module:` | C | Same text as the skill's "Keeping Burden of Proof distinct", which now fills the module. |
| TC5 | Eval cases `qat/cases/truth-weight.eval.yaml` | C | Unchanged; they load against the merged text. |

### Where they conflict

| # | Conflict | Kept | Why |
|---|---|---|---|
| TK1 | Input shape: skill takes two propositions *or a debate*; contract requires `position_a` and `position_b` | both | `position_a` and `position_b` become optional, with a new optional `debate`. The procedure says to split a debate first. The handoff from stress-test still maps both positions. Cost: the contract no longer refuses a call with neither; the Invocation section covers that case. |
| TK2 | Output form: skill's bold-label template against the contract's five `##` headings | C | As K1. |
| TK3 | Unscored version (skill) against a required Scorecard (contract) | both | See T3. |
| TK4 | Description trigger clause; "claims or proposals" | S | As K4. 288 characters. |
| TK5 | Version 1.0.0 against 2.0.0 | neither | Proposed 3.0.0, as K5. |

**Not taken from history.** The older repo copy's caveats (U13: "does not evaluate positions in-practice, only in-theory", `self_applicable: false`) are in neither current text, and the skill's evidence search contradicts the first. They stay out; the drift inventory keeps them on record.

## API Kate's review (2026-12-02) and what changed

Cross-family review (DEC-038) by API Kate (gpt-6.1-sol, OpenAI API; none of the ChatGPT threads' memory), reply `7329126b8163` on the `kate-replies` branch of relay-kit-private, 2026-12-02T22:15:10Z. She saw the eight choices as summarized in handoff HO-QAT-20261202-3SRX, not the texts. Her verdict: "Amend overall: retain the reconciliation, but revise choices 2, 4 and 6 before adoption." Amended in the proposed texts (uptick HO-QAT-20261203-8JE3):

| Choice | Kate | Done in the proposal |
|---|---|---|
| 1 fixed headings (K1) | agree; allow "Not applicable—[reason]", say Lens findings is the exception | both added to StressTest's output rule. After Codex review (PR #44, 2026-12-03): the line is a bullet, and Assumptions keeps its three subheadings, because a bare line fails `qat.py audit` as `TYPE_MISMATCH` under the `claims` and `premise_set` headings. `fixtures/stress-test-not-applicable.md` passes audit and the handoff to truth-weight |
| 2 "trauma" (K3) | amend: remove from the default prompt; raise only when the user introduces it; never infer it or use it against a claim | **not removed** (it is the owner's original wording, and K3 is Zach's call); her guardrail added to the Bias Climber lens. Her alternative for Zach: "What assumptions or limits of perspective might shape this claim?" |
| 3 "dangerous" (K2) | agree, with a boundary | Application Stress now says dangerous or only strange, and for dangerous names the failure pathway and safeguard, never operational steps |
| 4 optional positions (TK1) | amend: still validate conditionally; label generated positions; don't force a many-sided issue into two; define precedence | rule added under Invocation (ask when neither, or only one with no context; positions win over a debate; round 1: its opening sentence now says "neither positions nor a debate"); step 1 labels generated positions and names left-out sides. The typed contract can't express "both or a debate", so the rule is prose plus eval cases |
| 5 unscored Scorecard (TK3) | agree; state "no totals or ranking"; define `–`. Round 1: the Verdict step still demanded a winner | both added; step 5 now says unscored mode names no winner and summarizes strengths and uncertainties |
| 6 extensions (T10, T12) | amend: define hostile; attack-resistance isn't evasion; certification is an informal label; mini keeps every heading; place the notes | each defined in its bullet; the notes are guidance, never output after the Verdict |
| 7 `separate-claim-kinds` | agree; add a worked example; keep factual and value disagreement apart | both added to the reflex |
| 8 3.0.0 | agree; document migration | migration is step 1–3 below |

Her general checks, and where they stand: false balance (step 1 now says good-faith framing isn't equal support); behavioral tests, not just cases that load (step 1 below runs the eval cases; no new case written here); drift between skill and contract (Zach's (a)/(b) call below). Round 2 (reply `6645f309c516`, at `770f2fc2`, exact diffs supplied): "Agreed — no remaining blocker to presenting this as a proposal for Zach"; "This closes my requested text revisions, not adoption or verification; those remain Zach's decisions." She also notes that her summary-level review is not a negative-space pass or a StressTest run; both remain unperformed (see the last line).

## If Zach says yes

This PR changes no spec. On his yes, a follow-up PR, eval-gated under CONTRIBUTING.md:

1. replaces `qat/tools/<name>.qat.md` with the merged text (version 3.0.0) and runs `qat/cases/<name>.eval.yaml` against it, recording the run under `qat/eval-runs/<date>/<name>/`;
2. makes the standalone skill match the merged text. Two ways, and **which one is Zach's call**:
   - **(a) copy:** `qat/tools/<name>.skill.md` becomes the merged body with skill frontmatter (`name`, `version`, `description`); the two files are then kept identical by review;
   - **(b) generate:** `qat/scripts/skills.py` renders the skill from the `.qat.md`, so one file is the source. That changes the generator's job, so under AGENTS.md it needs a dissent review first;
3. updates the AGENTS.md "Open:" line, and rebuilds and bumps the Claude bundle.

Mason (relay-kit-private PR #269, design §9 Q1) builds its first GPT from whichever text Zach accepts here.

QAT: negative-space: not run (this diff is a line-by-line inventory of both texts, not a search for absences). stress-test (installed skill, 2026-10-15 upload): not run on this proposal; the review it needs is a cross-family one (Kate) on the PR.
