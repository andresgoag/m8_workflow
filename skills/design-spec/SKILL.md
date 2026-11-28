---
name: design-spec
description: Design the architecture for an acceptance criteria and write it as a complete spec to specs/ for the engineer to review. Use when the engineer asks to design, architect, or plan the implementation of an acceptance criteria, user story, or ticket (e.g. "help me design the implementation for <acceptance criteria>").
argument-hint: <ticket description and acceptance criteria>
---

# Design Implementation

Architecture only: decide data, module boundaries, contracts and data flow. The design work is done by subagents that have the mandatory engineering standards preloaded: `m8-workflow:designer` writes the spec and `m8-workflow:spec-checker` checks it. Do not write or edit the spec yourself.

The spec is the only deliverable. Replies to the engineer contain only business questions and the spec path.

## Process

### 1. Explore

Launch the `Explore` agent with the acceptance criteria. Ask it to return:

- Existing models, fields and relationships related to the criteria
- Existing API layer units (views, controllers, handlers, endpoints, async jobs), backend services and utils, frontend services and components that will be touched or reused
- Conventions in use (layers, naming, folder structure, frameworks)
- Package managers and dependency manifests, Docker and compose configuration, CI/CD workflows and deployment scripts
- Relevant file paths with line numbers

### 2. Ask about undefined business behavior

If the acceptance criteria leave business behavior undefined (what the user sees, which records a rule applies to, what happens in a business edge case), ask the engineer about each one, and wait for the answers. Skip this step if there are none.

### 3. Write the spec

Spawn an `m8-workflow:designer` subagent in design-from-requirements mode with the acceptance criteria, the engineer's answers from step 2 and the Explore findings. It writes `specs/<slug>/spec.md` and returns the spec path and any open business questions.

If it returns open business questions, ask the engineer as in step 2 and send the answers to the designer subagent with `SendMessage`. Repeat until it returns none.

### 4. Check consistency

Spawn a fresh `m8-workflow:spec-checker` subagent with the spec path. It checks the spec against the codebase and returns findings for:

- Acceptance criteria without a behavior scenario
- Types used in interfaces, contracts or flows that are not defined
- Modules missing from every flow, and modules in flows that are not defined
- Business logic in views, jobs or components; third-party calls outside their adapter
- New modules that duplicate an existing implementation
- Violations of the engineering standards
- Solution summary statements that contradict the detailed sections

Send every finding to the designer subagent with `SendMessage` to fix in the spec. If it returns open business questions, ask the engineer as in step 2 and send the answers to it.

### 5. Review

Reply with the spec path only. The engineer accepts the spec or gives feedback. On feedback, send it to the designer subagent with `SendMessage`, re-run step 4 when the change affects other items, and reply with the spec path only. Repeat until the engineer accepts.
