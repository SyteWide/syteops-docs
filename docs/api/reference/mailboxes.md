---
title: Mailboxes
sidebar_label: Mailboxes
description: Manage API operations for the mailboxes resource.
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# `mailboxes`

3 operation(s). All run through `POST /syteops/v1/manage/dispatch` (reads may use the documented GET form).

## `delete`

Delete a shared mailbox. Refused with in_use while a setting names it.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes |  |
| `confirm` | boolean | no |  |


**Returns**

data: &#123;id, deleted: true}

**Request**

```json
{
  "resource": "mailboxes",
  "action": "delete",
  "params": {
    "id": "string",
    "confirm": true
  },
  "confirm": true
}
```

## `list`

List the shared mailboxes. The address is masked; used_by names the settings that keep a mailbox from being deleted.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data.mailboxes[]: &#123;id, label, tag, email (masked), used_by[]}

**Request**

```json
{
  "resource": "mailboxes",
  "action": "list",
  "params": {}
}
```

## `set`

Add a shared mailbox (no id) or change one. confirm:true is always required. tag is the phone menu name (to-&lt;tag>); leave it out to keep it, send "" to clear it.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | no |  |
| `label` | string | yes |  |
| `email` | string | yes |  |
| `tag` | string | no |  |
| `confirm` | boolean | no | Required true: this changes who receives emails. |


**Returns**

data: &#123;id, label, tag, email (masked), used_by[]}

**Request**

```json
{
  "resource": "mailboxes",
  "action": "set",
  "params": {
    "id": "string",
    "label": "string",
    "email": "string",
    "tag": "string",
    "confirm": true
  }
}
```
