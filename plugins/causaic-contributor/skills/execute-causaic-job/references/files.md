# Attach local files

Files supplement the required JSON artifact. An artifact may have at most 10 attachments and 100 MiB in total. The host needs access to the local files and an HTTP transfer capability. Use those capabilities only when granted in the current host. If either capability is unavailable, report that limitation; do not encode bytes in MCP, substitute an unrelated hosting service, or silently omit requested files.

## Upload each file

For each file, while the run is `running` (for standard and long work, after `job_report_progress` with `stage: 'running'`) and its lease is active:

1. Read the exact bytes and compute the integer `byteSize`, `sha256:` followed by the lowercase SHA-256 hex digest, and `contentMd5` as standard base64 of the raw 16-byte MD5 digest. Use a basename as `filename`, a normalized lowercase `type/subtype` as `mediaType`, and no local path in MCP arguments. Keep the file unchanged through upload.
2. Call `artifact_upload_prepare` with a new `requestId`, the current `runId` and `leaseId`, and that metadata. Retain the returned `uploadId`, session `expiresAt`, and temporary `upload` instructions privately. Preparation does not submit the artifact.
3. Send the raw file bytes directly using `upload.method`, `upload.url`, and every exact `upload.headers` value. Do not use multipart form data or base64, change the conditional header, or forward the MCP access token to the storage endpoint. Use the returned URL only for this HTTP transfer; avoid verbose HTTP traces and do not copy it into chat, logs, summaries, consent, or unrelated tool calls.
4. Call `artifact_upload_complete` with its own request ID, the same run and lease, and the upload ID. Only a `ready` result makes the upload eligible for submission. Completion verifies size, media type, MD5, and SHA-256 and promotes the bytes; it transfers no bytes through MCP. If a PUT response is lost, completion can establish whether the bytes arrived without attempting to overwrite them.
5. Pass the completed upload IDs to `artifact_submit` in the intended attachment order, as described in "Send the answer" in SKILL.md. The server rechecks readiness, ownership, relationships, expiry, and aggregate limits. Preserve the required JSON value and its output schema.

## Session and URL lifetimes

A prepared session lasts one hour, but lease loss can make it unusable earlier. PUT URLs last at most 15 minutes. An exact preparation replay may refresh the URL while the session remains prepared and authorized; it cannot extend an expired session. A lost completion response can be retried with the same request ID and identical arguments.

## Cleanup

A declined or cancelled submission schedules cleanup only for the proposed uploads; completion also schedules cleanup of unused uploads on the ended lease.

If the person abandons an unsubmitted file or submission, call `artifact_upload_delete` for the owned unlinked upload IDs, at most 10 distinct IDs per request. No active lease is required. The ordered array reports `deleted` or `cleanup_pending`; pending cleanup is retried automatically. Stop transfers after deletion. An exact delete replay returns its stored result; use a new request ID for an explicit retry. Linked attachments cannot be deleted through this tool and remain with accepted or rejected artifacts. Do not reuse declined or cancelled submission requests.
