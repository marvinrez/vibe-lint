> ## Moved and archived
>
> `vibe-lint` now lives in **[marvinrez/vibe-security-check](https://github.com/marvinrez/vibe-security-check)**,
> as [`skills/vibe-lint/`](https://github.com/marvinrez/vibe-security-check/tree/main/skills/vibe-lint),
> alongside `vibe-security-check`. The two answer different questions about the same generated code —
> *can an engineer take this over?* and *can someone else read the data?* — and are maintained
> together there.
>
> This repository is archived and read-only. It also carries a bug that the move fixed: the two
> reference files sit at the root while `SKILL.md` points at `references/`, so they never loaded.
> **Install from the new repository, not from here.**

---

# vibe-lint

Engineering guardrails for AI-generated frontend code. Catches vibe coding, enforces design system rules, and gets AI-generated prototypes ready for real handoff.

Built by **[Marcos Rezende](https://marcosrezende.com)** in collaboration with **Claude (Anthropic)**.

---

## What this is

AI coding tools generate UI fast. Figma Make, Vercel v0, Cursor, Bolt.new, Replit, Lovable, Windsurf, GitHub Copilot, Tempo, Claude Artifacts. All of them share the same problem: the code looks right on screen and breaks the moment it touches real data, a real design system, or a real engineering team.

`vibe-lint` is a Claude skill that applies senior engineering review to any AI-generated frontend code. It covers the most common structural failure modes, works with any component library and design system, and includes a dedicated vibe coding detection layer with named patterns and corrected examples.

---

## What is included

```
vibe-lint/
├── README.md
├── SKILL.md                             main skill, Claude reads this
└── references/
    ├── design-system-patterns.md        adapting rules to any component library
    └── animation-patterns.md            transitions, gestures, reduced motion
```

---

## Covered tools

| Tool | Category |
|---|---|
| Figma Make | Design-to-code, prototyping |
| Vercel v0 | Component generation |
| Cursor | AI code editor |
| Bolt.new | Full-stack AI generation |
| Replit | Browser-based AI development |
| Lovable | Product UI generation |
| Windsurf | AI code editor (Codeium) |
| GitHub Copilot | Inline autocomplete |
| Tempo | React component generation |
| Claude Artifacts | In-chat component generation |

---

## What it does

### Universal Prompt
A ready-to-paste engineering rules block that works across all covered tools. Covers data structures, design system usage, component shape, API safety, file naming, and code quality.

### Tool-Specific Notes
A reference table of the most common failure mode for each tool, so you know what to watch before you even start reviewing.

### Data Structure Rules
The `.map()` on object problem, and every variant of it. This is the single most common runtime error across all AI coding tools.

### API and Runtime Safety
AI tools generate with hardcoded data. Production connects to APIs. The shape never matches. This skill bridges that gap with adapter patterns, fallback destructuring, and the four states every data-driven component must handle: loading, error, empty, success.

### Vibe Coding Detection
Seven named patterns that signal generated code with no structure, each with the broken version and the corrected version: magic numbers, copy-pasted blocks, nested ternaries, index as key, logic inside JSX, untyped props, missing API adapters.

### Code Review Checklist
Three tiers organized by severity: blockers (will break in production), quality (will confuse engineering), best practices (makes the codebase easier to maintain).

### Bug Prevention
The five most common runtime errors across all AI coding tools, each with a broken pattern and a fix.

### File Structure
How to organize AI-generated code so it can serve as a real engineering reference. Naming conventions, one-component-per-file rule, hooks isolation, utils separation.

### Design System Patterns (reference file)
How to apply the universal rules to any specific component library or token system. Covers MUI, Tailwind, Radix, shadcn, and custom token systems.

### Animation Patterns (reference file)
Entry and exit animations, stagger lists, gesture handling, and reduced motion support for accessibility.

---

## How to install

Install from [marvinrez/vibe-security-check](https://github.com/marvinrez/vibe-security-check),
not from this archived copy:

```bash
git clone https://github.com/marvinrez/vibe-security-check.git
mkdir -p ~/.claude/skills
cp -r vibe-security-check/skills/vibe-lint ~/.claude/skills/
```

Claude activates it automatically when you mention any covered tool, vibe coding, code review,
design system, or handoff.

---

## How to use

**Option A - paste the Universal Prompt into any AI tool**
Open `SKILL.md`, copy the block under `Universal Prompt`, paste it at the top of your session before describing the component.

**Option B - ask Claude to review generated code**
Paste AI-generated output into Claude and say "code review this." Claude applies the checklist and flags vibe coding patterns by name, with fixes.

**Option C - ask Claude to fix a bug**
Paste the broken component. Claude identifies the pattern and applies the appropriate fix.

**Option D - adapt to your design system**
Tell Claude which component library you are using. Claude reads `references/design-system-patterns.md` and adjusts the rules to match your stack.

---

## Why this exists

AI coding tools generate UI fast. Too fast. Prototypes influence sprint scope, engineering estimates, and client expectations. When one breaks because of a `.map()` on an object, or because someone generated ten similar blocks instead of one component, it is not just a code bug. It is a credibility problem in the room.

`vibe-lint` exists to make sure that does not happen.

---

## Stack compatibility

- React 18
- Any component library (MUI, Radix, shadcn, Chakra, Tailwind, custom)
- Any animation layer (Framer Motion, React Spring, CSS transitions)
- Any AI coding tool listed above

---

## Credits

**Created by** [Marcos Rezende](https://marcosrezende.com)

**Collaborator** Claude (Anthropic), AI pair that helped structure, write, and pressure-test every rule in this skill.

---

The real credit goes to the `.map()` error that started this whole conversation.
