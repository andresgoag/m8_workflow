---
name: github-pr-review
description: Review a GitHub pull request by writing a spec of what it implements and running code and security reviews. Use when the engineer shares a pull request link to review, optionally with a ticket description (e.g. "review https://github.com/org/repo/pull/123").
argument-hint: <pr-url> [ticket description and acceptance criteria]
---

# GitHub PR Review

Input: a pull request link and, optionally, a ticket description. If no link is given, ask for it. Never check out the pull request in the working tree.

## Process

### 1. Write the spec

Fetch the pull request's base branch and head commit without checking anything out. The pull request's commit range is `<base branch>...<head commit>`.

Spawn an `m8-workflow:designer` subagent in spec-from-a-diff mode with the commit range, the output path `reviews/pr-<number>/spec.md` and the ticket description, if one was given. It returns the spec path.

### 2. Review

- Invoke `/code-review high --max-findings all <pr-number>`. Never pass `--fix`, `--comment` or `--post`
- Invoke `/security-review` in a git worktree at the pull request's head commit, and remove the worktree afterwards
- Spawn a fresh `m8-workflow:standards-reviewer` subagent with the pull request's commit range

### 3. Report

Reply with the spec path and the merged findings without duplicates, grouped by severity, each with its `path:line`. List the simpler or better alternatives in their own group last.
