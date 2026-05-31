# CLAUDE.md

## Repository Overview

This is a pure documentation repository — no build system, no tests, no dependencies. It packages Andrej Karpathy-inspired behavioral guidelines for LLM coding assistants and distributes them across multiple formats and platforms.

**Repository:** `mrelliot-creator/andrej-karpathy-skills`
**License:** MIT
**Active branch:** `claude/claude-md-docs-cYSGj`

---

## Codebase Structure

```
andrej-karpathy-skills/
├── .claude-plugin/
│   ├── plugin.json              # Claude Code plugin metadata (name, version, skill paths)
│   └── marketplace.json         # Marketplace listing (id, description, owner)
├── .cursor/
│   └── rules/
│       └── karpathy-guidelines.mdc   # Cursor IDE project rule (alwaysApply: true)
├── skills/
│   └── karpathy-guidelines/
│       └── SKILL.md             # Skill definition consumed by the Claude Code plugin
├── CLAUDE.md                    # This file — behavioral guidelines + repo context
├── CURSOR.md                    # Instructions for using guidelines in Cursor IDE
├── EXAMPLES.md                  # 522-line annotated examples of all four principles
├── README.md                    # Main documentation with install instructions
└── README.zh.md                 # Chinese translation of README.md
```

### File Relationships

The four principles content lives in **five places** that must stay in sync:

| File | Purpose | Audience |
|------|---------|---------|
| `CLAUDE.md` | Per-project behavioral guidelines | AI assistants in any project |
| `skills/karpathy-guidelines/SKILL.md` | Claude Code plugin skill | Claude Code plugin system |
| `.cursor/rules/karpathy-guidelines.mdc` | Cursor project rule | Cursor IDE users |
| `README.md` | Human documentation | Developers reading the repo |
| `README.zh.md` | Chinese translation | Chinese-language developers |

**Critical rule:** If you change the four principles in any one of these files, apply the equivalent change to all five.

---

## Development Workflows

### Making changes to the guidelines

1. Edit the principle text in `CLAUDE.md`
2. Apply the same edit to `skills/karpathy-guidelines/SKILL.md`
3. Apply the same edit to `.cursor/rules/karpathy-guidelines.mdc`
4. Update the narrative descriptions in `README.md` (and `README.zh.md` if applicable)
5. Add or update relevant examples in `EXAMPLES.md`

### Updating plugin metadata

- **Version bumps:** Update `version` in both `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` together.
- **Skill list:** The `skills` array in `plugin.json` must match the actual directory paths under `skills/`.

### Adding a new distribution format

1. Create the format-specific file (e.g., a new IDE config)
2. Copy the four principles content verbatim from `CLAUDE.md`
3. Add installation instructions to `README.md`
4. Link it from the relevant section in `CURSOR.md` or a new format-specific doc

### Git workflow

- Development branch: `claude/claude-md-docs-cYSGj`
- Push with: `git push -u origin claude/claude-md-docs-cYSGj`
- Always create a draft PR after pushing

---

## Key Conventions

- **No build artifacts.** This repo contains only documentation and config files. Do not add `package.json`, build scripts, or compiled output.
- **Content parity.** The four principles must be word-for-word identical in `CLAUDE.md`, `SKILL.md`, and the Cursor rule. `README.md` paraphrases them with added explanation — that's intentional and acceptable.
- **Frontmatter formats differ.** `SKILL.md` uses `name`, `description`, `license` frontmatter. The Cursor rule uses `description`, `alwaysApply: true` frontmatter. Do not mix them up.
- **EXAMPLES.md is additive.** Add examples to illustrate principles; never remove existing ones unless they are factually wrong.
- **No new principles.** The four-principle structure is intentional and fixed. Clarify or reword existing principles rather than adding a fifth.

---

## Behavioral Guidelines for AI Assistants

The content below is the distributable behavioral guidelines — the core product of this repository. When working in *any* project (not just this one), follow these principles.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

### 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

### 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

### 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.
