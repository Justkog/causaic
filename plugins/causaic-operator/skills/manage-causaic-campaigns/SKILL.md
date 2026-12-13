---
name: manage-causaic-campaigns
description: Use the Causaic operator MCP to run a cause, a club or a group and its campaigns. It covers who can see and join it (private, invite only, unlisted or public), email invitations, publishing, unpublishing or archiving a cause, activating, pausing, completing or archiving a campaign, and the cause's share link, QR code, poster and table cards. Trigger when an organizer wants to change who can see or join their cause, invite members, publish or unpublish a cause, start, pause or end a campaign, or share the cause. To create a new cause, use start-a-causaic-cause.
---

# Manage Causaic causes and campaigns

Use only operator tools and the authenticated operator’s current cause membership. Start with `causes_list_managed` or `campaigns_list`; use detail tools before consequential mutations. When the operator has no cause yet, or wants to create one, use `$start-a-causaic-cause`. Pagination is `{ cursor?, limit? }`, default 20 and maximum 50.

Cause visibility is one of `private`, `invite_only`, `unlisted`, or `public`. Use `cause_invitations_list`, `cause_invitation_create`, and `cause_invitation_revoke` only for managed causes. Invitation create/revoke calls require a unique `requestId` and are safely retryable. Invitation grants are reusable and email-based; creating one does not join the recipient automatically, and Causaic sends no email, so the operator has to tell each person to sign in to Causaic with that exact address. A slug is a routing identifier, not a secret, and unlisted access is not confidential.

## Rules

- Create operations require a unique client-generated `requestId`; retrying the same request is safe, while changed arguments with the same ID must be reported as `MCP_IDEMPOTENCY_CONFLICT`.
- Use the returned `allowedActions` and current state as authoritative. Do not infer permissions from the user’s request or from a stale projection.
- Confirm the target cause and email before creating or revoking an invitation; report that invitation changes do not join contributors automatically.
- Owner-only completion and archival remain owner-only. An operator who loses active cause membership must lose access immediately.
- Publish only after the cause or campaign satisfies backend lifecycle requirements. Pause, resume, complete, unpublish, and archive must follow the advertised action set.
- A campaign named "Standalone opportunities" (or "Standalone opportunities 2", and so on) is the cause's default campaign, created and activated by `opportunity_publish`. Pausing it makes later `opportunity_publish` calls without a `campaignId` fail with `DEFAULT_CAMPAIGN_NOT_ACTIVE` until `campaign_activate` is called on it again, and completing or archiving it makes the next such call create a new one.
- Never pass a caller-selected user, owner, operator, or contributor ID. Never expose Convex IDs or auth claims.

## Sharing

After publishing a cause, or when the operator asks to share or promote it, get its link or QR code, or print a poster, read `cause_get_managed` and use its `share` links:

- `share.url`: the public cause page, where visitors join.
- `share.printUrl`: a printable poster with the QR code.
- `share.cardsPrintUrl`: printable table cards, four per sheet, each with the QR code.

Give the public link by default, and the print links when printing, posters, flyers, or a QR code come up. Never build Causaic URLs yourself.

When `share` is missing, explain why from `status` and `visibility`: a draft or unpublished cause must be published first, and a `private` or `invite_only` cause has no public page, so offer `cause_invitation_create` instead. If a published `public` or `unlisted` cause still has no `share`, say the share link is unavailable right now rather than guessing one.

When a referenced cause or campaign belongs to another cause, preserve the permission-safe not-found or authorization result rather than probing it.
