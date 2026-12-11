---
title: FluentSMTP
description: MCP tools provided by FluentSMTP (provider id fluent-smtp).
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# FluentSMTP

Provider id: `fluent-smtp` · 3 tool(s).

## `fsmtp_get_email_log`

Get a single FluentSMTP email-log record by ID: recipients, sender, subject, delivery status and dates. The message body is never returned (it can hold password reset links, login links and one-time codes), and one-time codes in the subject read as "[code withheld]"; read them on the FluentSMTP log screen. Raw transport headers/responses and attachments are withheld too. Answers body_withheld: true.

**Profiles:** `full`, `smtp`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Email log ID. |


## `fsmtp_get_settings`

Get FluentSMTP connection configuration (providers, sender emails/names, routing) with all secrets (passwords, API keys, tokens) redacted.

**Profiles:** `full`, `smtp`

**Parameters**

_No parameters._


## `fsmtp_list_email_logs`

List FluentSMTP email-delivery logs (newest first). Filter by status and search; paginate with page/per_page. Email bodies are never returned, and one-time codes in subject lines read as "[code withheld]"; search matches the subject as answered, so it never finds a withheld code. fsmtp_get_email_log reads one record by ID, with updated_at.

**Profiles:** `full`, `lean`, `smtp`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `status` | string | no | Filter by status (sent, failed, pending, resent). |
| `search` | string | no | Search the subject line. A row matches only when its subject as answered still holds the term, so a withheld code never matches (nor does the "[code withheld]" text). Reads the newest 5000 matching rows at most; search_truncated: true says older ones were not searched. |
| `per_page` | integer | no | Items per page (default 20, max 100). |
| `page` | integer | no | Page number. |

