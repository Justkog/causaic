---
name: start-a-causaic-cause
description: Use the Causaic operator MCP to set up a new cause for a club, an association, a team or a group, from nothing to a first ask its members can answer. It covers creating the cause, choosing who can see and join it, publishing it, bringing members in with a link, a QR code or invitations, and sending a first ask. Trigger when an organizer wants to create or set up a cause, put their club, association or group on Causaic, or asks how to get started as an organizer.
---

# Start a Causaic cause

Use only operator tools and the authenticated user's identity. Any signed-in person can create a cause, and becomes its owner. Speak of their club, association or group in their own words, and of members and asks. Keep operators, jobs, workstreams and campaigns out of what you say unless the organizer uses those words.

This skill covers the path from nothing to a first ask. Each later step hands over to the skill that owns it, so read that skill when you reach the step.

## 1. Check what exists

Call `causes_list_managed` first. When the organizer already runs a cause for this group, do not create another one. Continue from where it stands, by its `status`:

- `draft`: show its profile and confirm the slug and who can see and join it (steps 2 and 3) before publishing in step 4.
- `unpublished`: go to step 4.
- `published`: go to step 5.
- `archived`: it cannot be reopened or changed. When the group's only cause is archived, say so and create a new one with a different slug, since the archived cause keeps its own.

Create a second cause only when the organizer says it is for a different group.

## 2. Choose who can see and join

`cause_create` needs a `visibility`, so settle it before creating. Explain the choice in plain words and let the organizer make it:

- `invite_only`: only the people whose email address the organizer registers can see and join. For a closed group whose members the organizer knows.
- `unlisted`: anyone who has the link or the QR code can see and join, and the cause is not listed anywhere. For a club that shares the link in its own channels or on a poster. The link is not confidential.
- `public`: listed in Causaic for anyone to find and join.
- `private`: nobody can join, members cannot contribute, and asks stay hidden. A draft is already hidden, so this is rarely the right choice for a new cause.

Suggest `unlisted` when the group will share a link or a poster, and `invite_only` when the organizer wants to decide who is in. Never choose for them silently. The visibility can change later with `cause_update`.

## 3. Create the draft

Ask only for what you cannot guess: the name of the group, and what it is for, in a sentence or two. Draft the rest, show the whole profile with the chosen visibility, and create it once the organizer agrees.

`cause_create` takes:

- `requestId`: new for each intended creation. Reuse it only to retry the exact same call, which returns the first result. Changed arguments under the same `requestId` fail with `MCP_IDEMPOTENCY_CONFLICT`.
- `name`: 2 to 100 characters.
- `slug`: the last part of the cause's web address, 3 to 63 characters, made of lowercase letters, digits and single hyphens. The server normalizes what you send (lowercase, accents removed, spaces and underscores turned into hyphens, other characters dropped), so show the organizer the `slug` the result returns. A few words are reserved, such as `admin`, `app`, `new` and `settings` (`CAUSE_SLUG_RESERVED`), and a slug another cause uses is refused (`CAUSE_SLUG_ALREADY_EXISTS`): propose another one close to the name. A slug is a routing identifier, never a secret.
- `summary`: 10 to 280 characters, the one or two sentences people read first.
- `description`: 1 to 10,000 characters.
- `visibility`: the value chosen in step 2.
- `websiteUrl` (optional): an `https` address without credentials.

A profile the server refuses returns `INVALID_CAUSE_INPUT` with the issues for each field. Fix them and call again with a new `requestId`.

The result is a draft, and the organizer is its owner. A draft is visible only to the people who manage the cause, whatever its visibility. To change it, call `cause_update`, which takes the whole profile again: read `cause_get_managed` and send every field, with the change. An omitted `websiteUrl` is kept, and `null` removes it.

Settle the slug before publishing. It can change while the cause has never been published, and it is locked from the first publication on (`CAUSE_SLUG_LOCKED`), even after an unpublish.

## 4. Publish

Read `allowedActions.publish` on the cause. Tell the organizer what publishing does with the visibility they chose, and call `cause_publish` with a new `requestId` only after they agree. They can unpublish later with `cause_unpublish`. If a published cause stays hidden or has no share link, follow `$manage-causaic-campaigns`.

## 5. Bring members in

Use `$manage-causaic-campaigns`.

- For an `unlisted` or `public` cause it gives the share link, the printable poster with its QR code, and the table cards. People join on the cause page or through their agent.
- For an `invite_only` cause it registers an invitation for each email address the organizer gives. Causaic sends no email. Tell the organizer so, and that they have to tell each person themselves to sign in to Causaic with that exact address. An invitation does not join anyone: each invited person joins from their invitations in the Causaic web application, or through their agent with the Causaic contributor plugin. An `invite_only` cause has no public page, so no link, poster or QR code.

Members need an agent with the contributor plugin to answer asks.

Running a cause does not make the organizer a member of it. To answer their own asks, or to try one as a member would, they join like anyone else, through the contributor connection or the cause page. For an `invite_only` cause, first register an invitation for their own email address, with their agreement. A `private` cause cannot be joined.

## 6. Send a first ask

Use `$publish-causaic-job`: one `opportunity_publish` call publishes a question, a call for help, or a request for files. No campaign has to be created first, since the first ask creates the default one. Suggest a simple first question that the group really needs answered, for example who is coming to the next event. An ask published before members join is open to them when they join, until its answers are taken or it closes.

Then tell the organizer that nothing notifies them of answers, and that they can ask you for them at any time: read them with `$read-causaic-answers`.

## Rules

- Never create a cause, publish it, or change who can see it without the organizer's agreement on that exact step.
- Use the returned `allowedActions` and current state as authoritative, and report a backend refusal as it is, with its reason.
- Never pass a caller-selected user, owner, operator, or contributor ID, and never expose Convex IDs or auth claims.
- Names, summaries and descriptions are public once the cause is published. Do not put personal information about members in them.
