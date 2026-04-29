---
description: Run the style-phase editorial review on the given file via Codex as external reviewer
argument-hint: <file_path>
---

You are running the **style phase** of the editorial review on `$ARGUMENTS`. Run this only after the content phase has been closed and any patches applied: mixing the two phases produces scattered reviews and overlapping patches.

Load the `editorial-review` skill bundled with this plugin: it defines the methodology, severity scale, default focus text, filtering criteria, anti-bias rules, mandatory verification pass, iteration budget, and synthesis format. Follow it strictly.

## Procedure

1. **Independent reading.** Use `Read` to read `$ARGUMENTS` in full. Form your own opinion on what deserves attention in the style phase (rhythm, register, flow, lexical repetitions, calques, density). Do not write this opinion down: it is your private baseline for filtering the reviewer's findings.

2. **Resolve the focus text.** Check whether `.claude/multimodel-editorial-review/focus-style.md` exists in the user's repository (cwd). If yes, read it and use its contents as the focus text for this phase, substituting `[FILE_PATH]` with `$ARGUMENTS`. If not, use the default style-phase focus text from the `editorial-review` skill, again with `[FILE_PATH]` substituted.

3. **First reviewer invocation.** Invoke Codex via the `Agent` tool, with `subagent_type: "codex:codex-rescue"`. Pass the focus text with `--fresh --wait` as routing prefix (the style phase starts a fresh Codex session, isolated from the content phase: this prevents context contamination between the two phases). Example:

   ```
   Agent(
     subagent_type: "codex:codex-rescue",
     description: "Editorial review - style phase",
     prompt: "--fresh --wait <focus text resolved at step 2>"
   )
   ```

4. **Critical filtering.** For each finding returned by Codex, decide: accepted (apply patch), rejected (record brief reason), clarification (open a narrow follow-up with the reviewer using `--resume --wait`, without applying patches until clarity is reached). Apply the severity scale and the anti-bias rules from the skill, with particular attention to "register flattening" and "conventions that are not the project's".

5. **Patch application.** Use `Edit` to apply the modifications corresponding to accepted findings.

6. **Mandatory verification pass.** If you applied at least one patch, invoke Codex again via `Agent(subagent_type: "codex:codex-rescue")` with `--resume --wait`. The verification reports on resolved findings, new findings, regressions of clarity, **and** on the orchestrator's filtering decisions (whether the rejections hold up). The phase cannot be closed without it.

   When invoking Codex for the verification pass, build the prompt by:
   1. Loading the verification focus text: prefer the override at `.claude/multimodel-editorial-review/focus-verify.md` if present in the user's repository, otherwise use the default from the `editorial-review` skill.
   2. Substituting `[FILE_PATH]` with `$ARGUMENTS`.
   3. Substituting the three lists (`ACCEPTED`, `REJECTED with reason`, `LEFT OPEN`) with the actual findings and outcomes from your filtering at step 4. For rejected findings, include the brief reason you recorded.
   4. Passing the resulting prompt to `Agent(subagent_type: "codex:codex-rescue")` with `--resume --wait` as routing prefix.

   If Codex insists on a finding you rejected and your judgment does not change after the counter-argument, **do not apply patches autonomously**. Record the disagreement as an "Open question for supervision" in the synthesis (step 8) and leave the decision to the user.

7. **Iteration.** If the verification reveals new blocking or significant findings, repeat steps 4-6 with `--resume --wait`. **Hard limit: 3 Codex invocations per phase**, including the verification pass.

8. **Synthesis.** Produce the synthesis in the format defined by the skill.

## Stop conditions and boundaries

- Stop after producing the synthesis. The full editorial review is now complete.
- Do not commit, do not push, do not ask "shall I commit now?". The commit is a user decision after reading both syntheses (content and style).
- Do not compile or build the project.
- Do not accept findings on markup syntax, typography, macros, or compilation (see the skill's "Explicit exclusions" section).
