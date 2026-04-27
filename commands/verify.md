---
description: Standalone post-patch verification pass on the given file via Codex
argument-hint: <file_path>
---

You are running a **standalone verification pass** on `$ARGUMENTS`. Use this command when the user has manually edited the file between phases (or after closing a phase) and wants an independent check on the current state, without restarting a full phase.

Load the `editorial-review` skill bundled with this plugin: it defines the methodology, severity scale, and the default verification focus text.

## Procedure

1. **Resolve the focus text.** Check whether `.claude/multimodel-editorial-review/focus-verify.md` exists in the user's repository (cwd). If yes, read it and use its contents as the focus text for this verification, substituting `[FILE_PATH]` with `$ARGUMENTS`. If not, use the default verification focus text from the `editorial-review` skill, again with `[FILE_PATH]` substituted.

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
