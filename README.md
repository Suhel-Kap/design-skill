# design-skill

A local-first design mockup workflow for AI coding agents. No paid services, no
external APIs, no credit limits.

The `design` skill discovers your project's actual design system — tokens, fonts,
components, framework — generates a standalone HTML mockup that uses those tokens
verbatim, asks for your approval, then implements the approved design as real
code in your stack.

Works with React, Vue, Svelte, Solid, Astro, or plain HTML. With Tailwind v3/v4,
CSS modules, styled-components, Panda, vanilla CSS, or any combination.

## Why

Most "AI design" tools either:

1. Generate generic mockups that ignore your design system (so the output looks
   nothing like your real product), or
2. Charge per generation through a remote API.

This skill does neither. It reads your project's tokens and components first,
treats them as the only allowed vocabulary, and runs entirely against the model
your agent is already using.

## Installation

The recommended approach is the `npx skills` CLI:

```bash
# Install for the current project (.claude/skills + .agents/skills)
npx skills add Suhel-Kap/design-skill

# Or globally (~/.claude/skills) so it's available in every project
npx skills add Suhel-Kap/design-skill -g
```

You can also install manually:

```bash
git clone https://github.com/Suhel-Kap/design-skill.git
cp -r design-skill/skills/design .claude/skills/
```

## Usage

After installing, invoke from your agent (Claude Code, Cursor, Windsurf, etc.):

```
/design a stats card showing total earnings
```

```
/design --creativity high redesign this modal
[attach a screenshot]
```

```
/design --c low fix the spacing on the sidebar nav
```

### Creativity levels

- **`low`** — layout-only refinement. Reorder, resize, fix spacing, correct
  token misuse. No new elements, no color shifts, no structural changes.
- **`medium`** — purposeful redesign. Different layout patterns, adjusted data
  presentation, different accent emphasis. Same purpose, different execution.
- **`high`** — full reimagination. New structure, new visual language, new
  information architecture. Anything goes within the project's existing token
  system and component library.

If you don't pass a level, the skill will ask before generating.

### Output

Mockups are saved to `.design-mockups/runs/{timestamp-slug}/design.html` (override
with `--out <path>`). The skill writes a `.design-mockups/latest.json` index so
you can find the most recent run.

You review the HTML in your browser and reply with feedback or "looks good".
The skill only writes code to your project after explicit approval.

## How it works

The skill is a six-step workflow:

1. **Discover** — scans `package.json`, finds the styling system, locates the
   token source file(s), reads them, finds an anchor component, detects the
   theme (light/dark/both)
2. **Clarify** — resolves the creativity level and asks any missing questions
3. **Brief** — shows a specific bullet list of changes planned, scoped to the
   creativity level
4. **Mockup** — generates a standalone HTML file using the discovered tokens
   verbatim, saves it locally
5. **Verify** — hard gate: waits for explicit user approval before touching code
6. **Implement** — ports the approved design into the project's actual stack,
   matching its conventions

The verification gate in Step 5 is the entire reason the output is good. The
skill cannot skip it.

## Anti-patterns the skill is designed to avoid

- Hardcoding hex colors instead of referencing project tokens
- Using generic Tailwind colors (`bg-zinc-900`) instead of the project's
  semantic aliases (`bg-bg-base`)
- Mixing radius values that don't match the project scale
- Adding new dependencies or icon packages "for variety"
- Generating React code when the project is Vue/Svelte/etc.
- Implementing before the user has approved the mockup
- Wrapping the design in a custom design system instead of using the
  project's existing one

## License

MIT
