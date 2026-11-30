# m8_workflow

A Claude Code plugin that takes a ticket from the client meeting to a reviewed pull request. Each stage is a skill, and the engineer approves its output before the next stage starts. Design, implementation and review are done by subagents that have the team's engineering standards preloaded, so every spec, line of code and review follows the same conventions.

**[Read the interactive guide](https://andresgoag.github.io/m8_workflow/)** for an end-to-end walkthrough with step-by-step data-flow diagrams of each stage.

## Install

From a terminal:

```
claude plugin marketplace add andresgoag/m8_workflow
claude plugin install m8-workflow@m8-workflow
```

Or inside a Claude Code session:

```
/plugin marketplace add andresgoag/m8_workflow
/plugin install m8-workflow@m8-workflow
```

To get updates, run `claude plugin marketplace update m8-workflow`.

## Requirements

- The [`gh`](https://cli.github.com/) CLI, authenticated, for `github-pr-review`
- The Claude in Chrome extension, for the browser QA step of `implement-spec`
- The tests the workflow writes assume Python and pytest
- A repository ready for parallel worktrees: every host port its Docker Compose file publishes is read from an environment variable with a default, the README says which variables to set, and the backend URL the frontend calls from the browser (plus the backend's CORS origin, if any) follows those ports through one variable. See the [guide](https://andresgoag.github.io/m8_workflow/#parallel-worktrees) for a minimal example

## Workflow

The [interactive guide](https://andresgoag.github.io/m8_workflow/) diagrams how data moves between you, the skill, its subagents and the repository in each stage.

| Stage | Command | Input | Output |
| --- | --- | --- | --- |
| 1. Groom | `/m8-workflow:groom-ticket <client requirements>` | Notes from the client meeting | Ticket with EARS acceptance criteria |
| 2. Design | `/m8-workflow:design-spec <ticket>` | Groomed ticket | `specs/<slug>/spec.md` |
| 3. Implement | `/m8-workflow:implement-spec specs/<slug>/spec.md` | Approved spec | Tested, reviewed and QA'd code on a feature branch |
| 4. Review | `/m8-workflow:github-pr-review <pr-url> [ticket]` | A teammate's pull request | `reviews/pr-<n>/spec.md` and findings |

1. **Groom**: run it live in the client meeting. It warns about conflicts with existing business rules, reports what is already implemented, then fills the gaps (ambiguities, error handling, UX, edge cases, security, copy).
2. **Design**: a designer agent decides data, module boundaries, contracts and data flow, and writes them as a spec. A read-only checker validates the spec against the codebase and the standards.
3. **Implement**: an implementer agent builds the spec. A checker diffs the result against the spec, then code, security and standards reviews run, then the full test suite, then a QA agent tries to break the running application.
4. **Review**: the designer agent reverse-engineers the pull request into a spec, then the skill runs code, security and standards reviews on it, without checking out the branch.

The `python-testing` skill holds the pytest conventions. It also triggers on its own whenever you work on Python tests.

## Agents

| Agent | Used by | Preloaded skills | Role |
| --- | --- | --- | --- |
| `m8-workflow:designer` | design-spec, github-pr-review | All standards | Owns the spec format; designs a spec from acceptance criteria, or documents what a pull request implements |
| `m8-workflow:spec-checker` | design-spec, implement-spec | All standards | Read-only; checks a spec for consistency, or diffs code against it |
| `m8-workflow:implementer` | implement-spec | All standards, `python-testing` | Implements the spec; receives review, QA and test fixes |
| `m8-workflow:standards-reviewer` | implement-spec, github-pr-review | All standards, `python-testing` | Read-only; reviews a branch or pull request diff against the standards |
| `m8-workflow:qa-tester` | implement-spec | None | Exercises the spec's scenarios in the running application; never changes code |

## Standards

The team's engineering standards are skills, preloaded into the agents above through their `skills:` frontmatter, so they are part of each agent's instructions from the start:

| Skill | Covers |
| --- | --- |
| `software-design` | KISS, data first, cohesion, coupling, composition, abstractions, creation vs. use |
| `explicit-data-structures` | Typed structures instead of anonymous dicts, lists and tuples |
| `no-argument-mutation` | Functions return new values instead of mutating their arguments |
| `testing-standards` | Unit and integration coverage, no duplicate tests, final test audit |
| `coding-guidelines` | Code style, Docker Compose, database queries and schema changes, business logic placement |
| `python-testing` | pytest conventions |

Outside the workflow, Claude loads a standards skill when your task matches its description. To apply them to every session, copy them into your user rules:

```
for skill in software-design explicit-data-structures no-argument-mutation testing-standards coding-guidelines; do
  cp ~/.claude/plugins/marketplaces/m8-workflow/skills/$skill/SKILL.md ~/.claude/rules/$skill.md
done
```

## Contributing

Edit a skill or agent, bump `version` in `.claude-plugin/plugin.json`, and open a pull request. Run `claude plugin validate .` before pushing. The guide is a single static page at `docs/index.html`, published by GitHub Pages from the `docs/` folder of `main`; update it when a skill's steps change.
