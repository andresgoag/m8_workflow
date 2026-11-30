# m8 workflow

From the client meeting to a reviewed pull request: a Claude Code plugin.

**[Open the interactive guide](https://andresgoag.github.io/m8_workflow/)** to step through a data-flow diagram of each stage.

## Four stages

1. **Groom**: client notes become a ticket with EARS acceptance criteria. *You approve the ticket.*
2. **Design**: the ticket becomes `specs/<slug>/spec.md`. *You approve the spec.*
3. **Implement**: the spec becomes a tested, reviewed branch. *You open the pull request.*
4. **Review**: a teammate's pull request becomes a spec and findings.

## Install

```
claude plugin marketplace add andresgoag/m8_workflow
claude plugin install m8-workflow@m8-workflow
```

To get updates, run `claude plugin marketplace update m8-workflow`.

You need:

- The [`gh`](https://cli.github.com/) CLI, authenticated, for `github-pr-review`
- The Claude in Chrome extension, for the QA step of `implement-spec`
- A repository whose Docker Compose ports and backend URL can be overridden, as shown below

### Make ports and URLs overridable for parallel worktrees

The workflow is meant to run in several git worktrees at once, and the QA step starts each worktree's Docker Compose environment. When a published port is already taken, the agent moves that stack to free ports. Your repository has to tell it how.

- Read every published host port from an environment variable with a default, and list those variables in the README.
- Make the backend URL the frontend uses easy to override. The frontend runs in your browser, so it reaches the backend through the backend's host port. When that port moves, one variable must move the frontend with it.
- If the backend checks CORS, build its allowed origin from the frontend port the same way.
- Give each worktree its own `COMPOSE_PROJECT_NAME` so containers, networks and volumes don't collide.

Without this, the agent falls back to a git-ignored `docker-compose.override.yml`, and a frontend with a hard-coded backend URL keeps calling the first worktree's backend.

`docker-compose.yml`:

```yaml
services:
  db:
    ports: ["${DB_PORT:-5432}:5432"]
  backend:
    ports: ["${BACKEND_PORT:-8000}:8000"]
    environment:
      CORS_ORIGIN: http://localhost:${FRONTEND_PORT:-3000}
  frontend:
    ports: ["${FRONTEND_PORT:-3000}:3000"]
    environment:
      # the browser calls the backend through its host port
      VITE_API_URL: http://localhost:${BACKEND_PORT:-8000}
```

`.env` in a second worktree:

```
COMPOSE_PROJECT_NAME=myapp-feature-x
DB_PORT=5433
BACKEND_PORT=8001
FRONTEND_PORT=3001
```

`README.md`:

```
## Running several copies at once
Set DB_PORT, BACKEND_PORT and FRONTEND_PORT in .env
to move the stack to free ports. The frontend reads the
backend URL from VITE_API_URL, which follows BACKEND_PORT.
```

## Inside each stage

### 1. Groom

`/m8-workflow:groom-ticket <client requirements>`

Run it live in the client meeting while stakeholders read along.

- **Input**: requirements gathered in the client meeting
- **Output**: a ticket with a title, a user story and nested EARS acceptance criteria
- **You decide**: keep or adjust each requirement that conflicts with an existing business rule

1. **Find business rule conflicts**: an Explore agent searches the codebase for every existing rule a requirement contradicts, overrides or silently changes.
2. **Confirm the requirements**: the skill writes one numbered sentence per conflict and stops. Adjusted requirements go through the check again until you confirm.
3. **Check what already exists**: a second Explore pass reports which requirements are already implemented or partly implemented.
4. **Augment and write the ticket**: built work is dropped. The rest is augmented for ambiguities, error handling, UX, edge cases, security and copy, each addition as a nested acceptance criterion.

### 2. Design

`/m8-workflow:design-spec <ticket>`

A designer subagent decides data, module boundaries, contracts and data flow, and writes them as a spec. A read-only checker validates it.

- **Input**: the groomed ticket and its acceptance criteria
- **Output**: `specs/<slug>/spec.md`
- **You decide**: answer the business questions the criteria leave open, then accept the spec or send feedback

1. **Explore the codebase**: models, services and components to reuse, conventions, and dependency, Docker, CI and deploy configuration.
2. **Resolve business questions**: undefined business behavior goes to you, and your answers go to the designer.
3. **Write the spec**: data model, modules and boundaries, contracts and flows, behavior scenarios, DevOps.
4. **Check consistency**: a fresh spec-checker reports gaps, undefined types, misplaced business logic, duplicates and standards violations. The designer fixes each one.
5. **Accept the spec**: you get the spec path. Feedback goes back to the designer until you accept.

### 3. Implement

`/m8-workflow:implement-spec specs/<slug>/spec.md`

An implementer subagent builds the approved spec on a feature branch. Every check sends its findings back to the same implementer to fix and commit.

- **Input**: the approved spec
- **Output**: a feature branch that is tested, reviewed and QA'd, plus a results report
- **You decide**: accept or reject deviations from the spec, resolve test failures the change caused, then open the pull request

1. **Implement**: the implementer implements and tests every item in the spec, and commits.
2. **Diff the code against the spec**: a fresh spec-checker lists each difference. The implementer fixes it or rejects it with evidence.
3. **Review**: code-review, security-review and a standards-reviewer run on the branch.
4. **Run the full test suite**: failures are checked against the base commit to separate pre-existing ones.
5. **Internal QA**: the qa-tester exercises every behavior scenario in the running app and tries to break it.
6. **Report**: deviations, declined findings, the QA outcome and failing tests, then an offer to open the pull request.

### 4. Review

`/m8-workflow:github-pr-review <pr-url> [ticket]`

The designer reverse-engineers what a teammate's pull request implements into a spec, then three reviews run. The pull request is never checked out.

- **Input**: a pull request URL and, optionally, its ticket
- **Output**: `reviews/pr-<n>/spec.md` and findings grouped by severity
- **You decide**: which findings to post on the pull request

1. **Fetch without checking out**: the base branch and head commit give the commit range `base...head`.
2. **Reverse-engineer the spec**: the designer documents the design as the code implements it.
3. **Run three reviews**: `/code-review`, `/security-review` in a temporary worktree, and a standards-reviewer.
4. **Report**: the spec path and merged findings by severity, with simpler alternatives last.

## Contributing

Edit a skill or agent, bump `version` in `.claude-plugin/plugin.json`, and open a pull request. Run `claude plugin validate .` before pushing. The guide is a single static page at `docs/index.html`, published by GitHub Pages from the `docs/` folder of `main`; update it when a skill's steps change.
