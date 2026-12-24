---
title: Email
sidebar_label: Email
description: Manage API operations for the email resource.
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# `email`

3 operation(s). All run through `POST /syteops/v1/manage/dispatch` (reads may use the documented GET form).

## `brand_preview`

Preview the current email look: one email per kind as HTML, filled with made-up sample data only. Sends nothing and writes nothing. `kinds` limits it to those kinds (call, review, welcome, document, compatibility, summary, reminder, weekly, lead_summary, new_lead, lead_alert, test_email); `sample` says whether the email's own builder drew it or a short generic text did.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `kinds` | array | no |  |


**Returns**

data: &#123;emails: [&#123;kind, shell, subject, sample, html}], unavailable: [&#123;kind, reason}]}. 422 invalid_params

**Request**

```json
{
  "resource": "email",
  "action": "brand_preview",
  "params": {
    "kinds": []
  }
}
```

## `look_get`

Get the saved "Email look" settings (the master switch `enabled` and the `layout` always, the rest only when set), `warnings`, the contrast and picture sentences the settings card shows, and `site_reply_to`, the site-wide Reply-To (empty when none).

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;look: &#123;enabled, layout, logo_url?, logo_width?, primary?, primary_text?, ..., accent?, footer_bar?, plugin_footer?}, warnings, site_reply_to}

**Request**

```json
{
  "resource": "email",
  "action": "look_get",
  "params": {}
}
```

## `look_set`

Change "Email look" settings (partial map; "" or null clears one). `enabled` false switches the whole look off and keeps the saved values: emails then look as with nothing set (site code that filters the email look still runs). `layout` is `classic` (the default) or `card` (a type badge, a caller headline, large buttons, boxed details and one footer on a white page, on call and alert emails); `accent` is the card's line under the logo and `footer_bar` its footer color, both #rrggbb. `keep_colors` true keeps your colors exactly as entered, with no readability swap (default false). `logo_dark_plate` true puts a white plate behind the logo in dark mode. `plugin_footer` false hides the plugin footer. `form_credit`, `form_credit_dark_css` and `form_mobile_fixes` (true/false, off by default) change only a Fluent Forms email: the whole credit cell (including any footer text a site put there) becomes the footer text and wordmark on a white plate, that plate stays white in dark mode, and phone numbers stop growing on iPhone; they touch no other email. `form_credit_text` (plain text, `&#123;year}` allowed, blank off) is used in place of `footer_text` in those form emails only, and `form_credit_color` (#rrggbb, blank uses `muted`) colors that credit text only. `form_credit` also sets that cell's side padding to 12px, so the line has more room on a phone. One unknown key or unusable value (a `layout` other than those two too) refuses the whole write; image and link addresses must be https, and an image must be a .jpg, .png, .gif or .webp. They change every branded email the site sends: lead, callback, lead alert, call, review, welcome, document and compatibility emails. `site_reply_to` sets the site-wide Reply-To, used by every email that has no Reply-To of its own ("" clears it); send it with or without `values`.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `site_reply_to` | string | no | One email address, or "" for none. |
| `values` | object | no | Required unless site_reply_to is sent. Any of: enabled, layout, logo_url, logo_width, logo_dark_plate, primary, primary_text, primary_hover, link, keep_colors, ink, muted, rule, surface, font_stack, footer_text, accent, footer_bar, footer_wordmark_url, footer_wordmark_alt, footer_wordmark_height, footer_wordmark_width, footer_wordmark_href, plugin_footer, form_credit, form_credit_text, form_credit_color, form_credit_dark_css, form_mobile_fixes. |


**Returns**

data: &#123;look: &#123;...the saved settings...} when values were sent, site_reply_to when it was sent}. 422 invalid_params, 500 write_failed

**Request**

```json
{
  "resource": "email",
  "action": "look_set",
  "params": {
    "site_reply_to": "string",
    "values": {}
  }
}
```
