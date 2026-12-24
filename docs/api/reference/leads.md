---
title: Leads
sidebar_label: Leads
description: Manage API operations for the leads resource.
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# `leads`

55 operation(s). All run through `POST /syteops/v1/manage/dispatch` (reads may use the documented GET form).

## `call_lines_bind`

Destructive (it changes which people a private phone line's call emails go to, as it stops a row answering for any other campaign id). Give each Call emails phone line row that has a name and no campaign id the one id seen for that exact name (capitals and extra spaces ignored; seen means among the last 100 campaign ids seen on calls, each kept under the name it had on its latest call), when no other row holds that id or that name; a row that is not that clear is left as it is, listed with its reason under leads.ringtonic_status unlisted.lines_unbound. Needs confirm:true. Nothing is created or removed. The switch call_email_lines_autobind (default off, needs confirm either way) does the same by itself at the call that shows the id; its last bind is shown as leads.ringtonic_status unlisted.last_autobind &#123;row (the 1-based row number), at}, null when none.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `confirm` | boolean | no | Must be JSON true. |


**Returns**

data: &#123;bound (rows given an id), left (rows with no id still)}. changed is false when no row was bound. 409 confirmation_required, 500 write_failed

**Request**

```json
{
  "resource": "leads",
  "action": "call_lines_bind",
  "params": {
    "confirm": true
  },
  "confirm": true
}
```

## `callback_action`

Mark a callback done, not a lead, spam or a test, or reopen a closed one, recorded against a named person (their people slug) and the time. `do` is the verb. An API-key call must name the person with exactly one of `actor` (people slug) or `as_user_id` (WordPress user id); a signed-in SyteOps Admin who names nobody acts as themselves. A slug is accepted only while it belongs to the current holder of its Users slot (422 actor_not_current). 422 actor_unresolved answers an unknown actor slug, an as_user_id with no people-registry entry, and a signed-in SyteOps Admin with no registry entry who names nobody; sending both actor and as_user_id is 422 actor_required. 403 actor_not_permitted when the Callbacks access of that person does not allow acting. A second request on an already-handled callback, or reopen on a callback that is not closed, changes nothing and says who acted and when (changed:false, already:true). Refused 422 invalid_action for any other `do`, 404 not_found for an unknown id, 409 state_changed when the callback moved under two attempts, 409 contact_details_not_full while contact details are not stored in Full, 409 callbacks_disabled when the RingTonic integration is off, 409 module_unavailable while Lead Attribution is off, and 409 in_flight while the same request is still being applied. A callback the never-rang or Likely Spam rule hides from the asker (the signed-in person; an API key is answered as someone outside every never-rang audience, whoever actor names) is 404 not_found and nothing is written.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |
| `do` | string | yes | done, not_lead, spam, test or reopen (reopen applies only to a closed callback). test (needs confirm: true) closes the callback as not a lead with the reason test and marks every lead of that caller a test in batches, leaving Qualified and Customer leads as they are; reopen of such a callback takes off only those marks; both answer test \{marked, kept[], remaining, failed\}. test on a spam callback, or spam on a test one, is 409 state_changed. It does not add the number to the test callers. spam closes the callback as not a lead with the reason spam and marks every lead of that caller spam in bounded batches, leaving Qualified and Customer leads as they are; the answer carries spam \{marked, kept[], remaining, failed\} and a notice saying what was left and why; pressing it again on a spam callback continues with the remaining leads. |
| `actor` | string | no | People slug of the person acting; must be a current slot holder. |
| `as_user_id` | integer | no | WordPress user id of the person acting, resolved to their people slug. Use instead of actor. |
| `confirm` | boolean | no | Required true for do test; ignored for every other verb. |


**Returns**

data: &#123;id, action, status, already, message, by, by_label? (already only), at, spam? (do spam only: &#123;marked, kept[]: &#123;lead_id, status}, remaining, failed}), test? (do test, or reopen of a test caller: the same shape), notice? (spam or test only)}; changed is false when already is true

**Request**

```json
{
  "resource": "leads",
  "action": "callback_action",
  "params": {
    "id": 0,
    "do": "string",
    "actor": "string",
    "as_user_id": 0,
    "confirm": true
  }
}
```

## `callbacks_get`

One callback with its recent history: at most the 50 most recent events, including calls both ways: outbound (kinds outbound_completed, outbound_missed, outbound_recording, outbound_transcription, outbound_placed) and inbound (inbound_completed, inbound_missed, inbound_recording, inbound_transcription, inbound_voicemail; history only, these never change the status; the voicemail_contact event beside inbound_call records what a voicemail did to the status). Each call event carries event, call status, duration, when, and the AI summary only while contact details are stored in Full; an inbound call also carries caller_name (the caller-ID name the carrier gives, normalized; Full only); never a transcript or a recording link. A contact_edited event (a person edited the contact in the portal, or the AI read filled a field: source ai) carries the field names in changed, the source and via, never the values. The AI read of a call transcript (v1.6.781) adds three kinds: ai_read (one per call: state queued, running, done or skipped with why such as daily_limit, the outcome, confidence and pct, the follow_up_date, decision &#123;kind apply, suggest or none, why}, applied &#123;from, to}, suggest &#123;action, status_at}, contact_fill field names; reason, quote, contact_suggest and cnam only while contact details are stored in Full), ai_status (the status change the AI made: from, to, outcome, confidence, pct, read; reason and quote Full only; actor ai) and ai_dismissed (read, part status or contact; actor the person). `ai` (Full only, else &#123;}) is what the portal row shows now: label &#123;kind opened or closed, to, reason, pct, at}, suggest &#123;read, action done, not_lead or reopen, reason, pct, text}, contact &#123;read, fields &#123;field: &#123;value, source transcript or cnam}}, cnam, text}, skipped &#123;why, text}. Returns the full phone only while contact details are stored in Full; otherwise the masked number and an empty name (the stored row is kept, not shown). With an API key, a WordPress Application Password or the MCP (any caller that is not a signed-in person at a browser) it answers as if contact details were Masked, whatever the site setting: no phone, an empty name, no summary, caller_name, reason, quote, contact_suggest or cnam, and ai &#123;}. Every "Full only" below means: Full and a signed-in SyteOps Admin. A callback the never-rang or Likely Spam rule hides from the asker (as on the Callbacks card; an API key is answered as someone outside every never-rang audience) is 404 not_found, as if it did not exist.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |


**Returns**

data: &#123;id, phone? (Full and a signed-in admin only; never for an API key, an Application Password or the MCP), phone_masked, status, reason, display_name, carry_since, follow_up_date, follow_up_owner, closed_by, closed_at, last_lead_id, created_at, updated_at, events[] (at most 50, newest first): &#123;kind, actor, at, payload&#123;source?, lead_id?, status?, action?, from?, to?, via?, api_key?, event?, duration?, call_log_uuid?, started_at?, recording?, transcription_confidence?, summary? (Full only), caller_name? (inbound, Full only), changed? (contact_edited: field names), state?, why?, error?, direction?, attempts?, outcome?, confidence?, pct?, follow_up_date?, decision?, applied?, suggest?, contact_fill?, read?, part? (AI read events), reason?, quote?, contact_suggest?, cnam? (AI, Full only)}}, ai &#123;label?, suggest?, contact?, skipped?} (Full only)}

**Request**

```json
{
  "resource": "leads",
  "action": "callbacks_get",
  "params": {
    "id": 0
  }
}
```

## `callbacks_list`

List callbacks (people to call back, one per phone number), oldest first. OPEN statuses only by default (open, returned, follow_up): closed rows (done, not_lead, expired) are hidden unless `status` asks for them. `status` is open (default), closed, all (every status, including the seventh, held, which open never includes), one status, or a comma list; an unknown word is refused (422 invalid_status). per_page outside 1 to 200 is clamped to that range, not refused. The phone is always masked in this list; the full number is on callbacks_get. With an API key, a WordPress Application Password or the MCP (any caller that is not a signed-in person at a browser) this list answers as if contact details were Masked, whatever the site setting: display_name is always empty; only a SyteOps Admin signed in with a browser session sees names, and only under Full. Each row carries spam (the number is marked Spam now: closed not_lead with the reason spam), spam_withheld and spam_withheld_last (the calls withheld from the number since its latest Spam press, and when the latest was; kept after a Reopen as history, started again by the next Spam press) and rt_block (the state of the RingTonic block this site made for the number: none, blocked, failed, not_ours, unblocked, unblock_failed or not_found). Needs the RingTonic integration on. While contact details are not stored in Full, names come back empty. A caller the never-rang or Likely Spam rule hides from the asker (only while call emails are not Off; the Callbacks card hides the same rows) is left out of items and total, as if it did not exist; an API key has no person and is answered as someone outside every never-rang audience, a signed-in person as themselves.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `status` | string | no | Which callbacks: open (default: open, returned, follow_up), closed (done, not_lead, expired), all (every status, held included), one status, or a comma list of statuses. |
| `page` | integer | no | Page number, 1 to 10000 (default 1); above 10000 is 422 invalid_page. |
| `per_page` | integer | no | Rows per page, 1 to 200 (default 50); a value outside that range is clamped to it, not refused. |


**Returns**

data: &#123;items[]: &#123;id, phone_masked, status, reason, display_name (empty for an API key, an Application Password or the MCP, and unless contact details are Full), carry_since, follow_up_date, follow_up_owner, closed_by, closed_at, last_lead_id, created_at, updated_at, expires_on (Y-m-d while an open callback is in its 16th week, else empty)}, total, page, per_page (1-200, default 50), status}

**Request**

```json
{
  "resource": "leads",
  "action": "callbacks_list",
  "params": {
    "status": "string",
    "page": 0,
    "per_page": 0
  }
}
```

## `create`

Create a lead from a trusted caller (for example an outbound reply that should become a lead), with a source, an optional campaign, an optional tracked-link owner and an optional note. The lead is made exactly as a captured lead is: one event in the tamper-evident ledger, the contact details and note stored under the site's contact storage setting (pii_mode: full keeps them, masked stores the contact details masked and drops the note, off stores none of them), and the same new-lead automation webhook and new-lead email a captured lead sends. It is never scored. With test true the lead is a test: written and flagged, but it opens no callback, is not pushed to RingTonic and fires no webhook or email, so the flow can be tried without anything reaching a client or a third party. Not destructive (no confirm). A lead with only a source is valid. idempotency_key makes the call safe to repeat: a second call with the same key returns the same lead with created false and writes, fires and counts nothing; SyteOps stores only a keyed hash of the key, never the key, so the key must not contain personal data (use an opaque reference, not an email address or a name). dry_run true checks every param and answers with what would be made, writing, firing and counting nothing; it defaults to false here, so a caller that wants a preview must send it. A dry run neither checks nor uses the rate limit, so a live call after a clean preview can still be refused 429; the preview answers rate_limit_remaining for guidance. Live creates are rate limited per site (60 per rolling 60 minutes by default): over the limit is 429 rate_limited with error.retry_after_s (seconds to wait); a replay, a dry run and a refused call never use the budget. notify false makes a quiet lead: no new-lead email, no automation webhook and no host listener (the lead, its ledger event and its contact details are still written); left out it is true for an API call. Every answer reports duplicates: the references (never who) of up to 5 leads that already hold the phone or email, checked only when pii_mode is full; checked false never means no duplicate (a check cut short, or one whose phone cannot be read, still lists what it found). This is a lookup any caller can make, an API key and the MCP included: a dry run with a phone or email tells whether a lead already holds it and which lead references, writing nothing (owner decision 2026-12-09: kept as is; the Masked answer that callbacks_list and callbacks_get give a connected tool does not cover it). A lead added by hand (the private page, the wp-admin Leads screen or the typed MCP tool, which set the origin in process; an HTTP call can never) also needs one of name, phone or email, starts as new, contacted or unqualified, must give a phone that reads as E.164, stays quiet unless the Leads setting manual_leads_notify is on, and is refused 409 duplicate_lead (error.duplicates lists the references) when it matches a lead, unless allow_duplicate is true. Refusals: 409 module_unavailable (the Leads module or a piece the op needs is not available) or duplicate_lead, 422 invalid_params (an undeclared or mistyped param) or one of invalid_source, invalid_campaign, invalid_link_owner, invalid_note, invalid_contact_name, invalid_contact_email, invalid_contact_phone, missing_contact, invalid_status, invalid_idempotency_key, 429 rate_limited, and 500 create_failed (the lead or its event could not be written: nothing is left behind, the rate slot is given back and the same key can be retried). The response never carries a contact detail or the note.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `source` | string | yes | A short plain label (lowercased): 1 to 64 of a-z, 0-9, space, underscore, dot or hyphen, starting with a letter or digit. Stored as the lead's source. |
| `campaign` | string | no | A campaign key, the same label rule as source; empty or only spaces means none. Stored as the lead's campaign. |
| `link_owner` | string | no | The slug (or a former slug after a rename) of a person in the tracked-link people list; stored as the lead's tracked-link owner under the person's current slug. An unknown slug is 422 invalid_link_owner. |
| `note` | string | no | At most 1000 characters, stored as the lead's message only when pii_mode is full (dropped under masked and off, like a form message). |
| `contact_name` | string | no | Plain text, at most 200 characters; stored under pii_mode (full: as sent, masked: initials, off: not stored). |
| `contact_email` | string | no | A valid email address; stored under pii_mode (masked keeps the first letter and the domain). |
| `contact_phone` | string | no | A phone number of 7 to 15 digits, with spaces, dots, hyphens and brackets, and a + only as the first character; stored as E.164 (+15550100100) when it reads as one (10 US digits, 11 starting with 1, or + and 8 to 15 digits), else as sent; stored under pii_mode (masked keeps the last 4 digits). |
| `status` | string | no | The pipeline status the lead starts in: new (default; empty or only spaces also means new), contacted, qualified, unqualified or customer (a lead added by hand: new, contacted or unqualified). |
| `idempotency_key` | string | no | 1 to 64 of A-Z, a-z, 0-9, underscore, dot, colon or hyphen, matched exactly (case counts). A key that already made a lead returns that lead, even when the other params differ. Stored only as a keyed hash, so it must not contain personal data: use an opaque reference, never an email address or a name. |
| `test` | boolean | no | true makes a TEST lead: it is written, with its event and status log, so the flow can be tested, but it opens no callback row, is never pushed to RingTonic, fires no automation or CRM webhook and sends no new-lead email; reports and exports leave it out unless include_test is true, and it carries test true. Only JSON true switches it on. Default false. A replay of a known idempotency_key returns the lead as stored, whatever test says now. |
| `dry_run` | boolean | no | true validates and answers with what would be created, writing and firing nothing and using no rate budget; it does not check the rate limit either, so a live call can still be 429 (rate_limit_remaining in the answer says how many live creates the window still allows). Default false. |
| `notify` | boolean | no | JSON true or false. false: the new-lead action does not fire, so no new-lead email, no automation webhook and no host listener; the lead is still made. Left out: true for an API call; for a lead added by hand, the Leads setting manual_leads_notify (off unless turned on). |
| `allow_duplicate` | boolean | no | JSON true or false, default false. Read only for a lead added by hand: true adds it even when its phone or email matches a lead (otherwise 409 duplicate_lead). An API call is never refused for a duplicate. |


**Returns**

data: &#123;created, dry_run, id, ref, source, campaign, status, link_owner, test, first_seen, origin, notify, source_listed, campaign_listed, duplicates} (a dry run that would make a new lead adds rate_limit_remaining, an integer); origin is manage_create for an API call, manual or manual_mcp for a lead added by hand; notify is whether the new-lead action fires (or would), and false on a replay of a known idempotency_key, which fires nothing; source_listed and campaign_listed say whether the label is on the Source list and Campaign list (campaign_listed is true for no campaign); duplicates is &#123;checked, matches: [&#123;ref, matched}]}, matched phone or email, at most 5, newest first; only checked true with no matches means no duplicate; checked false means the check could not be completed (pii_mode is not full, no phone or email was sent, or too many candidate rows to read) and matches may still list real matches, so never read checked false as no duplicate; a lead added by hand is refused on any listed match; a replay answers checked false with no matches; created is true only when this call made the lead (false for a replay of a known idempotency_key and for a dry run); dry_run echoes the param; id, ref and first_seen are null on a dry run that would make a new lead; first_seen is the creation time in UTC (Y-m-d H:i:s); campaign is an empty string when none; link_owner is the person's slug or null; changed is true only when a lead was made; no name, email, phone or note. On failure: error.code is module_unavailable (409), duplicate_lead (409, error.duplicates: [&#123;ref, matched}]), invalid_params, missing_contact or an invalid_* code (422), rate_limited (429, error.retry_after_s) or create_failed (500)

**Request**

```json
{
  "resource": "leads",
  "action": "create",
  "params": {
    "source": "string",
    "campaign": "string",
    "link_owner": "string",
    "note": "string",
    "contact_name": "string",
    "contact_email": "string",
    "contact_phone": "string",
    "status": "string",
    "idempotency_key": "string",
    "test": true,
    "dry_run": true,
    "notify": true,
    "allow_duplicate": true
  }
}
```

## `delete`

LEGACY (deprecated: use delete_preview then delete_confirmed). Permanently delete one lead and everything this plugin keeps for it (the same purge as delete_confirmed), with no preview and no token. Its RingTonic step is unchanged: a fire-and-forget request to move the contact to "lost" (never a delete), reported as `ringtonic`: lost_requested (sent, not confirmed), no_contact, not_configured or not_sent. Checks no blocker and takes no lock. A refused or failed delete is 500 delete_failed (data left in place) or delete_partial (part of it removed), with data &#123;id, deleted: false, ringtonic, removed}. A lead hidden from the caller by the never-rang or Likely Spam hide answers exactly as a missing one (404 not_found), before any write. A lead that also carries a callback row hidden from the caller is 409 blocked (callback_not_available) before any RingTonic step.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |
| `confirm` | boolean | no |  |


**Returns**

data: &#123;id, deleted: true, ringtonic, removed&#123;}}

**Request**

```json
{
  "resource": "leads",
  "action": "delete",
  "params": {
    "id": 0,
    "confirm": true
  },
  "confirm": true
}
```

## `delete_confirmed`

Destructive. Permanently delete the leads a delete_preview showed, and everything this plugin keeps for them. Needs confirm:true, the preview's confirm_token and the same ids; the preview is recomputed and any difference refuses the whole call with nothing deleted: 409 token_invalid (malformed or not this preview: another id set, other counts, another caller), 409 token_expired, 409 blocked (data.leads names the blockers), 404 not_found (an id that is no longer a lead, so a repeat after success is a clean not_found). `ringtonic` is required when any lead has a RingTonic contact (422 ringtonic_choice_required): soft_delete sends DELETE /contacts/&#123;uuid} first (a 404 counts as already gone; any other failure stops the call there, 502 ringtonic_failed, with that lead untouched), leave keeps the contact and says so. RingTonic's delete is soft: it keeps a recoverable copy that a later contact push restores. soft_delete is refused 409 ringtonic_uuid_unknown for a lead whose contact uuid is not known and 409 ringtonic_unavailable while RingTonic is off. Each lead is then locked and checked again right before its own RingTonic step: 409 delete_in_progress (another call holds it) or 409 lead_changed (a change or a new blocker since the check) stops there, the leads after it not_attempted. A lead whose local delete could not run now (purge hooks detached, a pre_delete_post veto) is refused 500 delete_failed BEFORE any RingTonic request. A refused or failed local delete is 500 delete_failed (the lead untouched) or 500 delete_partial (part of its data removed); a hook that throws stops the call there with the results so far (hook_error warning). One lasting audit row per deleted lead; audit_recorded is false, with a warnings entry, when one could not be written. A lead hidden from the caller by the never-rang or Likely Spam hide counts as no lead (404 not_found), as a missing id does. A lead blocked with callback_not_available (it carries a callback row hidden from the caller) is refused as blocked before any RingTonic step. The test is repeated under each lead's lock (lead_changed).

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `ids` | array | yes | The same JSON list of 1 to 25 lead ids the preview was made for. |
| `confirm_token` | string | yes | The confirm_token delete_preview returned, unchanged. |
| `ringtonic` | string | no | soft_delete or leave. Required when any of the leads has a RingTonic contact. |
| `confirm` | boolean | no | Must be true. |


**Returns**

data: &#123;deleted[] (lead ids), results[]: &#123;id, status (deleted, failed, partial or not_attempted), removed&#123;} (the preview's count keys), ringtonic&#123;choice, outcome (no_contact, kept, deleted, already_gone, failed, transport or not_attempted), http}}, audit_recorded, warnings[]: &#123;code: audit_not_recorded|hook_error, id}, ringtonic_note}

**Request**

```json
{
  "resource": "leads",
  "action": "delete_confirmed",
  "params": {
    "ids": [],
    "confirm_token": "string",
    "ringtonic": "string",
    "confirm": true
  },
  "confirm": true
}
```

## `delete_preview`

Read-only. Show exactly what a permanent delete of up to 25 leads would remove, with no names, emails, phones or messages: per lead a short label (status, created date, source), the counts of every kind of stored data, the RingTonic contact and what each RingTonic choice would do, and any blockers. When nothing blocks, it returns a confirm_token (valid 10 minutes, bound to these ids, these counts and the caller) for delete_confirmed. Send exactly one of id or ids; an id that is not a lead is the blocker not_found. When a lead has scheduled items (counts.cron above 0), warnings says so: one that runs before delete_confirmed makes the token refuse (token_invalid), so wait and preview again. The ids are read as one batch deleted in ascending order: a callback row or session click rows held only by leads of the batch are removed with the last of them (callbacks_with_batch / click_rows_with_batch at the earlier ones), never counted as shared. A lead hidden from the caller by the never-rang or Likely Spam hide reads as an id that is no lead (found false, blocker not_found). A row hidden from the caller is counted nowhere, and a lead that carries one is blocked with callback_not_available.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | no | Record id, digits only. |
| `ids` | array | no | A JSON list of 1 to 25 lead ids (positive whole numbers). Send this or id, not both. |


**Returns**

data: &#123;ids[] (sorted), leads[]: &#123;id, found, label&#123;status, created, source (paid, organic, social, email, referral, direct or unknown)}, counts&#123;events, click_rows, click_rows_shared, click_rows_with_batch, callbacks, callbacks_shared, callbacks_with_batch, callback_marks_kept, callback_events, calls, transcripts, notes, messages, shared_events_unlinked, shared_names_cleared, attachments, meta, options, cron, pending_outbox}, ringtonic&#123;linked, uuid_known, on_soft_delete, on_leave}, blockers[]}, deletable, confirm_token (null unless deletable), expires_at (null unless deletable), warnings[] (plain sentences; empty unless a lead has counts.cron above 0)}

**Request**

```json
{
  "resource": "leads",
  "action": "delete_preview",
  "params": {
    "id": 0,
    "ids": []
  }
}
```

## `export`

Export the lead ledger as structured rows, newest first (optionally since a datetime). At most 2000 leads are returned; truncated says whether more matched. A row carries no name, email, phone or message. Test leads are left out unless include_test is true. For a connected tool (an API key, an Application Password or the MCP) each row's attribution addresses (landing, referrer, first_landing, originating_post) come without their query string and fragment, as leads.get gives them; the UTM tags and click ids are still in their own fields. A signed-in person gets the addresses as stored. A lead whose linked callbacks are all hidden from the asker by the never-rang or Likely Spam rule (as on the Callbacks card; an API key is answered as someone outside every never-rang audience) is left out of rows, count and truncated.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `since` | string | no |  |
| `include_test` | boolean | no | true also exports test leads (each row says test true). Default false: test leads are left out of rows and count. Only JSON true switches it on. |


**Returns**

data: &#123;rows[]: &#123;id, ref, source, campaign, status, status_reason, event_count, first_seen, rt_contact_id, score, tier, tier_manual, test, tier_label, deal_value_cents, deal_currency, last_status_change_at, retained_profit_cents, retained_profit_currency, last_call_duration_s, call_source, attribution: &#123;landing, referrer, utm_source, utm_medium, utm_campaign, utm_term, utm_content, gclid, fbclid, msclkid, gbraid, wbraid, ttclid, li_fat_id, first_landing, originating_post, link_owner, link_owner_slot, link_kind, link_id, ft_via}}, count, truncated}; score is a whole number, or null when the lead was never scored (never 0); tier and tier_label are null when unscored or empty; tier_manual is true only when the tier was set by hand with leads.set_tier; status_reason is spam on an Unqualified lead marked spam, else an empty string; deal_value_cents is a whole number in the currency's smallest unit, or null when no deal value was set, and deal_currency is the ISO code, or null when deal_value_cents is null; retained_profit_cents is a signed whole number in the smallest unit (negative is a loss) or null, and retained_profit_currency is the shared currency or null exactly when it is; last_status_change_at is ISO 8601 UTC from the lead's status log, or null when the lead has no log (never a guessed date); last_call_duration_s is the last recorded call length in seconds, or null; truncated is true only when more leads matched than the 2000 returned

**Request**

```json
{
  "resource": "leads",
  "action": "export",
  "params": {
    "since": "string",
    "include_test": true
  }
}
```

## `form_map_set`

Set or clear ONE form's field map; every other form's map stays. `map` replaces the whole map of that form. Clearing, disabling or leaving out a field the stored map has needs confirm: true, and so does changing a Fluent form's mapped email field while form_email_reply_to is on.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `provider` | string | yes |  |
| `form_id` | string | yes |  |
| `map` | object | no | \{contact_name\|contact_email\|contact_phone\|contact_office_phone\|form_message: field key\}. |
| `enabled` | boolean | no |  |
| `clear` | boolean | no |  |
| `confirm` | boolean | no |  |


**Returns**

data: &#123;form, map: none|enabled|disabled}

**Request**

```json
{
  "resource": "leads",
  "action": "form_map_set",
  "params": {
    "provider": "string",
    "form_id": "string",
    "map": {},
    "enabled": true,
    "clear": true,
    "confirm": true
  }
}
```

## `form_refuse_status`

Read-only. The spam-wave refusal for Fluent Forms: its mode, how many rules are saved, per-form and per-rule counts of refused and would-have-refused submissions (a rule is named by a hash of its form and conditions, so its count stays with it when the list changes), and the 10 newest outcomes of signed form tests that opted in (a link made with `wp syteops leads form-test-link --refusal`; no Manage operation makes a link). Never a field value, address or IP. Change it with leads.settings_set: form_refuse_mode (off, preview or on), form_refuse_rules (the whole list) and form_refuse_message.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;mode (off, preview or on), rules (how many are saved), ignored_rules (saved rules that fail the checks and are never used), forms[]: &#123;form_id, refused, last_refused_at, would_refuse, last_would_refuse_at}, by_rule[]: &#123;form_id, rule (its number in form_refuse_rules from 1 now, or null when no saved rule has that hash: edited or removed), rule_hash (8 hex characters), refused, last_refused_at, would_refuse, last_would_refuse_at}, tests[] (newest first): &#123;at, form_id, mode, result (refused, would_refuse, no_match or off), refused, rule (its number in form_refuse_rules from 1, or null), other_errors (another check had already refused it)}}; times are ISO 8601 UTC or null

**Request**

```json
{
  "resource": "leads",
  "action": "form_refuse_status",
  "params": {}
}
```

## `forms_list`

Read-only. Fluent, CF7, WPForms and Gravity forms with their field keys and stored field map. Anything in a title or label that reads as an address, link or number is masked. Each form also carries stale_fields (the lead map targets whose field the form no longer has: &#123;target, field}; empty when the form cannot be read) and, for a Fluent form with the RingTonic contact push on, contact_push: &#123;checked, name (mapped, unmapped, stale or unknown), stale_fields[]: &#123;slot, field}, form_missing}; null when the push is off for that form.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `provider` | string | no |  |
| `form_id` | string | no |  |


**Returns**

data: &#123;forms: &#123;provider: [&#123;form_id, title, fields[], map, stale_fields[], contact_push}]}, targets[]}

**Request**

```json
{
  "resource": "leads",
  "action": "forms_list",
  "params": {
    "provider": "string",
    "form_id": "string"
  }
}
```

## `get`

Get one lead with attribution, event timeline, chain status, and the history of who or what set each status. A test lead is returned by id like any lead, with test true. For a connected tool (an API key, an Application Password or the MCP) every page and referrer address is returned without its query string and fragment, and each event row has no payload and no ip_hash; the UTM tags and click ids are still in their own fields. A signed-in person is answered in full. A lead whose linked callbacks are all hidden from the asker by the never-rang or Likely Spam rule (as on the Callbacks card; an API key is answered as someone outside every never-rang audience) is 404 not_found, as if it did not exist.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |


**Returns**

data: &#123;id, ref, source, campaign, status, status_reason (spam or an empty string), event_count, first_seen, rt_contact_id, score, tier, tier_manual, test, deal_value_cents, deal_currency, last_status_change_at, retained_profit_cents, retained_profit_currency (each null when unset), attribution, events[], chain:&#123;ok,count,broken_at,reason}, status_log[]: &#123;from,to,at,by,via,ev?,r?}}; score and tier are null when the lead was never scored; tier_manual is true only when the tier was set by hand with leads.set_tier; status_log is oldest first (newest 50); at is a unix time; by is user:&lt;id>, manage:user:&lt;id>, manage:key, callbacks:user:&lt;id>, ringtonic or system; via is admin, manage, callbacks, ringtonic_lead_qualified, ringtonic_stage or capture; ev is the RingTonic event id when there is one; r is the status reason after the change (spam, or an empty string when the change cleared it) and is present only on an entry that changed the reason; empty when the lead has no recorded change (it predates the log or was imported)

**Request**

```json
{
  "resource": "leads",
  "action": "get",
  "params": {
    "id": 0
  }
}
```

## `goal_create`

Add a conversion goal through the settings screen's sanitizer. Needs confirm: true when its leads would be mailed or sent out with the current settings.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `trigger_type` | string | yes | tel_click, reveal_number or form_submit. |
| `form_provider` | string | no | auto (default), fluent, cf7, wpforms, gravity or generic. |
| `label` | string | no |  |
| `selector` | string | no |  |
| `id` | string | no |  |
| `enabled` | boolean | no |  |
| `automation` | boolean | no |  |
| `confirm` | boolean | no |  |


**Returns**

data.goal: as goals_list

**Request**

```json
{
  "resource": "leads",
  "action": "goal_create",
  "params": {
    "trigger_type": "string",
    "form_provider": "string",
    "label": "string",
    "selector": "string",
    "id": "string",
    "enabled": true,
    "automation": true,
    "confirm": true
  }
}
```

## `goal_update`

Enable, disable or relabel one goal. Disabling needs confirm: true (its leads stop being recorded), and so does a change that would start mail or a send.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes |  |
| `enabled` | boolean | no |  |
| `automation` | boolean | no |  |
| `label` | string | no |  |
| `confirm` | boolean | no |  |


**Returns**

data.goal: as goals_list

**Request**

```json
{
  "resource": "leads",
  "action": "goal_update",
  "params": {
    "id": "string",
    "enabled": true,
    "automation": true,
    "label": "string",
    "confirm": true
  }
}
```

## `goals_list`

Read-only. The conversion goals: id, label, enabled, trigger type, form provider, whether a selector is set and whether it feeds the automation webhook.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data.goals[]: &#123;id, label, enabled, trigger_type, form_provider, selector_set, automation}

**Request**

```json
{
  "resource": "leads",
  "action": "goals_list",
  "params": {}
}
```

## `held_delete`

Destructive. Permanently delete one held form entry from Fluent Forms, through Fluent's own delete, scoped to its form; it cannot be brought back. Only state held can be deleted. Refused with nothing changed: 404 not_found, 409 not_held, 409 entry_missing, 409 entry_moved, 409 busy, 503 fluent_unavailable. entry_deleted false means Fluent did not finish the delete: the entry stays held (state deleted, never sent) and is deleted again at day 30.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `form_id` | integer | yes | Record id, digits only. |
| `entry_id` | integer | yes | Record id, digits only. |
| `confirm` | boolean | no | Must be JSON true. |


**Returns**

data: &#123;item: the held_list row, state deleted, entry_deleted}

**Request**

```json
{
  "resource": "leads",
  "action": "held_delete",
  "params": {
    "form_id": 0,
    "entry_id": 0,
    "confirm": true
  },
  "confirm": true
}
```

## `held_list`

Read-only. List the held form entries: Fluent Forms submissions held instead of sent because Google's reCAPTCHA v3 scored them below their form's bar or no score could be read (the hold is set up with the form_hold_* settings). Newest first, at most 500. Each row carries ids, the form's title, the reason, the score, the bar, times, the state, who released or deleted it and the lead a release made: never a field value, name, email, phone, message, IP or the held entries inbox. States: held (waiting for you), queued (a release waits for WP-Cron), running (being released; with interrupted true it was cut short and is never run again), released, deleted. A held entry's Fluent entry is permanently deleted at deletes_at (30 days after it was held). The list keeps 500 entries waiting (held or queued; a release or a delete frees a place at once) and 2000 records of any state; past either a doubtful submission is not held but sent on as a normal lead marked "Not held: limit reached" (or "Not held" when its record could not be written). history[] keeps a line for each release, delete and day-30 purge after the record is gone (a not-held submission is counted in form_hold.not_held_24h, not listed).

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;items[]: &#123;form_id, form_title (null when the form cannot be read), entry_id, reason (low_score or unreadable), score (null when unreadable), bar, held_at, deletes_at (null unless held or deleted: a queued entry is never deleted by the purge), state (held, queued, running, released or deleted), interrupted, by (user:&lt;id>, manage:user:&lt;id>, manage:key, cli or cli:user:&lt;id>; null until someone acts), changed_at (null until someone acts), lead_id (null unless a release made or found a lead)}, total, max (500), unreadable: &#123;Y-m-d (UTC): holds with no readable score, 14 newest days}, form_hold: &#123;bar (the site bar, form_hold_bar), hold_on (form_hold_enabled), last_held_at (null until a hold), held_24h (holds in the last 24 hours, 200 at most), last_unreadable_alert_at (null until one is sent), unreadable_alert (form_hold_unreadable_alert), off_notice (form_hold_off_notice), off_notice_at (null unless the hold-not-working notice has gone for the current problem), not_holding (the reason word when SyteOps is not holding although set up: switch_off, no_inbox, no_fluent_forms, not_recaptcha_v3, captcha_autoload_other, no_forms or unusable_forms (any ticked form cannot be held); empty while holding), unusable_forms (how many ticked forms cannot be held), admin_ready (a call admin can be emailed), full (max entries are waiting now, or 2000 records of any state: a doubtful submission is then NOT held but sent to the team as a normal lead marked "Not held: limit reached"), not_held_24h, last_not_held_at, full_alert (form_hold_full_alert, on by default: the call admin is emailed at most once a day while the list is full), last_full_alert_at, reminders (form_hold_reminders, off by default: the call admin is reminded of held entries still waiting at day 7 and day 25), last_reminder_at}, history[] (newest first, at most 1000, kept after a record is dropped at day 30): &#123;form_id, entry_id, what (released, interrupted, deleted, expired (deleted by the day-30 purge), gone (its Fluent entry was deleted outside SyteOps while held) or not_held (the list was full; no longer written, older lines still read)), held_at (null for not_held), at, by (null when none), lead_id (null when none)}}; times are ISO 8601 UTC. Change them with leads.settings_set (form_hold_enabled, form_hold_bar, form_hold_forms, form_hold_unreadable_alert, form_hold_off_notice, form_hold_full_alert, form_hold_reminders)

**Request**

```json
{
  "resource": "leads",
  "action": "held_list",
  "params": {}
}
```

## `held_release`

Destructive (it sends contact details on). Release one held form entry: it is sent on once, as if it had just arrived, by a WP-Cron run within minutes: Fluent's email notifications (the visitor's auto-reply included), every form integration feed, the Leads capture and the RingTonic contact push. Only state held can be released, so a released, queued or deleted entry can never be sent twice. Refused with nothing changed: 404 not_found, 409 not_held, 409 entry_missing, 409 entry_moved (Fluent stores that entry id under another form), 409 entry_spam, 409 entry_trashed, 409 entry_awaiting (still waiting for Fluent Pro admin approval or the visitor's double opt-in, or Fluent has not run its submit actions for it), 409 entry_declined, 409 expired (past its 30 days: the purge deletes it), 409 busy (changed at the same moment), 503 fluent_unavailable, 500 schedule_failed. The answer is the queued row; read held_list for the outcome. If the entry changed before the run, it goes back to held with nothing sent; a run cut short leaves it running with interrupted true, never retried.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `form_id` | integer | yes | Record id, digits only. |
| `entry_id` | integer | yes | Record id, digits only. |
| `confirm` | boolean | no | Must be JSON true. |


**Returns**

data: &#123;item: the held_list row, state queued}

**Request**

```json
{
  "resource": "leads",
  "action": "held_release",
  "params": {
    "form_id": 0,
    "entry_id": 0,
    "confirm": true
  },
  "confirm": true
}
```

## `internal_status`

Report what browsers marked as internal (the configured internal cookie or query parameter) do on this site: the internal_skip_marked, internal_signal_cookie and open_leads_hide_tap_only switches (all default off, read and changed through leads.settings_get and leads.settings_set; turning internal_skip_marked on needs confirm:true), whether a cookie or parameter is configured at all, the parameter in force and whether it was borrowed from the Review settings (a link carrying it marks whoever opens it for 90 days, a forwarded reviewer link included), how many submissions made no lead because of the mark and when the latest was. Check dropped after turning the skip on: a real enquiry from a person who opened an internal link would be among them. Also test_mail_route_all (the form_test_route_all_mail switch) and how many form test emails were not sent (no test inbox, or recipients changed) with the latest time, and each internal user-agent rule with how many requests it matched on the server and whether it is shorter than a new rule may be (6 characters; a stored shorter rule keeps working). Counts and times only, no personal data. To an API key, an Application Password or the MCP bridge, param reads '[set]' ('' when none) and mark_words leaves the name out: whoever knows it can mark their own browser internal.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;skip_marked, mark_configured, param (the query parameter that marks a browser, empty for none, '[set]' to a connected tool), param_source (leads, review_settings or none), mark_days, mark_words (one sentence on what a mark does now), dropped, last_dropped_at, signal_cookie, hide_tap_only, test_mail_route_all, test_mail_dropped, test_mail_last_dropped_at, user_agent_rules (list of &#123;rule, matches, short})}

**Request**

```json
{
  "resource": "leads",
  "action": "internal_status",
  "params": {}
}
```

## `link_rt_contact`

Store the RingTonic contact id on a lead (the reconcile calls this after matching by phone/email). A lead hidden from the caller by the never-rang or Likely Spam hide answers exactly as a missing one (404 not_found), before any write.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |
| `rt_contact_id` | string | yes |  |


**Returns**

data: &#123;id, rt_contact_id}

**Request**

```json
{
  "resource": "leads",
  "action": "link_rt_contact",
  "params": {
    "id": 0,
    "rt_contact_id": "string"
  }
}
```

## `list`

List captured leads (paginated; filter by source/since). Test leads (made by leads.create with test true or by a signed RingTonic test delivery) are left out unless include_test is true. Spam leads (Unqualified with a spam-type reason: spam, spam_form, spam_call or robocall) are left out unless include_spam is true. A lead whose linked callbacks are all hidden from the asker by the never-rang or Likely Spam rule (only while call emails are not Off; the Callbacks card hides the same rows) is left out of items and total, as if it did not exist; a lead with no linked callback, or with one the asker can see, is listed. An API key has no person and is answered as someone outside every never-rang audience, a signed-in person as themselves.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `per_page` | integer | no |  |
| `page` | integer | no | Page number, 1 to 10000 (default 1); above 10000 is 422 invalid_page. |
| `source` | string | no |  |
| `since` | string | no |  |
| `include_test` | boolean | no | true also lists test leads (each row says test true). Default false: test leads are left out of items and total. Only JSON true switches it on. |
| `include_spam` | boolean | no | true also lists spam leads (each row carries its status_reason). Default false: spam leads are left out of items and total. Only JSON true switches it on. |


**Returns**

data: &#123;schema (3), items[]: &#123;id, ref, source, campaign, status, status_reason, event_count, first_seen, rt_contact_id, score, tier, tier_manual, test, deal_value_cents, deal_currency, last_status_change_at, retained_profit_cents, retained_profit_currency}, total, page, per_page}; an answer with schema 2 lacks the last two row fields, and one without schema is the older shape without deal_value_cents, deal_currency and last_status_change_at too; retained_profit_cents is a signed whole number in the currency's smallest unit (negative is a loss), or null when none was set (a set 0 stays 0), and retained_profit_currency is the currency the deal value shares, null exactly when retained_profit_cents is; deal_value_cents is a whole number of cents, or null when no deal value was set (a set 0 stays 0), and deal_currency is null exactly when deal_value_cents is; last_status_change_at is an ISO 8601 UTC time from the status history, or null when the lead has none; score is a whole number, or null when the lead was never scored (never 0); tier is the tier slug, or null when the lead is unscored or has no tier; tier_manual is true only when the tier was set by hand with leads.set_tier; status_reason is the reason key on an Unqualified lead that has one (spam, spam_form, spam_call, robocall or another reason) and an empty string on every other lead (spam is a reason on the unqualified status, never a sixth status; spam rows appear only with include_spam true); test is true only on a test lead (always false unless include_test is true); no name, email, phone or message

**Request**

```json
{
  "resource": "leads",
  "action": "list",
  "params": {
    "per_page": 0,
    "page": 0,
    "source": "string",
    "since": "string",
    "include_test": true,
    "include_spam": true
  }
}
```

## `people_issue_link`

Issue (or return) the people link of the person in a Users slot: the stable slug a callback closure and a call are credited to. Idempotent: a second call returns the same slug with changed:false. The same writer the Tracked Links screen and the portal's first Done / Not a lead / Reopen use; no tracked link rows are generated. 404 not_found for an empty slot; 422 name_required unless the person has a first and a last name; 409 registry_busy when the registry could not be locked.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `user_num` | string | yes | Slot number, one to three digits, for example 007 or 7. |


**Returns**

data: &#123;user_num, slug, name, issued (true when this call created the slug)}

**Request**

```json
{
  "resource": "leads",
  "action": "people_issue_link",
  "params": {
    "user_num": "string"
  }
}
```

## `privacy_status`

Report whether the WordPress privacy eraser and exporter for Leads are registered (Tools > Erase / Export Personal Data), what they search by, the contact-details mode and counts of leads held. The eraser and exporter work on an EMAIL ADDRESS only (WordPress's own request form does the same) and are deliberately not switchable: a site must always be able to answer an erasure request, and nothing runs unless an administrator starts a request in the WordPress tool. The eraser removes each lead found with the guarded permanent delete, keeps a lead with work in flight and says so, never calls RingTonic (it lists each contact for a manual delete), and does not reach phone-only leads, the IP-block tables, the person profile or a callback row another lead also holds. leads_unmatchable counts leads whose contact details are masked or empty, which no email search can find: while it is above 0, or pii_mode is not full, every erase and export result carries the notice that nothing found does not prove nothing is held. Read-only: no name, address, number, message or lead reference.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;eraser_registered, exporter_registered, switchable (always false), search (email_only), pii_mode (full, masked or off), leads_held, leads_unmatchable, notice_shown}; leads_held counts every lead in any status (the trash and test leads included); leads_unmatchable counts the ones with a masked or empty contact value; notice_shown is whether results carry the "nothing found proves nothing" notice. Refusal: 409 module_unavailable

**Request**

```json
{
  "resource": "leads",
  "action": "privacy_status",
  "params": {}
}
```

## `qualification_get`

Read the lead qualification config as stored: whether qualification is on, the qualification form id, the questions (each with its answer options and their points, and the form field and CRM field it maps to), the tiers (id, label, minimum score), and the form field maps (which form field fills which lead field), with the schema version. Takes no params. `notes` names a stored config that a save would store differently (an older shape, or a question with no id). Shaped so the reply can be sent back to qualification_set unchanged. Never returns a lead, a contact detail or a secret.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;schema_version, qualification: &#123;enabled, fluent_form_id, questions[]: &#123;id, label, type, required, options[]: &#123;value, label, points}, fluent_field, crm_field}, tiers[]: &#123;id, label, min}}, form_field_maps: &#123;"provider:form_id": &#123;provider, form_id, enabled, map&#123;}, custom[]}}, notes[]}

**Request**

```json
{
  "resource": "leads",
  "action": "qualification_get",
  "params": {}
}
```

## `qualification_set`

Replace the qualification config a script names and nothing else, through the sanitizers the settings screen uses (the screen quietly corrects a value; this refuses it instead, with 422 invalid_qualification naming the place, and writes nothing). `qualification` names the fields to replace (enabled, fluent_form_id, questions, tiers): a field that is not named is left exactly as stored, and a named list (questions, tiers) is replaced whole, never merged item by item. `form_field_maps` replaces every map (an empty object clears them). Send the shape qualification_get returns. Refused: no block named (invalid_params), a schema_version that is not the current one (422 schema_version_mismatch), a question or tier with no id, a repeated question id, option value, tier id or tier minimum, a tier id of auto (leads.set_tier reserves it), a tier with no min, an empty tiers list, text the screen would trim or strip, a list longer than its limit (50 questions, 30 options, 10 tiers, 100 form maps), an unknown question type, a switch that is not true or false. Needs no confirm: the config sends nothing anywhere. It never re-scores a lead: a lead keeps the score and tier it has, and leads.set_tier with auto derives one lead's tier again from its stored score through the saved tiers. The public qualification form and its page cache follow the settings screen: a change to what the form prints purges cached pages.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qualification` | object | no | The fields to replace: enabled (true or false), fluent_form_id (a whole number, 0 for none), questions (a list), tiers (a list of at least one). Name only the fields to change. |
| `form_field_maps` | object | no | Every form field map, keyed provider:form_id, as qualification_get returns it; \{\} clears them all. |
| `schema_version` | integer | no | The schema_version qualification_get returned; a different one is refused so a script written for an older shape cannot write a newer one. |


**Returns**

data: the same as qualification_get (the stored config after the write) plus changed_blocks[] (qualification, form_field_maps) and notes[] (tiers or questions removed). changed is false and nothing is written when the named values equal what is stored.

**Request**

```json
{
  "resource": "leads",
  "action": "qualification_set",
  "params": {
    "qualification": {},
    "form_field_maps": {},
    "schema_version": 0
  }
}
```

## `recipients_list`

Read-only. The Users slots (u:001) and shared mailboxes (m:&lt;id>) a setting can name, with masked addresses.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;users[]: &#123;ref, name, email (masked), usable}, mailboxes[]: &#123;ref, label, email (masked), tag}}

**Request**

```json
{
  "resource": "leads",
  "action": "recipients_list",
  "params": {}
}
```

## `retention_preview`

Read-only. Count what the "blank call words after N days" job would blank, and report the setting and the last run. The job removes the spoken and written WORDS of old calls (call transcripts, voicemail words, the AI read reasons, quotes and suggested contact values, and the AI call summaries: the deal summary of a caller and the call summary of a lead) after N days, for good; STAFF NOTES ARE KEPT, byte for byte; the event rows, the leads, the call records, numbers, durations, statuses and deal values stay, and so does a row of a call still in flight. It is OFF on every site and runs only while retention_blank_words_enabled is on AND retention_blank_words_days holds a number of at least 30 (set both with leads.settings_set; turning the job on, or lowering the number while it is on, needs confirm true and leaves an audit row; turning it off is free). 180 is only a suggested figure and is never stored. This preview works while the job is off, so a number can be judged before it is saved, and it writes nothing. There is no apply operation: the daily WP-Cron event does the work, or `wp syteops leads retention blank-words --apply --yes` in a terminal. Counts only: no word, number or name.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `days` | integer | no | The number of days to preview, 30 to 3650. Default: the saved number; 422 when neither is given. |


**Returns**

data: &#123;enabled, days_saved (0 = none), days_effective (0 = the job does nothing now), minimum_days (30), suggested_days (180, a suggestion only), preview_days, would_blank: &#123;rows, fields, by_kind: &#123;kind: rows}}, in_flight (rows skipped because their call is not finished), scanned, complete (false when the count stopped at its budget: the figures are then a lower bound), last_run: &#123;last_run_at, last_complete_at (unix times, 0 = never), days, runs, rows, fields, last: &#123;scanned, rows, fields, busy, raced, complete}}}. Refusal: 422 invalid_params, 409 module_unavailable

**Request**

```json
{
  "resource": "leads",
  "action": "retention_preview",
  "params": {
    "days": 0
  }
}
```

## `ringtonic_status`

Report the RingTonic receiver's health: module/integration state, whether it is ready to receive deliveries, observe mode, delivery counters, and stored-secret fingerprints. Also the calls key (present, fingerprint, RingTonic key id), what it can read (call-logs:read and tracking-numbers read: ok, missing_scope, invalid_key, rate_limited, error, not_checked, no_key or integration_off; calls:place is never probed, because only a real call would test it) and the caller-ID number with its state (unset, unknown, not_found, calls_disabled, ready) from the last tracking-number read. Also events_required (the webhook events a site should subscribe), events_seen (when each of them last arrived signed, noted at most once a day; absent: never) and test_list (how many test-caller numbers are listed and how many are stale because the site keys changed, so they match nothing; null while the Leads module is not loaded) and call_menu (problem counts of the phone-menu wait, only those that happened, each &#123;n, at}: tags_unreadable, tag_unknown, hold_failed, hold_no_cron, hold_run_failed, hold_gave_up, held_lost, route_late; route_late also carries max_secs, the most seconds after the call's first event a decision was made, and how, cron or delivery), lines_seen (a list of &#123;uuid, name}: campaign ids and names seen on calls, with every run of 7 or more digits in a name shown as [number]) and call_email (&#123;mode: off, preview or live, counts: &#123;code: n}} of the call email's problems, closed_no_email among them (a call row closed with no email and nothing sent; it should stay absent), and closed_no_email_last_at: the time of the last one, null when none; null while the Leads module is not loaded) and call_source (&#123;mode: off or on, lines: the number of valid rows, taps_stored: the website taps kept now, calls_settled: the calls whose website source is settled and still kept (a week at most), matching: whether SyteOps matches calls now (mode on and a valid row)}: counts only, never a tap or a result) and callbacks_checklist (what callbacks and placing calls still need, one row per requirement, the same rows and words as the RingTonic: Callbacks card: key, scope callbacks or calling, ok, text, fix (what to do), where (ringtonic_card, leads_contact, users, integrations or modules), target (a field id on the Leads screen, the id of the RingTonic: calls or RingTonic: Callbacks card, syteops-leads-ringtonic-calls or syteops-leads-ringtonic-callbacks, while a wp-config constant supplies the value, or empty), blockers (the tokens that open it), waits_on (the key of the row it depends on, or empty: while that row is open so is this one, with that row's fix); states only, never a secret). Also the call email health, all additive: last_call_event_at (Unix time of the last signed delivery of a call event, never form.submitted or a test send; null until one), last_error_at (Unix time a handler threw on a signed delivery; null if never; the unverified "Not configured" error is not stamped), queue (&#123;queued: call email rows waiting, overdue: those more than 120 seconds past their due time or claimed more than 600 seconds ago (the watchdog's rule), oldest_age: seconds since the oldest waiting row was written}: counts only, capped at 5000 rows), watchdog_beat_at (Unix time the watchdog last ran; null if never) and cron_alive (the judge that decides whether the phone-menu wait may start: false means WP-Cron is not running the watchdog; null while the Leads module is not loaded). A stale cron cannot email on its own, because the watchdog is what sends; a deactivated plugin shows only as a failing GET/HEAD probe of the receiver. Also spam_withheld (&#123;total: calls the spam block has withheld on this site, last_at: the ISO time of the latest, today: withheld on the current site day, daily_email: off, no_admin or ready, the state of the `call_spam_daily` email to the call admin, last_sent: the unix time of the newest daily email or 0, last_result: sent, failed, skipped or never for the newest finished day that had calls}: counts, times and state words, never a caller; the count is kept whether or not the email is on). Also alerts (&#123;overdue, errors, send_failed, quiet, receiver_key (any of the three RingTonic keys, the webhook signing secret, the API key and the calls key, was there once and now reads unset or undecryptable: for the webhook secret a signed delivery arrived, for any of them an earlier check of this alert saw it readable; a key cleared on purpose (the Leads screen's remove box, or `wp syteops systems-api set` with a JSON null) is forgotten, and evidence from before that clear no longer counts; receiver_key_slots lists the slot names now lost, never a value; receiver_key_unsure_slots those of them known only from a record (a signed delivery), never seen readable by the alert, whose email claims no certainty; it works with call emails off): each off (its switch), no_admin (on, nobody who can be emailed), watching (on, nothing wrong), held (a problem is open and its email has not gone: outside the window, a no-calls problem on a weekend with its weekend switch on, or being retried), held_gap (open and waiting out the 6-hour gap since that kind's last email, or its 3-a-day cap), stuck (its send claim has sat unsettled for over an hour), sent (its email went and the problem is still open) or gave_up; window: always or business; admin_ready: whether the call admin can be emailed; open_incidents: how many problems are open; last_alert_at: the unix time of the newest alert email or null}: the failure alert emails to the call admin, switched by call_alert_overdue, call_alert_errors, call_alert_send_failed, call_alert_quiet, call_alert_quiet_weekends (leaves Saturday and Sunday, site time, out of the no-calls hours and holds that email until Monday) and call_alert_receiver_key (booleans, default false), call_alert_window (always or business, default always) and call_alert_quiet_hours (24 to 720, default 72) through leads.settings_get and leads.settings_set; state words, counts and times only). Also crm_push_alert (&#123;enabled: the `crm_push_alert` switch, boolean default false, set through leads.settings_get and leads.settings_set, state: off, no_admin, watching, waiting or held_cap, admin_ready: the call admin can be emailed, waiting: alerts not yet sent, last_alert_at: the unix time of the newest alert or null, last_alert_ref: the form entry number of the newest alert or an empty string, alerts_sent: a count, last_failure_reason: one word from a fixed list or an empty string, last_failure_at: a unix time or null, dropped: how many failures were never alerted because the 200-mark ledger could not yet evict one}: the one email to the call admin when a lead fails to reach RingTonic for good, with no personal data; it tells them and does not retry or fix the lead; switching it off gives up the alerts still waiting). Also contact_push (&#123;failed, queued, without_contact_id}: pushes that ended failed (send them again with leads.rt_contact_resend), pushes still queued, and leads with no RingTonic contact id, which is not the same as a failed push because a call binds its lead later; counts only), attention ([&#123;key, text}]: what on the push side needs a person, built from crm_push_alert, contact_fallback and contact_forms of the same read, such as crm_alert_no_admin when the failure alert is on and no call admin can be emailed; empty when nothing does; counts and words only), contact_forms (&#123;checked, forms[]: &#123;form_id, form_missing, stale[]: &#123;slot, field}, name (unmapped, stale or an empty string)}}: the RingTonic contact map of each switched-on form against the live fields of the form; checked is false when the forms could not be read; slot words and field keys only), contact_fallback (&#123;enabled: the `ringtonic_contact_fallback` switch, boolean default false, turned ON through leads.settings_set with confirm:true and OFF without it, cap: the `ringtonic_contact_fallback_cap` entries per hour, integer 1 to 200 default 20, queued, sent, failed, skipped: counts of the last 30 days, capped_this_hour: entries refused by the cap this hour, last_attempt_at: a unix time or null, last_reason: one word or an empty string}: the RingTonic contact sent from the stored form entry when no lead could be saved for it, never for a held, spam, test or internal entry; counts and times only, no personal data). Also unlisted (&#123;mode: default, admin or ignore, the `call_email_unlisted` setting for a call on a campaign with no phone line row, effective: admin only when mode is admin AND the call admin can be emailed, ignore only when mode is ignore AND call emails are Live AND at least one line row exists, else default (so mode admin or ignore with effective default is the fallback), notice: off, no_admin or ready, the state of the `call_email_unlisted_notice` email, seen_count: campaigns noted (at most 50), last_seen_at: the ISO time of the newest sighting or an empty string, admin_ready: the call admin can be emailed, lines_unbound: [&#123;row, name (long digit runs masked), state (bindable, no_id_seen, several_ids, id_claimed or duplicate_name), ids, uuid}] the phone line rows with a name and no campaign id (apply with leads.call_lines_bind), lines_autobind: the call_email_lines_autobind switch, last_autobind: &#123;row, at} of the last bind it made or null}: the phone line rows' own names (the campaign name each waits for, every run of 7 or more digits masked as [number]) and a bindable row's campaign id in lines_unbound; everything else is state words, counts and times, never a phone number or a caller). Also landing_path (&#123;enabled: whether the Landing page row of call emails is on (call_email_landing_path, boolean, default false, through leads.settings_get and leads.settings_set), last_shown_at: the unix time a Landing page row last went out in a real call email, set once a message was taken for a recipient and never when it was only built or refused, null if never}: a switch and a time, never a path; a Test or Preview email does not set it). Also ai_summary (&#123;enabled: the AI summary switch (call_email_ai_summary), provider: ready or none (the Leads AI area can run), today_count and cap: the AI summaries asked for today and the daily limit (call_email_ai_summary_cap), skipped_today: calls the limit skipped today, last_ok_at: unix time or null, last_error_reason: a reason word or null, notice_today: none, claimed, sent, failed or no_admin (the once-a-day email to the call admin when the limit skipped calls)}: counts, times and words, never a call, a number or the AI text). Never returns a secret value.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `probe` | boolean | no | true re-checks the calls key now with two reads (GET /call-logs and GET /tracking-numbers, which also refreshes the caller-ID lookup), at most once a minute per key (a repeat returns the last check). Default false: the last check of the current key. |


**Returns**

data: &#123;leads_module_active, integration_enabled, receiver_ready, observe_mode, stats:&#123;counts,last_received_at,last_event,last_status,key_form}, api_key_present, api_key_fingerprint, webhook_secret_present, webhook_secret_fingerprint, calls_api_key_present, calls_api_key_fingerprint, calls_api_key_id, calls_scopes:&#123;checked_at, call_logs_read, tracking_numbers_read, calls_place}, caller_id:&#123;number, state}, events_seen:&#123;event: ISO time}, calls_recorded_check:&#123;recorded, transcript_last_seen_at (ISO time or empty), note (transcripts_while_off when a written-down call arrived while Record calls is off, else none)}, events_required:[event], test_list:&#123;entries, stale}|null, call_menu:&#123;code: &#123;n, at}}, last_call_event_at:int|null, last_error_at:int|null, queue:&#123;queued, overdue, oldest_age}, watchdog_beat_at:int|null, cron_alive:bool|null, callbacks_checklist:[&#123;key, scope, ok, text, fix, where, target, blockers, waits_on}], spam_withheld:&#123;total, last_at, today, daily_email, last_sent, last_result}, alerts:&#123;overdue, errors, send_failed, quiet, receiver_key, receiver_key_slots:[webhook_secret|api_key|calls_key], receiver_key_unsure_slots:[webhook_secret|api_key|calls_key], window, admin_ready, open_incidents, last_alert_at}, unlisted:&#123;mode, effective, notice, seen_count, last_seen_at, admin_ready, lines_unbound, lines_autobind, last_autobind}, landing_path:&#123;enabled, last_shown_at}, ai_summary:&#123;enabled, provider, today_count, cap, skipped_today, last_ok_at, last_error_reason, notice_today}, contact_fallback:&#123;enabled, cap, queued, sent, failed, skipped, capped_this_hour, last_attempt_at, last_reason}, plugin_version, leads_module_version}

**Request**

```json
{
  "resource": "leads",
  "action": "ringtonic_status",
  "params": {
    "probe": true
  }
}
```

## `rt_catchup`

Send what did not reach RingTonic. A preview by default: counts per category and lead ids and references, from this site's records only, with nothing sent. Categories: spam_marks (a spam lead whose call was never marked junk; only while ringtonic_spam_mark_call is on), call_status (the lead's first call: Qualified or Customer sets it to qualified, Unqualified to not_qualified, and one call tag names the lead status; New and Contacted leave the call status alone; a lead whose status was set by Reconcile is skipped), other_calls (the same for repeat calls and our own callback calls, counted per call; a callback call is never junk; no date limit), contact_stage (a contact whose RingTonic stage is not the lead's status), contact_push (contact pushes that ended failed) and test_tags (test-call tags that failed; only while ringtonic_test_tag_call is on). A call status set by someone in RingTonic, and junk, are never overwritten: they are listed as conflicts. Applies only with dry_run:false AND confirm:true (JSON booleans): it queues one batch of at most 10 through the existing jobs, books the rest one batch a minute under one run code, and stops on a rejected Site key or a missing call-log permission. A second apply finds nothing already done.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `dry_run` | boolean | no | Default true: preview only. JSON false (with confirm true) to send. "false", 0 and other spellings are refused 422. |
| `confirm` | boolean | no | JSON true; required with dry_run false. |


**Returns**

data: &#123;dry_run, preview: &#123;ready, blocked, blocked_message, older_scope_refusals: [&#123;scope, at}], total_to_send, categories: &#123;spam_marks|call_status|other_calls|contact_stage|contact_push|test_tags: &#123;enabled, to_send, status_changes, tag_only, queued, tried, conflicts, skipped: &#123;reason: n; no_call_id counts calls with no stored RingTonic uuid}, items: [&#123;id, ref}] (other_calls: [&#123;id, ref, call: repeat|callback}]), conflict_items: [&#123;id, ref, rt}], skipped_items: &#123;reason: [&#123;id, ref}]}}}, run: &#123;code, state, stop, stop_message, started_at, last_at, queued: &#123;category: n}, results: &#123;category: &#123;word: n}}} or null}, applied?: &#123;ok, code, message, run, queued: &#123;category: n}, remaining, state}}; changed is true when an apply queued anything. 409 confirmation_required (dry_run false without confirm), 409 off, key_rejected, scope:call-logs or busy (nothing queued), 409 module_unavailable, 422 invalid_params.

**Request**

```json
{
  "resource": "leads",
  "action": "rt_catchup",
  "params": {
    "dry_run": true,
    "confirm": true
  }
}
```

## `rt_changes`

List the status changes a RingTonic stage change made or held on leads, oldest first, one row per recorded change (newest 20 per lead). applied is true when the status was changed and false when the change was held (a stage change with no time only moves a lead forward). The row carries the lead ref, the status before (from) and asked for (to), the RingTonic event id (rows sharing one event id are one event that reached several leads), the event time (at, null when the event had none) and when SyteOps recorded it (seen). To put a status back so RingTonic follows, use the status menu on the Leads screen with the row's from (a person's change is pushed to RingTonic); leads.set_status changes SyteOps only and needs the lead id, which these rows do not carry (leads.list maps ref to id). A held move (applied false) leaves SyteOps at from while RingTonic is at to. Also records the move to Qualified a lead.qualified delivery made; an admin screen change and leads.set_status are not recorded here; every status change by anyone is in status_log on leads.get. Paging: above 2000 matching leads the answer is a prefix ordered by each lead's latest change, so a pager restarting at the last row's time can skip older entries of leads not yet read; more than limit rows in one second cannot be paged past (raise limit). Carries no names, phones, emails or lead ids.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `since` | string | no | Only changes SyteOps recorded at or after this time (compared with when the change was recorded, not the lead's creation; inclusive to the second, so a pager dedupes on ref + event_id). A date or datetime, UTC unless it names a zone; a value that is not a date is 422 invalid_since. |
| `limit` | integer | no | Most rows to return, 1 to 500 (default 200); a value outside that range is clamped to it. |


**Returns**

data: &#123;rows[]: &#123;ref, from, to, applied, event_id, at, seen}, count, truncated}; at and seen are ISO 8601 UTC, at is null when the event carried no time; truncated is true when more rows matched than limit

**Request**

```json
{
  "resource": "leads",
  "action": "rt_changes",
  "params": {
    "since": "string",
    "limit": 0
  }
}
```

## `rt_contact_resend`

Send again: put a lead's FAILED contact pushes to RingTonic (the ones whose retries ran out) back in the queue with a fresh set of attempts. The submission keeps its external id, so RingTonic still treats a repeat as the same contact. This sends the lead's contact details to RingTonic again, so it needs confirm:true; without it the answer is 409 confirmation_required with the number of failed pushes and nothing is changed. Only failed pushes are touched, never sent, partial, skipped or queued ones; a test lead and a lead marked spam in SyteOps are refused. leads.ringtonic_status contact_push counts the failed pushes a resend can send (the same rule). A lead hidden from the caller by the never-rang or Likely Spam hide answers exactly as a missing one (404 not_found), before any write.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |
| `confirm` | boolean | no | JSON true; required to resend. |


**Returns**

data: &#123;id, failed (the lead's failed pushes), reset (put back in the queue), busy (left alone because an attempt was running)}; changed is true when any push was reset. 409 confirmation_required (data: &#123;id, failed}), 409 nothing_to_send, 409 test_lead, 409 spam_lead, 404 not_found, 409 module_unavailable.

**Request**

```json
{
  "resource": "leads",
  "action": "rt_contact_resend",
  "params": {
    "id": 0,
    "confirm": true
  }
}
```

## `set_name`

Rename a lead that is in the New Leads list (status New, not held, not a test lead), through the same contact write a Callbacks "Edit Contact" uses: the name is stored as one a person confirmed (a caller-ID or AI name never replaces it), RingTonic's contact is updated shortly after when RingTonic is on, and the automation and CRM webhooks that already received the lead get a contact_updated message. PREVIEWS BY DEFAULT: without dry_run false it checks everything and answers would_save (or unchanged), writing and sending nothing. Only the name changes, split at the first space into first and last name; a name cannot be cleared. expect_name is the name you are replacing (an empty string when the lead has none): when the stored name is no longer that, nothing is written (409 name_changed). So a dry run also confirms or denies a guessed name for a lead id (would_save or unchanged versus 409 name_changed), for an API key and the MCP too: a narrower check of the same kind as leads.create's duplicates (owner decision 2026-12-09: kept as is). Needs contact details stored in full (pii_mode full), else 409 contact_details_not_full. The reply carries the saved name only; a refusal carries no name. A lead hidden from the caller by the never-rang or Likely Spam hide answers exactly as a missing one (404 not_found), before any write or dry run. The new name is not written to a callback row hidden from the caller.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `lead` | integer | yes | Record id, digits only. |
| `name` | string | yes | The new name: plain text, spaces collapsed, 1 to 200 characters; the first word and the rest may each be at most 100 characters. Empty or only spaces is 422 name_required. |
| `expect_name` | string | yes | The name the lead holds now as you read it (an empty string when it has none), compared with spaces collapsed. |
| `dry_run` | boolean | no | JSON false writes. Left out or true: a preview that writes and sends nothing. |


**Returns**

data: &#123;lead, result (would_save, saved or unchanged), dry_run, name}; changed is true only for saved. Errors: 404 not_found, 409 not_in_new_leads / name_changed / busy / contact_details_not_full / module_unavailable, 422 name_required / name_too_long / invalid_name / invalid_params.

**Request**

```json
{
  "resource": "leads",
  "action": "set_name",
  "params": {
    "lead": 0,
    "name": "string",
    "expect_name": "string",
    "dry_run": true
  }
}
```

## `set_retained_profit`

Set or clear a lead's retained profit: the business's own bookkeeping figure of what was kept on the lead, in the currency's smallest unit, SIGNED (a loss is negative, up to the same cap as the deal value; a decimal is refused, never rounded). Send retained_profit_cents to set it, or clear true to remove it (exactly one of the two; both or neither is 422 invalid_params). It is stored beside the deal value but separately: it is never sent to RingTonic, never replaces the deal value there, fires no deal value webhook, and appears on no portal page (not New leads, Callbacks or the person page). It SHARES the lead's currency with the deal value: currency left out uses that shared currency (else the site default); a currency other than the one a stored deal value holds is 409 currency_conflict, and the shared currency is removed only when neither value remains. It is also a column at the end of the Leads CSV export and a field on leads.get, leads.list and leads.export. A lead that is not found is 404 not_found. A lead hidden from the caller by the never-rang or Likely Spam hide answers exactly as a missing one (404 not_found), before any write.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |
| `retained_profit_cents` | integer | no | Amount in the smallest currency unit (cents), a whole number. |
| `currency` | string | no | ISO 4217 code; left out uses the currency the lead already holds, else the site default. |
| `clear` | boolean | no | JSON true removes the retained profit; send it instead of retained_profit_cents. |


**Returns**

data: &#123;id, retained_profit_cents, retained_profit_currency}; both are null after a clear; changed is false when the lead already held that value. Errors: 404 not_found, 409 currency_conflict / module_unavailable, 422 invalid_params / invalid_retained_profit (not a whole number inside the cap) / invalid_currency.

**Request**

```json
{
  "resource": "leads",
  "action": "set_retained_profit",
  "params": {
    "id": 0,
    "retained_profit_cents": 0,
    "currency": "string",
    "clear": true
  }
}
```

## `set_status`

Set a lead's pipeline status (New/Contacted/Qualified/Unqualified/Customer). The change is pushed to RingTonic like a person's change where the RingTonic integration is on; a caller copying RingTonic's own stage into SyteOps (the reconcile) sends from_ringtonic true, which records it as inbound so it does not echo back. expect (optional) is the status the caller read: when sent and the lead's stored status differs, the call is 409 stale and nothing is written; it compares the status only, never the spam mark (a lead marked spam since the read still has the status unqualified). A test lead's status cannot be changed (409 test_lead). Optionally also sets the lead's deal value (value_cents, in the smallest currency unit, plus an optional ISO 4217 currency — defaults to the site's configured deal currency). Spam is a reason on the Unqualified status, never a sixth status: reason spam marks the lead spam (status must be unqualified or left out; any other status with reason spam is 422 invalid_reason_status), and reason with an empty string removes the mark and leaves the lead Unqualified (with no status sent it changes nothing on a lead that is not Unqualified). A call that sends no reason behaves exactly as before: a move to any other status removes a spam mark, and unqualified on a spam lead keeps it. not_spam is accepted and changes nothing; sending it with a reason is 422 reason_conflict. A spam mark or its removal is recorded exactly like a plain status move (pushed, or inbound with from_ringtonic true), and the RingTonic echo of a stage it sent keeps the mark. A test lead cannot be marked spam (409 test_lead); another request holding the lead is 409 busy, and a lead that moved under the call is 409 state_changed. A read-only key cannot call this operation (403 read_only_key). A lead hidden from the caller by the never-rang or Likely Spam hide answers exactly as a missing one (404 not_found), before any write. A Spam mark on a visible lead leaves its callback rows hidden from the caller as they are.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |
| `status` | string | no | The pipeline status (new, contacted, qualified, unqualified or customer). Required unless reason is sent, where it may be left out or be unqualified. |
| `reason` | string | no | spam marks the lead spam; an empty string removes the mark. Any other word is 422 invalid_reason. Leave the param out to keep the old behavior. |
| `not_spam` | boolean | no | Accepted for clients that state they are not marking spam; changes nothing. |
| `expect` | string | no | The status the caller read (an empty string for a lead with no status). When sent and the stored status differs, 409 stale and nothing is written. It compares the status only, never the spam mark. Left out, the call is not stale-checked. |
| `from_ringtonic` | boolean | no | JSON true when the status is RingTonic's own (the reconcile): recorded as inbound, never pushed back to RingTonic. Left out or false, the change is pushed like a person's change. |
| `value_cents` | integer | no | Amount in the smallest currency unit (cents), a whole number. |
| `currency` | string | no |  |


**Returns**

data: &#123;id, status, label, reason (spam, or an empty string: the lead's reason after the call), deal_value_cents?, deal_currency?}; 409 stale (expect differs from the stored status), 409 test_lead, 409 busy, 422 invalid_expect; a deal value in a currency other than the one a stored retained profit holds is 409 currency_conflict (the currency is shared)

**Request**

```json
{
  "resource": "leads",
  "action": "set_status",
  "params": {
    "id": 0,
    "status": "string",
    "reason": "string",
    "not_spam": true,
    "expect": "string",
    "from_ringtonic": true,
    "value_cents": 0,
    "currency": "string"
  }
}
```

## `set_test`

Mark existing leads as tests (test: true), or take a mark made this way off (test: false). A marked lead is hidden from every report, count, export and client list (include_test brings it back), and nothing more is sent for it (no RingTonic push, webhook, CRM or email); nothing already sent is recalled, and a spam mark already in RingTonic stays there. Its callback row is closed when no real lead is left on it, and reopened when the mark comes off. A lead born a test (leads.create test, a signed RingTonic test, the test-caller list) can never be unmarked (result born_test). A mark needs confirm:true: without it the answer is 409 confirmation_required with data.preview, one &#123;id, result, row_closed, kept_rt_spam} per id, and nothing is written. An unmark needs no confirm. Every change leaves a lasting record. The ledger is never touched. A lead hidden from the caller by the never-rang or Likely Spam hide answers invalid, as a missing id does, and is not written; a Test mark on a visible lead leaves its callback rows hidden from the caller as they are. A preview's row_closed leaves out a row hidden from the caller, as the write does.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `ids` | array | yes | Lead ids, 1 to 50, as JSON integers or digit strings. |
| `test` | boolean | yes | JSON true to mark, false to unmark. "true", 1 and other spellings are refused 422. |
| `confirm` | boolean | no | JSON true; required when test is true. |


**Returns**

data: &#123;test, results: [&#123;id, result (applied, unchanged, born_test, invalid, busy or failed), row_closed, kept_rt_spam}]}; changed is true when any lead was applied. 409 confirmation_required (data: &#123;test, preview}), 422 invalid_params

**Request**

```json
{
  "resource": "leads",
  "action": "set_test",
  "params": {
    "ids": [],
    "test": true,
    "confirm": true
  }
}
```

## `set_tier`

Set a lead's tier by hand to one of the site's configured tiers (for example to park a vetted lead as Cold), or give it back to scoring. A hand-set tier is kept: a later re-score still updates the lead's score and answers but never changes its tier or label, and sends no tier change to the CRM or automation webhook. tier is a configured tier slug exactly as the site defines it (an unknown one is 422 invalid_tier, which lists the valid slugs), or the word auto: it clears the hand-set mark and derives the tier from the stored score again (a lead that was never scored ends with no tier). Only the last hand-set is recorded (who and when); there is no tier history. Writes the same tier and tier label that scoring writes, so every reader of the tier shows it. A lead that is not found is 404 not_found. A lead hidden from the caller by the never-rang or Likely Spam hide answers exactly as a missing one (404 not_found), before any write.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |
| `tier` | string | yes | A configured tier slug, or auto. |


**Returns**

data: &#123;id, tier, tier_label, tier_manual}; tier and tier_label are null when auto leaves an unscored lead with no tier; tier_manual is true after a hand-set and false after auto; changed is false when the lead already held that tier by hand

**Request**

```json
{
  "resource": "leads",
  "action": "set_tier",
  "params": {
    "id": 0,
    "tier": "string"
  }
}
```

## `settings_get`

Read the Leads settings as the code uses them (the effective value `wp syteops leads setting get` prints), with each key's type, whether it may be written, and whether it is masked. A webhook address (masked) reads '' when empty and '[set]' otherwise; it is never returned. The internal visitor mark (internal_param, internal_cookie, internal_cookie_value, internal_header, internal_header_value) reads the same way, with masked: true, to an API key, an Application Password or the MCP bridge; a person signed in sees it. pii_mode is the mode in force, through the syteops_leads_pii_mode filter the contact-details writers apply. `notes` names a key stored in an older shape, or the stored pii_mode when a filter overrides it. Never returns a RingTonic secret (they are not settings).

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `keys` | array | no | Only these setting keys (default: all). An entry that is not a string is 422 invalid_params; an unknown key is 422 unknown_setting. |


**Returns**

data: &#123;settings: &#123;key: value}, keys: &#123;key: &#123;type, writable, masked, egress, confirm}}, notes: &#123;key: note}}. egress: the key decides where lead data is sent. confirm: changing it on leads.settings_set needs confirm: true (pii_mode, ringtonic_store_call_summary, ringtonic_call_status_inbound and every egress key; ringtonic_contact_internal only when set to push).

**Request**

```json
{
  "resource": "leads",
  "action": "settings_get",
  "params": {
    "keys": []
  }
}
```

## `settings_set`

Set one or more Leads settings in one write, all or nothing, with the settings screen's own rule for each key (the same table `wp syteops leads setting set` uses): a value the screen would quietly correct is refused. Keys are applied in the screen's order, so consent_mode lands before consent_cookie. Refused with 422 and nothing written: an unknown key (unknown_setting), ringtonic_noabort and call_test_numbers (screen_only_setting: .htaccess; phone numbers go through test_callers_set), a RingTonic secret by any name (secret_setting: secrets are never written through this API; set them from a terminal with `wp syteops systems-api set --stdin`), a value the rules refuse (invalid_setting). A change to pii_mode (how contact details are stored) or to a key that decides where lead contact details are sent (crm_webhook_url, automation_webhook_url, recipient_emails, email_reply_to, callbacks_summary_slots, callbacks_reminder_slots, callbacks_weekly_slots, callbacks_reminders_enabled, callbacks_deal_summary_enabled, call_email_mode, call_email_voicemail, call_email_missed, call_email_answered, call_email_summary, call_email_ai_summary, call_email_follow_up, call_email_admin, call_email_admin_copy, call_email_never_rang, call_email_default, call_email_never_rang_default, call_email_lines, call_email_lines_autobind, call_page_link), or turns on a switch that sends lead details off-site (automation_webhook_enabled, automation_webhook_change_events, manual_leads_notify, callbacks_ai_reads_enabled (each call's transcript goes to the Leads AI provider), crm_webhook_enabled, qualification_crm_send, hot_warm_crm_send, email_instant_enabled, email_periodic_enabled, ringtonic_contact_forms, ringtonic_contact_field_names, ringtonic_contact_internal=push, ringtonic_contact_fallback=true: it sends the contact of a form entry that got no lead to RingTonic, never for a held, spam, test or internal entry, call_email_unlisted=admin: it sends the whole team mail of a line whose row name is mistyped or renamed to the call admin alone; call_email_unlisted=ignore: a call on a campaign with no row makes no lead and tells nobody, lead_messages_enabled: what people wrote or said is added to new-lead emails and the CSV export), or changes ringtonic_store_call_summary, or turns on ringtonic_call_status_inbound (a call's status set in RingTonic then changes lead statuses), needs confirm:true (409 confirmation_required, naming the keys); resending the current value does not; turning automation_webhook_enabled, automation_webhook_change_events, manual_leads_notify, callbacks_ai_reads_enabled, qualification_crm_send, hot_warm_crm_send or lead_messages_enabled off needs none. lead_messages_enabled (bool, default true; also switches.set lead_messages; an import or a restore keeps this site's value) keeps each form comment, voicemail's words and Add-lead note on its lead, dated, for staff, only while contact details are stored in full; off hides them and keeps what is saved; no Manage read returns the message text. qualification_crm_send (bool, default true) and hot_warm_crm_send (bool, default false) are Label leads 'Tell my CRM' for scoring by points and for the Hot and Warm rule: on, each labeled lead is sent to the CRM and automation webhooks that are set; an import or a restore keeps this site's values. ringtonic_contact_fallback_cap (1 to 200, default 20, no confirm) is the most entries sent that way per hour; ringtonic_contact_fallback (bool, default false) is the switch; turning it off needs none and drops what is queued without an alert. call_email_unlisted (default, admin or ignore, default default) decides what happens to a call on a campaign that matches no line row, by campaign id else exact name: admin tells the call admin alone with the number hidden (the call is still a lead; confirm:true to set it, none to set it back); ignore makes the call no lead and tells nobody, exactly like a line row marked Not a lead and Tell nobody, for a call that names a campaign (a call that names none stays a lead), is refused while there is no line row at all, needs confirm:true like admin, and is for one RingTonic account shared by two sites, and call_email_unlisted_notice (bool, default false, no confirm) emails the call admin once for each such campaign, its name only. call_email_landing_path (bool, default false, no confirm) adds one Landing page row to every call email: the path only of the page the caller landed on (no website name, port, login, query or fragment; plain text, never a link; at most 300 characters, cut at a path segment with an ellipsis or the row left out), from the phone system's own visit record; a path with an email address, an @, 7 or more number characters in a row once whatever sits between them (spaces, dashes, dots, slashes, brackets and the like) is taken out, or a session or login token (a ; path parameter, a UUID, a JWT or another random-looking string) leaves the row out whole, so a phone, card or social security number does not show, Test and Preview emails show /sample-landing-page/, Masked contact details still show it, and turning it off stops reading and showing it and removes every path already kept in queued, finished and side call rows. Form emails are not changed. call_email_trace_rows (bool, default false, no confirm) adds Referrer, Call ID and Call SID rows to the answered-call email and a Referrer row to the call summary email; the referrer is that call's own, as scheme, host and path only (no login, port, query or fragment, http and https only, a path that looks personal left out, at most 300 characters), Test and Preview emails show https://example.com/sample-referrer/, and turning it off removes every referrer already kept. manual_leads_notify (default false) lets leads added by hand send the new-lead email and the automation webhook; manual_lead_sources and manual_lead_campaigns are &#123;label: display name} maps (at most 50 rows, labels already lowercase, names 1 to 80 characters of text), refused whole on any bad row; a JSON list (keys exactly 0 to n-1 in order, so also &#123;"0": "Zero"}) is refused, while other digit-only labels (&#123;"1": "One"}) are stored as labels, and a stored list that cannot be read is reported by leads.settings_get as the default list the forms use, with a note. automation_webhook_change_events (default false) turns on the status_changed and deal_value_changed events to the automation webhook; a site that never set it sends neither. automation_webhook_enabled is never stored on with no automation_webhook_url: a never-saved switch reads on only with a URL, turning it on with no usable URL stored or sent in the same write is always refused (invalid_setting, nothing written), even when it already reads on; leaving the switch unnamed is never refused, and clearing the URL alone stores it off (the settings screen, which posts the switch on every save, stores it off quietly instead); naming it on on a never-saved site that already reads on still needs confirm. The confirm is one explicit step for every caller, not a role check. The call email keys name people by reference only, a Users slot (u:001) or a shared mailbox (m: and its id from mailboxes.list), never an address: call_email_default is a list of them, call_email_admin and call_test_inbox one each; anything but such a reference, a list naming one twice, a call_email_admin or call_test_inbox slot with no email address, an unknown mailbox id, and call_email_mode live without a call_email_admin who has one, are refused (invalid_setting). call_email_voicemail, call_email_missed and call_email_answered decide which calls are emailed, call_email_summary (default false) whether a transcribed call with no voicemail is emailed with the phone system's summary (decided when the transcript arrives; changing it needs confirm:true), call_email_ai_summary (default false) asks the Leads AI provider for a short summary of a transcribed call that came with none, at send time and at most once per call (the call's words go to the provider with the caller-ID name, phone numbers, emails, links and street addresses taken out first where they can be recognized, so a detail said aloud in another way may still go; only while contact details are stored in full, never for a test call; changing it needs confirm:true), call_email_ai_summary_cap (1 to 500, default 25, no confirm) is the most of those a site day, and call_email_follow_up (default true) whether one follow-up goes when a voicemail, or its transcript, arrives after the call's email went (within two days, at most one per call, by the voicemail email's rules), so changing one in either direction needs confirm:true. call_email_admin_copy (default false) also sends every Live call email to the call admin (never a private direct line, a line that tells nobody or a test call); changing it needs confirm:true. call_email_lines is the whole list of line rows (at most 50, [] clears it), each &#123;uuid, name, label, tell, to, lead, direct}: uuid or name, and tell (list, default or nobody), in every row; label up to 60 characters; to a list of references, only with tell list; lead yes (default), no or menu (decided by the phone menu); direct a boolean (a private direct line, never a lead). One row with another key, or with a value that would be stored differently, refuses the whole list (invalid_setting); a direct or menu row needs tell list. call_page_link (default empty: no button) is the https address, holding &#123;call_log_id}, behind the call email's Open the call page button; anything with a login or over 500 characters is refused, a blank clears it, a site filter's address wins over it, and changing it needs confirm:true. call_test_inbox (the one slot or mailbox a test caller's emails go to) is egress and needs confirm:true; settings_get returns call_test_numbers as &#123;last4} rows only. form_test_enabled (default false, no confirm) allows `wp syteops leads form-test-link` to make signed form test links (no Manage operation makes one: a link is a secret); turning it off stops new links only, a link already made works until it expires, and an import or a restore keeps this site's value. form_test_route_all_mail (default false; confirm:true to turn it on, none to turn it off) sends every wp_mail() of a signed form test submission to the test inbox only. A submission means a Fluent Forms, Contact Form 7, WPForms or Gravity Forms submit, or one the site's code names through the syteops_leads_form_test_is_submission filter (a custom wp_mail() form is NOT covered without it); every other request is untouched. The mail goes with [TEST] and no other recipient, and nothing is sent when no inbox resolves (counted in leads.internal_status); mail sent later by cron or a queue is not covered; an import or a restore keeps this site's value. form_call_back_mode (default off, no confirm) is off, preview (the call back link in a form email goes to the call admin's copy only) or live (to every copy that goes to one team member who may call); any other value is refused, and an import or a restore keeps this site's value. form_sent_to (default off, no confirm) is a true or false switch for the sent-to line in a form email, on or off; an import or a restore keeps this site's value. hot_warm_enabled and hot_warm_subject_enabled (default off, no confirm) switch the Hot/Warm rule and its subject mark; hot_warm_rule and hot_warm_subject are objects that must carry every key exactly as settings_get prints them, and a pattern that cannot run is refused; they are one form's rule. hot_warm_more_rules (default [], no confirm) is the whole list of further forms' rules, at most 9, each &#123;rule, subject} in those two shapes, one rule per form (the first form's included); [] removes them all. An import or a restore keeps this site's values. call_source_mode (default off, no confirm) is off or on: on keeps the website taps on the numbers in call_source_lines, only when the visitor has agreed to analytics (a call on a listed campaign gets a Likely website source row in its call email); call_source_lines (default [], no confirm) is the whole list of rows (at most 10, [] clears it), each &#123;number_last10, campaign_uuid, window}: exactly 10 digits, a phone campaign id, and 30 to 900 seconds; a number twice, a row with another key or a value that would be stored differently refuses the whole list (invalid_setting); an import or a restore keeps this site's values. portal_lead_delete and portal_test_caller (default false, no confirm): let portal people delete a New lead (15-minute Undo) and offer Test Caller. new_leads_reconcile_enabled (default true, no confirm) offers Reconcile on the portal New Leads card: a previewed, confirmed step that sets a status on New leads whose callback was closed and on older New leads with no open callback, deleting nothing; off, the card draws no control and its routes refuse. internal_skip_marked (default false; confirm:true to turn it on, none to turn it off) records NO SyteOps lead and queues no RingTonic contact for a browser marked by the internal cookie or query parameter (never by user agent; staff stay under internal_form_submissions; signed form tests are never dropped); the form plugin still saves its entry and sends its own emails, drops are counted in leads.internal_status, and an import or a restore keeps this site's value. internal_signal_cookie (default false, no confirm) sets the readable syteops_no_count=1 cookie for marked and form-test browsers, for the site's analytics code. open_leads_hide_tap_only (default false, no confirm) leaves leads that are only taps off the portal New Leads list and counts and the Kitchen running card; stored leads and wp-admin are unchanged. spam_suggest_call_no_menu (default true since 2026-12-16; a site that saved false keeps it; no confirm) turns on the suggest-only rule that lists New calls which left the phone menu with no choice and nobody answered (leads.spam_suggestions); it marks nothing. spam_suggest_vm_max_seconds (0 to 120, default 10) is the longest voicemail with no words that rule still lists. call_no_choice_tag (1.8.040; string, default blank = off; no confirm; per site, never imported) names the tag the phone menu adds only when the caller pressed nothing (for example no-ring): such a call counts as no choice for that rule and its call email says Phone Menu: Main Menu; routing is unchanged. Stored in lower case; 3 to 40 of a-z, 0-9 and hyphens with fewer than 7 digits; lead, not-lead, to-*, menu-* and picked-up are refused (422 invalid_setting, nothing saved). call_email_never_rang_nobody (1.8.043; bool, default false; no confirm; an import or a restore keeps this site's value) sends no email about a call that never rang anyone (a private direct line keeps its routing): it changes only mail, never who sees or opens those leads or callers, and the people stored in call_email_never_rang_default are kept as saved. leads_catch_never_rang (off, shadow or on, default off; setting on needs confirm:true, off and shadow none; an import or a restore keeps this site's value) is the catch stage for never-rang calls on phone-menu lines: shadow only records which never-rang leads it would hold and counts them in the daily note, and holds, hides and sends nothing; it records only while spam_suggest_call_no_menu is on and call emails are not Off. on (1.8.045) holds a new call that left the menu with no choice and rang nobody: no lead email, automation, Kitchen, webhook, CRM or RingTonic push and no lead count, until something shows the caller is real or its call email judges it likely spam (then it stays held); nothing is deleted; it acts only while call emails are Live, spam_suggest_call_no_menu is on and call_email_never_rang_default names someone; leads.stats shows caught. open_leads_hide_spam_suggested (default false, no confirm) also leaves the leads those rules list off the portal New Leads list and counts and the Kitchen running card. callbacks_likely_spam_everyone (default false, no confirm; 2026-12-16) shows the Likely Spam area of Callbacks to everyone with Callbacks access; off, only the people told about never-rang calls see it, or everyone when that list is empty or call emails are Off; display only. callbacks_bulk_spam (default true, no confirm; 1.8.047) shows Review Several on the Likely Spam group of Callbacks, to mark or keep many callers at once; it hides the button only. callbacks_spam_called_again (default true, no confirm; 1.8.048; also switches.set callbacks_spam_called_again) acts only while callbacks_spam_blocks_new_leads is on: a call from a caller marked Spam that the site held back, where the caller chose a phone-menu option (not the no-choice tag) or left a voicemail with words or longer than spam_suggest_vm_max_seconds, is recorded once on the spam callback (no name or number) so Callbacks shows the caller again; it still makes no lead and sends no email, and an answered call never counts. callbacks_expiry_enabled (default true, no confirm; 1.8.037) lets an open callback close as expired after 16 weeks, still only while callbacks_weekly_slots lists someone; false, no callback expires; expiry deletes nothing and a reopen undoes it. form_refuse_mode (default off) is off, preview (count only, block nothing) or on (a matching Fluent Forms submission is refused before it is saved and cannot be recovered; setting on needs confirm:true). form_refuse_rules (default []) is the whole list of at most 20 rules, each &#123;form_id, conditions: [1 to 5 of &#123;field, kind: value or email_host, pattern}]}: all conditions of a rule must match; patterns are anchored and ignore case (* any text, ? one letter or digit, # one or more digits, no regular expressions); a rule with no condition holding 3 or more letters or digits in a row (in a pattern with wildcards a domain ending does not count, and a bare ending such as com.au never does), or naming a form this site does not have, refuses the whole list (invalid_setting); adding a rule while the mode is on needs confirm:true, removing one does not. form_refuse_message (at most 160 characters of plain text, blank for the built-in one) is what the visitor sees. An import or a restore keeps this site's values. form_phone_format_enabled (default off; turning it on needs confirm:true) shows the fields in form_phone_format_fields as (NNN) NNN-NNNN while a visitor types (Fluent Forms only). form_phone_format_fields is a list of &#123;"form_id": number, "fields": [names]}, one row per form; adding a field while it is on needs confirm:true. Per-form Fluent Forms rules, all off by default and kept by an import or a restore. form_allow_values_enabled with form_allow_values, a list of &#123;form_id, field, values: list of texts or "form_options"}: a submitted value that is not allowed is stored empty, the entry is kept. form_pass_mark_enabled with form_pass_marks, an object &#123;"form id": 0.1 to 0.5}: lowers Fluent's reCAPTCHA v3 pass mark for the form, never raises it; no effect while the form hold judges that form. form_autocomplete_enabled with form_autocomplete_fields &#123;form_id, field (or name.sub), token}. form_check_enabled with form_checks &#123;form_id, field, check: phone_us or max_length, max (max_length only), optional message}: refuses a failing submission, an empty box is left to the field's Required rule. form_privacy_enabled with form_privacy_lines &#123;form_id, text, link_text, url}. form_call_button_enabled with form_call_buttons &#123;form_id, optional number (left out, the row takes the published phone number while form_call_buttons_use_published_number is on), optional dial (only with a number), optional text holding &#123;number}}. Four more booleans, all off by default and none needing confirm: form_email_tidy_empty_message (drops the empty Message box from a form notification when no message was written), form_call_buttons_use_published_number, form_markup_parity (the privacy line inside the disclaimer field of a form and an icon in the call button) and form_call_button_style (a default look for the call button: centered, outline, in the site's two brand colors; theme CSS overrides it with a two-class rule or the --syteops-form-call-* variables). Turning on form_allow_values_enabled or form_check_enabled, or adding or changing a rule of either while it is on, needs confirm:true. GA4 events (off by default): ga4_events_enabled (turning it on needs confirm:true) sends ga4_event_form_start, ga4_event_form_submit and ga4_event_phone_tap (GA4 event names, blank sends nothing) to the page's Google tag (ga4_events_transport gtag or datalayer), and sends nothing while an element id in ga4_events_yield_to is on the page. RingTonic website script (off by default): ringtonic_website_script (turning it on needs confirm:true) loads RingTonic's swap.js (number swap and form capture) on public pages behind the consent gate, for the campaign id in ringtonic_website_campaign (a UUID; changing it needs confirm:true; '' clears it, and then nothing loads). Turning it off is free. The internal visitor mark keys sent back as '[set]' are left unchanged, never written; a real value is written (or '' for a name, which clears it; '' is refused for internal_cookie_value and internal_header_value), and the reply shows '[set]' to a connected tool. changed is false and nothing is written when no stored value would change.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `settings` | object | yes | A non-empty object of \{setting: value\}; see settings_get for the keys and types. Lists and maps are JSON values. |
| `confirm` | boolean | no | true to change pii_mode, ringtonic_store_call_summary, a lead-data destination (the two webhook addresses, recipient_emails, email_reply_to, callbacks_summary_slots, callbacks_reminder_slots, callbacks_weekly_slots, callbacks_reminders_enabled, callbacks_deal_summary_enabled, call_test_inbox, form_hold_inbox, call_email_mode, call_email_voicemail, call_email_missed, call_email_answered, call_email_summary, call_email_ai_summary, call_email_follow_up, call_email_admin, call_email_admin_copy, call_email_never_rang, call_email_default, call_email_never_rang_default, call_email_lines, call_email_lines_autobind, call_page_link) or an off-site switch (automation_webhook_enabled, automation_webhook_change_events, manual_leads_notify, crm_webhook_enabled, email_instant_enabled, email_periodic_enabled, ringtonic_contact_forms, ringtonic_contact_field_names, ringtonic_contact_internal=push, or turning ON ringtonic_contact_fallback, ringtonic_spam_mark_call, ringtonic_spam_block_allowed, ringtonic_test_tag_call, ringtonic_call_status_sync, callbacks_ai_reads_enabled or setting call_email_unlisted to admin or ignore; turning one off needs none), or turning ON lead_messages_enabled, qualification_crm_send, hot_warm_crm_send or ringtonic_call_status_inbound (RingTonic can then change lead statuses). Also true to turn ON form_email_reply_to (it moves where the team replies to form emails go), form_test_route_all_mail (it sends a test submission's mail to the test inbox only), internal_skip_marked (a marked browser records no lead), internal_cookie_drops_form_lead (a browser with the private drop cookie records no lead), to set internal_form_submissions to skip (a form sent by staff records no lead), leads_catch_never_rang to on (held calls make no lead count or lead email until shown real), form_phone_format_enabled (it rewrites what visitors type in a phone field), form_allow_values_enabled or form_check_enabled (they can blank or refuse a visitor's entry; adding a rule to either while on needs it too) or ga4_events_enabled (it sends events to the site's Google tag), and to set ga4_events_transport to datalayer while GA4 events are on with no consent signal wired (a Tag Manager trigger could send before consent). Also true to turn ON ringtonic_website_script or to change ringtonic_website_campaign (they load RingTonic's script on public pages). |


**Returns**

data: &#123;changed_keys[], settings: &#123;key: value} (the keys sent, effective, masked keys as '' or '[set]')}

**Request**

```json
{
  "resource": "leads",
  "action": "settings_set",
  "params": {
    "settings": {},
    "confirm": true
  }
}
```

## `setup_apply`

The standard setup. Lists what it would change unless confirm: true. It only turns the module on, adds missing form goals, sets internal cookie or parameter names given here, allows form test links when a test inbox is set, turns on the spam-check visitor messages and sets email look keys given here. It never replaces a set value or turns on a switch saved as off, and never starts mail, sends, holds or refusals; those are in `needs_a_yes` with the command.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `confirm` | boolean | no | true to apply; without it nothing is written. |
| `dry_run` | boolean | no | true lists only, even with confirm. |
| `internal_cookie` | string | no |  |
| `internal_param` | string | no |  |
| `internal_signal_cookie` | boolean | no | true sets the syteops_no_count analytics cookie switch. Skipped once a value was saved. |
| `email_look` | object | no | Email look keys; only those not saved yet are set. |


**Returns**

data: &#123;applied, dry_run, changes[]: &#123;step, what}, needs_a_yes[]: &#123;what, command}, skipped[]}

**Request**

```json
{
  "resource": "leads",
  "action": "setup_apply",
  "params": {
    "confirm": true,
    "dry_run": true,
    "internal_cookie": "string",
    "internal_param": "string",
    "internal_signal_cookie": true,
    "email_look": {}
  }
}
```

## `setup_status`

Read-only, and allowed to the read-only key. The whole lead setup as states: module on, every setting as on/off, a choice, or set/empty, goal counts, forms with goal, mapping, reCAPTCHA and ownership, inboxes, cron, mail sender, where lead emails go (`lead_mail`: `recipients` is `setting`, `site_admin_fallback` when no recipient is set so the WordPress site admin address is used, or `none`, and `filtered` is true when a site filter changes the list), the GA4 events block (`ga4`: events on or off, the transport, how many event names and element ids are set, whether the events are yielding to an element id, and the keys that carry a warning; never a name or an id), RingTonic keys set/unset, a `missing` list of what is not set up (a line may name a form by id, a mapped slot or target and a form field key such as `names` or `input_3`: configuration names, never a visitor's value), and a `notes` list of what is set up but worth knowing (a site filter changing the lead mail recipients). Never a value, address, phone number, link or secret; the read-only key sees the same reply, field keys included (owner's delegate, 2026-12-09). Works with the module off.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;schema, module, features, values, goals, forms, inboxes, cron, mail_sender, email_look, indexnow, ga4: &#123;events, transport, names_set, yield_count, yielding, warnings[]}, lead_mail: &#123;recipients, filtered}, ringtonic_keys, owns, missing[], notes[]}

**Request**

```json
{
  "resource": "leads",
  "action": "setup_status",
  "params": {}
}
```

## `spam_suggestions`

A dry run of the suggest-only spam rules: which rules are on, the voicemail cutoff, whether suggested leads are left off the open lists, and the leads a rule would list now, as ids only. Rule call_no_menu (setting spam_suggest_call_no_menu, default on) lists New calls that left the phone menu with no choice, nobody answered, and the caller hung up or left a voicemail with no words no longer than spam_suggest_vm_max_seconds (0 to 120, default 10); it never lists a lead with a form, a deal value or retained profit, a status set by hand, a test lead, one already spam or excluded, or a caller who came back another way. Switches are read and changed through leads.settings_get and leads.settings_set (also open_leads_hide_spam_suggested, default off). Nothing is marked: marking is a person's Apply selected on the Leads screen, each one undone with Not spam. No personal data.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;rules (list of &#123;id, on, reason}), hide_from_open_lists, vm_max_seconds, count, ids (list of &#123;id, rule})}

**Request**

```json
{
  "resource": "leads",
  "action": "spam_suggestions",
  "params": {}
}
```

## `stats`

Counts of the published leads created in a date range, for content and lead reports: by source, campaign, tier and status, by originating post (the page or post that sent the visitor to the form), by first landing page, and by the one page each lead is credited to (by_attributed_page: the originating post when it is a valid path, otherwise the first landing, so each lead counts once and the list can be summed with its unattributed count to total), plus how many web leads carry a page attribution at all (coverage). Dates are in the site timezone (from defaults to 29 days before to, to defaults to today, at most 366 days; 400 invalid_from, invalid_to, range_inverted or range_too_long); a lead counts on the day it was created. Spam leads (Unqualified with a spam-type reason: spam, spam_form, spam_call or robocall) are counted in spam and by_reason BEFORE any exclusion, so exclude_status unqualified no longer hides them there; unless include_spam is true they are then left out of total and every by_* breakdown and counted once in excluded_spam (never also under excluded). by_reason counts every reason on the leads in range (&#123;spam: N, robocall: N, ...}). exclude_status leaves leads of the listed pipeline statuses out of every count (for example unqualified); an unknown status is 422 invalid_status, and the left-out counts come back in excluded. Pages are same-site paths with no query string; a plain-permalink post stays as /?p=123; anything that fails validation counts under (other); a lead with the field empty counts under unattributed (for by_attributed_page, a lead with neither field set; a lead whose fields are set but fail validation is credited to (other)). A campaign or source label that carries a year-first date (2026-11-25, 20261125, 2026-11) is reported as written; a phone-shaped digit run still folds into (other). An empty source, campaign, tier or status is bucketed as (none). Source and campaign are marketing labels from the visitor's URL tags: only short plain labels are reported and anything else is (other). Test leads (made by leads.create with test true or by a signed RingTonic test delivery) are left out of every count unless include_test is true. Read-only; carries no lead PII: no email, name, phone, IP, visitor id, lead id or raw URL.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `from` | string | no | First day, YYYY-MM-DD in the site timezone (default 29 days before to). |
| `to` | string | no | Last day, YYYY-MM-DD in the site timezone (default today). |
| `exclude_status` | string | no | Comma list of pipeline status slugs (new, contacted, qualified, unqualified, customer) to leave out of every count; an unknown status is 422 invalid_status. |
| `include_test` | boolean | no | true also counts test leads in every count. Default false: test leads are in no count (total, by_*, coverage). Only JSON true switches it on. |
| `include_spam` | boolean | no | true keeps spam leads in total and every by_* breakdown (excluded_spam is then 0). Default false: spam leads are counted only in spam, by_reason and excluded_spam. Only JSON true switches it on. |


**Returns**

data: &#123;schema, from, to, timezone, generated_at, exclude_status[], include_test (echoes the param), include_spam (echoes the param), excluded&#123;status: count}, excluded_spam (integer), caught (integer, 1.8.045: leads of the range the never-rang catch stage holds back now; they are in no total or breakdown, still counted in missed_calls; 0 while the stage is not in force), total, by_day&#123;date: count, every day from..to in the site time zone, zeros included, at most 366, sums to total}, busiest_day&#123;date, count, by_campaign&#123;label: count}, tie (true when another day has the same count; the earliest date is shown)} (null when total is 0), busiest_day_by_campaign&#123;label: &#123;date, count}} (earliest date on a tie, 100 labels then (other)), by_source&#123;}, by_campaign&#123;}, by_tier&#123;}, spam (integer), by_reason&#123;reason: count}, by_status&#123;} (each key => count, largest first, empty value as (none), values that are not plain labels or beyond the 100 largest folded into (other)), by_originating_post[], by_first_landing[], by_attributed_page[] (each &#123;path, count}, count desc then path, at most 200), truncated&#123;originating_post, first_landing, attributed_page}, unattributed&#123;originating_post, first_landing, attributed_page}, path_lookups_capped, coverage&#123;web_leads (source is not ringtonic), attributed (web leads with an originating post or first landing), ratio (null when there are no web leads)}, missed_calls&#123;missed (integer), by_cause&#123;voicemail, no_ring, menu_none, missed_event, unanswered_status: count, every key present}, answered, unclassified, calls, source, note, spam_withheld (integer, never part of missed), spam_note} (missed calls by cause from the processed call emails in range: only processed calls count, rows are dated by finish time and kept 90 days, an older call reads unclassified; spam calls withheld by the block are their own line and are never subtracted from missed)}

**Request**

```json
{
  "resource": "leads",
  "action": "stats",
  "params": {
    "from": "string",
    "to": "string",
    "exclude_status": "string",
    "include_test": true,
    "include_spam": true
  }
}
```

## `test_callers_set`

Add or remove numbers on the test-caller list (calls from them are tests, and their emails go to call_test_inbox only). Needs confirm:true. add holds whole phone numbers, which are hashed and never stored, returned or logged: do not log these parameters on your side either. remove holds the last 4 digits of entries (see settings_get call_test_numbers); every entry with those digits goes. Removals are applied first. refused counts an add that is not a full number, is one of the business's own lines or is already listed, and a remove that is not 4 digits; last 4 digits that match nothing are ignored. When an addition does not fit (at most 20 entries) the whole call is 422 test_list_full and nothing is written. stale counts entries that no longer match anything because the site keys changed: remove them and add the numbers again.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `add` | array | no | Whole phone numbers as strings. |
| `remove` | array | no | Last 4 digits as strings. |
| `confirm` | boolean | no | Must be true. |


**Returns**

data: &#123;entries, stale, added, removed, refused}; counts only. changed is false when nothing was added or removed. 409 confirmation_required, 422 invalid_params or test_list_full, 500 write_failed

**Request**

```json
{
  "resource": "leads",
  "action": "test_callers_set",
  "params": {
    "add": [],
    "remove": [],
    "confirm": true
  },
  "confirm": true
}
```

## `tracked_link_add_alias`

Add another path that answers with an existing link's tagged destination. An alias is always stored against the root link, so a `link_id` that names an alias answers with its root's id. 404 not_found (unknown link_id), 409 path_collision, 422 invalid_path.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `link_id` | integer | yes | Record id, digits only. |
| `path` | string | yes | The new address, for example /meet/new-name. |


**Returns**

data: &#123;link_id, alias: &#123;id, path}}

**Request**

```json
{
  "resource": "leads",
  "action": "tracked_link_add_alias",
  "params": {
    "link_id": 0,
    "path": "string"
  }
}
```

## `tracked_link_create_ownerless`

Add an ownerless tracked link with no tags (for example /meet/ourteam to /about/), the same writer as the screen's Add link. `destination` is a path on this site (a same-host address is reduced to its path). 409 path_collision when a tracked link, page, post or archive already answers at the path; 422 invalid_path (not usable or reserved), invalid_destination, invalid_kind. Never creates a link that has an owner.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The address visitors use, for example /meet/ourteam. |
| `destination` | string | yes | A path on this site (with any query), or an address on this site's own host. |
| `kind` | string | no | Lowercase letters, digits and hyphens, up to 32 (default team). |


**Returns**

data: &#123;link: &#123;id, path, destination, kind, owner_slug, active, aliases[], tags&#123;}, fragment, person_anchor}}

**Request**

```json
{
  "resource": "leads",
  "action": "tracked_link_create_ownerless",
  "params": {
    "path": "string",
    "destination": "string",
    "kind": "string"
  }
}
```

## `tracked_link_delete`

Permanently delete a main tracked link and every alias of it, freeing their paths. Destructive: needs confirm:true (409 confirmation_required without it) and a success leaves the lasting manage_destructive record. To see what a delete would remove first, read the link with tracked_link_list (with_clicks true): its aliases and all-time clicks. 404 not_found; 422 alias_not_editable (an alias is removed with its main link: delete that). The link's click events are NOT deleted: they stay in the events table and stop matching any link, so `clicks_orphaned` counts the events left unattributed and `clicks_removed` is always 0.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `link_id` | integer | yes | Record id, digits only. |
| `confirm` | boolean | no | Must be true. |


**Returns**

data: &#123;deleted (the link id), aliases_deleted, clicks_removed (always 0: no click rows are deleted), clicks_orphaned (the link's lifetime click events, left in place but no longer attributed to any link)}

**Request**

```json
{
  "resource": "leads",
  "action": "tracked_link_delete",
  "params": {
    "link_id": 0,
    "confirm": true
  },
  "confirm": true
}
```

## `tracked_link_list`

List the tracked links (root links with their aliases), in the Tracked Links screen order (owner, then path), a page at a time. `owner_slug` filters to one person's slug, or `__none` for the ownerless links. `per_page` is 1 to 200 (default 50) and is clamped, not refused. `next_cursor` is present while more links remain: send it back unchanged as `cursor`. A cursor this list did not issue is 422 invalid_cursor. `clicks` (all-time clicks) is on each item only when `with_clicks` is true.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `owner_slug` | string | no | A person's link slug, or __none for ownerless links (default: every link). |
| `with_clicks` | boolean | no | true to add each link's all-time click count (default false). |
| `per_page` | integer | no | Links per page, 1 to 200 (default 50); a value outside that range is clamped to it, not refused. |
| `cursor` | string | no | The next_cursor of the previous page, unchanged. |


**Returns**

data: &#123;items[]: &#123;id, path, destination, kind, owner_slug, active, aliases[]: &#123;id, path}, tags&#123;}, fragment, person_anchor, clicks? (only with with_clicks)}, total (root links matching the filter), next_cursor? (only while more remain)}

**Request**

```json
{
  "resource": "leads",
  "action": "tracked_link_list",
  "params": {
    "owner_slug": "string",
    "with_clicks": true,
    "per_page": 0,
    "cursor": "string"
  }
}
```

## `tracked_link_metrics`

Tracked-link metrics for reports: clicks, unique clicks and attributed leads per person and kind, plus company, ownerless and total rows. Dates are in the site timezone; the same answer as GET syteops/v1/leads/tracked-links/metrics. Carries no lead PII.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `from` | string | no |  |
| `to` | string | no |  |
| `group` | string | no |  |


**Returns**

data: &#123;schema, from, to, timezone, group[], generated_at, people[]: &#123;slug, name, kinds&#123;}, totals, first_touch_landings[]}, company, ownerless, totals, kinds?}

**Request**

```json
{
  "resource": "leads",
  "action": "tracked_link_metrics",
  "params": {
    "from": "string",
    "to": "string",
    "group": "string"
  }
}
```

## `tracked_link_rename`

Give an ownerless main link a new path, keeping its id so its click history stays attached. With keep_old_as_alias true (the default) the old path becomes an alias of the link and still redirects; false lets the old path fall through to WordPress. A new_path that is already an alias OF THIS LINK is swapped in as the main path. All or nothing (one transaction): a failure leaves the old path serving and writes 500 write_failed. 404 not_found; 409 path_collision (another link, a page or post, or an archive); 422 invalid_path (not usable, reserved, or the link's current path), alias_not_editable (an alias id), rename_not_allowed (a link that has an owner: its path follows its link-set template and the Move tool).

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `link_id` | integer | yes | Record id, digits only. |
| `new_path` | string | yes | The new address, for example /meet/new-name. |
| `keep_old_as_alias` | boolean | no | true (default) keeps the old path answering as an alias of the link; false frees it. |


**Returns**

data: &#123;link: &#123;id, path, destination, kind, owner_slug, active, aliases[], tags&#123;}, fragment, person_anchor}}

**Request**

```json
{
  "resource": "leads",
  "action": "tracked_link_rename",
  "params": {
    "link_id": 0,
    "new_path": "string",
    "keep_old_as_alias": true
  }
}
```

## `tracked_link_set_active`

Enable or disable a tracked link; a disabled link and its aliases fall through to WordPress. changed is false when the link was already in that state. 404 not_found for an unknown link_id.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `link_id` | integer | yes | Record id, digits only. |
| `active` | boolean | yes | true to enable the link, false to disable it. |


**Returns**

data: &#123;link_id, active}

**Request**

```json
{
  "resource": "leads",
  "action": "tracked_link_set_active",
  "params": {
    "link_id": 0,
    "active": true
  }
}
```

## `tracked_link_update`

Edit a main link's destination, fragment, tags and person anchor, with the screen's own rules. A key not sent leaves the stored value alone. `tags` is an object of the five utm_* tags the screen shows (utm_source, utm_medium, utm_campaign, utm_content, utm_term): one left out or empty is removed, and a stored tag beyond the five is kept; another key or a non-text value is 422 invalid_tags. `person_anchor` true needs a link that has an owner (422 person_anchor_needs_owner); false is always allowed. The path never changes. 404 not_found, 422 alias_not_editable (an alias follows its main link: edit the main link), 422 invalid_destination.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `link_id` | integer | yes | Record id, digits only. |
| `destination` | string | no | A path on this site (with any query), or an address on this site's own host; a #fragment typed here is kept when `fragment` is not sent. |
| `fragment` | string | no | The part after #; empty clears it. |
| `tags` | object | no | The link's utm_source, utm_medium, utm_campaign, utm_content and utm_term as text values. |
| `person_anchor` | boolean | no | true to anchor the destination to the owner's slug (owner's links only). |


**Returns**

data: &#123;link: &#123;id, path, destination, kind, owner_slug, active, aliases[], tags&#123;}, fragment, person_anchor}}; changed is false when nothing differed

**Request**

```json
{
  "resource": "leads",
  "action": "tracked_link_update",
  "params": {
    "link_id": 0,
    "destination": "string",
    "fragment": "string",
    "tags": {},
    "person_anchor": true
  }
}
```

## `verify`

Verify the tamper-evident integrity chain for a lead. chain.reason is null when ok (imported_source_key when imported events verified with the source site's key), else fork (two events saved at the same instant linked to one earlier event; each intact), mismatch (an edited event or another site's key), imported_mismatch (an imported event altered since export), imported_no_key (imported without the source key; cannot be re-verified) or no_key. A lead hidden from the caller by the never-rang or Likely Spam hide answers exactly as a missing one (404 not_found), before any write.

**Access:** SyteOps Admin or API key.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Record id, digits only. |


**Returns**

data: &#123;id, chain:&#123;ok,count,broken_at,reason}}

**Request**

```json
{
  "resource": "leads",
  "action": "verify",
  "params": {
    "id": 0
  }
}
```

## `webhook_signing_get`

Read whether the automation webhook has a signing secret and its fingerprint, never the secret. state is constant (set in wp-config.php), stored, unset (none yet: one is made on the first delivery) or unreadable (stored but it no longer decrypts: nothing is sent until a new one is generated). Every automation webhook delivery carries X-SyteOps-Signature: t=&lt;unix seconds>,v1=&lt;hex HMAC-SHA256 of "&lt;t>.&lt;raw body>">, plus X-SyteOps-Event and X-SyteOps-Event-Id.

**Access:** SyteOps Admin or API key.

**Parameters**

_No parameters._


**Returns**

data: &#123;state, fingerprint (sha256:&lt;16 hex> or the state word), algorithm, signature_header, event_header, event_id_header}

**Request**

```json
{
  "resource": "leads",
  "action": "webhook_signing_get",
  "params": {}
}
```

## `webhook_signing_rotate`

Replace the automation webhook signing secret. The old one stops verifying at once, so a receiver that checks signatures rejects deliveries until it has the new one, which is shown only on the Leads Settings screen when generated there: this answers the fingerprint, never the secret. So a rotate through this API makes a secret that no SyteOps screen or API ever shows, which works as a stop switch for verifying receivers: deliveries still go out, signed, and every receiver that checks the signature rejects them until someone makes a new secret on the settings screen and gives it to the receiver. Refused with secret_in_wp_config when wp-config.php sets it.

**🔴 Destructive**  
**Access:** SyteOps Admin or API key, plus `confirm: true`.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `confirm` | boolean | yes | true to replace the secret. |


**Returns**

data: the same as webhook_signing_get, after the change

**Request**

```json
{
  "resource": "leads",
  "action": "webhook_signing_rotate",
  "params": {
    "confirm": true
  },
  "confirm": true
}
```
