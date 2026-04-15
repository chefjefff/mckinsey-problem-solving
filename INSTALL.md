# Install Guide — `/problem-solving`

*2 minutes from zero to installed. One skill file. No dependencies.*

---

## Quick install

```bash
# 1. Clone this repo
git clone https://github.com/chefjefff/mckinsey-problem-solving.git

# 2. Install the skill — choose global OR project-local

# Global (works in every Claude Code session):
mkdir -p ~/.claude/skills
cp -r mckinsey-problem-solving/skills/problem-solving ~/.claude/skills/

# Project-local (only this one repo):
mkdir -p .claude/skills
cp -r mckinsey-problem-solving/skills/problem-solving .claude/skills/

# 3. Add the CLAUDE.md content
# Copy the content of mckinsey-problem-solving/CLAUDE.md and paste it at the
# top of your project's CLAUDE.md (create the file if it doesn't exist).
```

That's it. Next Claude Code session, `/problem-solving` is available.

**Verify:** type `/problem-solving` in Claude Code. If the skill loads, you're done.

---

## What this gives you

Once installed, Claude Code agents in your project will default to the 7-step problem solving method whenever you ask them strategic, analytical, or diagnostic questions.

**Before install:**
> *"Why is our CAC up?"* → Claude lists 10 possible causes with rough commentary

**After install:**
> *"Why is our CAC up?"* → Claude builds a MECE issue tree, applies 5 Whys to the binding driver, uses "what would you have to believe?" testing on each branch, and delivers a pyramid-structured recommendation with the answer at the top

The skill doesn't change Claude's knowledge. It changes the **scaffolding** Claude uses to structure an answer.

---

## Optional: persistent memory

To make `/problem-solving` a default operating principle across every conversation (not just when you invoke it), drop in a memory seed.

Claude Code maintains per-project memory at `~/.claude/projects/<slug>/memory/`.

```bash
# Find your project slug
ls ~/.claude/projects/

# Example — if your project is at /Users/you/my-project:
MEMORY_DIR=~/.claude/projects/-Users-you-my-project/memory
mkdir -p "$MEMORY_DIR"

# Create the memory file
cat > "$MEMORY_DIR/feedback_problem_solving_default.md" << 'EOF'
---
name: /problem-solving is the operating default for analysis
description: Any complex question, strategic diagnosis, or "should we do X?" decision uses the McKinsey 7-step method.
type: feedback
---

# /problem-solving is the default for analytical work

The rule: for any non-trivial analysis, diagnosis, or strategic recommendation, use the 7-step McKinsey method from Conn & McLean's *Bulletproof Problem Solving*.

1. Define the problem (SMART+, porpoise)
2. Disaggregate (MECE logic trees)
3. Prioritize (impact × ability-to-move)
4. Build workplan (hypothesis, knock-out)
5. Analyze (heuristics first, then big guns)
6. Synthesize (pyramid, cross-cutting insights)
7. Tell the story (SCR, lead with answer)

Try multiple cleaving frames. Use the bias-fighting team processes. Test against "what would you have to believe?"

Full skill: `.claude/skills/problem-solving/SKILL.md`
EOF

# Add to MEMORY.md index
echo "
## 🧭 HOW WE THINK
- [feedback_problem_solving_default.md](feedback_problem_solving_default.md) -- /problem-solving is the operating default for any analytical or strategic work.
" >> "$MEMORY_DIR/MEMORY.md"
```

---

## Optional: wire into custom agents

If you have custom Claude Code agents (orchestrators, strategists, planners), add this block near the top of each agent file:

```markdown
## 🧭 HOW YOU THINK

For any complex question, strategic diagnosis, or analytical output, use the `/problem-solving` skill (McKinsey 7-step method).

- Define the problem before running analysis
- Disaggregate into MECE logic trees
- Try multiple cleaving frames
- Use heuristics first (80/20, 5 Whys, Occam's Razor, expected value)
- Synthesize with pyramid principle
- Lead your recommendation with the answer (SCR: situation, complication, resolution)

The test: is the logic tree MECE, are hypotheses testable, does the synthesis lead with the answer?

Full method: `/problem-solving`.
```

---

## Troubleshooting

**"The skill isn't loading."**
Check `ls ~/.claude/skills/problem-solving/SKILL.md` (global) or `ls .claude/skills/problem-solving/SKILL.md` (project). The file should be there.

**"Claude isn't using the framework by default."**
Check that `CLAUDE.md` has the snippet from this repo. Claude Code loads `CLAUDE.md` into every conversation — if `/problem-solving` isn't named as the default there, Claude won't reach for it automatically.

**"I'm using Cursor / a different AI IDE."**
The skill file is just markdown. Paste it into `.cursor/rules/` (or your equivalent) and reference the 7 steps in your system prompt.

**"I want to uninstall."**
Delete the skill directory. Remove the CLAUDE.md snippet. Delete the memory file. Nothing else is touched.

---

## What next?

- Read [the case study](./examples/case-study-event-plan.md) showing the 7 steps applied to a real B2B event decision
- Share [`README.md`](./README.md) with your team or on LinkedIn
- If you want the full operating triad (Problem-Solving + Work-Plan + Mochary Method), see [github.com/chefjefff/mckinsey-mochary](https://github.com/chefjefff/mckinsey-mochary)
- Buy the book: [*Bulletproof Problem Solving*](https://www.wiley.com/en-us/Bulletproof+Problem+Solving%3A+The+One+Skill+That+Changes+Everything-p-9781119553021) by Conn & McLean

— Jeffrey
