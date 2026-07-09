---
description: Run the translation-fidelity review comparing a source file with its translation via Codex as external reviewer
argument-hint: <source_file> <translation_file> [profile]
---

You are running the **translation-fidelity phase** of the editorial review. `$ARGUMENTS` contains two file paths (the source file, then its translation), optionally followed by a profile name (a single token, e.g. `en`; see step 3).

Load the `editorial-review` skill bundled with this plugin: it defines the methodology, severity scale, default focus texts, filtering criteria, anti-bias rules, mandatory verification pass, iteration budget, and synthesis format. Follow it strictly, including the section "Translation-fidelity phase".

This phase compares the translation against its source **section by section**: one reviewer invocation per section pair, all within the same reviewer session. It runs on the translated file **before** its style phase.

## Procedure

1. **Independent reading.** Use `Read` to read both files in full. Form your own opinion on where the translation might have drifted from the source (omissions, additions, meaning shifts, terminology). Do not write this opinion down: it is your private baseline for filtering the reviewer's findings.

2. **Section pairing.** Enumerate the sectioning units of both files (for LaTeX, `\section`; for Markdown, the top heading level below the title; adapt to the markup at hand) and pair them by order. If the two files have a different number of sections, **stop here** and report the mismatch to the user: the fidelity review requires mirrored structures, and the structural gap must be resolved first. If the user's repository provides a structural parity check (e.g. a `translation_check.py` script), running it first is a good preliminary signal.

   The text before the first section (chapter or document opening) is reviewed together with section pair 1 as the "first unit".

3. **Resolve the focus text.** If a profile was given, check whether `.claude/multimodel-editorial-review/<profile>/focus-translation.md` exists in the user's repository (cwd): if yes, use it; if not, use the default translation-phase focus text from the `editorial-review` skill (do NOT fall back to the base override: a profile is an explicit request for a distinct focus set). If no profile was given, check `.claude/multimodel-editorial-review/focus-translation.md`; if present use it, otherwise use the skill default. In all cases substitute `[SOURCE_PATH]`, `[TRANSLATION_PATH]`, and `[SECTION_LIST]` (the numbered list of paired section titles from step 2).

4. **First reviewer invocation.** Invoke Codex via the `Agent` tool, with `subagent_type: "codex:codex-rescue"`. Pass the focus text with `--fresh --wait` as routing prefix. This first invocation sets up the session (Codex reads both files and the project conventions) and covers the first unit (document opening plus section pair 1). Example:

   ```
   Agent(
     subagent_type: "codex:codex-rescue",
     description: "Translation review - section 1",
     prompt: "--fresh --wait <focus text resolved at step 3>"
   )
   ```

5. **Per-section sweep.** For each subsequent section pair, invoke Codex again with `--resume --wait` and a short continuation prompt built on the template in the skill (section number and the two section titles). One invocation per section pair: this is the granularity of the phase, do not batch several sections into one invocation.

   After each invocation, apply **critical filtering** to the findings of that section pair: accepted, rejected (record brief reason), or clarification (a narrow follow-up with `--resume --wait`; clarifications draw on the reserve budget, see step 8). Keep a running record of the decisions per section pair.

6. **Patch application.** Apply the patches for the accepted findings with `Edit` **after the sweep is complete**, not during it: the reviewer's line references stay valid for the whole sweep, and traceability stays clean. Patches go to the translation file.

   **Source defects.** If an accepted finding is of category "source defect" (an error in the source file that the translation reproduced or silently fixed), check the project conventions: if the project mandates content parity between editions and the fix is objective (e.g. a mathematical error), patch **both** files and mark the double patch clearly in the synthesis; otherwise record it under "Open questions for supervision" and do not touch the source.

7. **Mandatory verification pass.** If you applied at least one patch, invoke Codex again with `--resume --wait`. Build the prompt by:
   1. Loading the verification focus text with the same profile-aware lookup as step 3 (`focus-verify.md` in the profile directory, else the base override if no profile was given, else the skill default).
   2. Substituting `[FILE_PATH]` with the translation file path (mention the source file too if any source-defect patch was applied).
   3. Substituting the three lists (`ACCEPTED`, `REJECTED with reason`, `LEFT OPEN`) with the actual findings and outcomes from your filtering, grouped by section pair.

   If Codex insists on a finding you rejected and your judgment does not change after the counter-argument, **do not apply patches autonomously**. Record the disagreement as an "Open question for supervision" in the synthesis and leave the decision to the user.

8. **Iteration budget.** This phase has its own budget, replacing the fixed limit of 3: **one invocation per section pair, plus one verification pass, plus at most 2 reserve invocations** for clarifications or a second verification. If the budget runs out, close the phase and state explicitly which findings remain open.

9. **Synthesis.** Produce the synthesis in the format defined by the skill, with findings **grouped by section pair**. This is your only output to the user.

## Stop conditions and boundaries

- Stop after producing the synthesis. The user reviews it and decides whether to proceed to the style phase on the translated file using `/multimodel-editorial-review:style`.
- Do not commit, do not push, do not ask "shall I commit now?". The commit is a user decision.
- Do not compile or build the project.
- Do not accept findings on markup syntax, typography, macros, or compilation (see the skill's "Explicit exclusions" section).
- Do not accept findings that demand word-for-word correspondence: fidelity is equivalence of technical content and completeness, not literal translation (see the phase's anti-bias rules in the skill).
