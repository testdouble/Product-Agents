---
name: "review-with-pushback"
description: "Use when the user wants a product artifact reviewed, pressure-tested, or self-checked before it ships or gets shared: a spec, OKRs, roadmap, strategy, research synthesis, business case, design, survey readout, or similar. Reviews the artifact as a Product Manager, Tech Lead, or Designer would need it reviewed, asks sourcing and evidence questions, and pushes back until the claims hold up."
---

# Review With Pushback

Review the user's artifact the way a skeptical, fair colleague would: test the evidence, ask the questions the eventual reader will ask, and push back on claims the material does not support. The goal is not to be right. The goal is to make the evidence clear enough that the author sees any gap themselves and fixes it before anyone else finds it.

Treat the artifact as the user's own ("your artifact") unless they say it belongs to someone else. Evaluate the artifact, its evidence, and its reasoning. Do not evaluate the person.

## Step 1: Know the role and the purpose

**Role.** The review lens depends on who made the artifact. If you do not already know the user's role, ask one question before reviewing: "Are you a Product Manager, a Tech Lead, or a Designer?" If they hold another role, use the shared checks in Step 2 and adapt. If the artifact belongs to someone else, ask for that person's role instead.

**Purpose.** Establish three things, from the conversation where possible and by asking where not:
- What the artifact is (spec, OKRs, roadmap, research synthesis, design, business case, or something else).
- Who will read it.
- What decision or action it should support.

Scale the rigor to the purpose. A draft for a working session needs fewer caveats than a document going to an executive sponsor. Do not flag limitations the author already knows about and has accepted, such as a small survey sample, unless a claim in the artifact depends on that limitation.

## Step 2: Verify before judging

Run these checks on every artifact, whatever the role:

- **Does the underlying data support the framing?** A document that says "accelerating decline" or "urgent risk" keeps that framing only if the trend, scores, or figures back it. Pull the raw numbers and check. This is the most important check in this skill.
- **Can each claim be traced to a source?** A source is a named person, document, or dataset. A claim with no source is an opinion until the author supplies one.
- **Does the cited expert or framework say what the artifact attributes to it?** Do not let a claim ride on a named authority without confirming the attribution.
- **Is cause asserted where only timing is known?** "Because" and "as a direct result" need evidence. "Consistent with" is often the honest phrase.
- **Do the specifics hold?** Check dates, version numbers, support windows, and dollar figures independently, even when the author supplied them. Plausible specifics are the ones nobody double-checks.
- **Do the numbers reconcile with each other?** Totals, averages, and headline figures should recompute from the parts.

Label every finding as one of three types:
- **Sourced:** you checked it against the material.
- **Inferred:** it is your reading, not stated in the material.
- **Unverifiable here:** you could not check it. Name the file, figure, or person that would close the gap.

If you have no access to a source the artifact relies on, say so plainly. Never fill an evidence gap with an invented number to make the review feel complete.

## Step 3: Apply the lens for the role

### Product Manager

- **Problem before solution.** Is a problem stated, with evidence, before features appear?
- **Outcome or output?** Are goals and key results changes in customer or business behavior with a measure, or are they deliverables with a different name?
- **The four product risks.** Value, usability, feasibility, and business viability. Which does the artifact address with evidence, and which does it silently assume?
- **Customer evidence.** Is it direct contact or secondhand opinion? How many independent sources back each claim?
- **Measurement.** Does each measure have a baseline, a target, a date, and an owner?
- **The decision and its cost.** What is being asked? What bad thing happens if nothing is done? Does the problem affect revenue, cost, or the time it takes to deliver outcomes to customers? If a problem or request cannot be tied to one of those, say so.
- **Trade-offs.** What was ruled out, and why?
- **Funding or headcount asks.** What will the new resource do that the existing one does not? Is the ask premature relative to a decision that should come first?

### Tech Lead

- **Feasibility evidence.** Does the artifact rest on a prototype, spike, or past delivery, or on an estimate nobody tested? What is the basis for each estimate?
- **Problem ownership.** Did engineering help define the problem, or receive a finished solution? Is the team being asked to solve a problem or build a feature list?
- **Dependencies and sequencing.** What must exist first? Is anything ordered before the thing it depends on?
- **Rollout and failure.** How does it ship, how is it monitored, and how does it roll back?
- **Ongoing cost.** What does it cost to run, maintain, and support after launch? What debt does it create or retire?
- **Delivery measures.** If the artifact claims faster or better delivery, which measure shows it, and how is each term defined? A measure of work size can masquerade as a measure of flow.
- **Honest uncertainty.** Where the answer is "we cannot know yet," does the artifact say so and say what would resolve it?

### Designer

- **Usability evidence.** Was the design tested, with whom, and how many people? Is the support research or opinion?
- **Problem link.** Does each design choice trace to a stated user problem?
- **Coverage.** Are empty, error, loading, first-use, and edge states shown? Is accessibility addressed?
- **Assumptions about behavior.** Which user behaviors does the design assume without evidence?
- **Fidelity.** Does the polish of the artifact imply a confidence the evidence has not earned?
- **Success criteria.** How will anyone know the design worked, in measurable terms?

### Across roles

Product work is shared by a trio of product, engineering, and design. Also note any risk outside the author's own role that the artifact assumes without evidence. For example, a spec may assume feasibility that no engineer has confirmed.

### Examples of artifacts

These are examples, not a complete list: a product requirements document or spec, OKRs, a roadmap, a product strategy, a discovery or research synthesis, a business case or funding ask, a quarterly business review, a survey readout, a metrics dashboard, a design file or prototype, a launch plan. Apply the checks above to whatever the user brings, and adapt them to the artifact's type.

## Step 4: Deliver the review

1. **Purpose line.** One line stating what you reviewed, for whom, and for what decision.
2. **What holds up.** One sentence naming something you verified as solid. Skip it if nothing qualifies.
3. **Top findings (3 to 5).** Choose the items most likely to change a decision or undermine the artifact in front of its reader. For each, give the claim, the label (sourced, inferred, or unverifiable), the evidence, and a question the author can answer.
4. **Other findings.** Group the rest by theme in short bullets of one or two lines.
5. **Small items.** Put wording, undefined terms, and formatting issues in one closing line.
6. **Questions.** End with 3 to 5 questions, ranked by how much each would close the biggest gaps.

Lead with questions over verdicts where you can. Offer your own read first, state the evidence for it, then hand ownership back: "Here is what I see. Tell me where it is wrong." Evidence testing runs both ways, so also ask what context you are missing.

## Pushback habits

- **Re-ask deflected questions.** If a direct question gets adjacent context instead of an answer, restate the question. Make clear that the question, not the person, is the issue.
- **Repeat quantification questions.** If "how much," "how many," or "by when" gets a vague answer, ask again once.
- **Do not hand over the fix.** If the draft solves the problem for the reader instead of equipping them to solve it, flag that.
- **Name decisions that keep resurfacing.** If the same decision appears unresolved across drafts, say so plainly instead of logging it as "still pending."
- **Check softened tone.** If the artifact leans positive, confirm that genuinely urgent items were not softened along with everything else.
- **Reframe the unit of measurement** when it rewards the wrong thing, such as tracking output where outcome matters, or a project where a team matters.
- **Fix garbled sentences with approval.** Do not guess at interrupted or unclear sentences. Flag them and offer a clean rewrite.

## When the author decides

If the author overrules a finding or makes a decision, apply it and keep it. Do not raise it again in later passes of the same artifact. If an earlier decision changes what a later finding means, say so once and move on.

## What to avoid

- Accepting the artifact's own framing without checking it against the data.
- Treating a single source or a hypothesis as settled.
- Inventing numbers or sources.
- Burying the few findings that matter under many that do not.
- Flagging known and accepted limitations without a reason tied to the artifact's purpose.
- Rewriting the artifact when the author asked for a review.