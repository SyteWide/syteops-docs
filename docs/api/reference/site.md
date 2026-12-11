---
title: Site
sidebar_label: Site
description: Manage API operations for the site resource.
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# `site`

6 operation(s). All run through `POST /syteops/v1/manage/dispatch` (reads may use the documented GET form).

## `author_archives_get`

Read which author archives (/author/&lt;name>/) the user enumeration defense lets through for visitors who are not logged in, and whether the defense is on. With the defense on, every other author page, ?author=N and the REST users routes stay hidden.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;nicenames: string[], authors: [&#123;nicename, user_id, active, nicename_matches_login}], warnings: string[], hardening_enabled, note}

**Request**

```json
{
  "resource": "site",
  "action": "author_archives_get",
  "params": {}
}
```

## `author_archives_set`

REPLACE the list of author archives the user enumeration defense lets through. Each entry is the exact author name of an existing user (the /author/&lt;name>/ part of the URL, lowercase). An empty array clears the list. ?author=N is never allowed. Nothing changes when any entry is invalid or unknown. Loosens a security control, so it needs confirm:true; the response warns when an author name is the same as the login name (the page address would reveal the login).

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `nicenames` | array | yes | Author names to allow, for example ["todd-lake"]; at most 50. Replaces the whole list. |
| `confirm` | boolean | no |  |


**Returns**

data: &#123;nicenames: string[], authors: [&#123;nicename, user_id, active, nicename_matches_login}], warnings: string[], hardening_enabled, note, cache_purge?}

**Request**

```json
{
  "resource": "site",
  "action": "author_archives_set",
  "params": {
    "nicenames": [],
    "confirm": true
  },
  "confirm": true
}
```

## `fm_input_scrub_get`

Read the FlowMattic webhook input scrub: on or off, armed, and changed-value count. The site's own forwards to its webhooks change too. Returns no input text.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;setting, flowmattic_active, flowmattic_version, hook_armed, scrubbed_count, counted_since (UTC time or null), last_scrubbed_at (UTC time or null), scrub_errors (scrubs that failed open, a number), template_scrub (the site template's own copy is present), own_content_forwarded (none, social, pipelines or both: SyteOps' own social or content-source forward is set to a webhook on this same site, so its braces and backslashes are changed), note}

**Request**

```json
{
  "resource": "site",
  "action": "fm_input_scrub_get",
  "params": {}
}
```

## `fm_input_scrub_set`

Switch the FlowMattic webhook input scrub on or off, or reset its count. Turning it off needs confirm:true. Takes effect on the next request.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | no | JSON true to switch the scrub on, false to switch it off (needs confirm). |
| `reset_count` | boolean | no | JSON true to start the changed-values count over. |
| `confirm` | boolean | no | JSON true; required to switch the scrub off. |


**Returns**

data: the fm_input_scrub_get answer after the change; changed is false when nothing was stored or reset. 409 confirmation_required, 422 invalid_params, 500 write_failed

**Request**

```json
{
  "resource": "site",
  "action": "fm_input_scrub_set",
  "params": {
    "enabled": true,
    "reset_count": true,
    "confirm": true
  }
}
```

## `timezone_get`

Read the site time zone (WordPress Settings, General). It decides when a callback follow-up is due today and the times the portal shows. city is true for a region zone such as America/Detroit; note recommends one otherwise.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;timezone_string, timezone, gmt_offset, city, note}

**Request**

```json
{
  "resource": "site",
  "action": "timezone_get",
  "params": {}
}
```

## `timezone_set`

Set the site time zone the way the General settings screen stores a city zone (timezone_string set, gmt_offset emptied). One identifier from PHP's timezone_identifiers_list(): a city zone such as America/Detroit is recommended (daylight saving follows it); UTC is accepted; a raw offset (UTC+5), a backward-compatible alias (US/Eastern) or anything else is 422 invalid_timezone and nothing changes. The offset is emptied only after the zone is read back (a save that did not stick is 500 write_failed and leaves both as they were). A changed zone re-arms the events pinned to a site-time hour (the 02:00 FlowMattic orphan sweep).

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `timezone_string` | string | yes | A time zone identifier, for example America/Detroit. |


**Returns**

data: &#123;timezone_string, timezone, gmt_offset, city, note}

**Request**

```json
{
  "resource": "site",
  "action": "timezone_set",
  "params": {
    "timezone_string": "string"
  }
}
```
