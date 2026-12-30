---
title: Newsletter
sidebar_label: Newsletter
description: Manage API operations for the newsletter resource.
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# `newsletter`

13 operation(s). All run through `POST /syteops/v1/manage/dispatch` (reads may use the documented GET form).

## `approve`

Approve a saved newsletter as it is stored now, so a draft of exactly this version may be created. Needs `confirm` JSON true and `hash` from newsletter.preview (with `id`): a change since (another edit, a sender or brand change) is 409 `changed` and nothing is stored. Stores &#123;hash, user, at} (user 0 for the API key) and an audit row; any later change to the title, subject, preview text, body, lists, picture, author, brand or sender cancels it. `result` is `approved` or `already_approved`. Calls no provider and sends nothing.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |
| `confirm` | boolean | no | Required: JSON true. |
| `hash` | string | yes | The hash from newsletter.preview with this id. |


**Returns**

data: &#123;result, message, approved}. 404 not_found, 409 confirmation_required|newsletters_off|changed|save_busy, 500 record_failed

**Request**

```json
{
  "resource": "newsletter",
  "action": "approve",
  "params": {
    "id": 0,
    "confirm": true,
    "hash": "string"
  }
}
```

## `brands`

List the provider's sender brands &#123;id, name} (up to 500; `ignored` counts rows that were unreadable). Calls Sendy POST /api/brands/get-brands.php with the stored key; at most 30 provider reads a minute. Each reply has `result` (`ok`, or after a request `invalid_key`, `invalid_brand`, `refused` or `unknown`: Sendy gave no readable answer or timed out, check Sendy; never retried), `message` and `called` &#123;provider, endpoint, sent}: the endpoint asked and whether a request left.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;result, message, blockers[], called: &#123;provider, endpoint, sent}, brands: [&#123;id, name}], ignored}. 409 newsletters_off|not_ready|address_refused|provider_missing (nothing called), 429 rate_limited

**Request**

```json
{
  "resource": "newsletter",
  "action": "brands",
  "params": {}
}
```

## `create_draft`

Create a saved newsletter as a DRAFT in the provider, never sent or scheduled. Needs `confirm` JSON true, and the newsletter approved as it is now (newsletter.approve or the Review Portal; else 409 not_approved, checked at the push). When a draft of an earlier version already exists it is 409 `draft_exists` unless `second_draft` is JSON true. Send `hash` from preview to refuse it when the newsletter or sender changed since. The record `sending` is written before the call; content already pushed (or of unknown outcome) is 409 duplicate. `result` is `created`, `unknown` (no clear answer: check Sendy, never retried), `unexpected_send`, or the provider's refusal (`invalid_key`, `refused` and so on). Calls Sendy once, to create the draft.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |
| `confirm` | boolean | no | Required: JSON true. |
| `hash` | string | no | The hash from newsletter.preview. |
| `second_draft` | boolean | no | JSON true to create a draft when one of an earlier version already exists (else 409 draft_exists). |


**Returns**

data: &#123;result, message, blockers[], called: &#123;provider, endpoint, sent}}. 404 not_found, 409 confirmation_required|newsletters_off|not_ready|address_refused|duplicate|busy|changed|not_approved|draft_exists, 422 no_subject|empty_body|no_lists|list_not_allowed|missing_address|missing_unsubscribe|too_large, 429 rate_limited, 500 record_failed

**Request**

```json
{
  "resource": "newsletter",
  "action": "create_draft",
  "params": {
    "id": 0,
    "confirm": true,
    "hash": "string",
    "second_draft": true
  }
}
```

## `design_get`

Get this site's newsletter email design: `html` as stored (after cleaning; "" when the built-in template is in use), `built_in`, `bytes`, `sha256`, `updated`, `updated_by`, `greeting`, `webversion`, `gmail_clip` (over 102 KB, where Gmail cuts the email) and `note`. The design is this site's copy and may not match a template saved in Sendy. Works while the switch is off. Calls no provider.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;built_in, html, bytes, sha256, updated, updated_by, greeting, webversion, gmail_clip, note}. 409 module_unavailable

**Request**

```json
{
  "resource": "newsletter",
  "action": "design_get",
  "params": {}
}
```

## `design_set`

Save this site's newsletter email design, used by the preview, the test email and every new draft. `html` is the email HTML (up to 250 KB, else 422 too_long) with exactly one &#123;&#123;content}} where the newsletter goes, a link to [unsubscribe] and the postal address (&#123;&#123;address}}, or the company postal code). Optional slots: &#123;&#123;title}}, &#123;&#123;preview_text}}, &#123;&#123;featured_image}}, &#123;&#123;author}}, &#123;&#123;date}}; without its own slot, the picture, title and byline go at the top of &#123;&#123;content}}. The HTML is parsed and written again: scripts, forms, frames, objects, event handlers, javascript: and data: addresses, meta refresh, base, link, comments and CSS expression() and @import are removed; tables, inline styles, &lt;style> and media queries stay; [unsubscribe], [webversion] and [FirstName,fallback=there] stay. `html` "" restores the built-in template. Needs `confirm` JSON true. Any change cancels the approval of every newsletter it changes. For a large design use `wp syteops newsletters design set --file=&lt;path>`. Works while the switch is off. Calls no provider.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `html` | string | yes | The email HTML; "" restores the built-in template. |
| `confirm` | boolean | no | Required: JSON true. |


**Returns**

data: &#123;result (saved or cleared), message, received: &#123;bytes, sha256} (the html as sent), stored: &#123;bytes, sha256} (as kept, null when cleared), removed: [&#123;what, count}], cleaned (stored differs from received), changed, built_in}. 409 confirmation_required, 422 too_long|content_slot_missing|content_slot_repeated|unknown_slot|slot_misplaced|missing_unsubscribe|missing_address|unreadable (each message names what is missing), 500 parser_missing|save_failed|module_unavailable

**Request**

```json
{
  "resource": "newsletter",
  "action": "design_set",
  "params": {
    "html": "string",
    "confirm": true
  }
}
```

## `get`

Get one saved newsletter: subject, preview_text, body (as typed), list_ids, rev, updated, state and `log`, the record of each draft push &#123;id, at, by (user id, 0 for the API key), via, result, lists}. Calls no provider.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |


**Returns**

data: &#123;id, subject, preview_text, body, list_ids[], rev, updated, state (draft, sending, created, check; by the content hash), draft_exists, log[]}. 404 not_found, 409 newsletters_off

**Request**

```json
{
  "resource": "newsletter",
  "action": "get",
  "params": {
    "id": 0
  }
}
```

## `list`

List the newest saved newsletters (up to 50) without their bodies: &#123;id, subject, updated, state}. `state` is `draft` (not pushed), `sending`, `created` (the provider holds a draft of this revision), `edited` (changed since that draft) or `check` (outcome unknown: check the provider). Calls no provider.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;items[]}. 409 newsletters_off|module_unavailable

**Request**

```json
{
  "resource": "newsletter",
  "action": "list",
  "params": {}
}
```

## `lists`

List one brand's lists &#123;id, name, allowed} (the saved brand unless `brand_id` is given; `include_hidden` true also returns lists Sendy hides). `allowed_missing` names allowed list IDs the brand no longer has. Calls Sendy POST /api/lists/get-lists.php with the stored key; at most 30 provider reads a minute. Each reply has `result` (`ok`, or after a request `invalid_key`, `invalid_brand`, `refused` or `unknown`: Sendy gave no readable answer or timed out, check Sendy; never retried), `message` and `called` &#123;provider, endpoint, sent}: the endpoint asked and whether a request left.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `brand_id` | string | no | A brand id from newsletter.brands; omitted means the saved brand_id. |
| `include_hidden` | boolean | no | true also returns hidden lists. |


**Returns**

data: &#123;result, message, blockers[], called: &#123;provider, endpoint, sent}, brand_id, lists: [&#123;id, name, allowed}], ignored, allowed_missing[]}. 409 newsletters_off|not_ready|address_refused|provider_missing (nothing called), 422 invalid_brand, 429 rate_limited

**Request**

```json
{
  "resource": "newsletter",
  "action": "lists",
  "params": {
    "brand_id": "string",
    "include_hidden": true
  }
}
```

## `preview`

Render a newsletter through the template: send either `id` (a saved one) or `subject`, `preview_text` and `body`. Shortcodes, square-bracket tags, scripts and event handlers are removed; the unsubscribe tag and the company postal address are added. `missing` names what would block a draft (`missing_unsubscribe`, `missing_address`, `too_large` over 95 KB of HTML). With `id`, `hash` names exactly what was rendered; pass it to create_draft. Calls no provider.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | no | Record id, digits only. |
| `subject` | string | no |  |
| `preview_text` | string | no |  |
| `body` | string | no |  |


**Returns**

data: &#123;subject, preview_text, html, text, missing[], hash?}. 404 not_found, 409 newsletters_off, 422 invalid_params|too_long

**Request**

```json
{
  "resource": "newsletter",
  "action": "preview",
  "params": {
    "id": 0,
    "subject": "string",
    "preview_text": "string",
    "body": "string"
  }
}
```

## `save`

Create a newsletter (no `id`) or change one. Only the fields you send change. `subject` (required on create) and `preview_text` are one line, up to 255 bytes; `body` is up to 200,000 bytes of text with simple HTML (a blank line starts a paragraph); `list_ids` must all be in allowed_lists. Send `rev` from get to refuse the write when it changed since. Calls no provider and creates no draft.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | no | Record id, digits only. |
| `rev` | integer | no |  |
| `subject` | string | no |  |
| `preview_text` | string | no |  |
| `body` | string | no |  |
| `list_ids` | array | no | List ids from allowed_lists; [] clears. |


**Returns**

data: as get. 404 not_found, 409 conflict|newsletters_off, 422 invalid_newsletter|invalid_params|too_long|no_subject|list_not_allowed, 500 save_failed

**Request**

```json
{
  "resource": "newsletter",
  "action": "save",
  "params": {
    "id": 0,
    "rev": 0,
    "subject": "string",
    "preview_text": "string",
    "body": "string",
    "list_ids": []
  }
}
```

## `settings_get`

Get the Newsletters settings (drafts only: nothing in SyteOps sends or schedules a newsletter). Calls no provider. `enabled` (the switch, written with switches.set `newsletters`, confirm to turn on; default off), `drafts_only` (always true), `provider` &#123;id (`sendy`), label, ready, blockers: the provider's own setup codes, read locally: `integration_off`, `key_missing`, `key_unreadable`, `url_missing`, `url_invalid`}, `brand_id`, `from_name`, `from_email`, `reply_to`, `allowed_lists` (the only lists a draft may name), `blockers` (everything that stops a draft, in order: `switch_off`, `provider_missing`, the provider codes, `brand_missing`, `from_name_missing`, `from_email_missing`, `reply_to_missing`, `lists_missing`) and `called` (null). `available` is true when the switch is on AND at least one mailing service has its integration on (every other operation needs that); `providers` names the services that are on and `provider_setting` is the stored choice ("" when none).

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;enabled, available, providers[], provider_setting, drafts_only, provider: &#123;id, label, ready, blockers[]}, brand_id, from_name, from_email, reply_to, allowed_lists[], greeting, webversion, design (site or built_in), blockers[], called}. 409 module_unavailable

**Request**

```json
{
  "resource": "newsletter",
  "action": "settings_get",
  "params": {}
}
```

## `settings_set`

Change the Newsletters settings (partial map) in `values`: `brand_id` (the provider brand drafts are filed under), `from_name` (up to 100 characters, no &lt; > or "), `from_email` and `reply_to` (one valid email address each), `allowed_lists` (a list of up to 50 list IDs; [] clears; only these lists can receive a draft), `provider` (the mailing service id; used only when two or more services are on, else the one that is on), `greeting` (JSON true adds "Hi [FirstName,fallback=there]," before the body; needs a Sendy custom field FirstName) and `webversion` (JSON true adds a "View in your browser" [webversion] link at the top); both default off and change the content hash, so they cancel an approval. IDs use letters, digits, `.`, `_` and `-` only. "" clears a text value. Refused rather than repaired; one unknown key or bad value refuses the whole write. Works while the switch is off, so a site can be set up first. The switch is switches.set `newsletters` (422 here). Any key naming a send or a schedule is 422 drafts_only.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `values` | object | yes |  |


**Returns**

data: as settings_get. 422 invalid_params|drafts_only, 500 save_failed

**Request**

```json
{
  "resource": "newsletter",
  "action": "settings_set",
  "params": {
    "values": {}
  }
}
```

## `test`

Email a saved newsletter as a test to 1 to 10 of the site's own people: the people the Review Portal's "Send to a Colleague" list offers (SyteOps users linked to a WordPress account, as review.reviewers_add accepts). `user_ids` carries WordPress user ids only, never an address; the server reads each account's own address, and one unknown id refuses the whole call. One email each, never a shared To line. Needs `confirm` JSON true. At most 30 recipients per sender in ten minutes. Writes an audit row with the user ids; approves and pushes nothing. `result` is `test_people_sent`, `test_people_partial` or `test_people_failed`; `people` gives each &#123;user_id, name, result: sent, failed or no_email}. Calls no provider.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |
| `user_ids` | array | yes | 1 to 10 WordPress user ids of the site's own people. |
| `confirm` | boolean | no | Required: JSON true. |


**Returns**

data: &#123;result, message, people: [&#123;user_id, name, result}]}. 404 not_found, 409 confirmation_required|newsletters_off, 422 no_people|too_many_people|invalid_person, 429 test_limited

**Request**

```json
{
  "resource": "newsletter",
  "action": "test",
  "params": {
    "id": 0,
    "user_ids": [],
    "confirm": true
  }
}
```
