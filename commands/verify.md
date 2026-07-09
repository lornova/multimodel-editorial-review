---
description: Standalone post-patch verification pass on the given file via Codex
argument-hint: <file_path> [profile]
---

You are running a **standalone verification pass**. `$ARGUMENTS` contains the target file path, optionally followed by an override profile name (a single token, e.g. `en`; see step 1). Use this command when the user has manually edited the file between phases (or after closing a phase) and wants an independent check on the current state, without restarting a full phase.

Load the `editorial-review` skill bundled with this plugin: it defines the methodology, severity scale, and the default verification focus text.

## Procedure

1. **Resolve the focus text.** If a profile was given, check whether `.claude/multimodel-editorial-review/<profile>/focus-verify.md` exists in the user's repository (cwd): if yes, use it; if not, use the default verification focus text from the `editorial-review` skill (do NOT fall back to the base override: a profile is an explicit request for a distinct focus set). If no profile was given, check `.claude/multimodel-editorial-review/focus-verify.md`: if present use it, otherwise use the skill default. In all cases substitute `[FILE_PATH]` with the target file path.

2. **Reviewer invocation.** Invoke Codex via the `Agent` tool, with `subagent_type: "codex:codex-rescue"`. This is a standalone verification, so use `--fresh --wait` as routing prefix (no continuity with previous Codex sessions is assumed). Example:

   ```
   Agent(
     subagent_type: "codex:codex-rescue",
     description: "Standalone verification pass",
     prompt: "--fresh --wait <focus text resolved at step 1>"
   )
   ```

3. **Report.** Present the findings to the user in the standard severity-graded format (blocking / significant / minor). **Do not apply patches**: this is a verification, not a phase. The user decides what to do with the findings.

## Boundaries

- This command is read-only on the file: it never edits.
- It is a single Codex invocation, not a phase: no iteration budget applies.
- For a full review with filtering and patching, use `/multimodel-editorial-review:content` or `/multimodel-editorial-review:style` instead.
