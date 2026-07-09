# multimodel-editorial-review

A Claude Code plugin for **multi-model editorial review of technical prose**. Claude orchestrates, Codex provides an independent second opinion. Two phases (content, then style), severity-graded findings, mandatory post-patch verification, bias-aware filtering. Projects with a translated edition get an optional third phase, **translation fidelity**, which compares the translation against its source section by section.

Built originally for editorial review of a math/CS textbook, generalized to any technical prose: books, manuals, lecture notes, long-form documentation.

## Why multi-model

A single LLM reviewing its own (or another instance's) prose tends to either rubber-stamp it or hallucinate problems. Two different model families on the same text catch different things, especially when one is the author and the other is the reviewer.

This plugin sets up that dynamic explicitly:
- **Claude** orchestrates the review, reads the text independently, filters Codex's findings critically, applies patches.
- **Codex** (via the [openai-codex](https://github.com/openai/codex-plugin-cc) plugin, which this plugin depends on) plays the read-only external reviewer: it analyzes the text and reports findings, never modifies files.

The methodology forces a real second opinion: Codex never writes; Claude reads independently before invoking Codex; findings are filtered, not rubber-stamped; a mandatory verification pass on the updated file closes each phase.

## Workflow

```
        ┌─────────────────┐         ┌──────────────────────┐
        │ /content <file> │         │ /style <file>        │
        └────────┬────────┘         └─────────┬────────────┘
                 │                            │
                 ▼                            ▼
       ┌───────────────────┐        ┌──────────────────────┐
       │ Read file (Claude)│        │ Read file (Claude)   │
       │ Invoke Codex      │        │ Invoke Codex (fresh) │
       │ Filter findings   │        │ Filter findings      │
       │ Apply patches     │        │ Apply patches        │
       │ Verify + filter   │        │ Verify + filter      │
       │ Synthesis         │        │ Synthesis            │
       └───────────────────┘        └──────────────────────┘
```

The two phases run separately. After the content phase, the user reads the synthesis and decides whether to proceed to style. Hard limit: 3 Codex invocations per phase including the verification pass.

For translated editions there is a third workflow, `/translation <source> <translation>`: Claude pairs the sections of the two files by order, Codex compares them one section pair per invocation (in a single session), findings are filtered per section, patches land on the translation after the sweep, and a verification pass closes the phase. On a translated file this phase replaces the content phase (content correctness is inherited from the reviewed source) and runs before its style phase. Its budget is one invocation per section pair, plus verification, plus 2 in reserve.

The verification pass that closes each phase is also where the reviewer gets a chance to push back on the orchestrator's filtering: for each rejected finding, Codex is asked to confirm or counter-argue. Disagreements that don't converge end up as open questions for human supervision, not silently dropped.

## Severity scale for findings

- **blocking**: factual error or ambiguity that compromises understanding.
- **significant**: imprecision, missing step, local opacity, terminology incoherence, stylistic choice that hurts the exposition.
- **minor**: polishing.

## Slash commands

| Command | Purpose |
|---|---|
| `/multimodel-editorial-review:content <file> [profile]` | Run the content-phase review (factual correctness, logical order, completeness, definitions). |
| `/multimodel-editorial-review:style <file> [profile]` | Run the style-phase review (rhythm, register, flow, repetitions, calques). Run only after the content phase is closed (for a translated file: after the translation phase). |
| `/multimodel-editorial-review:translation <source> <translation> [profile]` | Run the translation-fidelity review: section-by-section comparison of a translation against its source (omissions, additions, meaning shifts, terminology drift). |
| `/multimodel-editorial-review:verify <file> [profile]` | Standalone verification pass on the current state of the file. Read-only, no patches applied. |

The optional `[profile]` argument selects an alternative override set (see "Override profiles" below).

## Installation

This plugin depends on [`openai-codex`](https://github.com/openai/codex-plugin-cc), which provides the `codex:codex-rescue` subagent used as the bridge to Codex. Install it first if not already installed.

### Local development

Clone the repo and load it directly:

```bash
git clone https://github.com/lornova/multimodel-editorial-review.git
claude --plugin-dir ./multimodel-editorial-review
```

Inside Claude Code, use `/reload-plugins` to pick up changes during development.

### As an installed plugin

The repository doubles as the `lornova-plugins` marketplace:

```
/plugin marketplace add lornova/multimodel-editorial-review
/plugin install multimodel-editorial-review@lornova-plugins
```

The dependency on `openai-codex` is whitelisted cross-marketplace and resolved by Claude Code.

## Customization: project-specific focus texts

The default focus texts (in English, generic technical prose) can be overridden by placing custom files in the working repository:

```
<repo-root>/
└── .claude/
    └── multimodel-editorial-review/
        ├── focus-content.md       # Overrides the content-phase focus text
        ├── focus-style.md         # Overrides the style-phase focus text
        ├── focus-translation.md   # Overrides the translation-fidelity focus text
        └── focus-verify.md        # Overrides the verification focus text
```

Use this to:
- adapt the review to a specific language (Italian, French, German, etc.);
- target a specific domain (mathematics, software engineering, biology, history);
- enforce project-specific editorial conventions.

The orchestrator checks for these files on every invocation; no extra config is needed.

### Override profiles

One repository may need more than one override set. The canonical case is a bilingual book: the review of the original follows one set of conventions, the review of the translation another. Every command accepts an optional trailing profile name, which redirects the lookup to a subdirectory:

```
<repo-root>/
└── .claude/
    └── multimodel-editorial-review/
        ├── focus-content.md       # base set (no profile argument)
        ├── focus-style.md
        ├── focus-verify.md
        └── en/                    # profile "en": /style <file> en
            ├── focus-translation.md
            ├── focus-style.md
            └── focus-verify.md
```

If the profile file for a phase is missing, the skill default is used: there is no fallback to the base set, because the base set may encode conventions (e.g. a different language) that do not apply to the profile.

If your repository has an `AGENTS.md` at the root with editorial conventions for the reviewer, Codex reads it automatically (it is part of its standard context). The default focus texts already point to it.

### What makes an override valuable

A useful override is more than a translation of the default. Two patterns lift it above mere translation, and a focus text that ignores them leaves the reviewer underinformed:

- **Deliberate conventions explicitly listed as not-to-flag.** When your project deliberately adopts choices that conflict with general conventions (a non-standard decimal separator, a specific punctuation discipline, a register the reviewer would otherwise flatten, deliberate spelling choices), list them in the focus text so the reviewer recognizes them as intentional and stops re-flagging them across reviews.
- **Accepted domain jargon.** When your domain uses loanwords or technical terms that a general reviewer would flag as calques or unnatural phrasing, list them as accepted in the focus text. Examples: programming jargon kept in English inside a non-English text; field-specific terms that have no native equivalent.

The example below shows both patterns applied to a real-world project.

### Example

A complete real-world override set for an Italian math/CS textbook is in [`examples/italian-math-textbook/`](examples/italian-math-textbook/). It shows how to express deliberate language conventions (euphonic *d*, decimal point, en-dash in birth/death dates) and accepted domain jargon (`framework`, `toolkit`, `stack`, `pipeline`) as **not-to-flag** in the focus texts, so the reviewer respects the author's voice instead of standardizing it.

## Requirements

- Claude Code (recent version with plugin support)
- [`openai-codex` plugin](https://github.com/openai/codex-plugin-cc) (declared as dependency, installed automatically by Claude Code if marketplace is configured; otherwise install manually)
- A configured Codex CLI with API access

## Status

Early access (`v0.3.0`). The methodology is stable and battle-tested on real chapters of a Math/CS textbook in Italian; the translation-fidelity phase was built for (and is being exercised on) the English edition of the same book. The plugin packaging is fresh and may need iteration on first contact with diverse projects. Issues and pull requests welcome.

## License

MIT. See [LICENSE](LICENSE).

## Author

[Lorenzo Novara](https://lornova.it). Built while writing *Matematica per Informatica*, a textbook for Italian Computer Science undergraduates. The need for a real second opinion on each chapter, without falling into single-model rubber-stamping, drove the design.
