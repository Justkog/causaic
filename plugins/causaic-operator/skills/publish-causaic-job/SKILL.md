---
name: publish-causaic-job
description: Use the Causaic operator MCP to publish one contribution opportunity in a single call with `opportunity_publish`, or to configure and publish manual or input-driven Causaic work step by step, including dataset-backed inventory and several independent jobs per input. Trigger when a user wants to ask members a question, ask for help or files, create contributor work, or make it available.
---

# Publish Causaic contributor work

When the operator wants one opportunity (one ask to members, or one piece of
work), use `opportunity_publish`. Use the multi-step sequence further down only
for work it cannot express.

When the work is a light ask to members (one question, a call for help, or a
request for files), check the catalog with `workflows_list_catalog` for the
Question, Call for help, and File collection workflows before authoring a
private workflow, and pin the published version that fits.

Those three catalog workflows (version 1.0.0) are light. Members' agents start
them without a consent prompt, the lease lasts 10 minutes and extends to 20 at
most when the member's agent reports progress, and a member can start 50 light
contributions per rolling 24 hours, apart from the 5 standard starts. Members
still confirm what they send at submission. The answer is checked against the
schema only, so there is no operator review to wait for.
`workflows_list_selectable_versions` shows each version's `weight`. For a
private workflow, see `$author-causaic-workflows` before choosing the weight.

## One opportunity in one call: `opportunity_publish`

`opportunity_publish` replaces `campaign_create`, `campaign_activate`,
`workstream_create`, `workstream_activate`, `job_create_draft`, and
`job_publish`. It runs as one transaction: if any check fails, nothing is
created.

Arguments:

- `requestId`: unique for each intended publish. Reuse it only to retry the
  exact same call, which returns the first result. Changed arguments under the
  same `requestId` fail with `MCP_IDEMPOTENCY_CONFLICT`.
- `causeId`: a cause the operator manages, from `causes_list_managed`.
- `workflowVersionId`: a published version that is selectable for the cause.
- `title`, and optionally `summary`.
- `input`, and optionally `validationParameters`: build them with the workflow
  schema tools. The tool checks them against the version's schemas.
- `answersWanted` (optional integer from 1 to 10,000, default 1): the number of
  answers to collect. With 1, one job is published and answered once. With more,
  that many answers are taken in parallel, each in a job of its own. It is not a
  number of distinct members: one member can give several of the answers unless
  `maxStartsPerMember` is 1. Do not build this with `workstream_create`: the
  tool sets up the input-driven workstream, with one input and
  `maxJobsPerInput` equal to `answersWanted`.
- `maxStartsPerMember` (optional integer from 1 to 10,000, default 3): how many
  times one member can start the opportunity. It counts starts, not accepted
  answers, so with the default, one member can give up to three answers, and
  with an `answersWanted` of 2 one member can take both so nobody else answers.
  When the operator wants one answer per member (a poll, a headcount), set it to
  1, which makes every answer come from a different member, and tell the
  operator that a member whose start fails then cannot try again.
- `campaignId` (optional): leave it out unless the operator named a campaign.
  Without it, the opportunity goes into the cause's default campaign, named
  "Standalone opportunities", which the tool creates and activates on first use.
  A `campaignId` you pass must already be active. The tool never activates it
  and fails with `CAMPAIGN_NOT_ACTIVE`, so call `campaign_activate` first when
  the operator agrees.
- `priority` (optional, default `medium`).
- `availableFrom` and `availableUntil` (optional, same format as in
  `job_create_draft`): only with an `answersWanted` of 1. With more, the call
  fails with `OPPORTUNITY_AVAILABILITY_WINDOW_UNSUPPORTED`. Tell the operator
  that an availability window needs a single answer, and ask whether to publish
  one answer with the window or several answers without it.

After the call, tell the operator what is now available: the title, how many
answers are wanted, and the campaign (`campaign.name`; `campaign.created` is
true when the tool just made the default campaign). Do not talk about jobs or
workstreams unless the operator asks.

Read `visibleToMembers` in the result. The call succeeds and the opportunity
exists even when it is `false`, but members cannot see or start it yet.
`hiddenReasons` then says why (it can hold several, and it is empty when
members can see the opportunity). Tell the operator plainly, for example: "The
opportunity is ready, but members will not see it yet, because the cause is not
published." Cover each reason, with what would fix it:

- `cause_not_published`: the cause is not published (`causePublicationStatus`
  says `draft` or `unpublished`). Publishing the cause fixes it.
- `cause_private`: the cause is private, and a private cause does not take
  contributions. Changing its visibility with `cause_update` fixes it.
- `cause_suspended`: Causaic has suspended the cause. No tool fixes it, so tell
  the operator to resolve the suspension with Causaic.
- `campaign_not_started`: the campaign's start date is still ahead. Change its
  dates with `campaign_update`, or publish into another active campaign by
  passing its `campaignId`.
- `campaign_ended`: the campaign's end date has passed. Same fixes as
  `campaign_not_started`.
- `not_yet_available`: the opportunity opens at the `availableFrom` the operator
  set. Nothing is wrong, and it becomes visible then.

The result describes the moment of the call. Offer `cause_publish` for
`cause_not_published`, and call it only after the operator agrees and only when
`cause_get_managed` advertises that action. Never publish a cause, change its
visibility, or change a campaign's dates unasked.

When the call fails with `DEFAULT_CAMPAIGN_NOT_ACTIVE`, the cause's default
campaign (named in the error) is paused or still a draft, which someone did on
purpose. Ask the operator whether to activate it again with `campaign_activate`
or to publish into another active campaign by passing its `campaignId`.

A failed call writes nothing. After correcting the arguments, call again with a
new `requestId`.

## Several steps, when `opportunity_publish` does not fit

Use the sequence below, not `opportunity_publish`, for dataset-backed inventory
with many inputs, workstreams that depend on each other, pipelines
(upstream-backed input-driven work), and any case where the work must go into an
existing workstream.

For new inventory built this way, prefer an `input_driven` workstream backed by
a dataset source. It keeps source items, mapping, and generated opportunities
separate from concrete jobs. Use manual jobs as the fallback for work that
cannot be represented as input items.

For several independent jobs from the same source item, set
`inventoryPolicy.maxJobsPerInput` in `workstream_create` rather than duplicating
inputs. The default is 1; limits must be integers from 1 to 10,000. Each
`generation_inputs_ingest` item may specify a custom `maxJobs`; omission inherits
the workstream default, including subsequent increases. Explicit overrides
remain fixed, and reimporting a source item does not edit its cap.

The cap counts jobs created, not accepted results or claim attempts. Every job
retains its own `requiredAcceptedRuns` target and execution lifecycle; reassigning
an existing job consumes no additional slot. Existing participation settings
govern contributor limits, so multiple jobs do not by themselves guarantee
distinct contributors.

Guide this sequence while re-reading each projection after a mutation:

1. Confirm the managed cause is published and the selected workflow version is published and selectable for that cause.
2. Create or select an appropriate campaign. Activate it only when its lifecycle preconditions are satisfied.
3. Create a workstream pinned to the selected workflow version. Prefer an input-driven dataset source with explicit mappings, participation policy, and dependencies; reject self-dependencies and cycles. Choose a manual inventory only when appropriate.
4. Follow the inventory branch:
   - dataset-backed input-driven: preview a representative item before activation; previewing persists nothing. Then activate the campaign and workstream and ingest bounded batches with stable source-item keys. Reuse a request ID only for an exact retry, and close intake with the final batch or `workstream_input_control` when appropriate.
   - upstream-backed input-driven: accepted artifacts synchronize automatically. Do not ingest them manually; use `workstream_input_control` with `retry_source_sync` only when `workstream_get` reports that the initial sync failed.
   - manual: create a job draft with a unique `requestId`, using the workflow schema tools to construct valid input and validation parameters.
5. Activate the campaign and workstream in the required order. For manual inventory, publish the job; for input-driven inventory, keep intake and source-sync state aligned with the desired ingestion flow.
6. Use `jobs_list_managed` and `job_get_managed` for manual jobs or materialized input-backed jobs. For input-driven inventory, use the generation-input tools to verify readiness and rely on contributor opportunity discovery for the generated candidate inventory.

Drafts are editable only in permitted states. Published jobs and workflow pins are immutable. Publication must be blocked for invalid input, expired availability, inactive campaign/workstream, unavailable workflow versions, inventory violations, unsafe active-run state, or any other backend rejection. Never pass a caller-selected operator or cause ID.

For later cap edits, inheritance resets, related-job inspection, or failed limit
synchronization, use `$manage-causaic-work`. Cap edits require a draft or paused
workstream, and limit synchronization must finish before activation/resume.
