---
title: Users
sidebar_label: Users
description: Manage API operations for the users resource.
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# `users`

6 operation(s). All run through `POST /syteops/v1/manage/dispatch` (reads may use the documented GET form).

## `create`

Create a SyteOps team-member record in the next free slot and fill its fields. A slot reused after a delete starts fully blank: no name, contact details, links, Model consent, or Model photos survive from the previous occupant. A non-empty email, ringtonic_email, email_personal or email_alternate needs confirm:true (409 confirmation_required, no slot taken).

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `first_name` | string | no |  |
| `last_name` | string | no |  |
| `full_name` | string | no |  |
| `nickname` | string | no |  |
| `company_name` | string | no |  |
| `phone_number` | string | no |  |
| `phone_map_pref` | string | no |  |
| `email` | email | no |  |
| `email_alternate` | email | no |  |
| `email_personal` | email | no |  |
| `link_profile_pic` | url | no |  |
| `link_profile_pic_attachment_id` | integer | no | Record id, digits only. |
| `model_photo_ids` | object | no | Curated Model photo attachment ids. Site-local; not portable to another site. |
| `model_photo_exclude_profile` | string | no | '1' excludes the profile picture from the curated Model photo set; '' includes it. |
| `model_consent_granted` | string | no | The Model consent flag and the only consent signal: '1' or ''. |
| `notify_reminders` | string | no | Whether this person receives publishing reminders and deferral escalations: '1' or ''. Absent means on. |
| `notify_replies` | string | no | Whether this person receives article feedback and reply notifications: '1' or ''. Absent means on. |
| `email_photos` | string | no | Whether article photos show on the cards in the review emails sent to this person: true or '1' (show), false or '0' (hide), or '' to follow the site setting. Anything else is 422 and nothing is written. Site-local. |
| `list_per` | string | no | Review list page size for this person: '5', '10', '25', '100', or '' to inherit the site default. |
| `preview_width` | string | no | The width in pixels the Review Portal page preview opens at for this person: a whole number from 320 to 2560 (clamped), or '' for the site default. Site-local. |
| `callbacks_access` | string | no | Callbacks access in the person's private page: '' (off), 'act' (view and act) or 'call'. Anything else is stored as off. Site-local. |
| `new_leads_access` | string | no | New leads access in the person's private page: '' (off), 'status' (set the status and deal amount of New leads) or 'contact' (the same, plus each lead's name and phone as far as the Leads contact-details setting stores them). Anything else is stored as off. Site-local. |
| `add_leads` | string | no | The right to add a lead by hand from the person's private page: '' (off, the default) or 'add'. It does not let them set statuses or see who a lead is. Anything else is stored as off. Site-local. |
| `ringtonic_email` | string | no | This person's RingTonic member login email, when it differs from their email: the phone RingTonic rings first when they place a call. '' rings their email. Anything that is not an email address is stored as ''. Site-local. |
| `kitchen_member_id` | string | no | This person's Kitchen member id (`u_` and letters or digits, never an email): the running Kitchen card is assigned to the person set under Record actions as. '' clears it. Anything else is 422 and nothing is written. Writes need the Kitchen integration on (409 integration_off); the stored value is kept while it is off. Site-local; shown on the Roles & Users screen only. |
| `confirm` | boolean | no | Required true when email, ringtonic_email, email_personal or email_alternate is not empty: they decide where this person's emails and calls go. |


**Returns**

data: &#123;user_num, ...fields}

**Request**

```json
{
  "resource": "users",
  "action": "create",
  "params": {
    "first_name": "string",
    "last_name": "string",
    "full_name": "string",
    "nickname": "string",
    "company_name": "string",
    "phone_number": "string",
    "phone_map_pref": "string",
    "email": "name@example.com",
    "email_alternate": "name@example.com",
    "email_personal": "name@example.com",
    "link_profile_pic": "https://example.com",
    "link_profile_pic_attachment_id": 0,
    "model_photo_ids": {},
    "model_photo_exclude_profile": "string",
    "model_consent_granted": "string",
    "notify_reminders": "string",
    "notify_replies": "string",
    "email_photos": "string",
    "list_per": "string",
    "preview_width": "string",
    "callbacks_access": "string",
    "new_leads_access": "string",
    "add_leads": "string",
    "ringtonic_email": "string",
    "kitchen_member_id": "string",
    "confirm": true
  }
}
```

## `delete`

Soft-delete a SyteOps team-member record and blank its editable fields (frees its slot for reuse).

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `user_num` | string | yes | Slot number, one to three digits, for example 007 or 7. |
| `confirm` | boolean | no |  |


**Returns**

data: &#123;user_num, deleted: true}

**Request**

```json
{
  "resource": "users",
  "action": "delete",
  "params": {
    "user_num": "string",
    "confirm": true
  },
  "confirm": true
}
```

## `get`

Get one SyteOps team-member record by slot number (e.g. "003").

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `user_num` | string | yes | Slot number, one to three digits, for example 007 or 7. |


**Returns**

data: &#123;user_num, ...fields}

**Request**

```json
{
  "resource": "users",
  "action": "get",
  "params": {
    "user_num": "string"
  }
}
```

## `list`

List all active SyteOps team-member records.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data.users[]: array of &#123;user_num, ...fields}

**Request**

```json
{
  "resource": "users",
  "action": "list",
  "params": {}
}
```

## `send_welcome_email`

Email the person their personal page link at their stored work email. Requires a saved work email and a linked WordPress account. dry_run previews eligibility and the destination without sending, and still requires confirm:true. A repeat to the same address within 5 minutes is refused.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `user_num` | string | yes | Slot number, one to three digits, for example 007 or 7. |
| `confirm` | boolean | no |  |
| `dry_run` | boolean | no |  |


**Returns**

data: &#123;eligible, outcome, to, retry_after}

**Request**

```json
{
  "resource": "users",
  "action": "send_welcome_email",
  "params": {
    "user_num": "string",
    "confirm": true,
    "dry_run": true
  },
  "confirm": true
}
```

## `update`

Update fields on an existing SyteOps team-member record. Setting, changing or clearing email, ringtonic_email, email_personal or email_alternate needs confirm:true (409 confirmation_required, and no other field of the call is written); a stored value sent again needs none.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `user_num` | string | yes | Slot number, one to three digits, for example 007 or 7. |
| `first_name` | string | no |  |
| `last_name` | string | no |  |
| `full_name` | string | no |  |
| `nickname` | string | no |  |
| `company_name` | string | no |  |
| `phone_number` | string | no |  |
| `phone_map_pref` | string | no |  |
| `email` | email | no |  |
| `email_alternate` | email | no |  |
| `email_personal` | email | no |  |
| `link_profile_pic` | url | no |  |
| `link_profile_pic_attachment_id` | integer | no | Record id, digits only. |
| `model_photo_ids` | object | no | Curated Model photo attachment ids. Site-local; not portable to another site. |
| `model_photo_exclude_profile` | string | no | '1' excludes the profile picture from the curated Model photo set; '' includes it. |
| `model_consent_granted` | string | no | The Model consent flag and the only consent signal: '1' or ''. |
| `notify_reminders` | string | no | Whether this person receives publishing reminders and deferral escalations: '1' or ''. Absent means on. |
| `notify_replies` | string | no | Whether this person receives article feedback and reply notifications: '1' or ''. Absent means on. |
| `email_photos` | string | no | Whether article photos show on the cards in the review emails sent to this person: true or '1' (show), false or '0' (hide), or '' to follow the site setting. Anything else is 422 and nothing is written. Site-local. |
| `list_per` | string | no | Review list page size for this person: '5', '10', '25', '100', or '' to inherit the site default. |
| `preview_width` | string | no | The width in pixels the Review Portal page preview opens at for this person: a whole number from 320 to 2560 (clamped), or '' for the site default. Site-local. |
| `callbacks_access` | string | no | Callbacks access in the person's private page: '' (off), 'act' (view and act) or 'call'. Anything else is stored as off. Site-local. |
| `new_leads_access` | string | no | New leads access in the person's private page: '' (off), 'status' (set the status and deal amount of New leads) or 'contact' (the same, plus each lead's name and phone as far as the Leads contact-details setting stores them). Anything else is stored as off. Site-local. |
| `add_leads` | string | no | The right to add a lead by hand from the person's private page: '' (off, the default) or 'add'. It does not let them set statuses or see who a lead is. Anything else is stored as off. Site-local. |
| `ringtonic_email` | string | no | This person's RingTonic member login email, when it differs from their email: the phone RingTonic rings first when they place a call. '' rings their email. Anything that is not an email address is stored as ''. Site-local. |
| `kitchen_member_id` | string | no | This person's Kitchen member id (`u_` and letters or digits, never an email): the running Kitchen card is assigned to the person set under Record actions as. '' clears it. Anything else is 422 and nothing is written. Writes need the Kitchen integration on (409 integration_off); the stored value is kept while it is off. Site-local; shown on the Roles & Users screen only. |
| `confirm` | boolean | no | Required true when email, ringtonic_email, email_personal or email_alternate differs from the stored one. |


**Returns**

data: &#123;user_num, ...fields}

**Request**

```json
{
  "resource": "users",
  "action": "update",
  "params": {
    "user_num": "string",
    "first_name": "string",
    "last_name": "string",
    "full_name": "string",
    "nickname": "string",
    "company_name": "string",
    "phone_number": "string",
    "phone_map_pref": "string",
    "email": "name@example.com",
    "email_alternate": "name@example.com",
    "email_personal": "name@example.com",
    "link_profile_pic": "https://example.com",
    "link_profile_pic_attachment_id": 0,
    "model_photo_ids": {},
    "model_photo_exclude_profile": "string",
    "model_consent_granted": "string",
    "notify_reminders": "string",
    "notify_replies": "string",
    "email_photos": "string",
    "list_per": "string",
    "preview_width": "string",
    "callbacks_access": "string",
    "new_leads_access": "string",
    "add_leads": "string",
    "ringtonic_email": "string",
    "kitchen_member_id": "string",
    "confirm": true
  }
}
```
