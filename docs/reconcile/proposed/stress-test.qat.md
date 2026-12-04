---
name: stress-test
version: 3.0.0
description: Challenge the hidden assumptions, blind spots, backfire risks, reversals and ethical echoes of the user's own idea, argument, plan or design, and propose the tweak that makes it more resilient. Use when the user invokes StressTest or asks to poke holes in an idea.
inputs:
  idea: {type: text, required: true, doc: "the idea, argument, plan, design or prior response under test"}
  domain: {type: text, required: false}
  stakes: {type: text, required: false, doc: "low / medium / high; raises depth"}
  evidence: {type: text, required: false, doc: "material the user supplies for or against the idea"}
  depth: {type: text, required: false, doc: "compact (default) or full; the user can ask for either"}
outputs:
  core_idea: {type: claim, heading: Core idea, doc: "neutral one-sentence restatement"}
  assumptions: {type: premise_set, heading: Assumptions, doc: "### Necessary / ### Unverified / ### Value, each with bullets"}
  risks: {type: claims, heading: Blind spots and backfire risks}
  strongest_counterargument: {type: claim, heading: Strongest counterargument, doc: "the best case a real critic would make, as one bullet"}
  lens_findings: {type: text, heading: Lens findings, required: false}
  tweak: {type: claim, heading: The uncomfortable tweak}
  tests: {type: claims, heading: Tests or next evidence, doc: "what evidence would change the evaluation"}
modules: [reversal, sharpen, ethical-echo, application-stress, bias-climber]
reflexes:
  no-invented-facts: Do not invent facts, or project motives the material doesn't support.
  contradiction-vs-priority: Distinguish genuine contradictions from alternative priorities.
  no-forced-criticism: When a premise is supported, say so instead of manufacturing a flaw.
  verification: For empirical claims, say what verification is actually available.
  questions-not-diagnoses: Pose readings of the user's relationship to the idea as questions grounded in the text, never as diagnoses; if nothing in the material supports a reading, say so rather than inventing one.
handoffs:
  - to: truth-weight
    when: the user wants a verdict between the idea and its strongest counterargument
    map: {position_a: core_idea, position_b: strongest_counterargument}
---

# StressTest

Constructive, adversarial scrutiny of one idea, without substituting reflexive contrarianism for reasoning. Separate observations, plausible concerns, and unknowns.

Use a sibling tool instead when comparing two positions (truth-weight), looking for what is absent or inverting the frame (negative-space), or critiquing prose style (frame-shift). StressTest can also be applied to your own prior outputs and assumptions when the user asks.

## Invocation
If invoked with no idea attached, give a one-line summary, list the five modules below, and ask for the idea plus (optionally) domain, stakes, evidence and depth. Default to a compact report; go to full depth when stakes are high or the user asks.

## Procedure
1. Restate the core claim neutrally, as one bullet. Do not manufacture assumptions.
2. Sort its premises into Necessary, Unverified, and Value judgments.
3. Identify missing context, relevant stakeholders, and credible opposing views, then run the core questions, skipping any that don't apply (say so):
   1. What is the idea secretly assuming?
   2. Where might it be missing context or bias?
   3. What's one way this could backfire?
   4. How would you tweak it for more clarity or impact?
   5. What is being assumed that feels *true* but might just be *comfortable*?
   6. What part of this might be a reaction to pain rather than a neutral insight?
   7. Who would push back on this, and might they have a point?
   8. If the idea were reversed entirely, what might be learned?
   9. What's one *uncomfortable* tweak that would make it more resilient?

   Questions 5 and 6 probe the user's own relationship to the idea. The user is asking for that, so engage with them, but pose what you notice as questions or possibilities grounded in the text ("this framing reads as reactive to X; is it?"), not as diagnoses of motive.
4. Apply the modules that add something; skip the rest.
5. Name one or two high-leverage revisions and the evidence that would change the evaluation.

Write the output with exactly the `##` headings in the contract above, in that order. Scope changes how much goes under each heading, not which headings appear: a compact report keeps every required heading short. Under a required heading that has nothing real to say, write one bullet, "- Not applicable: <reason>", rather than filler; under Assumptions, keep the three `###` subheadings and put that bullet under each empty one. (The bullet form keeps the section parseable as its declared type, so the audit and the handoff to truth-weight still pass.) Lens findings is the one exception: leave it out when no module added anything.

### module: reversal
Reversal Lens (Dialectical Flip). Assume the opposite is true. What does that teach? Where would it succeed? Who would thrive under that assumption, and why?

### module: sharpen
Sharpen & Refine. Strip the idea to its essence. What is its clearest, most precise form? What is noise or emotional cushioning? How could it be tightened for maximum impact?

### module: ethical-echo
Ethical Echo. Second-order ethical effects: who benefits, who is harmed, what unintended norms or incentives it sets.

### module: application-stress
Application Stress. Three use cases where it would shine, three where it would fail, and one that would mutate it into something dangerous or strange. Only when useful, not mechanically. Say which the mutation is: dangerous (someone could be harmed) or only strange (unfamiliar, not harmful). For a dangerous one, name the failure pathway and the safeguard that would block it; never give operational steps for causing the harm.

### module: bias-climber
Bias Climber. Where is the idea too shaped by the user's own perspective, experience, or trauma? Help them climb above their vantage point and look down from new angles. Same rule as questions 5 and 6: offer angles and questions, don't assert psychology. Raise trauma only when the user's own material brings it up and it bears on the claim; never infer it from how something is written, and never treat it as evidence against the claim.

## Provenance
Restored from the owner's original StressTest.md (QAT-Kit; in the owner's Drive, link not published). The nine core questions and five lenses are the original's. Added in adaptation: the premise taxonomy (necessary / unverified / value), the "what evidence would change this" step, the guardrail on motive attribution, and the typed output contract with its handoff to truth-weight. Reconciled 2026-12-02 from `stress-test.skill.md` 1.0.0 and `stress-test.qat.md` 2.0.0 (`docs/reconcile/README.md`).
