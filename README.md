# claude-skill-design-md

A [Claude Code](https://claude.com/claude-code) skill that wraps Google Labs' [`@google/design.md`](https://github.com/google-labs-code/design.md) — the format spec for describing a project's visual identity to coding agents.

## What it does

Given a brief like *"minimal editorial web app with black/cream and one accent"*, this skill:

1. **Drafts** a spec-compliant `DESIGN.md` at your project root (YAML token frontmatter + ordered prose sections).
2. **Lints** it via `npx @google/design.md lint` — catches broken token references and WCAG contrast failures.
3. **Detects existing UI** and pauses for review before propagating tokens across components.
4. **Wires it into `CLAUDE.md`** so future UI work in the project automatically honors the tokens.

It also handles `diff` (regression detection) and `export` (Tailwind, DTCG) flows.

## Install

```bash
git clone https://github.com/ericxyz86/claude-skill-design-md ~/.claude/skills/design-md
```

That's it — Claude Code auto-discovers skills in `~/.claude/skills/`. Restart your session and the skill will be matched against prompts mentioning `DESIGN.md`, design tokens, design systems, or aesthetic-driven UI work.

To verify it loaded, run `/help` in Claude Code or just ask: *"Use the design-md skill to draft a DESIGN.md for a brutalist dev tool with a lime accent."*

## Requirements

- [Claude Code](https://claude.com/claude-code) (the skill is metadata; Claude does the work).
- `npx` available in your shell — used to invoke `@google/design.md`. **No Google API key required**, the CLI is pure local computation (YAML parsing, contrast math, file diffing).

## Usage examples

**Greenfield project:**
```
Use the design-md skill to draft a DESIGN.md for a minimal,
editorial web app with black/cream/one-accent palette,
then build the homepage with these tokens.
```

**Existing project (skill auto-gates before mass edits):**
```
Use the design-md skill to redesign this project around
a brutalist dark dev-tool aesthetic with lime accents.
```

The skill detects existing components and asks for confirmation on palette, type pairing, and scope before applying tokens to multiple files.

**Lint / diff / export:**
```
Lint the DESIGN.md.
Diff DESIGN.md against last week's version.
Export DESIGN.md tokens to a Tailwind theme.
```

## What the skill knows

- The full DESIGN.md token schema (colors, typography, spacing, rounded, components).
- Required prose section order: Overview → Colors → Typography → Layout → Elevation → Shapes → Components → Do's and Don'ts.
- Valid component properties: `backgroundColor`, `textColor`, `typography`, `rounded`, `padding`, `size`, `height`, `width`.
- WCAG contrast checks via the linter.
- Token reference syntax: `{colors.primary}`, etc.

## License

MIT. The upstream [`@google/design.md`](https://github.com/google-labs-code/design.md) tool is Apache-2.0.

## Credits

- Format spec and CLI: [Google Labs — design.md](https://github.com/google-labs-code/design.md)
- Skill packaging: [@ericxyz86](https://github.com/ericxyz86)
