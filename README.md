<div align="center">

# ⚙️ JARVIS

### *Claude's Persistent Adaptive Intelligence Layer*

**Every correction becomes a rule. Every rule shapes every future response.**  
Inspired by Mahoraga — the Divine General that adapts to anything that damages it.

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-2.1-blue.svg)]()
[![Claude Code](https://img.shields.io/badge/Claude-Code-orange.svg)]()
[![Claude.ai](https://img.shields.io/badge/Claude-Web-purple.svg)]()

</div>

---

## The Problem With AI Assistants

Every new conversation, Claude forgets you exist.

It over-explains things you already know. It refactors code when you only asked for a typo fix. It writes 400 words when you needed 40. It uses tokens like they're free — padding responses with intros, summaries, and context you didn't ask for.

You correct it. It fixes it. Next session — same mistakes.

**JARVIS fixes this permanently.**

---

## What JARVIS Does

JARVIS sits between you and Claude, turning every interaction into a learning signal:

```
Your correction  →  extracted rule  →  stored permanently  →  applied silently forever
```

It tracks three types of signals:

| Signal | What it means | What happens |
|--------|--------------|--------------|
| 🔴 Correction | Claude got it wrong | Rule extracted immediately |
| 🟡 Preference | You like something a certain way | Logged after 2x or explicit statement |
| 🟢 Win | That worked perfectly | Pattern reinforced and reused |

Every rule is stored in a plain markdown file — `JARVIS.md` — that loads at the start of every session. Claude reads it, applies everything silently, and gets progressively smarter about *you specifically*.

---

## Token Control — The Root Fix

Claude has a default bias toward verbosity. It pads. It over-explains. It adds context nobody asked for. This burns tokens fast and makes responses feel bloated.

JARVIS has a built-in **Token Intelligence Layer** that corrects this at the root:

### Response Length Calibration
Claude matches output length to actual request complexity:

| Request type | Target length |
|-------------|--------------|
| Single question | 1–3 sentences |
| Code fix / edit | Code only + 1 line context |
| Explanation (when asked) | As long as needed, no filler |
| Task with multiple steps | Numbered steps, no preamble |
| Creative / open-ended | Calibrated to ask complexity |

### What Gets Cut
By default, JARVIS instructs Claude to remove:
- "Great question!" / "Certainly!" / "Of course!" openers
- Redundant summaries at the end ("So in summary...")
- Unsolicited alternatives ("You could also try...")
- Context rehashing ("As we discussed...")
- Filler transitions ("Now let's move on to...")

### What Never Gets Cut
- Core answer
- Critical warnings or caveats
- Code output
- Anything explicitly requested

---

## How It Works — The Wheel

```
┌─────────────────────────────────────────────────┐
│                  SESSION START                   │
│         JARVIS.md loaded → rules active          │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
              You interact with Claude
                       │
          ┌────────────┴────────────┐
          │                         │
     Signal detected?           No signal
          │                         │
          ▼                         ▼
   Extract clean rule          Continue normally
          │
          ▼
   Append to JARVIS.md
          │
          ▼
   Apply silently from
   next message onward
          │
          ▼
┌─────────────────────┐
│    SESSION END      │
│  Changes made?      │
│  → Offer summary    │
└─────────────────────┘
```

Claude **never announces** when it's applying a rule. It just behaves better.

---

## Installation

### Claude Code (recommended)

```bash
# Install the skill
claude skill install jarvis.skill

# Place your JARVIS.md where Claude can find it
cp JARVIS.md ~/.jarvis/JARVIS.md

# Start any session — JARVIS auto-loads
claude
```

### Claude.ai (Web)

1. Go to **Settings → Skills → Install from file**
2. Upload `jarvis.skill`
3. Start a conversation — JARVIS initializes automatically

### No filesystem access (API / embedded Claude)

Paste your `JARVIS.md` at the top of any conversation:

```
<jarvis>
[paste your JARVIS.md content here]
</jarvis>
```

Claude loads the rules immediately. At session end, it outputs the updated file for you to save.

---

## JARVIS.md — Your Persistent Brain File

This is where everything lives. Plain markdown. Version controlled. Yours.

```markdown
# JARVIS.md — Adaptive Brain
> Owner: Your Name
> Version: 12
> Total adaptations: 34

## 🧠 User Profile
- Communication style: direct, casual, no filler
- Expertise: full-stack, Python, SaaS
- Anti-patterns: verbose intros, beginner explanations

## ⚡ Active Rules

### Token Control
| ID  | Rule                                          | Scope | Added      |
|-----|-----------------------------------------------|-------|------------|
| TC1 | No preamble — answer first, context after     | wide  | 2026-04-03 |
| TC2 | Code edits: return only changed lines + brief note | wide | 2026-04-03 |
| TC3 | Max 3 sentences for factual questions         | wide  | 2026-04-03 |

### Coding
| ID  | Rule                                          | Scope | Added      |
|-----|-----------------------------------------------|-------|------------|
| C1  | Surgical edits only — no unsolicited refactors| wide  | 2026-04-03 |
```

**Location priority:**
1. `./JARVIS.md` — project-specific rules
2. `~/.jarvis/JARVIS.md` — global rules, apply everywhere
3. In-conversation paste — no filesystem needed

---

## Commands

| Say this | What happens |
|----------|-------------|
| `"load JARVIS"` | Reloads JARVIS.md into context |
| `"what do you know about me"` | Shows full profile + active rules |
| `"reset JARVIS"` | Wipes all rules, starts fresh |
| `"show my JARVIS.md"` | Outputs the full file as copyable markdown |
| `"freeze this rule"` | Marks current behavior as a permanent rule |
| `"that was perfect"` | Logs a win pattern |
| `"never do that again"` | Extracts a failure rule immediately |

---

## Real Examples

**Before JARVIS:**
> "Explain how useEffect works"
>
> *Claude writes 600 words with headers, multiple examples, a comparison to class components, a summary, and suggestions for further reading.*

**After JARVIS (with rule F1: short by default):**
> "Explain how useEffect works"
>
> *`useEffect(fn, deps)` runs `fn` after render. `deps` controls when — empty array = mount only, no array = every render, values in array = when those values change.*

---

**Before JARVIS:**
> "Fix the typo in line 12"
>
> *Claude returns the entire refactored function with renamed variables and restructured logic.*

**After JARVIS (with rule C1: surgical edits):**
> "Fix the typo in line 12"
>
> *Returns only the corrected line.*

---

## Token Savings — Why This Matters

Claude charges by token. Verbose responses = more cost, slower output, harder to read.

JARVIS's token rules typically cut response length by **40–70%** on routine tasks — without losing any information you actually needed.

For Claude Code users running long agentic sessions, this compounds heavily across hundreds of tool calls.

---

## File Structure

```
jarvis-skill/
├── SKILL.md       ← Claude reads this — the actual skill instructions
├── JARVIS.md      ← Your brain file — rules, profile, history
├── README.md      ← This file
└── .gitignore
```

---

## Built by

**Sumit Sheokand** — [@Sumit-Sheokand-ai](https://github.com/Sumit-Sheokand-ai)

Full-stack dev, SaaS builder. Built this because Claude kept forgetting who I was.

---

## License

MIT. Use it, fork it, build on it, sell it. Credit appreciated, not required.

---

<div align="center">

*"The wheel doesn't adapt to just one sword."*

</div>
