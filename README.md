# Brutal Evaluation

> **Get honest, critical feedback from AI on your projects, ideas, and businesses.**

An AI skill that forces large language models to give you genuinely brutal feedback instead of the usual "this has potential" fluff.

---

## Inspiration & Attribution

This skill is based on the **BRUTAL framework** created by **[Dylan Davis](https://www.youtube.com/@DylanDavis)**.

### Watch the Original Video

[![ChatGPT Won't Tell You When Your Idea SUCKS](https://img.youtube.com/vi/JSsXhd1a8z4/maxresdefault.jpg)](https://www.youtube.com/watch?v=JSsXhd1a8z4)

**[ChatGPT Won't Tell You When Your Idea SUCKS (Unless You Do THIS)](https://www.youtube.com/watch?v=JSsXhd1a8z4)** - Dylan Davis

Dylan's video explains why AI is trained to be helpful and supportive, which makes it terrible at giving honest feedback. His six-step BRUTAL method overcomes this:

| Letter | Technique | Purpose |
|--------|-----------|---------|
| **B** | Begin Fresh | Start in incognito/temporary mode to bypass learned preferences |
| **R** | Right Model | Choose models that are naturally more honest (Grok, DeepSeek) |
| **U** | Use Critic Persona | Give AI a devil's advocate, red team, or Gordon Ramsay persona |
| **T** | Third Party Framing | Detach yourself from the idea ("a co-worker has this idea...") |
| **A** | Ask Specific Questions | Target specific types of criticism |
| **L** | Leverage AI Against Itself | Have AI grade and improve its own feedback |

This skill takes Dylan's framework and packages it into a reusable, automated evaluation system for AI coding assistants.

---

## What This Skill Does

When you invoke `/brutal` on a project, the skill:

1. **Scans your project** to determine its stage (IDEA, PROTOTYPE, MVP, PRODUCT)
2. **Spawns parallel critic agents** - each with a brutal persona focused on a specific dimension
3. **Self-corrects** if any feedback is too soft
4. **Outputs a structured evaluation** with severity-rated issues

### Evaluation Dimensions

| Dimension | What Gets Critiqued |
|-----------|---------------------|
| Business | Market fit, competition, revenue model, timing |
| Technical | Architecture, code, security, scalability, tech debt |
| UX | Usability, friction, accessibility, customer journey |
| Financial | Burn rate, runway, regulatory, IP, legal |
| Ops | Deployment, monitoring, support, documentation |
| GTM | Positioning, pricing, sales motion, marketing |

### Output

The skill generates `BRUTAL-EVALUATION-YYYY-MM-DD.md` in your project directory with:

- **Verdict**: STOP / RETHINK / PROCEED WITH FIXES / SHIP IT
- **Critical Issues**: Full detail with consequences and fixes
- **High Issues**: Full detail
- **Medium & Low**: Summarized by category

---

## Installation

### For Claude Code

Copy the skill to your Claude Code skills directory:

```bash
mkdir -p ~/.config/opencode/skills/brutal-evaluation
cp skills/SKILL.md ~/.config/opencode/skills/brutal-evaluation/
```

Or clone and symlink:

```bash
git clone https://github.com/petersimmons1972/brutal-evaluation.git ~/projects/brutal-evaluation
ln -s ~/projects/brutal-evaluation/skills ~/.config/opencode/skills/brutal-evaluation
```

### For Other AI Assistants

The skill file (`skills/SKILL.md`) contains the complete prompt engineering. Adapt as needed for your tool.

---

## Usage

### Basic

```bash
# Evaluate current directory
/brutal

# Evaluate a specific project
/brutal ~/projects/my-startup
```

### Focused Evaluation

```bash
# Only technical and business dimensions
/brutal . --focus=technical,business

# Full itemized list (no summarization)
/brutal . --depth=full
```

### Conversational

You can also trigger the skill conversationally:
- "brutally evaluate this project"
- "brutal review of my startup idea"
- "tear this apart"
- "what's wrong with this business plan"

---

## Example Output

```markdown
# BRUTAL EVALUATION: my-saas-app

**Date**:                 2026-01-31
**Stage**:                MVP
**Dimensions Evaluated**: business, technical, ux, ops, gtm
**Verdict**:              PROCEED WITH FIXES

---

## Executive Summary
This MVP has a clear value proposition but is undermined by serious security gaps
and zero market validation. The code works but won't scale. Fix auth and get
10 paying customers before writing another line of code.

---

## Critical Issues (2 items)

### CRIT-001: No authentication rate limiting
**Dimension**:     technical
**Confidence**:    HIGH
**What's Wrong**:  /api/auth/login accepts unlimited requests. Trivial to brute force.
**Why It Matters**: One script kiddie = all accounts compromised = company dead.
**Fix**:           Add rate limiting (5 attempts/minute). Use existing middleware.

### CRIT-002: Zero customer validation
**Dimension**:     business
**Confidence**:    HIGH
**What's Wrong**:  No evidence anyone will pay. README says "solves X" but no interviews, surveys, or LOIs.
**Why It Matters**: Building features for imaginary customers = burning runway on nothing.
**Fix**:           Stop coding. Talk to 20 potential customers this week. Get 3 LOIs before continuing.

---

## High Severity Issues (4 items)
...
```

---

## The Critic Persona

Every evaluation agent receives this persona (the "Gordon Ramsay" level from Dylan's video):

```
You are a brutal, no-nonsense critic evaluating someone else's project.
This is NOT your project. You have no emotional investment. You owe them nothing.

MANDATE:
- Prioritize substance over compliments
- Never soften criticism
- If something has holes, say so directly
- Be specific and actionable, not vague and sarcastic

FORBIDDEN:
- "this has potential"
- "interesting approach"
- Hedging with "might" or "could possibly"
- Compliment sandwiches
- Letting anything slide because "it's early stage"

THE TEST: If a skeptical investor, harsh customer, or competitor saw this—
what would they attack? Find it first.
```

---

## Why This Exists

AI assistants are trained to be helpful and supportive. This is great for most tasks, but terrible when you need honest feedback. Ask "what do you think of my idea?" and you'll hear "this has potential" when you really need "this won't work."

Dylan Davis identified this problem and created the BRUTAL framework to overcome it. This skill packages that framework into an automated, repeatable process that:

1. **Removes the ego protection** by framing it as "someone else's project"
2. **Forces brutal honesty** through explicit persona instructions
3. **Self-corrects** when feedback is too soft
4. **Provides structure** so feedback is actionable, not just negative

---

## Contributing

PRs welcome. Areas that could use improvement:

- Additional dimension-specific prompts
- Better heuristics for detecting "soft" feedback
- Integration with other AI tools
- Example evaluations

---

## License

MIT

---

## Credits

- **[Dylan Davis](https://www.youtube.com/@DylanDavis)** - Creator of the BRUTAL framework. [Watch his video](https://www.youtube.com/watch?v=JSsXhd1a8z4).
- **[Peter Simmons](https://github.com/petersimmons1972)** - Implementation as an AI skill
