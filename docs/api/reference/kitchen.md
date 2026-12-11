---
title: Kitchen
sidebar_label: Kitchen
description: Manage API operations for the kitchen resource.
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# `kitchen`

2 operation(s). All run through `POST /syteops/v1/manage/dispatch` (reads may use the documented GET form).

## `settings_get`

Get the Kitchen sync settings and state: the sending switch `sync_enabled`, the receiving switch `inbound_enabled`, the card switches `send_callbacks` and `send_leads` (on by default), `card_assign` (on by default: the running card is assigned to the acting person's Kitchen member id, set per person with the users field `kitchen_member_id`, and due on the site-local date), the card style `card_mode` (`running`, one card listing everything open, the default; or `per_item`), workspace, the custom API host of a white-labeled Kitchen portal (`api_host`, "" for the workspace's kitchen.co address) and where the API token is sent (`api_url`), the person label changes are recorded as, the board/list/milestone/label ids, whether the API token and the webhook secret are saved (`none`, `stored` or `unreadable`; never the values), why sending or receiving is not running (`sending_blockers`, `inbound_blockers`, and the same as a checklist, `checklist`: rows of `key`, `scope`, `ok`, `text`, `fix`, `where`, `target`, `blockers` and `waits_on`), the webhook address to paste into Kitchen (`inbound_url`) the last signed delivery and the last refused one (`inbound_last`: `last_verified_at`, `last_type`, `last_form`, `last_outcome`, and `last_rejected_at` with `last_rejected_reason`, a code such as `bad_signature`, `no_signature`, `no_secret` or `bad_body`; times are Unix seconds, 0 for none), and the outbox in numbers (`queue`, counts and times only, never a subject, card id or name: `pending` rows waiting, `retrying` of them that failed at least once, `failed` rows that stopped (eight attempts spent, or a card create Kitchen did not confirm) and wait for their record to change; a row dropped when sending was switched off is not counted, `oldest_pending_age` seconds the oldest row has been due, `last_success` when Kitchen last answered a send, written at most once a minute and 0 before the first, and `hold`: `active`, `until` and `failures` for a Kitchen-wide pause). The same JSON prints from `wp syteops kitchen get`.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;integration_enabled, sync_enabled, inbound_enabled, send_callbacks, send_leads, card_assign, card_mode, running_card_gone_at, old_card_unreachable_at, workspace, api_host, api_url, actor_user_id, ids: &#123;kitchen_board_id, ...}, token, webhook_secret, sending_blockers[], inbound_blockers[], checklist[], status, inbound_url, inbound_last: &#123;last_verified_at, last_type, last_form, last_outcome, verified_count, last_rejected_at, last_rejected_reason}, queue: &#123;pending, retrying, failed, oldest_pending_age, last_success, hold: &#123;active, until, failures}}}

**Request**

```json
{
  "resource": "kitchen",
  "action": "settings_get",
  "params": {}
}
```

## `settings_set`

Change Kitchen sync settings (partial map): `sync_enabled` and `inbound_enabled` (true or false; both off by default), `card_assign` (true or false; on by default: off stops sending the running card's assignee and due date and clears nothing in Kitchen; the assignee is the acting person's `kitchen_member_id`, a `u_...` id typed from Kitchen, and with none saved only the due date is sent), `send_callbacks` and `send_leads` (true or false; both on by default: off stops new and changed cards of that kind, or that section of the running card, and leaves existing cards alone, and a Done or Not a lead label on an existing callback card is still acted on), `card_mode` (`running` or `per_item`; the sync owns the running card's description and rewrites it, a person adds notes as comments), `workspace`, `actor_user_id` (a person who can manage the site; "" clears) and any id key such as `kitchen_board_id` or `kitchen_label_done` ("" clears). One unknown key or invalid value refuses the whole write. The API token and the webhook secret are not settable here (422 secret_not_settable): they are pasted only into the Kitchen card in wp-admin. Nor is the custom API host (`api_host`, 422 host_not_settable): it decides where the stored token is sent, so it is set only on the Kitchen card (settings_get reads it). With `inbound_enabled` true, a Done or Not a lead label added in Kitchen to a callback's card closes that callback; check the first real delivery (settings_get inbound_last) before turning it on. 409 integration_off while the Kitchen integration is off.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `values` | object | yes |  |


**Returns**

data: as settings_get. 409 integration_off, 422 invalid_params|invalid_id|invalid_workspace|invalid_actor|secret_not_settable|host_not_settable, 500 save_failed

**Request**

```json
{
  "resource": "kitchen",
  "action": "settings_set",
  "params": {
    "values": {}
  }
}
```
