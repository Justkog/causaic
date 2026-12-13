# Change a sent answer

An accepted answer stays the person's while its ask is open, and the person can correct it or take it back. Act only when the person says their answer changed or that they can no longer do it. Never amend or withdraw on your own initiative, and never to tidy up. Speak of their answer for an ask and of their submission for standard or long work.

## Read what can change

Find the contribution with `contributions_list`, or `contribution_get` when you have its ID, and read `followThrough`. It appears once the contribution had an accepted answer. `currentArtifactId` is the answer the cause reads, and it is absent after a withdrawal. `canWithdraw` and `canAmend` say what works now, each with a blocked reason. Without `followThrough` nothing can be changed here: either there is no accepted answer yet (still under review, rejected, or never sent), or the contribution was not made through this plugin connection. Tell the person so, and do not call the tools.

## Amend

1. When the content changes and `canAmend` is true, call `contribution_amend` with a new request ID, the contribution ID as `runId`, and the complete new `artifact`. Start from the current answer in `contribution_get` and change only what the person changed. The server checks it against the same pinned output schema as the first answer. `validation_failed` lists the issues: fix the JSON and use a new request ID.
2. Amendment consent works like the submission consent in "Send the answer" in SKILL.md. Present the exact returned proposal, which holds the new answer and the one it replaces, and collect the person's `accept`, `decline`, or `cancel`. For form-elicitation clients let the MCP client collect it and continue its signed one-time request. Otherwise retry the identical `contribution_amend` request with `interactionResponse`. Never skip, assume, or manufacture it, even though the person just asked for the change.
3. After a decline or cancel the answer stays as it was and that request ID is finished. After an accept the cause sees only the new answer, and the old one stays in the person's history marked as replaced.

## Withdraw

1. When the person no longer wants to answer, or `canAmend` is false because of `has_attachments` or `review_required`, call `contribution_withdraw` with a new request ID, the contribution ID as `runId`, and, when the person gives one, a `reason` in their words (at most 1000 characters, and the people who run the cause can read it). It has no consent prompt because nothing is sent, so tell the person first that the cause stops seeing the answer at once, and confirm.
2. When they still want to answer after a blocked amendment and the ask is still listed, answer again through the normal flow. A withdrawal does not give back their starts on that ask, so a start limit can refuse a new one: report the reason and stop.
3. `placeReopened: true` means the place is open to other members again. `placeReopened: false` comes with `placeNotReopenedReason`, and the answer is withdrawn all the same. Tell the person their answer is withdrawn and the cause no longer sees it, and that the cause may have to put the ask out again. Do not retry. Never show `replacementJobId` to the person. The reasons:
   - `job_not_open`: the cause paused, closed, cancelled, or archived the ask.
   - `availability_window_ended` and `due_date_passed`: the ask's window or due date has passed.
   - `input_not_open`, `input_limit_sync_pending`, `input_limit_reached`, and `inventory_full`: the ask cannot take another answer now.
   - `job_creation_not_allowed`, `workflow_version_unavailable`, and `job_input_invalid`: the cause has to fix something before it can reopen.

## Refusals

A refusal is `CONTRIBUTION_NOT_AMENDABLE` or `CONTRIBUTION_NOT_WITHDRAWABLE` with a `reason`. Read `followThrough` first so you rarely hit one. Tell the person:

- `not_accepted`: there is no accepted answer to change yet. If it is under review, it can be changed once the review is done.
- `already_withdrawn`: it is already withdrawn. Nothing more to do.
- `opportunity_closed`: the ask is no longer open (paused, completed, or ended), so it cannot be changed here. They can contact the cause.
- `feeds_downstream`: the answer already fed other work of the cause, which cannot be undone. They can contact the cause.
- `review_required`: answers to this ask are reviewed and an amendment cannot skip that. Offer to withdraw and answer again.
- `has_attachments`: an amendment cannot carry the files. Offer to withdraw and answer again.
- `amendment_limit`: it was already amended 10 times. Offer to withdraw and answer again.
- `unchanged`: the new answer is the same as the current one. `canAmend` cannot predict this one, only the call can.

## Request IDs

Use a new request ID for each attempt. After a lost response, retry with the same request ID and the same arguments to get the stored result. A changed replay fails with `MCP_IDEMPOTENCY_CONFLICT`, and a declined or cancelled amendment cannot be replayed. Do not use `job_cancel`, `lease_release`, or `job_fail` on a sent answer.
