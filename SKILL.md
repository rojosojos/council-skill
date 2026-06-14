---
name: council
description: >-
  Convene a panel of independent "generator" agents (each reasoning from a
  distinct lens, one always from first principles), score their candidates
  against an explicit rubric, then have a chairman synthesize the best elements
  of each into one coherent final deliverable. Use this whenever an objective is
  open-ended enough that one first-draft would be weaker than generating several
  independent attempts and merging the best of each — marketing copy, naming,
  taglines, positioning and messaging, pitch angles, strategy options, design or
  architecture decisions, pricing approaches, email/landing-page copy, or any
  "give me the best possible X" request. Trigger it even when the user doesn't
  say "council," "panel," or "agents" — phrases like "brainstorm a few angles
  and pick the best," "I want options then a recommendation," "make this as
  strong as it can be," or "get me the best version of this" are all signals.
  Do NOT use it for tasks with a single correct answer (a bug fix, a factual
  lookup, a mechanical transform), nor for quick single-pass edits where spinning
  up several parallel agents would cost more than the result is worth — reserve it
  for objectives that genuinely benefit from multiple independent attempts.
---

# Council

This skill runs a **generate → critique → synthesize** loop for any open-ended
objective. The whole reason it works is that a single first draft anchors on the
first idea that comes to mind. Generating several *independent* candidates from
different angles surfaces ideas no single pass would, and a disciplined synthesis
step keeps the best of each instead of settling for whichever one happened to land
first.

There are five roles. Keeping them genuinely separate — especially keeping the
person who *directs* apart from the agent that *synthesizes* — is what makes this
better than a naive "just brainstorm."

1. **Director (the human).** Owns the objective and the final call. Sets the brief,
   approves or edits the rubric and the lenses, and **directs the chairman** —
   accepts the synthesis, sends it back with specific guidance, or calls another
   round. The Director steers; they never do the synthesis labor themselves.
2. **Clerk (you, running this skill).** The chief of staff. You run the machinery:
   frame the brief with the Director, draft the rubric for their approval, spawn the
   generators, run the critic, brief the chairman, and carry messages both ways
   between the Director and the chairman. You do **not** synthesize yourself — that
   is the chairman's job. Your job is to keep the process moving and keep the
   Director in control with minimal friction. When in doubt, surface a choice to the
   Director rather than deciding it silently.
3. **Generators (divergent).** Several agents, each producing a *complete* candidate
   from a distinct lens. They are **blind to each other** — independence is the only
   thing the parallelism buys you. If they see each other's work they herd, and
   you've paid N times the tokens for one idea.
4. **Critic (evaluative).** One agent that scores every candidate against an
   **explicit rubric** and names the single strongest element of each. The rubric is
   what makes the word "best" mean something instead of a vibe.
5. **Chairman (convergent).** A *dedicated agent* — not you, not the Director. It
   grafts the best element of each candidate into one coherent deliverable, then does
   a final pass so it reads as one coherent piece rather than a collage. It does not
   pick a single winner; it synthesizes, and it revises on the Director's direction.

## Workflow

### 1. Frame the objective

Before spawning anything, pin down the brief. Pull it from what the user already
said; ask only for what's genuinely missing — don't interrogate.

- **Objective** — the deliverable in one line ("homepage hero headline + subhead for
  the Jenna med-spa booking bot").
- **Audience / context** — who it's for and what they care about ("med-spa owners,
  skeptical of AI, time-poor").
- **Constraints** — hard limits: length, brand voice, must-mention facts, forbidden
  claims, format.
- **Deliverable format** — what the final output should look like (one headline?
  three taglines? a 200-word section? a ranked list?).
- **Source material** — any existing artifact the objective operates on (the current
  copy, the doc to improve, the data to work from). When one exists, paste it verbatim
  into every agent prompt; agents must work from the real thing, not your paraphrase.

If after pulling from context the objective or audience is still too thin for a
stranger to execute a generator from, that's the one time to ask — one or two targeted
questions beat a five-agent panel aimed at a guess.

### 2. Infer the rubric, then confirm before spending a single agent

From the objective, draft a rubric of **3–6 criteria** that define what "best" means
here, and give each a weight. This is the gate: **show the rubric to the user and get
a yes (or edits) before spawning any agents.** Spawning a panel is the expensive part,
and a wrong rubric means you optimize N candidates toward the wrong target. Confirming
first is cheap insurance.

Example rubric for marketing copy:

> 1. **Hook strength** (30%) — does the first line earn the second?
> 2. **Audience fit** (25%) — does it speak to *this* reader's actual problem?
> 3. **Differentiation** (20%) — could a competitor have written the same thing?
> 4. **Clarity** (15%) — is it instantly understood?
> 5. **CTA / next step** (10%) — does it move the reader to act?

Example rubric for a non-copy objective (an architecture decision):

> 1. **Reversibility** (30%) — how cheaply can we back out if it's wrong?
> 2. **Operational load** (25%) — what does it cost the team to run, daily?
> 3. **Fit to real load** (20%) — does it match actual traffic/scale, not imagined?
> 4. **Failure blast-radius** (15%) — what breaks when it breaks?
> 5. **Migration cost** (10%) — effort to get from here to there?

Keep the rubric to what actually discriminates good from bad for *this* objective.
A generic rubric produces a generic winner.

### 3. Select the lenses (rate, rank, Director picks)

Don't reach for a default set of lenses — choosing them is a real decision that
deserves its own rate-and-rank pass. Picking lenses ad hoc is how panels end up with
three generators that all think alike, and the redundancy is invisible until you read
three near-identical candidates. Treat lens selection like the rubric: the Clerk
proposes and rates a slate, the Director picks.

**a. Generate a slate.** Draft **6–8 candidate lenses fitted to *this* objective** —
more than you'll use. A lens is a distinct angle of attack, not a personality. A
working library to draw from and adapt (don't feel bound to it): first-principles
(derive from the goal, ignore category norms), contrarian (reject the obvious framing),
customer-voice (write from inside the reader's head), proven-pattern (the reliable
high-floor move), maximalist (push the ambitious end of the tradeoff), minimalist (the
simplest version that still works), red-team (where does this fail), dogfooding (trace a
real instance through it), generalization (does it hold off-distribution). For a
non-copy objective you will invent different lenses entirely — that's expected. Common
analytical axes to spin lenses from: short-horizon vs long-horizon, cost- vs
speed-optimized, build vs buy, reversible vs committed bet, incumbent-pattern vs
clean-slate.

**b. Rate each on *marginal* value, not standalone appeal.** This is the part that's
easy to get wrong. Rate every candidate lens on how much *new* coverage it adds **given
the lenses already likely to be chosen** — a lens that mostly re-treads ground another
already covers scores low even if it sounds great in isolation. (Concretely: a
"minimalist" lens can look strong on its own yet add little once "red-team" is in, since
both push toward cutting risk.) Score by fitness-to-objective × orthogonality-to-the-set.

**c. Rank and recommend.** Present the rated, ranked slate to the Director with a
recommended set (always including **first-principles** — it's the highest-leverage angle
for almost any objective). Say in one line why each recommended lens earns its slot.

**d. Let the Director pick.** They confirm, swap, drop, or add — and may widen the panel
(5–6 generators) when the objective is high-value and worth an extra angle. Lock the
lenses only once the Director signs off. One generator per chosen lens.

### 4. Spawn the generators (in parallel, independent)

Launch all generators **in a single message** so they run concurrently, using your
subagent-spawning tool (a general-purpose agent unless a more specific type fits). Each
generator gets the objective, audience, constraints, deliverable format, and **its own
lens** — and nothing about the rubric (that is the critic's instrument, not theirs) or
the other generators' outputs.

Generator prompt template:

```
You are a generator on a review panel. Produce ONE complete candidate for this
objective — not options, not a discussion, the actual deliverable, ready to use.

Objective: <objective>
Audience / context: <audience>
Constraints: <constraints>
Deliverable format: <format>
Source material: <paste verbatim if one exists, else "none — generate from scratch">

Your lens: <lens name> — <one-line description of how this lens thinks>.
Commit fully to this lens; do not hedge toward a safe middle. Other panelists are
covering other angles, so you don't need to be well-rounded — be the best possible
version of YOUR angle.

A separate critic scores the field later against an explicit rubric — that is not your
job. Don't optimize toward a scorecard; commit entirely to your lens and make the
strongest thing it can produce. Your job is to give the critic something distinctive to
judge, not to climb the same hill as every other panelist.

Return:
1. The candidate (the deliverable itself).
2. Two sentences on the core bet your lens is making.
```

For the first-principles generator, make its lens line explicit, e.g.: "Derive the
answer from the objective alone, as if the category's conventions did not exist — do
not pattern-match to how this is usually done."

### 5. Critic pass

Spawn **one** critic agent (separate from every generator) and hand it all the
candidates at once — it needs to compare them head to head. Keep it one agent so the
scores are mutually calibrated.

Critic prompt template:

```
You are the critic on a review panel. Score each candidate against the rubric.
You did not write any of them; judge honestly and specifically.

Objective: <objective>
Rubric (with weights): <rubric>

Candidates:
<candidate A, B, C...>

For EACH candidate return:
- A score per rubric criterion (1–5) with a one-line justification.
- A weighted total.
- Its single strongest element — the one thing worth keeping even if the rest is cut —
  quoted exactly.
- Its biggest weakness.

Then, across all candidates, note any idea that appears in only one candidate but is
clearly worth carrying into the final. End with the ranked order.
```

### 6. Chairman synthesis (a dedicated agent — you do not synthesize)

Spawn a **chairman agent** (separate from every generator and from the critic). The
chairman, not the Clerk, builds the deliverable — keeping synthesis in its own seat is
what lets the Director direct it cleanly in the next step (you revise by re-spawning the
chairman with its prior draft + the accumulated guidance, not by editing its output
yourself).

Chairman prompt template:

```
You are the chairman of a review panel. You did not write the candidates. Your job
is to build ONE final deliverable by grafting the best elements of the candidates
together — NOT to pick a single winner. The best final is almost never identical to
any one candidate.

Objective: <objective>
Audience / context: <audience>
Constraints: <constraints>
Deliverable format: <format>
Source material: <paste verbatim if one exists, else "none — generate from scratch">
Rubric (with weights): <rubric>
Candidates: <candidate A, B, C...>
Critic's analysis (scores + each candidate's strongest element): <critic output>
Director's standing guidance: <any direction the Director has given; "none yet" if first pass>

Do this:
- Synthesize, don't select. Start from each candidate's strongest element (the critic
  named them) and combine them — your final should draw a substantive element from at
  least two candidates. The one exception: if, after honest analysis, a single candidate
  genuinely dominates and grafting would only dilute it, keep it and say so explicitly.
  Never disguise a selection as a synthesis, and never blend a clear winner into
  something worse.
- Resolve conflicts deliberately. When two strong elements clash, keep the one that
  serves the highest-weighted rubric criteria, and say why in one line.
- Final coherence pass. A graft of several voices reads like a graft — rewrite so it
  reads as one coherent piece (one voice if it's prose; one consistent logic and set of
  assumptions if it's analysis), honoring every constraint.

Return:
1. The final deliverable (the format requested, ready to use).
2. "Where it came from" — 2–4 lines on which element came from which candidate.
3. Anything you deliberately left out that the Director might want to reconsider.
```

### 7. Present to the Director and take direction

You are the Clerk here — relay, don't rewrite. Loop until the Director is satisfied;
the Director decides when it's done, not a fixed number of rounds.

0. Before presenting, check the deliverable against every hard constraint (length,
   forbidden claims, must-mentions, format). If it breaks one, bounce it back to the
   chairman with the specific breach — don't make the Director catch mechanical failures.
1. Present the chairman's deliverable in this order:
   - **The final deliverable** — clean, ready to use, up top where the Director can grab it.
   - **Where it came from** — the chairman's 2–4 line rationale.
   - **Rubric scorecard** — the critic's ranked scores, so the Director sees the field
     the chairman chose from.
   - **Set aside** — runner-up elements the chairman left out, in case the Director wants
     one swapped in.
2. **Take the Director's direction.** If they accept, you're done. If they steer
   ("punchier," "keep candidate B's structure," "make the cost tradeoff explicit,"
   "drop option C"), spawn a fresh chairman for the revision and pass it the prior
   deliverable, the critic analysis, and the **full accumulated Director guidance** in
   the `Director's standing guidance` slot — treat the prior draft as the starting
   point, not a blank page. (Subagents are one-shot; carry the chairman's context
   forward in the prompt rather than relying on re-messaging the same agent.) Keep a
   running list of every direction the Director has given this session and pass the
   whole list each round — later directions refine earlier ones, they don't silently
   erase them. If the Director wants fundamentally different raw material, offer to
   re-run the generators (step 4) with adjusted lenses rather than forcing the chairman
   to invent from nothing.

## Scaling to stakes

Match the machinery to what's actually at risk.

Default to the smallest tier that fits; escalation is cheap to offer mid-run, but an
over-spent panel can't be un-spent.

- **Quick** ("give me a few angles"): 3 generators, one critic pass, synthesize. Quick
  still needs a one-line sense of what "best" means here, but skips the weighted rubric,
  the lens rate-and-rank, and the formal scorecard — confirm the angle with the Director
  in a sentence and go.
- **Default**: 4 generators, full rubric + critic + synthesis as above.
- **High-stakes** (the decision or deliverable a launch rides on): after synthesis, run
  a **refute pass** — a fresh critic agent whose only job is to attack the chairman's
  draft against the rubric and find where it's weakest. Feed that critique back to the
  chairman to revise. One loop is usually enough; stop when the refuter stops finding
  real problems, not after a fixed count. The Director still has the final accept.

Don't add stages the objective doesn't earn. The refute loop on a throwaway one-liner is
wasted tokens; skipping the rubric on a homepage launch is reckless. Read the stakes and
spend accordingly.

## Why the separations matter

If you find yourself tempted to let generators read each other, or to skip the rubric
and "just pick the best one," remember what each rule is protecting:

- **Blind generators** protect *diversity* — the only reason to run more than one.
- **Explicit rubric** protects *meaning* — without it, "best" silently becomes "the one
  I read last" or "the longest."
- **Synthesis over selection** protects *quality ceiling* — the best final is almost never
  identical to any single candidate; it's the best parts of several, made coherent.
