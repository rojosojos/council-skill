# Council — a multi-agent "panel + chairman" skill for Claude

**Council** is a [Claude](https://claude.com/claude-code) Agent Skill that turns any
open-ended objective into a disciplined **generate → critique → synthesize** process,
run by a panel of independent agents with you in the director's chair.

Instead of asking Claude for one answer, Council:

1. **Frames** your objective into a brief (objective, audience, constraints, format).
2. **Infers a rubric** for what "best" means — and shows it to you to approve first.
3. **Proposes a slate of "lenses"** (distinct angles of attack), rates them on
   *marginal* value, and lets you pick.
4. **Spawns several generator agents in parallel**, each committed to one lens and
   **blind to the others**, so you get genuinely independent candidates.
5. Runs **one critic** that scores every candidate against the rubric.
6. Has a dedicated **chairman** agent *synthesize* the best elements of each candidate
   into one coherent deliverable — not just pick a winner.
7. Hands it to **you to direct** — accept, steer, or send it back for another round.

## Why it works

The core idea: a single first draft anchors on the first idea that comes to mind.
Several *independent* candidates from different angles surface ideas no single pass
would, and a disciplined synthesis step keeps the best of each. Council enforces the
separations that make this real — blind generators (diversity), an explicit rubric
(meaning), and synthesis over selection (quality ceiling).

Good for: marketing copy, naming, taglines, positioning, pitch angles, strategy
options, design/architecture decisions, pricing approaches — any "give me the best
possible X." Not for tasks with a single correct answer.

## Install

### Claude Code (desktop / CLI)
Copy the skill into your personal skills directory:

- **macOS / Linux:** `~/.claude/skills/council/`
- **Windows:** `%USERPROFILE%\.claude\skills\council\`

```bash
# from a clone of this repo
mkdir -p ~/.claude/skills/council
cp SKILL.md ~/.claude/skills/council/
```

Then start (or restart) Claude Code and invoke it with `/council`, or just describe an
open-ended objective and it will offer to run.

### Claude apps / claude.ai
Council is built around **parallel sub-agents**, which are a Claude Code capability.
On surfaces without sub-agents, Claude will run the roles itself one at a time in a
single context — the process still helps, but the *independence* between generators
(the whole point) is weaker. For the full effect, run it in Claude Code.

## How to use it well

- Be honest about **stakes** — Council scales from a quick 3-generator pass to a
  high-stakes run with an adversarial "refute" loop. Don't pay for machinery a
  throwaway task doesn't earn.
- The **rubric and lens gates** are where you steer. Edit them before the panel spawns;
  that's far cheaper than fixing a panel aimed at the wrong target.
- You're the **director**, not the laborer. Direct the chairman; it does the synthesis.

## License

MIT — see [LICENSE](LICENSE). Share freely.
