# Contributing to design-skill

Thanks for your interest in improving this skill. This document explains how to
test changes locally, what kinds of contributions are welcome, and how to
propose them.

## What this skill is

A workflow that:
1. Discovers a project's design system (tokens, fonts, components, framework)
2. Generates a standalone HTML mockup using those tokens verbatim
3. Waits for explicit user approval
4. Implements the approved design as real code in the project's stack

It is intentionally **discovery-driven**. The skill should never assume a
framework, styling system, or token format. Every assumption is a failure mode
when the skill is run against a project that doesn't match.

## Repository structure

```
design-skill/
├── README.md            installation and usage
├── LICENSE              MIT
├── CONTRIBUTING.md      this file
├── .gitignore
└── skills/
    └── design/
        └── SKILL.md     the actual skill prompt
```

A skill is a single markdown file with YAML frontmatter. The frontmatter tells
agents *when* to use the skill; the body tells them *how*.

## Testing changes locally

The fastest feedback loop is to symlink the skill into a real project and
invoke it with your agent of choice (Claude Code, Cursor, Windsurf, etc.):

```bash
# From this repo's root, in a sibling test project:
ln -s "$(pwd)/skills/design" /path/to/test-project/.claude/skills/design

# Then in the test project, invoke:
/design a stats card showing earnings
/design --creativity high redesign this sidebar
/design --c low fix the spacing on this form
```

Try the skill against projects with **different stacks** to verify it adapts:

- A Next.js + Tailwind v4 project
- A Vue/Nuxt project with vanilla CSS custom properties
- A Svelte project with CSS Modules
- An Astro project mixing frameworks
- A plain HTML project with no framework

If discovery fails for any of those, that's a bug. Discovery is the most
important part of the skill.

## What kinds of contributions are welcome

### High value

- **Better discovery** — new ways to detect token sources, frameworks, or
  styling systems the skill currently misses. Especially welcome: Panda CSS,
  vanilla-extract, Stitches, Emotion theme objects, Tamagui, Tailwind v3 ↔ v4
  edge cases.
- **Better framework adapters** — improvements to Step 6 implementation rules
  for stacks the skill doesn't handle well yet.
- **Better creativity-level scoping** — clearer boundaries between `low`,
  `medium`, and `high` so the agent doesn't drift between levels.
- **Reproductions of bad output** — if the skill produced something
  off-system for a real project, open an issue with the project's design
  system summary, the prompt used, and the output you got.

### Lower priority but still welcome

- Typo fixes, clarifications, examples in the README
- Additional anti-patterns in the SKILL.md "Anti-patterns" section
- Better error messages when discovery fails

### Out of scope

- Adding remote API integrations or paid services. The skill is intentionally
  local-only.
- Hardcoding any project's specific tokens, fonts, or component names into
  the SKILL.md.
- Making the skill framework-specific. It must stay generic.

## Style for SKILL.md changes

- Keep the six-step structure (Discover → Clarify → Brief → Mockup → Verify → Implement)
- Keep the verification gate in Step 5. Without it, the output drops in quality.
- Be concrete with examples. Vague instructions produce vague output.
- Prefer "Don't / Do" tables over long prose explanations
- When adding a new discovery target, include the file glob, the format, and
  what to extract — not just "look for X"

## Proposing a change

1. Fork the repo
2. Create a branch (`fix/discovery-panda-css`, `feat/svelte-5-runes`, etc.)
3. Make your change
4. Test against at least one real project (more if the change touches discovery)
5. Open a PR. In the description, include:
   - What changed in SKILL.md
   - What project(s) you tested against
   - Before/after of the skill's output if relevant

## Reporting bugs

Open an issue with:
- Your agent (Claude Code, Cursor, etc.) and version
- Your project's stack (framework, styling system)
- The exact prompt you used
- What the skill produced
- What you expected

If discovery is the failing step, include the relevant config files (sanitized
if needed).

## License

By contributing, you agree your contributions will be licensed under the MIT
License (see LICENSE).
