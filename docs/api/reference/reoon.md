---
title: Reoon
sidebar_label: Reoon
description: Manage API operations for the reoon resource.
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# `reoon`

2 operation(s). All run through `POST /syteops/v1/manage/dispatch` (reads may use the documented GET form).

## `settings_get`

Get the Reoon Email Verifier integration's readiness: `integration_enabled`, `api_key_saved` (true or false; the key is never returned, and no operation accepts it: it is entered on the Systems/API tab only), `blockers` (`integration_off`, `key_missing`), `host` (the fixed vendor host), `mode` (`quick`) and `consumers` (each feature that can use Reoon with its own switch: today `sendy_signup`, switch `sendy_signup_email_check`, and whether it is on).

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;integration_enabled, api_key_saved, blockers[], host, mode, consumers: [&#123;id, switch, enabled}]}. 409 module_unavailable

**Request**

```json
{
  "resource": "reoon",
  "action": "settings_get",
  "params": {}
}
```

## `test_connection`

Check the stored Reoon key by reading the account balance (the balance endpoint only; no address is checked). Works while every consumer switch is off. At most one call a minute. `result`: `ok` (`api_status` is `active`), `inactive` (any other `api_status`), `vendor_error` (Reoon answered with an error, such as a bad key), `unreachable`, `http_status`, `too_large`, `bad_json`, `bad_reply` or `key_unreadable`; on `ok` also `api_status`, `remaining_daily_credits` and `remaining_instant_credits` (null when Reoon did not send a number).

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;result, api_status, remaining_daily_credits, remaining_instant_credits}. 409 not_ready (names the blockers), 429 rate_limited

**Request**

```json
{
  "resource": "reoon",
  "action": "test_connection",
  "params": {}
}
```
