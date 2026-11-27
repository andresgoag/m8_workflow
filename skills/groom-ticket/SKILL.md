---
name: groom-ticket
description: Groom a bugfix or feature request for the current project from requirements gathered in a client meeting. First warns about conflicts between the requirements and existing business rules, then reports what is already implemented, then augments the requirements with ambiguities, error handling, UX, edge cases, security and user-facing copy to produce a complete ticket. Use when the user asks to groom, refine, or flesh out a ticket, bug, feature request, or client requirements (e.g. "help me groom this ticket: <requirements>").
argument-hint: <client requirements>
---

# Groom Ticket

Runs live during a client meeting while stakeholders read along.

Before your first reply, read `communication-style.md` in this skill's directory. Follow it for every reply in Steps 1 and 2.

If you cannot launch agents, do each exploration in this skill yourself.

## Step 1 — Business rule conflicts

### 1.1 Explore

Launch the `Explore` agent with the requirements. Ask it to return every existing business rule that a requirement contradicts, overrides or silently changes, even if the requirements don't mention the rule. Business rules include validations, permissions, limits, state transitions, calculations, notifications and integrations. Ask it to describe each rule in business language.

### 1.2 Warn

If there are no conflicts, say so in one sentence and continue to Step 2.

Otherwise, write one numbered sentence for each conflict. State the requirement, the existing business rule and how they conflict. Do not propose a resolution. End by asking the user to keep or adjust each conflicting requirement, then stop.

### 1.3 Confirm

When the user adjusts requirements, launch the `Explore` agent again with only the changed requirements and warn about their conflicts as in 1.2. Continue until the user confirms. Do not start Step 2 before confirmation.

## Step 2 — Implementation status

Launch the `Explore` agent with the requirements confirmed in Step 1. Ask it to return which requirements are already implemented or partially implemented and, for partial ones, what is missing, described in business language.

Write one sentence for each implemented or partially implemented requirement. For a partial one, state what is missing. Do not mention requirements with no implementation. Do not wait for confirmation; continue to Step 3.

## Step 3 — Augment and draft the ticket

Remove the implemented requirements. Keep only the missing part of the partially implemented ones.

Augment the remaining requirements into a solid engineering requirement for developers. Add what the requirements miss and improve what they state. Do not ask questions and do not list findings: decide, and put every addition into the acceptance criteria. Nest each addition under the requirement it refines, for example the unhappy paths of a happy-path requirement. Use these areas as guidance:

1. **Ambiguities**: underspecified behavior, implicit business rules (permissions, validations, business limits), legacy data and migrations when existing data is affected.
2. **Error handling and reporting**: dependency failures, HTTP status codes and error messages, whether each error is silent, logged, alerted, or blocking for the user, timeouts, retries and partial failures.
3. **UX**: loading, empty and error states, user-facing error messages (understandable, not developer-facing), behavior under slow or interrupted connections.
4. **Edge cases**: boundary values (min, max, zero, negative, empty, null), unexpected or malformed inputs, race conditions, empty, single-item and very large collections.
5. **Security**: input validation and sanitization, access control (who may perform this action), sensitive data exposure in logs, error responses and API responses.
6. **Copy**: final text for labels, buttons, emails, notifications and error messages; rewrite the user's text to be concise, clear and grammatically correct, and write any missing text. Match the tone and language of existing copy in the codebase.

Output the ticket as markdown:

- **Title**: short, action-oriented
- **Summary**: "As a `<user>`, I would like `<feature>` so that `<justification>`."
- **Acceptance criteria**: covering the confirmed requirements and the augmentations
  - Numbered list. Write each item in the one EARS pattern that fits the behavior it describes:
    - Always true: "The `<system>` shall `<response>`."
    - Triggered by an event: "When `<trigger>`, the `<system>` shall `<response>`."
    - True during a state: "While `<state>`, the `<system>` shall `<response>`."
    - Error or unwanted situation: "If `<condition>`, then the `<system>` shall `<response>`."
    - Only when a feature is enabled: "Where `<feature is included>`, the `<system>` shall `<response>`."
  - Nest items when they refine the parent item.
  - Every item must be verifiable by the user of the product.
  - Provide the copy or communication template inline with the item it belongs to, using `{placeholders}` for dynamic values.

### Example

```markdown
# Enable Microsoft background sync

As a user, I want Microsoft sync to run in the background so that clients stay synced without me clicking a button.

## Acceptance criteria

1. The client model shall include a boolean field `microsoft_background_sync_enabled` with a default value of `false`.
2. The system shall trigger a scheduled task at the url `task/clients-background-sync` once per day.
3. When the `task/clients-background-sync` task runs, the system shall queue one `MicrosoftBackgroundSync` task for each client included in the background sync.
   1. Where `microsoft_background_sync_enabled` is `false` for a client, the system shall not include the client in the daily background sync.
   2. Where `microsoft_background_sync_enabled` is `true` for a client, the system shall include that client in the daily background sync.
   3. While a `MicrosoftBackgroundSync` task is in progress for a client, when the `task/clients-background-sync` task runs, the system shall not queue another sync for that client.
   4. If a `MicrosoftBackgroundSync` task fails for one client, then the system shall continue processing the sync tasks of the remaining clients.
4. The `MicrosoftBackgroundSync` task shall run asynchronously and sync exactly one client.
   1. While a `MicrosoftBackgroundSync` task is running for a client, the system shall display the status `In progress` in that client's sync log.
   2. If the client has no connected Microsoft account, or its Microsoft credentials are expired, then the system shall stop the task before calling Microsoft and set the client's sync log status to `Error` with the message: `Microsoft is not connected for this client. Reconnect the Microsoft account to resume the background sync.`
   3. If Microsoft does not respond within 60 seconds, or responds with a server error (HTTP 5xx) or a rate-limit error (HTTP 429), then the system shall retry the request up to 3 times.
   4. The system shall wait 1 minute before the first retry, 5 minutes before the second retry, and 25 minutes before the third retry.
   5. If all retries fail, then the system shall set the client's sync log status to `Error` with the message: `Microsoft could not be reached after 3 attempts. The next sync runs tomorrow.`
   6. If all retries fail, then the system shall discard all data retrieved for that client during the run.
   7. When a `MicrosoftBackgroundSync` task completes successfully, the system shall set the client's sync log status to `Success`.
5. When a `MicrosoftBackgroundSync` task ends with status `Error`, the system shall send a failure notification email to support@example.com with the client administrator in CC.
   1. If the client has no administrator email address, then the system shall send the failure notification email to support@example.com only.
   2. The failure notification email shall use the subject `Microsoft background sync for client {client_name}`.
   3. The failure notification email shall use the following body, with one line per error message:
      > Hi {name},
      >
      > The Microsoft background task for the client {client_name} has failed because:
      >
      > - {error.message}
      >
      > Please correct the errors before the next run.
      >
      > Thanks,
      > The {company_name} team
```
