---
title: Squirrly
sidebar_label: Squirrly
description: Manage API operations for the squirrly resource.
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# `squirrly`

3 operation(s). All run through `POST /syteops/v1/manage/dispatch` (reads may use the documented GET form).

## `indexnow_send`

Queue one live post for IndexNow. It is not sent inside this request: it goes out through the normal queue about a minute later, and Squirrly's 24-hour rule still applies (an accepted send in the last 24 hours, or a timeout, 429 or 5xx Squirrly is retrying in the last 65 minutes, is 409 recently_sent; a 401, 403, 404 or 422 can be sent again at once). A missing, trashed or non-viewable post is 404 post_not_found and a signed-in caller who cannot edit it is 403 forbidden.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Record id, digits only. |


**Returns**

data: &#123;queued, post_id, url, not_before, paused}

**Request**

```json
{
  "resource": "squirrly",
  "action": "indexnow_send",
  "params": {
    "post_id": 0
  }
}
```

## `indexnow_set`

Turn the SyteOps IndexNow switch on or off. Turning it on sends page addresses to search engines and needs confirm:true (409 confirmation_required, nothing written); turning it off, or sending the current value, needs none. 409 integration_inactive when Squirrly SEO is not the active SEO tool. Terminal: `wp syteops squirrly indexnow status|on|off`.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes |  |
| `confirm` | boolean | no | Required true to turn the switch on. |


**Returns**

data: &#123;enabled}. changed is false when the switch already had that value.

**Request**

```json
{
  "resource": "squirrly",
  "action": "indexnow_set",
  "params": {
    "enabled": true,
    "confirm": true
  }
}
```

## `indexnow_status`

Read the Squirrly IndexNow state: whether SyteOps may send, why not (reason staging when WordPress says this copy is staging, development or local), the queue and how many posts it could not hold (dropped), the last result, the last failed send, the key file check and, with post_id, that post's eligibility. The switch, auto-indexing, post types and key_stored are reported while the switch is off too (state words only, never the key). With check_key_file:true, Squirrly's own check of the key file runs now (a request this site makes to itself); without it the last check is reported. With post_id, a missing, trashed or non-viewable post is 404 post_not_found and a signed-in caller who cannot edit it is 403 forbidden. Terminal: `wp syteops squirrly indexnow status [--check-key-file]`.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | no | Record id, digits only. |
| `check_key_file` | boolean | no | true runs Squirrly's key file check now. Only JSON true runs it. |


**Returns**

data: &#123;state, reason, enabled, squirrly_version, auto_indexing, post_types[], key_stored, paused, queue: &#123;count, next_run, dropped}, last: &#123;time, post_id, kind, result, http}, last_failure: &#123;time, post_id, kind, result, http} (empty when none), key_file: &#123;verdict (ok, wrong_content, http_error, unreachable, not_checked or cannot_check), http, time}, post?: &#123;post_id, eligible, reason, last}}

**Request**

```json
{
  "resource": "squirrly",
  "action": "indexnow_status",
  "params": {
    "post_id": 0,
    "check_key_file": true
  }
}
```
