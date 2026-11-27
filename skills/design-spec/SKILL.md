---
name: design-spec
description: Design the architecture for an acceptance criteria and write it as a complete spec to specs/ for the engineer to review. Use when the engineer asks to design, architect, or plan the implementation of an acceptance criteria, user story, or ticket (e.g. "help me design the implementation for <acceptance criteria>").
argument-hint: <ticket description and acceptance criteria>
---

# Design Implementation

Architecture only: decide data, module boundaries, contracts and data flow. Code inside a module (private functions, algorithms, exact queries, styling) is out of scope and left to the implementer.

Before starting, read every file in `${CLAUDE_PLUGIN_ROOT}/standards/`. They are the team's engineering standards. Apply them, and the 7 principles of modern software design in `software-design.md`, to every decision. Cite a principle in the item's Why line when it drives the decision.

The spec is the only deliverable. It must be complete and understandable on its own: decide every technical question yourself and record the reasoning in the items. Replies to the engineer contain only the questions from step 2 and the spec path.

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

1. Derive a kebab-case slug from the acceptance criteria.
2. Create `specs/<slug>/spec.md` at the project root (create `specs/` if missing).
3. Design the phases defined in [spec-format.md](spec-format.md) in order and write each item in its notation, following the template. Put the Explore findings under Codebase context.
4. For every New module, search the repository for an existing implementation of its responsibility; reuse it and mark the module Reused or Changed when one exists.
5. Write the Solution summary last, from the content of the other sections.

### 4. Check consistency

Spawn a fresh `m8-workflow:spec-checker` subagent with the spec path. It checks the spec against the codebase and returns findings for:

- Acceptance criteria without a behavior scenario
- Types used in interfaces, contracts or flows that are not defined
- Modules missing from every flow, and modules in flows that are not defined
- Business logic in views, jobs or components; third-party calls outside their adapter
- New modules that duplicate an existing implementation
- Violations of the engineering standards
- Solution summary statements that contradict the detailed sections

Fix every finding in the spec. If a finding needs business behavior the acceptance criteria don't define, ask the engineer as in step 2.

### 5. Review

Reply with the spec path only. The engineer accepts the spec or gives feedback. On feedback, update the spec, re-run step 4 when the change affects other items, and reply with the spec path only. Repeat until the engineer accepts.
