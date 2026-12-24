---
title: Review
sidebar_label: Review
description: Manage API operations for the review resource.
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# `review`

22 operation(s). All run through `POST /syteops/v1/manage/dispatch` (reads may use the documented GET form).

## `agent_report`

A coding session reports what it did with a Review Portal agent prompt: the report is added to the post's Agent reports list in the portal's AI agent prompts card, labeled as an agent report, never as a reviewer note. It changes no review state: no note is opened or resolved, nothing is approved, published or scheduled, and nobody is emailed. status is done, partial, blocked or failed; summary is plain text of 1 to 2000 characters (tags are removed; never put secrets or contact details in it); changed is a list of at most 50 file paths or http(s) URLs (one line, at most 300 characters, no credentials, query or fragment, else the whole report is refused 422 invalid_changed; a file path containing an @ such as logo@2x.png is left out on its own and the rest of the report is accepted, with changed_dropped counting the entries left out; never file contents). prompt_ref is the reference the prompt quoted: a report whose prompt_ref is not the current prompt's is kept and marked stale:true. A post with no generated agent prompt is refused (409 no_agent_prompt). idempotency_key (1 to 64 letters, digits, _ . : -) makes a retry answer the stored report with replayed:true and write nothing; only a keyed hash of it is stored. The post keeps its 20 newest reports by default; the oldest is dropped (dropped counts it). At most 60 reports per hour per site by default (429 rate_limited with retry_after_s). Who sent it is the API key or the signed-in SyteOps Admin, never a param.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Record id, digits only. |
| `status` | string | yes | done, partial, blocked or failed. |
| `summary` | string | yes | Plain text, 1 to 2000 characters: what changed and where, and what was not done. |
| `changed` | array | no | At most 50 changed file paths or http(s) URLs, each one line of at most 300 characters. A URL with credentials, a query or a fragment, or a path with ? or #, refuses the report; a path containing @ is left out and counted in changed_dropped. |
| `prompt_ref` | string | no | The 16 hex characters the prompt quoted as prompt_ref. |
| `idempotency_key` | string | no | 1 to 64 letters, digits, underscores, dots, colons or hyphens; the same key on a retry. |


**Returns**

data: &#123;post_id, replayed, report: &#123;id, status, created_at, summary_chars, changed_count, prompt_ref|null, stale, source: agent_report}, kept, dropped (older reports removed by the cap), changed_dropped (changed entries left out because the path contained @; 0 when none), cap}

**Request**

```json
{
  "resource": "review",
  "action": "agent_report",
  "params": {
    "post_id": 0,
    "status": "string",
    "summary": "string",
    "changed": [],
    "prompt_ref": "string",
    "idempotency_key": "string"
  }
}
```

## `approve`

Approve a post for publishing, as the Review Portal's Publish does with nothing edited: it publishes now, or schedules it when the post holds a reviewer's intended time or a reserved cadence slot at least a minute ahead and scheduling is on. A post already scheduled keeps its own date: with scheduling on and the date at least a minute ahead it is ok with changed:false and already_scheduled:true, and nothing is written, logged or emailed; with scheduling off that date could not be kept, so it is refused (409 scheduling_off; unschedule it first to publish now). A scheduled date already due (a missed schedule) publishes with that date. Acts with admin authority: an admin or API-key caller bypasses the post's reviewer list and the who_can_publish rule, which gate people in the portal, and is limited to posts in review. It records the approver as user 0 whenever the API key authorized the call, otherwise the signed-in SyteOps Admin. A post never sent for review (no reviewers and no review link) is refused (409 not_in_review). A post already live is ok with changed:false and already_live:true, and nothing is written, logged or emailed. A title, excerpt or body the call does not send is published exactly as stored. Every portal check applies: 409 not_ready (with failed[] requirements), 409 published_immutable, 500 publish_failed. Open notes do not block it (the portal only warns); open_notes reports them. Destructive: send confirm:true.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Record id, digits only. |
| `confirm` | boolean | no | Must be true: this puts a post live. |


**Returns**

data: &#123;post_id, status, scheduled, scheduled_readable, permalink, emailed, notify: &#123;outcome, partial}, images: &#123;imported, reused, failed, capped}|null, open_notes, approved_by: &#123;user_id, via, api_key}, already_live, already_scheduled}

**Request**

```json
{
  "resource": "review",
  "action": "approve",
  "params": {
    "post_id": 0,
    "confirm": true
  },
  "confirm": true
}
```

## `bundles_delete`

Delete one page bundle. Its review link stops working and its pages leave reviewers' bundle lists; the posts stay. This cannot be undone.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bundle_id` | string | yes | The bundle id. |
| `confirm` | boolean | no |  |


**Returns**

data: &#123;bundle_id, losses[]} (losses as in bundles_preview)

**Request**

```json
{
  "resource": "review",
  "action": "bundles_delete",
  "params": {
    "bundle_id": "string",
    "confirm": true
  },
  "confirm": true
}
```

## `bundles_get`

One Review Portal page bundle. 404 bundle_not_found when there is no such bundle.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bundle_id` | string | yes | The bundle id from bundles_list (cpack_...). |


**Returns**

data: &#123;bundle} as in bundles_list

**Request**

```json
{
  "resource": "review",
  "action": "bundles_get",
  "params": {
    "bundle_id": "string"
  }
}
```

## `bundles_list`

Every Review Portal page bundle, oldest first, with its pages in order and its reviewers. last_sent is null when no send is recorded; sends made before this version were not recorded.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;bundles[], total, max_items}; a bundle is &#123;bundle_id, title, note, items[] &#123;post_id, title, post_type, post_status}, reviewers[] &#123;user_id, display_name, roles[]}, created, last_sent} (times are ISO 8601 UTC or null)

**Request**

```json
{
  "resource": "review",
  "action": "bundles_list",
  "params": {}
}
```

## `bundles_preview`

Read-only. What bundles_update (do: update, with the same fields) or bundles_delete (do: delete) would take off each reviewer's My Portal. Changes nothing.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bundle_id` | string | yes | The bundle id. |
| `do` | string | yes | update or delete. |
| `title` | string | no | As in bundles_update. |
| `note` | string | no | As in bundles_update. |
| `items` | array | no | As in bundles_update. |
| `reviewers` | array | no | As in bundles_update. |


**Returns**

data: &#123;bundle_id, do, losses[] &#123;user_id, display_name, posts[] &#123;post_id, title, post_status, still_has_access}}}; the posts this bundle stops giving them (a scheduled post was never in their My Portal list); still_has_access true means they review or watch that post anyway

**Request**

```json
{
  "resource": "review",
  "action": "bundles_preview",
  "params": {
    "bundle_id": "string",
    "do": "string",
    "title": "string",
    "note": "string",
    "items": [],
    "reviewers": []
  }
}
```

## `bundles_update`

Change one page bundle. Send only the fields to change. items replaces the whole ordered page list (add, remove and reorder; 1 to 20; to remove the bundle use bundles_delete). reviewers replaces the whole list. A listed person gets the pages on My Portal and may comment on them. No email is sent. 422 invalid_title, invalid_items, too_many_items, user_not_selectable or nothing_to_change.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bundle_id` | string | yes | The bundle id. |
| `title` | string | no | The bundle name; not empty. |
| `note` | string | no | Note for reviewers, at most 1000 characters; "" clears it. |
| `items` | array | no | JSON list of post ids in order. |
| `reviewers` | array | no | JSON list of WordPress user ids. |
| `confirm` | boolean | no |  |


**Returns**

data: &#123;bundle, losses[]} (the bundle as stored; losses as in bundles_preview); 409 busy: try again

**Request**

```json
{
  "resource": "review",
  "action": "bundles_update",
  "params": {
    "bundle_id": "string",
    "title": "string",
    "note": "string",
    "items": [],
    "reviewers": [],
    "confirm": true
  },
  "confirm": true
}
```

## `comments_add`

Add a review note as one person, through the Review Portal's own writer, so the notes email batches it the same way. Send exactly one target: parent_id (a reply to a top-level note; notify and resolve apply), attachment_id or image_url (a note on a picture), or element (a note pinned to a page element, with the portal's element fields such as selector, text and heading). The portal has no untargeted note; use request_changes for an article-level note. The note is marked as added via API, and the portal's history says so. An API-key call must send as_user_id; that person must be able to comment on the post (403 forbidden), and resolve needs edit rights.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Record id, digits only. |
| `body` | string | yes | The note, plain text. |
| `as_user_id` | integer | no | Record id, digits only. |
| `parent_id` | string | no | Reply to this top-level note id. |
| `notify` | boolean | no | Reply only: email the thread (default true). |
| `resolve` | boolean | no | Reply only: also resolve the parent note. |
| `attachment_id` | integer | no | Record id, digits only. |
| `image_url` | string | no | The picture's URL, when it has no attachment id. |
| `element` | object | no | Element target: selector, sig, text, ox, oy, vw, media, src, name, breakpoint, bp_px, tag, el_id, classes, heading, html, builder_path, rect, url, bld. |
| `view_notes` | object | no | Element note only: a comment per other device size, as \{"768": "text", "390": "text"\} (viewport width in px to plain text). At most 7 entries; a width must be 1 to 10000 and the text non-empty, capped to the note length; anything else is dropped. The comments are HELD on the note and become its per-size comments only when the note's author walks the page widths in the Review Portal and reaches that width; nothing is written for a size until then. The response view_notes_queued is how many were held. |


**Returns**

data: &#123;post_id, as_user_id, kind: reply|image|element, entry: &#123;id, parent, kind, created_at, via_api}}; a reply adds &#123;resolve: changed|unchanged|missing|failed|null (null when not asked), notified, notify: &#123;outcome, partial}}; an element note sent with view_notes adds &#123;view_notes_queued}, the number of per-size comments held on the note

**Request**

```json
{
  "resource": "review",
  "action": "comments_add",
  "params": {
    "post_id": 0,
    "body": "string",
    "as_user_id": 0,
    "parent_id": "string",
    "notify": true,
    "resolve": true,
    "attachment_id": 0,
    "image_url": "string",
    "element": {},
    "view_notes": {}
  }
}
```

## `comments_list`

One post's review notes and replies, oldest first, as the portal shows them. per_page is 1 to 100 (default 25). A note made in one device size can carry a comment per other size: they are listed in views as &#123;px, text}, never as notes of their own, and never counted in total. A comment sent with the note that has not yet become a measured size is listed with queued: true.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Record id, digits only. |
| `per_page` | integer | no | Notes per page, 1 to 100 (default 25). |
| `page` | integer | no | Page number from 1 (default 1). |


**Returns**

data: &#123;post_id, total, page, per_page, has_more, comments[]}; a comment is &#123;id, parent, user_id, user_name, note, created_at, kind, target_kind, att_id, resolved, via_api, views, bp_px?, breakpoint?, breakpoint_label?}; via_api is true for a note written through this API; bp_px (integer, 320 to 2560) is the exact preview width a picture or element note was made at, breakpoint its stored key (desktop, laptop, tablet_landscape, tablet, mobile or custom, where custom is a typed width) and breakpoint_label the display name the agent prompt uses (for example Custom width); each is present only when the note stored it, and a reply or an article-level note has none; views is always present: [&#123;px, text, queued?}] widest first, one per other device size where the card holds its own comment (note is the comment for the size the card was made in), queued true while a comment waits for the author's width walk, [] when none or for a reply

**Request**

```json
{
  "resource": "review",
  "action": "comments_list",
  "params": {
    "post_id": 0,
    "per_page": 0,
    "page": 0
  }
}
```

## `email_options_get`

The Review Portal's site-wide email options. show_photos is the site default for whether a review email card carries the article's featured photo (on unless switched off). A person's own choice (users.update email_photos) overrides it in either direction and a person with none follows it; people_showing and people_hiding count the active people who have made one. Emails only: the photo on the site and in the portal is unaffected.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;show_photos, people_showing, people_hiding}

**Request**

```json
{
  "resource": "review",
  "action": "email_options_get",
  "params": {}
}
```

## `email_options_set`

Set the site default for article photos in review emails. false leaves the photo off the cards in every review email (digest, new draft, updated draft, reminders and the rest) sent to anyone who has not chosen for themselves; true puts it back. A person's own choice (users.update email_photos) is never changed by this and still wins. Takes effect on the next email built, including one already queued. Not destructive: no confirm needed, and calling it again reverses it. show_photos must be the JSON value true or false (422 otherwise).

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `show_photos` | boolean | yes | JSON true (show the featured photo on review email cards, the default) or false (leave it off). |


**Returns**

data: &#123;show_photos, people_showing, people_hiding} as stored after the change

**Request**

```json
{
  "resource": "review",
  "action": "email_options_set",
  "params": {
    "show_photos": true
  }
}
```

## `get`

One post's review status: post status, whether changes are requested, open and total note counts, the reviewers and watchers, and the latest recorded activity. A missing, trashed or non-viewable post is 404 post_not_found.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Record id, digits only. |


**Returns**

data: &#123;post_id, title, post_status, changes_requested, open_notes, total_notes, reviewers[], watchers[], last_activity: &#123;event, at}|null}; a person is &#123;user_id, display_name, roles[]}

**Request**

```json
{
  "resource": "review",
  "action": "get",
  "params": {
    "post_id": 0
  }
}
```

## `notify_status`

Read-only, and allowed to the read-only key. The Review Portal notification outbox, counts and times only: pending (queued, not yet tried), retrying (failed at least once, waiting for the next try), people (how many have rows), oldest_pending_age (seconds since the oldest queued notice was queued, 0 when none), last_success and last_success_age (the newest routine digest that reached anyone; a direct or Now live send does not move it; null age when none yet), given_up and last_given_up (notices given up for good, and when the last one was; the counter starts when this release is installed), and truncated (the row cap was hit). No person, address, article or note text. Sign-ins and magic links are not counted. Also wp syteops review notify-status.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;pending, retrying, people, oldest_pending_age, last_success, last_success_age|null, given_up, last_given_up, truncated}

**Request**

```json
{
  "resource": "review",
  "action": "notify_status",
  "params": {}
}
```

## `permissions_get`

The Review Portal's Portal Permissions as the settings screen reads them: who_can_publish (any or author_approver) and the per-area matrix, with a default row (everyone else), role rows keyed by SyteOps role slug and person rows keyed by user number. An absent role or person cell inherits; an absent default cell is that area's default. Also lists every area with its allowed values and whether this site's screen shows it, and the role and person rows that may be set (a person is listed only when linked to a WordPress account, as on the screen). A SyteOps Admin is never restricted by the matrix, and site administrators can always publish. Works before the portal is in use.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;who_can_publish, permissions: &#123;default: &#123;area: value}, roles: &#123;slug: &#123;area: value}}, users: &#123;user_num: &#123;area: value}}}, areas[]: &#123;key, label, values[], default, shown}, roles[]: &#123;slug, name}, users[]: &#123;user_num, name}}

**Request**

```json
{
  "resource": "review",
  "action": "permissions_get",
  "params": {}
}
```

## `permissions_set`

Change who can review and publish in the Review Portal. Partial: only the cells sent change, every other cell and row is kept. In roles and users a cell of inherit (or null) clears it and a row of null clears the whole row; the default row takes real values only. Every section, role slug, user number (a person linked to a WordPress account, as the screen lists), area and value is checked against the settings screen's own lists, and an area the screen does not show on this site is refused (422 invalid_permissions; nothing is written). who_can_publish is any or author_approver (422 invalid_who_can_publish). Switching to author_approver when no user holds the administrator publish override is refused (409 no_publisher_left). Send at least one of the two (422 nothing_to_change). One set runs at a time; a concurrent one is refused (409 busy) rather than risk losing a cell, so retry it. Saved through the screen's own validator and recorded in the activity log. Requires confirm:true.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `permissions` | object | no | Partial matrix: \{default?: \{area: value\}, roles?: \{slug: \{area: value\|inherit\|null\}\|null\}, users?: \{user_num: \{area: value\|inherit\|null\}\|null\}\}. |
| `who_can_publish` | string | no | any (any selected reviewer) or author_approver (the post author or an administrator). |
| `confirm` | boolean | no |  |


**Returns**

data: &#123;who_can_publish, permissions: &#123;default, roles, users} as stored after the change, changes[]: &#123;row, area, from, to}} (null = unset)

**Request**

```json
{
  "resource": "review",
  "action": "permissions_set",
  "params": {
    "permissions": {},
    "who_can_publish": "string",
    "confirm": true
  },
  "confirm": true
}
```

## `queue_list`

One page of a person's Review Portal queue, as that person sees it. list is pending (default), watching, live, live_posts, live_pages, coming_up or notes. An API-key call must send as_user_id (the person whose queue to read; 422 as_user_id_required otherwise, 404 user_not_found when no such user); a signed-in SyteOps Admin defaults to themselves. per_page is 5, 10, 25 or 100. Page with the returned next_cursor. No review links are returned.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `as_user_id` | integer | no | Record id, digits only. |
| `list` | string | no | pending (default), watching, live, live_posts, live_pages, coming_up or notes. |
| `per_page` | integer | no | Page size: 5, 10, 25 or 100. |
| `cursor` | string | no | next_cursor from the previous page. |


**Returns**

data: &#123;as_user_id, list, rows[], has_more, next_cursor, truncated, page_count}; a post row is &#123;post_id, title, source, received, scheduled_ts, modified_ts, feedback_count, changes_requested, qa}, a notes row is &#123;post_id, title, author, excerpt, created, note_id}

**Request**

```json
{
  "resource": "review",
  "action": "queue_list",
  "params": {
    "as_user_id": 0,
    "list": "string",
    "per_page": 0,
    "cursor": "string"
  }
}
```

## `request_changes`

Send a post back for changes as one person, as the Review Portal's Request Changes does: records message as their note, cancels a pending schedule when they may publish, and emails the author and co-reviewers. The note is marked as added via API, and the portal's history says so. An API-key call must send as_user_id; a signed-in SyteOps Admin defaults to themselves. That person must be able to edit the post in the portal (403 forbidden); 409 schedule_due when it is about to publish and they cannot cancel it.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Record id, digits only. |
| `message` | string | yes | The note, plain text, up to the portal's note length. |
| `as_user_id` | integer | no | Record id, digits only. |


**Returns**

data: &#123;post_id, as_user_id, entry: &#123;id, parent, kind, created_at, via_api}, emailed, notify: &#123;outcome, partial}, unscheduled, status}

**Request**

```json
{
  "resource": "review",
  "action": "request_changes",
  "params": {
    "post_id": 0,
    "message": "string",
    "as_user_id": 0
  }
}
```

## `reviewers_add`

Add a reviewer to one post, as the portal's Send to a colleague does: the person is emailed that they were asked to help review, the post's review link gets a fresh expiry window, and the post's activity log records it. Adding a reviewer lets that person open and edit the post, and publish it when who_can_publish is any. Under who_can_publish=author_approver they can edit but not publish, unless they are the post's author or a site administrator or SyteOps Admin. user_id must be a SyteOps user linked to a WordPress account (422 user_not_selectable; 404 user_not_found when no such account). A post that was never sent for review is refused (409 not_review_managed). A watcher who is added as a reviewer stops being a watcher. Someone already listed is ok with changed:false and is not emailed again.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Record id, digits only. |
| `user_id` | integer | yes | Record id, digits only. |


**Returns**

data: &#123;post_id, user_id, emailed, notify: &#123;outcome: sent|queued|failed|off|none, partial}, reviewers[], watchers[]}; emailed and notify only when the person was added; a person is &#123;user_id, display_name, roles[]}

**Request**

```json
{
  "resource": "review",
  "action": "reviewers_add",
  "params": {
    "post_id": 0,
    "user_id": 0
  }
}
```

## `reviewers_get`

The people who may review one post and the people watching it. Ids, display names and roles only; no email addresses.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Record id, digits only. |


**Returns**

data: &#123;post_id, reviewers[], watchers[]}; a person is &#123;user_id, display_name, roles[]}

**Request**

```json
{
  "resource": "review",
  "action": "reviewers_get",
  "params": {
    "post_id": 0
  }
}
```

## `reviewers_remove`

Remove a reviewer from one post: they can no longer open, edit or publish it through the portal (unless they are a site administrator, or a watcher or a bundle reviewer of it, which keeps that narrower access), and their queued review emails for it are dropped when they no longer have any access. The post's author stays on the list (409 author_protected). The removal sticks: the post's source default reviewers and CCs do not put them back. Someone not listed is ok with changed:false. No email is sent; the activity log records it.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Record id, digits only. |
| `user_id` | integer | yes | Record id, digits only. |


**Returns**

data: &#123;post_id, user_id, reviewers[], watchers[]} (the lists after the call); a person is &#123;user_id, display_name, roles[]}

**Request**

```json
{
  "resource": "review",
  "action": "reviewers_remove",
  "params": {
    "post_id": 0,
    "user_id": 0
  }
}
```

## `watchers_add`

Add a watcher to one post: they may open it and comment, and receive its routine review emails, but cannot edit or publish it. user_id must be a SyteOps user linked to a WordPress account (422 user_not_selectable). A post that was never sent for review is refused (409 not_review_managed). A reviewer of the post is refused (409 already_reviewer). Someone already watching is ok with changed:false. No email is sent; the activity log records it.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Record id, digits only. |
| `user_id` | integer | yes | Record id, digits only. |


**Returns**

data: &#123;post_id, user_id, reviewers[], watchers[]} (the lists after the call); a person is &#123;user_id, display_name, roles[]}

**Request**

```json
{
  "resource": "review",
  "action": "watchers_add",
  "params": {
    "post_id": 0,
    "user_id": 0
  }
}
```

## `watchers_remove`

Remove a watcher from one post: they can no longer open or comment on it unless something else grants that, and their queued review emails for it are then dropped. The removal sticks: the post's source default CCs do not put them back. Someone not watching is ok with changed:false. No email is sent; the activity log records it.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Record id, digits only. |
| `user_id` | integer | yes | Record id, digits only. |


**Returns**

data: &#123;post_id, user_id, reviewers[], watchers[]} (the lists after the call); a person is &#123;user_id, display_name, roles[]}

**Request**

```json
{
  "resource": "review",
  "action": "watchers_remove",
  "params": {
    "post_id": 0,
    "user_id": 0
  }
}
```
