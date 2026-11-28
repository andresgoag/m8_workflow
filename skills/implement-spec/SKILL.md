---
name: implement-spec
description: Implement an approved design spec through an implement → review → fix cycle using subagents. Use when the engineer asks to implement a design, spec or plan file (e.g. "implement specs/<slug>/spec.md").
argument-hint: <path to spec, e.g. specs/<slug>/spec.md>
---

# Implement Spec

Input: path to a design spec. If none is given, ask for one. Read the spec before starting.
The engineer approved the spec and guards its design, not the implementation.
Code is written and checked only by subagents that have the mandatory engineering standards preloaded; do not edit code yourself.

## Process

### 1. Implement

If the current branch is the default branch, create a feature branch first. Then spawn an `m8-workflow:implementer` subagent with the spec path. It loads the engineering standards, implements and tests every item in the spec, commits, and returns the files changed and the tests added.

### 2. As-built diff

Spawn a fresh `m8-workflow:spec-checker` subagent with the spec path and the branch diff. It returns each difference between the code and the spec's design, with the spec item, what the code does and the `path:line`. Helpers and implementation decisions inside a module are not differences. Reporting that the code follows the spec is a valid outcome.

If differences are found, send them to the implementer subagent with `SendMessage`. Tell it to make the code match the spec, re-run its tests and commit the fixes, and that it may reject a difference only when following the spec is impossible or would cause a defect, giving the reason with `path:line` evidence. Rejected differences are the deviations reported in step 6.

### 3. Review

Run these reviews:

- Invoke the `code-review` skill at high effort on the current branch to review the committed changes and report all findings. It must not apply fixes or post comments
- Invoke the `security-review` skill
- Spawn a fresh `m8-workflow:standards-reviewer` subagent with the commit range from the base branch to the feature branch's last commit (`<base branch>...<head commit>`)

If findings are reported, send them to the implementer subagent with `SendMessage`. Tell it to fix them, re-run its tests and commit the fixes, and that it may decline a finding by giving the reason. Declined findings are reported in step 6.

### 4. Run the full test suite

Run the project's full test suite. For each failing test, check whether it also fails without the change (e.g. in a git worktree at the base commit); if it does, it is pre-existing and goes to step 6. Send the other failures to the implementer subagent with `SendMessage` to fix when they come from tests written for this implementation, from a behavior change the spec specifies, or have an obvious fix. Leave the remaining failures unfixed and collect them, with `path::test` and the failure reason, for step 6.

### 5. Internal QA

Find the application URL, credentials and test data in the repository (README, compose configuration, environment files, seed data and fixtures), starting the environment if needed. Ask the engineer only for what cannot be found.

Spawn a fresh `m8-workflow:qa-tester` subagent with the spec path and the application URL, credentials and setup. It exercises every behavior scenario in the spec end to end, tries to break the implementation beyond them, and returns its findings and the scenarios it could not verify.

If findings contradict a scenario in the spec, send them to the implementer subagent with `SendMessage`. Tell it to fix them, re-run its tests and commit the fixes, and that it may decline a finding by giving the reason. Declined findings are reported in step 6. Then re-run step 4 and the affected scenarios. Collect findings outside the spec for step 6.

### 6. Done

Reply with the results of the process:

- Deviations: differences from step 2 the implementer rejected, each with the spec item, what was implemented instead and the reason. For each one, offer to accept it and update `spec.md` to match
- Review findings the implementer declined in step 3, each with the finding and the reason, or "None" when all were fixed
- Internal QA: "successful" when every scenario was verified and no finding is left; otherwise the findings the implementer declined, with the reason; the findings outside the spec, with steps to reproduce and expected vs actual behavior; and the scenarios that could not be verified, with the reason
- Failing tests caused by the change and left from step 4, each with `path::test` and the failure reason, asking how to resolve them
- Pre-existing failing tests: the tests that also fail without the change, each with `path::test`

Finally, offer to open a pull request or to iterate on anything in the results.
