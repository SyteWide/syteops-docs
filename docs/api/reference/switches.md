---
title: Switches
sidebar_label: Switches
description: Manage API operations for the switches resource.
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# `switches`

2 operation(s). All run through `POST /syteops/v1/manage/dispatch` (reads may use the documented GET form).

## `list`

Read feature on/off switches with the state each feature is in now (a Review Portal flag nobody saved reads on). Ids: review_notify_on_receive, review_notify_on_update, review_notify_on_publish, review_notify_on_held, review_notify_on_defer, review_notify_on_image_feedback, review_reminder, review_allow_scheduling, review_soft_lock, social_publish, documents, documents_notifications, visitor_check_email, site_code_header, site_code_body, site_code_posts_top, site_code_posts_bottom, callbacks_call_total, ringtonic_call_status_sync, ringtonic_call_status_inbound, qualification_crm_send, hot_warm_crm_send, form_call_button_style, lead_messages, repeat_caller, llms_author_names, rest_restriction, auth_hardening, debug_log_guard, rest_logging. confirm says which direction needs confirm:true on switches.set. off_over_connected_tools is false for rest_restriction, auth_hardening and debug_log_guard: a connected tool cannot turn those off. Never returns saved code. note names each unmet condition of a switch saved on that reads off ("needs Full contact details"), and a feature kept on by a filter or another setting while the saved flag is off.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `switch` | string | no | One switch id; omit for all. |


**Returns**

data: &#123;switches: [&#123;id, area, label, enabled (the EFFECTIVE state), stored (true, false or null when nothing is stored), default, confirm (on, off, both or none), off_over_connected_tools (false: turning it off is dashboard-only for a connected tool), effect, note}]}. 422 unknown_switch

**Request**

```json
{
  "resource": "switches",
  "action": "list",
  "params": {
    "switch": "string"
  }
}
```

## `set`

Switch one feature on or off. A request for the state already in force writes nothing (changed false), so a default is never stored. A switch that starts mail, outbound posts or front-end code, records requests, or loosens a security control needs confirm:true in the direction its confirm field names (409 confirmation_required, nothing written): site_code_* on, social_publish on, documents_notifications on, visitor_check_email on, review mail switches on, ringtonic_call_status_sync, ringtonic_call_status_inbound, qualification_crm_send, hot_warm_crm_send and lead_messages on, llms_author_names on (publishes author display names), rest_logging on, rest_restriction either way, auth_hardening and debug_log_guard off. A connected tool (an API key, the read-only key, an Application Password, the MCP or a call with no transport) cannot turn rest_restriction, auth_hardening or debug_log_guard OFF: 403 dashboard_only, whatever confirm says, nothing written and no record; turning them ON stays allowed, and a person in wp-admin or the WP-CLI is unchanged. Site Code only switches saved code on; it never reads or writes the code text. A real change leaves one lasting record (the switch id, the old and new state, who and how) whatever the debug setting; a no-op or refusal leaves none. rest_restriction on also clears Block All, and debug_log_guard rewrites the wp-content/.htaccess rules at once.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `switch` | string | yes | A switch id from switches.list. |
| `enabled` | boolean | yes | JSON true to switch on, false to switch off. |
| `confirm` | boolean | no | JSON true; required for the direction the switch lists in confirm. |


**Returns**

data: &#123;switch: &#123;id, area, label, enabled (the EFFECTIVE state), stored (true, false or null when nothing is stored), default, confirm (on, off, both or none), off_over_connected_tools (false: turning it off is dashboard-only for a connected tool), effect, note}}; changed is false when the state was already as asked. 403 dashboard_only, 409 confirmation_required or module_unavailable, 422 unknown_switch or invalid_enabled, 500 write_failed

**Request**

```json
{
  "resource": "switches",
  "action": "set",
  "params": {
    "switch": "review_reminder",
    "enabled": true,
    "confirm": true
  }
}
```
