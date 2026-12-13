# Long contributions

A long opportunity (`weight: 'long'`, with a `dueAt`) is a task a person takes on over days. Starting it reserves it for the person until the due date: nobody else can take it, and the person can continue it from any conversation. The lease ends at the due date and does not need to be kept alive.

## Before starting

1. Read `dueAt` (a timestamp in milliseconds) from `opportunity_get`. If a long opportunity shows no `dueAt`, do not begin: report it.
2. Before the person decides, say what the contribution is and which cause it is for, then tell them the due date and that starting reserves the work for them until then, so nobody else can take it. Say that they can give it back at any time and that they confirm exactly what is sent at submission. Describe it as a contribution reserved for them, not as a job or a lease. If the person cannot finish by the due date, or does not want to commit, stop: do not begin.

## Start with consent

1. Call `opportunity_begin` with the opportunity and a new request ID. Do not send a lease duration, approval booleans, executor, lease, or run IDs, runtime types, or continuation metadata. The first call must not acquire work.
2. If the client returns protocol-level `input_required`, let the MCP client present its form elicitation and continue with its signed state. If it returns `interaction_required`, present the exact proposal to the person and retry the same `opportunity_begin` business request with `interactionResponse` containing the returned interaction ID and the person's `accept`, `decline`, or `cancel` decision. Decline and cancel are terminal and must not execute the contribution.
3. The consent prompt is the same as for a standard start, and it states the due date. Present it as it is returned. Do not start before the person has seen the date, and never manufacture the decision or answer the prompt on their behalf.
4. On `started`, the work is reserved and the run is `preparing`. `inputs.expiresAt` is the due date. Report `stage: 'running'` with `job_report_progress` when the work begins, because file uploads, approval requests, and `artifact_submit` need a running run. Then handle any workflow approvals and send the submission as described in SKILL.md.

## Progress

There is no heartbeat. The reservation ends at the due date whatever the agent does: progress never moves it, and `lease_renew` is refused. Do not report progress to keep the work alive. Report it when something meaningful changed, since the people who run the cause see the latest phase and message.

## In every new conversation

1. At the start of every conversation, before looking for new ways to contribute, call `contributions_list` with `active: true`. Each item with `activeLease.weight: 'long'` is a reservation the person holds; items with another weight are ordinary short leases. For each reservation, tell the person which contribution it is, the cause, the due date (`activeLease.expiresAt`), and the status of any `activeLease.extensionRequest`:
   - `pending`: the cause has not answered and the due date is unchanged.
   - `granted`: the cause moved the date. `grantedDueAt` is the date it gave, which can be earlier than the `requestedDueAt` the person asked for, and `expiresAt` already shows it.
   - `declined`: the date is unchanged, with the cause's `answerReason` when there is one.

   Nothing tells the person when the cause answers, so this check is how they find out.

2. To pick the work back up, call `contribution_get` with that contribution's ID. Its `resume` block holds the same `inputs` (with the run and lease IDs for later calls) and `executionContract` that the start returned. Work from that contract, not from memory of an earlier conversation. If the contribution's `status` is still `preparing`, report `stage: 'running'` before uploading or submitting. `resume` returns the input and the contract only. It does not return work in progress, so ask the person what they already have, and where it is. If `resume` is absent, the reservation is over: read `failure` and tell the person why.

## More time

Ask for an extension only when the person asks for more time. Settle the new date with them, then call `contribution_request_extension` with a new request ID, the run ID, the lease ID, `requestedDueAt` (a timestamp in milliseconds, later than the current due date and at most 90 days from now), and, when they give a reason, a `message` in their words. Tell them it is a request: nothing changes until the cause answers, and the reservation still ends at the current due date. A new request replaces the previous one. Check its status at the start of the next conversation.

## Giving it back

When the person no longer wants or cannot do the contribution, and says so, call `lease_release` with a new request ID, the run ID, and the lease ID. It ends the contribution without failing it, offers it to other members again, and gives the attempt back (`attemptRefunded`). Never use `job_cancel` for this: it cancels the task for every member. Do not use `job_fail` either. Never release a reservation on the person's behalf.

## Files

Upload sessions last 60 minutes from when they are prepared, whatever the reservation. For a contribution with files, prepare the uploads within the hour before `artifact_submit`, and prepare them again if a session expired. Submission then works as described in "Send the answer" in SKILL.md.

## How a reservation ends

A reservation ends at the due date, when the person gives it back, when the cause takes it back, or when the person leaves the cause. `contribution_get` then shows `failure` with a `code` and a `message`. For `operator_released`, tell the person the cause's reason as written. For `lease_expired`, say the due date passed. Do not start the contribution again silently.

## Limits and errors

- `MCP_LITE_LIMIT_EXCEEDED` with reason `active_reservation` means the person already holds a long contribution: name it from `contributions_list`, and stop. Do not release it for them. A member can hold one reservation, apart from one short lease.
- The other reasons are `daily_acquisition_limit` (5 long starts per rolling 24 hours, counted apart from the other weights) and `job_attempt_limit`: report the reason and stop.
- `MCP_RESERVATION_DUE_DATE_CHANGED` means the cause moved the due date after the person was asked, and nothing was reserved. Tell them the new date (`dueAt` in the error details, against `consentedDueAt`), and if they still want it, call `opportunity_begin` again with a new request ID, which asks them again with the new date. Never reuse the old request ID or answer for the person.
