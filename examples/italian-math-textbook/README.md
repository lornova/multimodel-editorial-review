# Example: Italian math/CS textbook

This example shows a concrete customization of the `multimodel-editorial-review` plugin for an **Italian-language textbook on mathematics and computer science**. It is taken from a real working project: a textbook for first-year Italian Computer Science undergraduates (laurea L-31).

It demonstrates that the plugin is **language-agnostic** (default focus texts are in English, but Italian works just as well) and **domain-agnostic** (the methodology applies to any technical prose).

## What's in this folder

| File | Purpose | Goes where in your repo |
|---|---|---|
| `focus-content.md` | Italian override of the content-phase focus text (mathematical correctness, definitional precision, logical order, internal terminological coherence with Italian mathematical pedagogy). | `<your-repo>/.claude/multimodel-editorial-review/` |
| `focus-style.md` | Italian override of the style-phase focus text (rhythm, register, fluency, repetitions, calques). Explicitly **excludes** project-specific deliberate conventions: euphonic *d* in Italian (`ed il`, `ad un`), decimal point, high double quotes, en-dash in birth/death dates. Lists accepted English loanwords from CS jargon (`framework`, `toolkit`, `stack`, `pipeline`) as **not to be flagged**. | `<your-repo>/.claude/multimodel-editorial-review/` |
| `focus-verify.md` | Italian post-patch verification prompt (resolved findings / new findings / clarity regressions). | `<your-repo>/.claude/multimodel-editorial-review/` |
| `AGENTS.md` | Real-world `AGENTS.md` from the textbook project. Tells Codex its role, what to ignore, the editorial conventions of the project, the deliberate stylistic choices not-to-flag. Read autonomously by Codex CLI as persistent context: not part of this plugin, but the plugin's focus texts are designed to leverage it. | `<your-repo>/AGENTS.md` (repository root) |
| `LEGGIMI.md` | Italian-language quick-start guide for using the plugin on the textbook (mirror of this README, in Italian). Useful as a template for writing your own localized guide. | Wherever fits in your repo's documentation structure. |

## How to reuse this example for your own project

1. **Override files** — copy `focus-content.md`, `focus-style.md`, `focus-verify.md` into:
   ```
   <your-repo>/.claude/multimodel-editorial-review/
   ```
   The plugin auto-detects this folder and uses the overrides instead of the English defaults.

2. **AGENTS.md** — copy `AGENTS.md` to your repository root (not inside any subfolder). Codex CLI reads it autonomously every time it is invoked, no plugin involvement needed. Adapt:
   - context section (which book/project, what's in scope);
   - role and what to ignore;
   - editorial conventions of your project;
   - deliberate language choices to declare as not-to-flag.

3. **Adapt the focus texts** to your project:
   - replace mentions of "Matematica per Informatica" with your project name;
   - update the deliberate-conventions list with your own consciously chosen conventions;
   - update the accepted-loanwords list with the jargon your domain accepts;
   - if your project-conventions live in a file other than `AGENTS.md`, point the focus texts there.

4. **(Optional) localized quick-start guide** — if your contributors work in a language other than English, mirror `LEGGIMI.md` in your language so the plugin workflow is documented locally.

## Why two configuration surfaces (overrides vs `AGENTS.md`)

- **Overrides** belong to the plugin: they tell *the plugin orchestrator* which focus text to pass to the reviewer, and what to filter out from findings.
- **`AGENTS.md`** belongs to Codex CLI: it tells *Codex itself* the role to play and the project conventions to know about, regardless of which plugin invokes it.

The split is deliberate. The plugin can change tomorrow; the editorial conventions of your project are stable and live with the project, not with the tooling.

## Reference

The textbook this example comes from is *Matematica per Informatica* (Italian, in progress). The pattern shown here, deliberate conventions explicitly listed as not-to-flag and accepted domain jargon excluded from the calque check, is what makes the difference between a generic review and a review that actually understands the project.
