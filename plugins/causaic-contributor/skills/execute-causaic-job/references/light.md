# Light contributions

A light opportunity (`weight: 'light'`) is a short ask the person answers in a few minutes, such as a question, an offer of help, or a request for files. It starts without a consent prompt, so the person must agree to answer, and give the answer, before the contribution starts.

## Before starting

1. `opportunity_get` returns the input and the pinned `executionContract` and takes no lease. Do not call `opportunity_begin` just to read an opportunity.
2. Before asking, tell the person where their answer goes: the cause it is for, that the people who run the cause receive it, what will be sent, and that they confirm the exact answer before anything is sent. Then put the question in plain words and collect the answer. For a request for files, also settle which files the person chooses to share. Describe it as a way to contribute or a contribution, not as a job. If the person does not want to answer, stop: do not begin.
3. The lease lasts 10 minutes and can be extended to 20 minutes in total, counted from the start. Begin only when the answer, and any files, can be submitted within that time.

## Start

With the answer ready, call `opportunity_begin` with the opportunity and a new request ID. There is no prompt: do not send `interactionResponse` or `continuationKey`, and do not wait for a consent interaction. The result is `started` and the run is already `running`, so do not report `preparing`: a `job_report_progress` call with `stage: 'preparing'` fails with `INVALID_RUN_TRANSITION`. No progress call is needed.

Retry a lost `opportunity_begin` response with the same request ID and the same arguments, which returns the same run and lease. Never reuse that request ID for another opportunity.

## Keep the lease

If the work takes longer than 10 minutes, for example uploading files, call `job_report_progress` with a `phase` and no `stage` (or `stage: 'running'`) before the lease ends. That extends the lease by up to 10 minutes, never past 20 minutes after the start. When the lease expires, tell the person the time to send their answer ran out; do not start again silently.

## Submit

Build the artifact from the answer and the output schema, then call `artifact_submit` straight away, after any file uploads, and follow "Send the answer" in SKILL.md, after "Workflow approvals" there when the instructions require one. Starting without a prompt does not make the submission consent optional.

## Limits

A member can make 50 light starts per rolling 24 hours, counted apart from the 5 standard starts and from long starts. Only one light or standard contribution can be in progress at a time. A contribution reserved for the person until a due date does not count, so never refuse a light ask, or suggest giving a reservation back, because of one. `MCP_LITE_LIMIT_EXCEEDED` names the reason: `active_lease` (a light or standard contribution is already in progress, so name it from `contributions_list`), `daily_acquisition_limit`, or `job_attempt_limit`. Report it and stop.
