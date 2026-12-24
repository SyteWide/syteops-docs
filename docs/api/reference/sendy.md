---
title: Sendy
sidebar_label: Sendy
description: Manage API operations for the sendy resource.
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# `sendy`

4 operation(s). All run through `POST /syteops/v1/manage/dispatch` (reads may use the documented GET form).

## `settings_get`

Get the Sendy newsletter sign-up settings and health: `integration_enabled`, `enabled` (the sign-up switch, written with switches.set `sendy_signup`), `ip_per_hour` (sign-ups per visitor address per clock hour, default 5), `hourly_cap` (sign-ups the site sends to Sendy per clock hour, default 30), `per_address_hours` (24: one sign-up per email address per day), `installation_url` (the Sendy address the API key is sent to, "" when missing or refused) and `installation_url_state` (`ok`, `missing` or `invalid`), `api_key` (`none`, `stored` or `unreadable`; never the value), `list_id_saved`, `blockers` (why the sign-up refuses: `integration_off`, `switch_off`, `key_missing`, `key_unreadable`, `list_missing`, `url_missing`, `url_invalid`, and `rest_block_all` while the REST restriction blocks all anonymous calls), `email_check` (the optional Reoon email check: `enabled`, its own switch, written with switches.set `sendy_signup_email_check`; `reject_disposable`; `daily_cap`, Reoon checks per UTC day, default 40; `used_today`; `blockers`, only while its switch is on: `email_check_integration_off`, `email_check_key_missing`, which skip the check and never refuse a sign-up), `verified_field` (`enabled`, written with switches.set `sendy_signup_verified_field`; `name` and `by_name`, the Sendy custom fields sent as `yes` and `Reoon` for an address the check finds valid, `Verified` and `VerifiedBy` unless filtered; `blockers`, why nothing is marked while its switch is on: `email_check_off`, or the email check's own `blockers`), `signup_counts` (the sign-up counts for reports: `enabled`, written with switches.set `sendy_signup_counts`; `blockers`, as signup_counts `reason`), `fields` (the optional sign-up fields: `name_format`, the Sendy Name format in force; `extra_offers` and `offers`, every accepted offer word; `field_map`, the rows in force `&#123;key, field, type, max_length (text rows only), values}`, which settings_set takes back unchanged; `field_map_ignored`, stored rows dropped because they fail the rule now), `routes` (the ticket and sign-up route paths), `state` (counts by result code, including the email check codes `ec_*`, `last_error` and `last_error_at`, `last_ok_at`, the daily health signal `signal_code` and `signal_at`, the last connection `test`, and the email check's last fail-open code `ec_last_error` and `ec_last_error_at`; codes and Unix times only, never an address or a reply) and `signal` (the open health signal, "" when none).

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;integration_enabled, enabled, ip_per_hour, hourly_cap, per_address_hours, installation_url, installation_url_state, api_key, list_id_saved, blockers[], email_check: &#123;enabled, reject_disposable, daily_cap, used_today, blockers[]}, verified_field: &#123;enabled, name, by_name, blockers[]}, signup_counts: &#123;enabled, blockers[]}, fields: &#123;name_format, extra_offers[], offers[], field_map[], field_map_ignored}, routes: &#123;ticket, signup}, state: &#123;counts, last_error, last_error_at, last_ok_at, signal_code, signal_at, test: &#123;result, at}, ec_last_error, ec_last_error_at}, signal: &#123;code, at}}. 409 module_unavailable

**Request**

```json
{
  "resource": "sendy",
  "action": "settings_get",
  "params": {}
}
```

## `settings_set`

Change the Sendy sign-up limits and fields (partial map): `ip_per_hour` (whole number 1 to 50), `hourly_cap` (whole number 1 to 500) and `email_check_daily_cap` (Reoon checks per UTC day, whole number 1 to 5000), refused rather than clamped, `email_check_reject_disposable` (true or false: also refuse disposable addresses), and the sign-up fields: `name_format` (how Sendy Name is built from &#123;first_name} and &#123;last_name}, letters, digits, spaces and , . ' - only, up to 60 characters, the two never touching or joined only by dots; "" for the default "&#123;first_name} &#123;last_name}"), `extra_offers` (a list of up to 10 lowercase words also accepted as `offer`; [] clears) and `field_map` (a list of up to 20 rows that forward a posted key to a Sendy custom field: `&#123;key, field, type: "text", max_length: 1-255}` or `&#123;key, field, type: "enum", values: [...]}`; key ^[a-z][a-z0-9_]&#123;0,31}$, field ^[A-Za-z][A-Za-z0-9]&#123;0,31}$, neither may be a Sendy parameter, a field the plugin sends or a request key the route reads, case ignored; [] clears; a map that adds or changes a row needs confirm: true, a real boolean, 409 confirmation_required otherwise, since it widens what visitor data goes to Sendy, while removing rows, [] or resending the rows in force needs none); one unknown key or bad value refuses the whole write. The on/off switches are switches.set `sendy_signup`, `sendy_signup_email_check`, `sendy_signup_verified_field` and `sendy_signup_counts` (confirm to turn on). Neither the Sendy API key nor the Reoon API key is settable here (422 secret_not_settable, answered before any other check, also while the integration is off). Nor is the installation address (`installation_url` or `admin_sendy_installation_url`, 422 host_not_settable): it decides where the stored API key is sent, so it is set only on the Systems/API tab (settings_get reads it). 409 integration_off while the Sendy integration is off.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `values` | object | yes |  |
| `confirm` | boolean | no | true (a JSON boolean) when field_map adds or changes a row: more visitor data would be sent to Sendy. Removing rows, [] or resending the rows in force needs none; the other keys never need it. |


**Returns**

data: as settings_get. 409 integration_off|confirmation_required, 422 invalid_params|secret_not_settable|host_not_settable, 500 save_failed

**Request**

```json
{
  "resource": "sendy",
  "action": "settings_set",
  "params": {
    "values": {},
    "confirm": true
  }
}
```

## `signup_counts`

Read-only. Email sign-up counts for reports, read from the report-counts.php page on the Sendy installation with the Sendy API key already stored (sent only in the request body; never returned or accepted here). Counts only: no address, person or key. `from` and `to` are days YYYY-MM-DD in the site time zone (`timezone`), both included; leave both out for the last 7 full days (to = yesterday, from = six days before to); `to` alone gives the 7 days ending then, `from` alone runs to yesterday; at most 400 days, `to` no later than today. `status`: `ok`, `off` (`reason` `switch_off` or `integration_off`: switches.set `sendy_signup_counts`, confirm to turn on, default off; no request is made), `not_configured` (`url_missing`, `url_invalid`, `key_missing`, `key_unreadable`) or `failed` (`rate_limited`, `unreachable`, `key_refused`, `redirected`, `http_error`, `too_large`, `bad_json`, `bad_schema`, `range_mismatch`, `bad_value`); `reason` is "" when ok. `total` and `pending` are as of the page's run (`generated_at`, Unix seconds); `period` &#123;new, unsubscribed, bounced, complained} counts the days asked. When the status is not ok, `total`, `pending`, `generated_at` and `period` are null, never 0. `previous: true` adds `previous` &#123;status, reason, from, to, generated_at, period} for the same number of days just before `from` (not read when the first read did not answer). A good answer is cached about 10 minutes; at most 20 requests a minute leave the site.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `from` | string | no | First day, YYYY-MM-DD in the site time zone, included. |
| `to` | string | no | Last day, YYYY-MM-DD in the site time zone, included; no later than today. |
| `previous` | boolean | no | true also returns the period of the same length just before. |


**Returns**

data: &#123;status, reason, timezone, from, to, total|null, pending|null, generated_at|null, period: &#123;new, unsubscribed, bounced, complained}|null, previous?: &#123;status, reason, from, to, generated_at|null, period|null}}. 422 invalid_from|invalid_to|range_inverted|range_too_long|range_in_future, 409 module_unavailable

**Request**

```json
{
  "resource": "sendy",
  "action": "signup_counts",
  "params": {
    "from": "string",
    "to": "string",
    "previous": true
  }
}
```

## `test_connection`

Check the stored Sendy address, API key and list ID by asking Sendy for the list's active subscriber count (nobody is subscribed; the count is not returned). Runs while the sign-up switch is off. At most one call a minute. `result`: `ok`, `invalid_key`, `invalid_list`, `unreachable` or `unknown`, also recorded as settings_get `state.test`.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;result, state: &#123;result, at}}. 409 not_ready (names the blockers), 429 rate_limited

**Request**

```json
{
  "resource": "sendy",
  "action": "test_connection",
  "params": {}
}
```
