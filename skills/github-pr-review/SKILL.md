---
name: github-pr-review
description: Review a GitHub pull request by writing a spec of what it implements and running code and security reviews. Use when the engineer shares a pull request link to review, optionally with a ticket description (e.g. "review https://github.com/org/repo/pull/123").
argument-hint: <pr-url> [ticket description and acceptance criteria]
---

# GitHub PR Review

Input: a pull request link and, optionally, a ticket description. If no link is given, ask for it. Never check out the pull request in the working tree.

Before starting, read every file in `${CLAUDE_PLUGIN_ROOT}/standards/`. They are the team's engineering standards; violations of them are findings.

## Process

### 1. Write the spec

Write `reviews/pr-<number>/spec.md` describing what the pull request implements, following [spec-format.md](../design-spec/spec-format.md). Describe the design as the code implements it, not as the pull request description claims. Write "No changes" under sections the pull request does not touch. Under Acceptance criteria, put the ticket description verbatim; if none was given, describe the behavior the pull request delivers.

### 2. Review

- Invoke `/code-review high --max-findings all <pr-number>`. Never pass `--fix`, `--comment` or `--post`
- Invoke `/security-review` in a git worktree at the pull request's head commit, and remove the worktree afterwards
- Check the pull request's diff against the engineering standards and add each violation as a finding

### 3. Report

Reply with the spec path and the merged findings without duplicates, grouped by severity, each with its `path:line`. List the simpler or better alternatives in their own group last.
