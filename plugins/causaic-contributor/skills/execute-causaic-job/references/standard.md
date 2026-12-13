# Standard contributions

A standard opportunity (`weight: 'standard'`, or no `weight`) is work done in one session, and it starts with a consent prompt. The server assigns the fixed 20-minute initial lease and enforces the 60-minute total limit, so ensure the task fits the available session before beginning.

## Start with consent

1. Call `opportunity_begin` with the opportunity and a new request ID. Do not send a lease duration, approval booleans, executor, lease, or run IDs, runtime types, or continuation metadata. The first call must not acquire work.
2. If the client returns protocol-level `input_required`, let the MCP client present its form elicitation and continue with its signed state. If it returns `interaction_required`, present the exact proposal to the person and retry the same `opportunity_begin` business request with `interactionResponse` containing the returned interaction ID and the person's `accept`, `decline`, or `cancel` decision. Never manufacture consent. Decline and cancel are terminal and must not execute the contribution.

## Work and keep the lease

1. On `started`, use the returned authoritative `inputs` and `executionContract`. The lease and reserved run were created atomically, and the run is already `preparing`. The contract is pinned to the started workflow version: follow its instructions and use its output schema to construct the artifact.
2. Report progress with `job_report_progress` using the required `phase` and an optional `message` or `stage` (`preparing` or `running`). The server assigns the monotonic sequence and maps the stage to lifecycle state. The response contains only `runId`, `status`, `progressSequence`, and `leaseExpiresAt`. Artifact submission owns the transition to validation.
3. Before any file upload, approval request, or `artifact_submit`, call `job_report_progress` with `stage: 'running'`. A progress call without a `stage` leaves the run `preparing`, and until it is `running` the server refuses uploads (`RUN_CANNOT_UPLOAD_ARTIFACT`), submission (`RUN_CANNOT_SUBMIT_ARTIFACT`), and approvals. Once the run is `running`, do not report `stage: 'preparing'`: it fails with `INVALID_RUN_TRANSITION`.
4. Each accepted new progress call keeps the active lease alive. Use `lease_renew` only for an exceptional blocking operation that cannot produce meaningful progress before expiry.

Then handle any workflow approvals and send the submission as described in SKILL.md.

## Limits

A member can make 5 standard starts per rolling 24 hours, counted apart from light and long starts. Only one light or standard contribution can be in progress at a time; a contribution reserved for the person until a due date does not count. The limits are checked before the consent prompt and again at the start. `MCP_LITE_LIMIT_EXCEEDED` names the reason: `active_lease` (a light or standard contribution is already in progress, so name it from `contributions_list`), `daily_acquisition_limit`, or `job_attempt_limit`. Report it and stop.
