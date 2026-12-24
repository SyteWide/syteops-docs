---
title: SyteOps
description: MCP tools provided by SyteOps (provider id syteops).
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# SyteOps

Provider id: `syteops` · 127 tool(s).

## `syteops_builder_guard`

Read-only. Recompute the agent-prompt guard hash (CANON-1) for one Elementor element (SyteOps builder.guard). Call it right before an Elementor MCP write and compare it with the task's guard; if they differ the element changed, so stop. Never hash by hand. Returns &#123;status, reason, guard, guard_keys, widget_type}, never a setting value. Check status first: when the element can't be resolved (bad el_id, not found, ambiguous) the call still succeeds, with a reason and an empty guard, so two empty guards matching proves nothing. post_id may be a page or a published Elementor template (elementor_library); syteops_seo_get and syteops_seo_set refuse templates. An API key is trusted; a signed-in caller needs edit access to the post. Errors: post_not_found (trashed or not viewable), forbidden (no edit access), module_unavailable (Review Portal not loaded). Note for the write that follows: EMCP update-element and update-widget merge settings shallowly, so writing __globals__ or link replaces that whole object; send every key it should keep.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `el_id` | string | yes | Elementor element ID. |


## `syteops_cache_purge`

Purge one post's page, or up to 30 URLs on this site, from LiteSpeed and Cloudflare when present (SyteOps cache.purge). Send post_id or urls, not both. Prefer post_id: only that path also clears Elementor's generated CSS (site-wide, and only when the post is built with Elementor; elementor_css reports cleared, unavailable or not_elementor). A URL on another host refuses the whole call. Returns &#123;urls, purged, attempted, skipped, errors, elementor_css}.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | no | Post ID. |
| `urls` | array | no | Absolute http(s) URLs on this site's host, at most 30. |


## `syteops_cache_state`

Read-only. How the site's caches stand right now (SyteOps cache.state; SyteOps 1.7.003 or newer). Takes no params and changes nothing. Returns which cache layers are present: LiteSpeed Cache with its cache lifetimes, Cloudflare with its purge mode, and Elementor. For each layer, the last purge with its status and delivery. Whether a purge is still owed, and whether WP-Cron is disabled. The purge delivery trace: when the last nudge and the last carried purge happened and how many purges are waiting; a nudge row only shows that a request arrived, not who sent it. And the page builder in effect. No URLs and no secrets come back. Use it to check a purge landed or is still pending before calling syteops_cache_purge again.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_calendar_check`

Read-only advisory: would scheduling this post at this moment break the site's publishing rhythm, and where would it fit instead? (SyteOps calendar.cadence_check; SyteOps 1.6.758+). Nothing is written or refused. scope is all (default) or pipeline. Returns &#123;post_id, date_gmt, enabled, collides, reasons[], conflicts[], suggestion_label, suggestion_local, truncated}. Returns 409 module_unavailable when Content Pipelines is not active.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `date` | string | yes | ISO 8601 date-time, e.g. 2026-11-03T09:00:00 (site timezone) or with Z / +02:00 (that instant). A bad date is 422 invalid_date. |
| `scope` | string | no | pipeline (posts the content pipeline produced) or all. |


## `syteops_calendar_next_slot`

Read-only. The next free publishing moment on the site's cadence after a time (SyteOps calendar.cadence_next_slot; SyteOps 1.6.758+). enabled is false and the slot empty when cadence is off; truncated means the calendar could not be read completely. scope is all (default) or pipeline. Returns &#123;enabled, truncated, slot_gmt, slot_site}. Returns 409 module_unavailable when Content Pipelines is not active.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `after` | string | no | ISO 8601 date-time to search after (default now). |
| `exclude_post_id` | integer | no | Post ID kept out of its own conflicts. |
| `scope` | string | no | pipeline (posts the content pipeline produced) or all. |


## `syteops_calendar_query`

Read-only. The publishing calendar for a window (SyteOps calendar.query; SyteOps 1.6.758+): scheduled and published posts in it (grid_events) plus the undated draft and pending rail. The window may span at most 92 days (422 range_too_large; 422 invalid_range when to is before from). scope is pipeline (default) or all. grid_truncated is true when the window held more than 500 posts: narrow it. The rail is not date-bounded: page it with rail_cursor (422 invalid_cursor) and rail_per. A site-local time the clocks skip is 422 date_in_dst_gap. Returns &#123;from_gmt, to_gmt, scope, grid_events[], grid_truncated, rail_drafts[], rail_has_more, rail_next_cursor, rail_truncated}. Returns 409 module_unavailable when Content Pipelines is not active.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `from` | string | yes | Window start: YYYY-MM-DD (start of that day) or an ISO 8601 date-time, in the site timezone unless it has Z or an offset. |
| `to` | string | yes | Window end: YYYY-MM-DD (end of that day) or an ISO 8601 date-time. At most 92 days after from (422 range_too_large). |
| `scope` | string | no | pipeline (posts the content pipeline produced) or all. |
| `post_types` | array | no | List of calendar post type names, e.g. ["post","page"]; a keyed object or an unknown type is 422 invalid_post_type. |
| `rail_per` | integer | no | Draft rail page size: 5, 10, 25 or 100. |
| `rail_cursor` | string | no | rail_next_cursor from the previous page, unchanged; anything else is 422 invalid_cursor. |


## `syteops_calendar_reschedule`

Move a post's publication to a future moment, as dragging it on the calendar does (SyteOps calendar.reschedule; SyteOps 1.6.758+): a draft or pending post becomes scheduled and goes live by itself at that time (no review approval, readiness check or confirm), a scheduled post moves, and the schedule notice goes to the people the portal tells. date must be at least five minutes ahead (422 date_not_future); a date under five minutes ahead is refused, never published immediately; a live post cannot get a later date (409 published_immutable). A bad date is 422 invalid_date. SyteOps 1.6.804+: 422 invalid_datetime and unsupported_type, 409 unsupported_status and scheduling_disabled (all were 400). Returns &#123;post_id, status, scheduled, intent, date_gmt, date_site, notify}. Returns 409 module_unavailable when Content Pipelines is not active.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `date` | string | yes | ISO 8601 date-time, e.g. 2026-11-03T09:00:00 (site timezone) or with Z / +02:00 (that instant). A bad date is 422 invalid_date. |


## `syteops_calendar_reserve_slot`

Hold the next free cadence moment on a draft or pending post, as an arriving article gets one; a post already holding one is moved (SyteOps calendar.slot_reserve; SyteOps 1.6.758+). Other statuses are 409 not_holdable; a post type the calendar does not handle is 422 unsupported_type (SyteOps 1.6.804+; was 400). Not reserving is an answer: reserved is false with reason slots_disabled, cadence_opt_out or not_reserved. Returns &#123;post_id, reserved, reason, slot_gmt, slot_site}. Returns 409 module_unavailable when Content Pipelines is not active.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |


## `syteops_calendar_unpublish`

DESTRUCTIVE: takes a LIVE post down and returns it to a draft (SyteOps calendar.unpublish; SyteOps 1.6.758+). Needs confirm:true. 409 not_published when it is not live; the static front page and posts page are 409 protected_page. The publication date is kept; pending post-publish recipe runs and social sends are stood down. Returns &#123;post_id, status, previous_status}. Returns 409 module_unavailable when Content Pipelines is not active.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `confirm` | boolean | no | Required (true): this takes the live post down. |


## `syteops_calendar_unschedule`

Cancel a scheduled post's publication and return it to a draft (SyteOps calendar.unschedule; SyteOps 1.6.758+); 409 not_scheduled when it is not scheduled. Reversible: previous_gmt is returned and syteops_calendar_reschedule puts it back. Returns &#123;post_id, status, previous_gmt, notify}. Returns 409 module_unavailable when Content Pipelines is not active.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |


## `syteops_dispatch`

Invoke any SyteOps Manage operation. Pass resource + action (see syteops_manifest) and params per that operation's schema. Destructive operations (the manifest marks them) require confirm:true. The dedicated secret-slot writes (crm.set_secret, ai.set_key, any action ending set_secret or set_key, and any operation that takes one of its own secret_keys as a param) are refused, so stored API keys are set from a terminal or the SyteOps admin, not as an MCP tool input. leads.create and leads.delete_confirmed are refused too: use syteops_leads_create and the syteops_leads_delete_preview / _confirm pair, whose gates dispatch would skip. leads.set_name is refused as well, preview included: use syteops_leads_set_name, which previews by default and renames only with dry_run:false and confirm:true. The legacy leads.delete (use the preview / _confirm pair) and leads.tracked_link_rename (use syteops_tracked_link_rename, which previews) are refused whatever the params. kitchen.settings_set (SyteOps 1.7.175+) is sent only with params.values holding nothing but the 13 plain Kitchen ids (board, lists, milestones, labels; prefer syteops_kitchen_settings_set, which previews and verifies): sync_enabled, inbound_enabled, workspace, actor_user_id, the Kitchen address, the token and the webhook secret are refused here, set by the owner by hand on the Kitchen card; kitchen.settings_get and settings_set replies are reduced to what syteops_kitchen_settings_get answers (0.52.7: also the card switches and mode, the card times, the checklist as words and booleans, and the last refused delivery's time and reason code), and their errors to the code. integrations.enable and integrations.disable with slug kitchen (any casing or spacing) are refused: the owner switches Kitchen by hand. site.fm_input_scrub_set (SyteOps 1.7.199+) with enabled anything but a JSON true (false, 0, "0", "off", null, "true" and the like, a key spelled another way included) is refused whatever the confirm: the owner switches the FlowMattic input scrub off by hand; turning it on (enabled: true), reset_count and site.fm_input_scrub_get are sent as usual. variables.catalog, variables.get and variables.set replies answer a credential value (a SyteOps API variable, a credential-shaped name, description or value) as "[redacted by SyteWide MCP]", and only their documented keys. content_sources replies mask credentials in forward_url, static fm_variables values and the stored sample, and withhold a new webhook secret (create, import). content_sources.rotate_secret and an import with overwrite are refused (a working secret would die and the new one be withheld): rotate or overwrite in the SyteOps admin (Admin > Content Pipelines > Content Sources), where the new secret is shown once. So is content_sources.create or update with a non-empty secret (0.57.6). review.reviewers_add, review.watchers_add, and content_sources.create or update carrying default_reviewers or default_ccs (unchanged included) need confirm:true as a JSON true: they decide who receives Review Portal emails. variables.set holding that marker in any casing is refused, and so is variables.set without a value (missing or null); nothing is sent for either. Without a value SyteOps would store an empty value and empty the FlowMattic variable; send "" to clear one on purpose. leads.callback_action with do spam, test, done, not_lead or reopen also requires confirm:true here (a JSON true, top level or params.confirm), on the operator's go (done, not_lead and reopen can move leads' status, which is sent to RingTonic when that integration is on; their confirm is this plugin's own and is not sent on; do test, SyteOps 1.7.156+, marks every lead of that caller a test; its confirm is sent on, as SyteOps requires it). leads.set_test &#123;ids, test, confirm} (SyteOps 1.7.156+): a mark (test true) without confirm is an error, confirmation_required, that carries data &#123;test, preview: [&#123;id, result, row_closed, kept_rt_spam}]} and writes nothing; show the preview to the operator and send confirm:true only on their go. An unmark (test false) needs no confirm. users.create or users.update carrying email (blank or unchanged included) also requires confirm:true, because that address decides who receives call emails, and so does carrying ringtonic_email, email_personal or email_alternate (leave them out when not changing). Other calls that decide who receives SyteOps email need confirm:true here too (params.confirm a JSON true), unchanged values included: users.delete; roles.assign, unassign, create, update and delete (SyteOps rewrites FlowMattic's recipient copies from roles); mailboxes.set; leads.settings_set carrying recipient_emails, email_reply_to, call_email_admin, call_email_default, call_email_lines, call_email_lines_autobind, call_test_inbox, the callbacks summary, reminder or weekly slots, a copy switch (call_email_admin_copy, callbacks_reminder_copy_enabled), or a held form entries setting (form_hold_inbox, form_hold_enabled, form_hold_forms, form_hold_bar: a held submission's mail goes only to that inbox), or call_email_unlisted (exactly default, admin or ignore, else refused here: admin sends an unlisted line's team mail to the call admin alone, ignore (SyteOps 1.7.242+): no lead and no call email for a call on a campaign with no line row (SyteOps refuses it unless call emails are Live and a line row exists); every value), or form_email_reply_to or form_test_route_all_mail (SyteOps 1.7.223+: where replies to form emails go; whether every email of a recognized form's test submission goes to the test inbox alone). Lead setup (SyteOps 1.7.223+; prefer the typed syteops_leads_setup_status, _setup_apply, _goal_create, _goal_update, _form_map_set and the other new syteops_leads_* tools): leads.setup_apply, goal_create, goal_update, form_map_set, call_lines_bind and rt_contact_resend take confirm only as a JSON boolean (a confirm of "yes", "true" or 1, top level or in params, is refused); leads.form_map_set needs confirm:true (a JSON true) on every call (any call can change where replies to that form's team emails go while form_email_reply_to is on: map replaces the whole map, enabled:true switches a stored one back on, clear drops it); an absent or false confirm is refused and nothing is sent. leads.call_lines_bind (SyteOps with the call line binding only; it changes which people a private line's call emails go to) and leads.rt_contact_resend &#123;id, confirm} (it sends one lead's contact details to RingTonic again; id a whole number of 1 or more) also need confirm:true as a JSON true, and the replies of them, leads.privacy_status and review.notify_status keep only their documented fields. The replies of the ten setup ops (setup_status, internal_status, form_refuse_status, recipients_list, goals_list, forms_list and the four writes) keep only their documented fields, with addresses, links and phone numbers in owner text masked. Held form entries (SyteOps 1.7.173+): leads.held_list is read-only (ids, form title, reason, score, bar, times, state, who acted, lead id; never a field value or contact detail, and only those keys pass here; SyteOps 1.7.205+ also form_hold, the hold's site bar, switches, counts and times, only its 18 documented fields; and history[], at most 1000 rows). leads.held_release (sends the held submission on once: Fluent emails including the visitor's auto-reply, form integrations, Leads, RingTonic) and leads.held_delete (deletes the Fluent entry for good) are refused here while the site has leads.held_list: use syteops_leads_held_preview, then syteops_leads_held_release or syteops_leads_held_delete with its single-use token. Only on a SyteOps without held_list do they go through here, with confirm:true (a JSON true) after the operator saw the row and said so; neither takes a dry run. email.brand_preview &#123;kinds?} is read-only: one sample email per kind as HTML, made-up data in the site's look, sends nothing (the HTML is large: pass kinds). Feature switches (SyteOps 1.7.231+; prefer the typed syteops_switches_list and syteops_switches_set): switches.set needs confirm:true as a JSON true on every call here (a confirm of "yes", "true" or 1, top level or in params, is refused), enabled a real JSON true or false, and switch exactly one of the ids in syteops_switches_set; switches.list takes switch only; both replies keep only their documented fields. SyteOps 1.8.012+: leads.rt_catchup (sends earlier calls\' statuses to RingTonic; a dry run unless params.dry_run is a JSON false and confirm a JSON true). Newsletters (SyteOps 1.8.017+; drafts only: nothing schedules one or sends it to a list): newsletter.preview &#123;id} gives a hash; newsletter.approve &#123;id, hash, confirm} approves that exact version; newsletter.create_draft &#123;id, confirm, hash?, second_draft?} makes a draft in the mailing service. Pass the hash back unchanged and send either confirm only after the operator approved that version. newsletter.settings_set carrying from_email, reply_to or allowed_lists needs confirm:true (a JSON true), unchanged values included: they decide the sender, where replies go and which lists a draft may target. SyteOps 1.8.018+: newsletter.test &#123;id, user_ids, confirm} sends email, a test of that saved newsletter to 1 to 10 of the site's own people (WordPress user ids, never addresses). newsletter.design_get &#123;} reads the site's email design; newsletter.design_set &#123;html, confirm} saves it (up to 250 KB; an empty string restores the built-in one) and cancels the approvals it changes. After design_set compare received.sha256 and bytes with your source (shasum -a 256): a long HTML retyped into a call can differ. For a large design prefer wp syteops newsletters design set --file=&lt;path> on the server. Send either confirm only after the operator approved. sendy.settings_set, leads.rt_catchup, newsletter.approve, newsletter.create_draft, newsletter.design_set, newsletter.test, and leads.settings_set carrying ringtonic_call_status_sync, ringtonic_call_status_inbound, qualification_crm_send or hot_warm_crm_send take confirm only as a JSON boolean: a string or number is refused before anything is sent. switches.set with enabled false for rest_restriction, auth_hardening or debug_log_guard is refused (dashboard_only): the owner turns those off in the SyteOps dashboard; on is allowed. Blank call words after N days (SyteOps 1.7.232+; prefer syteops_leads_retention_preview): leads.retention_preview &#123;days?} is read-only, counts only, days a whole number of 30 to 3650 (else refused here, nothing sent), and its reply keeps only its documented fields; leads.settings_set with retention_blank_words_enabled (a JSON boolean) or retention_blank_words_days (a JSON whole number, 0 or 30 to 3650) is type-checked here, and true or any days above 0 needs params.confirm true: once on, it blanks old call words for good. Returns &#123;ok, changed, data} on success. SyteOps 1.6.982+: users.create and users.update take email_photos, that person's own choice of article photos in their review emails: JSON true or '1' (show), false or '0' (hide), or '' (follow the site default, see syteops_review_email_options_get). Send it exactly so: "false", "true", 2 or null is 422 invalid_params and nothing is written. SyteOps 1.6.804+: modules get_config and update_config reach only the syteops_banners bucket (other modules 403 config_not_exposed; update_config 422 unknown_config_key or invalid_config_value; Leads uses leads.settings_get and settings_set). 409 busy is retryable. SyteOps 1.7.093+: Spam is a reason on the Unqualified status, never a sixth status. leads.set_status takes an optional reason: spam marks the lead spam (status unqualified or left out; any other status is 422 invalid_reason_status) and an empty string removes the mark, leaving the lead Unqualified (with status left out changes nothing on a lead that is not Unqualified; with status unqualified moves it there); any other word is 422 invalid_reason. Send reason and not_spam inside params; anywhere else, or spelled another way, is refused here. not_spam is accepted and changes nothing; sent with a reason it is 422 reason_conflict. Without reason, a move to another status removes a mark and unqualified keeps it. Also 409 test_lead, busy, state_changed. The reply's data.reason is the lead's reason after the call. leads.set_status needs confirm:true as a JSON true (top level or params.confirm; "yes", "true" and 1 are refused), sent only after the operator confirmed it, because a status change or Spam mark made with it is sent to RingTonic when that integration is on, like one made in the admin; this confirm is this plugin's own and is not sent on to SyteOps, and syteops_leads_set_status takes it too. Optional params.expect (the status you last saw; SyteOps 1.8.036+) is 409 stale when the stored status differs and 422 invalid_expect when it is not a status; a site whose manifest lacks it is refused here, nothing sent. On an older site, asking for Spam (this, or leads.callback_action do spam) answers an error saying site too old for Spam (needs SyteOps 1.7.093), never success: nothing is sent when the site's manifest shows it; if only the reply shows it, a status sent with the call may already have applied. Call setup (SyteOps 1.7.147+): call settings name shared mailboxes as m:&lt;id>. mailboxes.list (addresses masked, like t***@example.com), mailboxes.set &#123;id? (the id from mailboxes.list, without m:; omit to add), label, email, tag? (left out keeps it, an empty string clears it)}: label and email are required on every set, a change included, and email must be the full real address from the operator, never the masked one from mailboxes.list, which SyteOps would store, losing that mailbox\'s emails. mailboxes.delete &#123;id} is refused with in_use while a setting names the mailbox. leads.test_callers_set &#123;add?: whole phone numbers, remove?: last-4 strings} changes the test-caller list and answers counts only: never repeat the numbers, in a confirm prompt either. All these writes need confirm:true, sent only after the operator approved. This tool has NO dry run of its own: a top-level dry_run is refused and nothing runs, and sytewide_bulk refuses a dry run of it before any call. A params.dry_run is sent only where the operation's manifest declares dry_run (see params).

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `resource` | string | yes | Manage resource, e.g. 'modules', 'users', 'roles', 'status'. See syteops_manifest. |
| `action` | string | yes | Action on the resource, e.g. 'list', 'get', 'activate'. See syteops_manifest. |
| `params` | object | no | Operation parameters per the manifest's params schema for this resource+action. A dry_run here (anything but absent, null or false) is sent as JSON true only where the operation's manifest declares dry_run (users.send_welcome_email, seo.set, pipelines.run; users.send_welcome_email is destructive, so its dry run also needs confirm:true); anywhere else, or when the manifest entry cannot be read, the call is refused and nothing is sent, because SyteOps would drop the flag and run the operation. pipelines.run's dry run is not free (it writes a run-history row and may call the paid AI provider), so it needs confirm:true, which is not sent on, and its answer reports changed:false with SyteOps's own figure as data.would_change. The preview SyteOps answers comes back with credentials masked. Spell the flag dry_run: dryRun, DRY_RUN or dry-run is refused. |
| `confirm` | boolean | no | Set true to authorize a destructive operation (the manifest marks which actions are destructive), a pipelines.run dry run, a callback Spam or Test, a leads.set_test mark, mailboxes.set / mailboxes.delete, leads.test_callers_set, users.delete, any roles write (assign, unassign, create, update, delete), a leads.settings_set carrying a recipient key (call_email_lines_autobind, form_hold_inbox, form_hold_enabled, form_hold_forms, form_hold_bar, call_email_unlisted, form_email_reply_to and form_test_route_all_mail included), any leads.form_map_set (every call), leads.call_lines_bind, leads.rt_contact_resend, any switches.set, leads.held_release or leads.held_delete, or a users.create / users.update carrying email, ringtonic_email, email_personal or email_alternate (blank or unchanged included). Read as a yes/no here, except for leads.setup_apply, goal_create, goal_update, form_map_set, call_lines_bind and rt_contact_resend, which take only a JSON boolean, and the calls above that decide who receives email (users.delete, roles writes, mailboxes.set, a recipient key, a user slot's address), which count only a JSON true ("yes", "true" or 1 is refused); params.confirm must be a JSON true. |


## `syteops_email_look_get`

Read-only. The saved Email look (SyteOps email.look_get; SyteOps 1.7.165+): &#123;look &#123;enabled, layout always; logo_url, logo_width, primary, link, footer_text, accent, footer_bar, plugin_footer, form_credit, form_credit_dark_css, form_mobile_fixes and the rest only when set}, warnings (the contrast and picture sentences the settings card shows)}. Only the Email look keys with plain values, and warnings as a list of text lines, are passed on (both look tools). Takes no parameters. Read it before syteops_email_look_set.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_email_look_set`

Change the Email look, the branding of every email SyteOps sends (lead, call, review and other emails) (SyteOps email.look_set &#123;values}; SyteOps 1.7.165+). Partial: only the keys sent change; null clears one ("" clears a text or number). enabled false switches the look off and keeps the saved values. layout classic (default) or card. accent and footer_bar are #rrggbb. keep_colors true keeps colors as entered. logo_dark_plate true puts a white plate behind the logo in dark mode. plugin_footer false hides the plugin footer. SyteOps 1.7.227+: form_credit, form_credit_dark_css and form_mobile_fixes (JSON booleans, off by default) change only a Fluent Forms email: the credit cell becomes the footer text and wordmark on a white plate (white in dark mode too), and phone numbers stop growing on iPhone. form_credit_text (plain text, &#123;year} allowed, at most 300 bytes, no tags; "" or null clears) replaces footer_text in those form emails. form_credit_color (#rrggbb, blank uses muted) colors it. Keys and JSON types are checked here first (unknown key, layout or type: refused); SyteOps then refuses the whole write for an unusable value (image and link addresses must be https; an image must be .jpg, .png, .gif or .webp). Changes no recipient. Returns &#123;look}.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `values` | object | yes | The keys to change: enabled, layout, logo_url, logo_width, logo_dark_plate, primary, primary_text, primary_hover, link, keep_colors, ink, muted, rule, surface, font_stack, footer_text, accent, footer_bar, footer_wordmark_url, footer_wordmark_alt, footer_wordmark_height, footer_wordmark_width, footer_wordmark_href, plugin_footer, form_credit, form_credit_dark_css, form_mobile_fixes, form_credit_text, form_credit_color. |


## `syteops_kitchen_settings_get`

Read-only. The SyteOps Kitchen sync's settings and state (SyteOps kitchen.settings_get; SyteOps 1.7.175+), reduced to: integration_enabled, sync_enabled, inbound_enabled (JSON booleans; null when unreadable), workspace, token and webhook_secret as the words none, stored or unreadable (never a value), ids &#123;the 13 plain ids: kitchen_board_id, kitchen_list_ready, _waiting, _doing, _scheduled, _done, kitchen_milestone_leads, _followup, kitchen_label_done, _not_lead, _contacted, _qualified, _unqualified; "" when not set or unreadable}, sending_blockers and inbound_blockers (SyteOps's reason words such as switch_off, no_lists, inbound_off; null when unreadable), status (running when SyteOps lists no sending blocker, else not_running), inbound_url (the webhook address to paste into Kitchen), send_callbacks, send_leads, card_assign (JSON booleans), card_mode (running or per_item), running_card_gone_at and old_card_unreachable_at (Unix seconds, 0 = never), checklist (rows &#123;key, scope sending|receiving, ok, where, blockers, waits_on}; never the row sentences) and inbound_last &#123;last_rejected_at (Unix seconds, 0 = never), last_rejected_reason (one of four SyteOps codes: bad_signature, no_signature, no_secret, bad_body; "" = none)}, and, on a SyteOps that has it, queue &#123;pending, retrying, failed, oldest_pending_age (whole numbers), last_success (Unix seconds, 0 = never), hold &#123;active, until, failures}}: the outbox in numbers, never a subject, card id or name, and absent on an older SyteOps; a field of the wrong type is null. Nothing else SyteOps returns is passed on (no api_host, api_url, actor, status sentence or other delivery stats). Ids are not secrets. Takes no parameters. 409 module_unavailable when the Kitchen sync is not loaded. syteops_dispatch kitchen.settings_get answers the same projection.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_kitchen_settings_set`

Write the SyteOps Kitchen sync's plain ids: board, lists, milestones and labels (SyteOps kitchen.settings_set &#123;values}; SyteOps 1.7.175+). Takes ONLY the 13 id keys: kitchen_board_id, kitchen_list_ready, kitchen_list_waiting, kitchen_list_doing, kitchen_list_scheduled, kitchen_list_done, kitchen_milestone_leads, kitchen_milestone_followup, kitchen_label_done, kitchen_label_not_lead, kitchen_label_contacted, kitchen_label_qualified, kitchen_label_unqualified; each value 1 to 64 of letters, digits, _ and -, or "" to clear. Any other key (sync_enabled, inbound_enabled, workspace, actor_user_id, the token, the webhook secret, the Kitchen address, anything unknown) is refused before any call: those switches and secrets are set by the owner by hand on the Kitchen card in wp-admin. PREVIEWS BY DEFAULT: it reads the current ids and answers the plan &#123;key, before, after} and the unchanged keys, writing nothing. A write needs dry_run:false AND confirm:true (JSON booleans), only on the operator's go; it reads first, sends only the ids that differ, reads again and answers written[] and verified (a read-back that differs is an error: do not retry, read the settings again). Answers carry ids and words only. integration_off: the Kitchen integration is off on the site (409); nothing is written and this tool never switches it on. Other errors: 409 module_unavailable; 422 invalid_id, invalid_params; 500 save_failed (read the settings again: the ids may have changed).

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `values` | object | yes | The ids to set, a non-empty object of only the 13 id keys; "" clears an id. |
| `confirm` | boolean | no | Must be JSON true, with dry_run:false, to write. Never sent to SyteOps. |


## `syteops_leads_call_lines_bind`

DESTRUCTIVE: changes which people a private phone line's call emails go to (SyteOps leads.call_lines_bind, 1.7.230+; only on a SyteOps that has it). It gives each Call emails phone line row that has a name and no campaign id the one id seen for that exact name (capitals and extra spaces ignored), when no other row holds that id or that name, so the row stops answering for any other campaign id. A row that is not that clear is left as it is. Read syteops_ringtonic_status first: unlisted.lines_unbound lists each unbound row with its state (bindable, no_id_seen, several_ids, id_claimed or duplicate_name). Needs confirm:true (a JSON true), sent only after the operator approved it: without one nothing is sent (SyteOps itself answers 409 confirmation_required). Nothing is created or removed. Returns &#123;bound (rows given an id), left (rows with no id still)}; changed is false when no row was bound. 500 write_failed. The setting call_email_lines_autobind (syteops_leads_settings_set, needs confirm either way) does the same by itself at the call that shows the id.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `confirm` | boolean | yes | Required (true): this changes which people a private phone line's call emails go to. Send it only after the operator approved it. |


## `syteops_leads_callback_action`

Mark a callback done, not a lead, spam or a test, or reopen a closed one (SyteOps leads.callback_action; SyteOps 1.6.764+; spam 1.7.093+; test 1.7.156+, see do). It records the person (people slug) and time. The verb param is do, not action (refused as unknown). Safe to repeat: a callback already in that state, already closed by someone else, or not closed when you reopen it, changes nothing and answers ok, changed:false, already:true, with who and when. Name the person with actor (a people slug held by the current holder of its Users slot, else 422 actor_not_current) or as_user_id, not both (422 actor_required); through MCP omit both to act as yourself, the SyteOps Admin (422 actor_unresolved when you have no people-registry entry). 409 contact_details_not_full unless contact details are stored in Full; 409 in_flight while the same request is landing; 409 state_changed when it moved meanwhile; 403 actor_not_permitted when that person may not act; 404 not_found (also a row hidden from the acting account by the never-rang rule); 422 invalid_action. Returns &#123;id, action, status, already, message, by, by_label (already only), at}. do spam needs confirm:true (JSON true, on the operator's go); so do done, not_lead and reopen, which can move leads' status (RingTonic gets it if that integration is on). Spam closes the callback as not a lead and marks the caller's leads spam in batches, never moving Qualified and Customer leads. Spam is a reason on the Unqualified status, never a sixth status. It adds spam &#123;marked, kept[], remaining, failed} and notice: report them. The rest runs by itself a minute later, or at once on another do spam. reopen undoes this callback's marks. Like admin status changes, these marks are sent to RingTonic where the site pushes statuses. With the setting callbacks_spam_blocks_new_leads (default off), the number's calls make no lead. Older site: site too old for Spam (needs SyteOps 1.7.093), nothing sent. 409 callbacks_disabled while the RingTonic integration is off; 409 module_unavailable when Lead Attribution or callbacks are not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Callback id from syteops_leads_callbacks. |
| `do` | string | yes | done, not_lead, spam, test or reopen (reopen applies only to a closed callback). spam needs SyteOps 1.7.093 or newer. test needs SyteOps 1.7.156 or newer (an older one answers 422 invalid_action, nothing written) and confirm:true: it closes the callback as not a lead and marks every lead of that caller a test in batches, leaving Qualified and Customer leads as they are, and answers test \{marked, kept[], remaining, failed\} and notice: report them. A test lead drops out of every report, count, export and list, and nothing more is sent for it. reopen of such a callback takes off only those marks. test on a spam callback, or spam on a test one, is 409 state_changed. test does not add the number to the test callers (leads.test_callers_set does that). The param is do, not action. |
| `actor` | string | no | People slug of the person acting; must belong to the current holder of its Users slot. Send actor or as_user_id, not both. |
| `as_user_id` | integer | no | WordPress user ID of the person acting, resolved to their people slug; use instead of actor. Through MCP omit both to act as yourself. |
| `confirm` | boolean | no | Required (JSON true) for do spam, test, done, not_lead and reopen, sent after the operator confirmed it: spam and test mark every lead of this caller; the others can move leads' status, which is sent to RingTonic when that integration is on. It is sent to SyteOps only with do test (SyteOps requires it there); ignored and never sent for any other do. |


## `syteops_leads_callback_get`

Read-only. One callback with its 50 newest events (leads.callbacks_get, SyteOps 1.6.764+). With SyteOps 1.7.229 or later, connected tools (an API key, an Application Password or the MCP bridge) read callbacks as Masked whatever the contact-details setting: the list has no caller name; a get has no phone, name, summaries, caller-ID name, AI reason, transcript quotes or AI suggestions, and ai is empty. Signed-in people in wp-admin and the portal are unchanged. An older SyteOps still returns them while contact details are Full. Log nothing identifying. 404 not_found (also a row hidden from the acting account by the never-rang rule). events[]: &#123;kind, actor, at, payload}. Kinds: person actions, contact events, system_expired (1.6.786+); outbound_ and inbound_ completed, missed, recording, transcription, outbound_placed (missed: canceled = rep never pressed 1; no-answer; busy; inbound never changes status); contact_edited (1.6.780+; field names only); ai_read, ai_status, ai_dismissed (1.6.781+). Calls add event, duration, call_log_uuid, started_at, transcription_confidence. payload.api_key and payload.recording are booleans (an API key authorized it, never which key; never a recording link). Never a transcript. 409 callbacks_disabled while the RingTonic integration is off; 409 module_unavailable when Lead Attribution or callbacks are not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Callback id from syteops_leads_callbacks. |


## `syteops_leads_callbacks`

Read-only. Leads callback list: people to call back, one row per number, oldest first (leads.callbacks_list, SyteOps 1.6.764+). Default: open rows (open, returned, follow_up); closed (done, not_lead, expired) and held rows need status. Bad status: 422 invalid_status; page over 10000: 422 invalid_page. Rows the never-rang rule hides from the acting account are left out of the list and total. With SyteOps 1.7.229 or later, connected tools (an API key, an Application Password or the MCP bridge) read callbacks as Masked whatever the contact-details setting: the list has no caller name; a get has no phone, name, summaries, caller-ID name, AI reason, transcript quotes or AI suggestions, and ai is empty. Signed-in people in wp-admin and the portal are unchanged. An older SyteOps still returns them while contact details are Full. Returns &#123;items[], total, page, per_page, status}; item &#123;id, phone_masked, status, reason, display_name, carry_since, follow_up_date, follow_up_owner, closed_by, closed_at, last_lead_id, created_at, updated_at, expires_on (1.6.786+; 16th week, weekly list on)}. 1.7.093+ items add spam (marked Spam now), spam_withheld and spam_withheld_last (calls withheld since the last Spam press, and its time; kept on reopen). 409 callbacks_disabled while the RingTonic integration is off; 409 module_unavailable when Lead Attribution or callbacks are not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `status` | string | no | Which callbacks: open (default: open, returned, follow_up), closed (done, not_lead, expired), all (every status, held included), one status, or a comma list of open, returned, follow_up, done, not_lead, expired, held. An unknown word is 422 invalid_status. |
| `page` | integer | no | Page number from 1 to 10000 (default 1); above is 422 invalid_page. |
| `per_page` | integer | no | Rows per page, 1 to 200 (default 50). |


## `syteops_leads_create`

Add a lead by hand in SyteOps (a LinkedIn conversation, a referral, an event): a REAL lead made by leads.create with the hand-made lead rules (origin manual_mcp). Needs SyteOps 1.7.103 or newer whose leads.create takes allow_duplicate, otherwise refused with the site's version. PREVIEWS BY DEFAULT: dry_run defaults to true, and SyteOps then checks every param and answers what would be made, writing nothing. A real create needs dry_run:false AND confirm:true AND an idempotency_key; without any of them it is refused and nothing is sent. Takes source (required), campaign, link_owner (a tracked-link person slug), note, contact_name, contact_email, contact_phone, status (new, contacted or unqualified; default new), allow_duplicate and idempotency_key. At least one of contact_name, contact_phone or contact_email is required (422 missing_contact); a phone must read as E.164 (10 US digits, 11 starting with 1, or + and the country code; a number from another country needs its + and country code, or it is stored as a US number) and is stored so. QUIET BY DEFAULT: no new-lead email and no automation webhook unless the site's Leads setting manual_leads_notify is on; this tool sends no notify of its own. DUPLICATES: SyteOps checks the phone and email against existing leads (only under pii_mode full) and answers duplicates &#123;checked, matches:[&#123;ref, matched}]}, references only, never who; checked false is never "no duplicate". A live create that matches is refused 409 duplicate_lead with the references, and nothing is written; send allow_duplicate:true only after the operator says to add it anyway. The contact details typed here pass through the AI provider; when that matters, use the SyteOps portal form instead. idempotency_key: make one new key (for example a UUID) for each lead you mean to make, never containing personal data, and send the SAME key on any retry after an error or timeout; SyteOps then answers with the lead that key already made (idempotency_key_used:true, created:false) and makes no other. NEVER retry without the key the first call sent: a new key or no key makes another lead. When unsure whether a lead was made, check syteops_leads_list. Keys are site-wide and kept for good, and SyteOps does not compare the other params, so never reuse a key for a different lead. While a live create with a key is still running on the site, a second one with that key is refused; wait and send it again. A preview with a used key shows the id of that lead. note and the contact details are stored only as pii_mode allows (note only under pii_mode full): put no more personal data in them than needed. Live creates are rate limited (60 per hour by default): 429 rate_limited with error.retry_after_s; a dry run does not check the limit. Returns &#123;created, dry_run, id, ref, source, campaign, status, link_owner, test, first_seen, origin, notify, source_listed, campaign_listed, duplicates, idempotency_key_used, summary} (a preview adds rate_limit_remaining). SyteOps returns no contact detail and no note; summary is the lines to show the operator, and the one contact value it repeats is the contact_phone you sent, in the site's display format (not proof it was stored: under pii_mode masked the lead keeps only its last 4 digits, under off none). Errors: 422 invalid_source, invalid_campaign, invalid_link_owner, invalid_note, invalid_contact_name, invalid_contact_email, invalid_contact_phone, missing_contact, invalid_status, invalid_idempotency_key, invalid_params; 409 duplicate_lead, module_unavailable; 500 create_failed (nothing kept).

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `source` | string | yes | Required label, lowercased by SyteOps: 1 to 64 of a-z, 0-9, space, _ . -, starting with a letter or digit. |
| `campaign` | string | no | Optional campaign label, same rule as source; empty means none. |
| `link_owner` | string | no | Optional slug of a person in the tracked-link people list (422 invalid_link_owner otherwise). |
| `note` | string | no | Optional, at most 1000 characters. Kept only under pii_mode full; keep personal data out of it. |
| `contact_name` | string | no | Optional plain text, at most 200 characters. Stored as pii_mode allows (masked: initials). |
| `contact_email` | string | no | Optional valid email address. Stored as pii_mode allows; matched lowercased in the duplicate check. |
| `contact_phone` | string | no | Optional phone that reads as E.164: 10 US digits, 11 starting with 1, or + and 8 to 15 digits (+44 20 7946 0958). Stored as E.164, as pii_mode allows. |
| `status` | string | no | Optional starting status: new (default), contacted or unqualified. |
| `allow_duplicate` | boolean | no | Optional JSON boolean, default false. true adds the lead even when its phone or email matches a lead (otherwise 409 duplicate_lead). Only on the operator's say-so. |
| `idempotency_key` | string | no | Required for a real create, optional for a preview. 1 to 64 of A-Z a-z 0-9 _ . : - (case-sensitive). One new key per lead; the SAME key on every retry of that lead. |
| `confirm` | boolean | no | Must be JSON true, with dry_run:false, to create the lead. Never sent to SyteOps. |


## `syteops_leads_delete_confirm`

DESTRUCTIVE and permanent: deletes the leads a syteops_leads_delete_preview showed, and everything SyteOps keeps for them (SyteOps leads.delete_confirmed; SyteOps 1.6.954+). There is no undo. Call it ONLY after the operator has seen that preview's counts and told you in chat to delete, and with the RingTonic choice the operator gave; never decide it yourself. It takes the preview's confirm_token, exactly the preview's ids, ringtonic and confirm:true. The token is accepted only from a syteops_leads_delete_preview made by this same WordPress user on this site in the last 10 minutes, and only ONCE: whatever the answer, a second call with it is refused. Never retry this tool after an error: report the error, the results and the warnings to the operator, and on their say-so start again with a new preview. ringtonic has no default: soft_delete sends RingTonic's delete first (a SOFT delete: the contact leaves the contact list and its page, but RingTonic keeps a copy that is still matched by phone and is restored by the next contact push for the same person; an erasure request must also be raised with RingTonic); leave keeps the RingTonic contact. A lead without a RingTonic contact ignores the choice (outcome no_contact). Any refusal deletes nothing: 409 token_invalid (another id set, a change since the preview, another caller), token_expired, blocked, ringtonic_uuid_unknown (only the legacy contact id is known: use leave), ringtonic_unavailable, 404 not_found, 422 ringtonic_choice_required. Leads go in ascending id order, RingTonic first per lead; a failure stops the batch at that lead and the leads after it are not_attempted, while the ones before it stay deleted: 409 delete_in_progress or lead_changed, 502 ringtonic_failed (that lead untouched), 500 delete_failed (that lead untouched) or delete_partial (part of its data went). The answer always carries deleted[], results[] &#123;id, status: deleted, failed, partial or not_attempted, removed counts, ringtonic &#123;choice, outcome, http}}, audit_recorded, warnings[] and ringtonic_note: pass every warning and the ringtonic_note on to the operator. Needs a SyteOps Admin (403 forbidden otherwise); 409 module_unavailable while Lead Attribution is off. The legacy leads.delete (one lead, no preview, no token, no RingTonic choice) is refused by syteops_dispatch. SyteOps 1.8.038+: a lead whose linked callbacks are all hidden from the caller (never-rang or Likely Spam, only while call emails are not Off) is left out of lists and exports and answers like a missing one by id (404 not_found; found:false on delete_preview). An API key counts as outside every audience.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `ids` | array | yes | Exactly the ids of the preview that issued confirm_token (order does not matter). |
| `confirm_token` | string | yes | The confirm_token syteops_leads_delete_preview returned, unchanged. |
| `ringtonic` | string | yes | The operator's choice, no default. soft_delete: RingTonic's soft delete (the contact stays matchable by phone and revives on the next push). leave: keep the RingTonic contact. |
| `confirm` | boolean | yes | Required (true): the operator has confirmed this permanent delete in chat. |


## `syteops_leads_delete_preview`

Read-only. Shows what a PERMANENT delete of 1 to 25 leads would remove, so the operator can decide (SyteOps leads.delete_preview; SyteOps 1.6.954+). Changes nothing and never contacts RingTonic. Per lead: a label (status, created date, a source word), the counts of every kind of stored data (events, click_rows, callbacks, callback_events, calls, transcripts, attachments, meta, options, cron, pending_outbox, and the *_shared / *_with_batch counts of rows that are kept or go with another lead of the batch), the RingTonic contact (linked, uuid_known) and what each RingTonic choice would do (on_soft_delete: delete, refused_uuid_unknown, refused_not_configured or nothing; on_leave: kept or nothing), and blockers (not_found, held_for_review, contact_write_in_flight, ringtonic_push_in_flight, email_in_flight, call_in_flight, ai_read_in_flight). No names, emails, phones or messages: use the leads read tools for identity. When nothing blocks it returns deletable:true, a confirm_token and expires_at (10 minutes). AFTER THIS CALL: show the operator the per-lead counts, blockers and RingTonic plan, and ask whether to delete and which RingTonic choice to use (soft_delete or leave). Call syteops_leads_delete_confirm only when the operator says so in chat; never on your own judgment. RingTonic's delete is soft: the contact leaves the list but stays findable by phone and comes back on the next contact push for that person. Needs a SyteOps Admin (403 forbidden otherwise); 409 module_unavailable while Lead Attribution is off. The legacy leads.delete (one lead, no preview, no token, no RingTonic choice) is refused by syteops_dispatch. SyteOps 1.8.038+: a lead whose linked callbacks are all hidden from the caller (never-rang or Likely Spam, only while call emails are not Off) is left out of lists and exports and answers like a missing one by id (404 not_found; found:false on delete_preview). An API key counts as outside every audience.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `ids` | array | yes | Lead ids (WordPress post ids of the leads), 1 to 25. Read as one batch, deleted later in ascending order; duplicates collapse. |


## `syteops_leads_export`

Read-only. The lead ledger as rows, newest first (SyteOps leads.export; SyteOps 1.4.000+). Each row is the leads_list item plus attribution &#123;landing, referrer, utm_*, click ids, first_landing, originating_post, link_owner, link_kind, link_id, ft_via} (the utm values are free text from the link that was clicked): no name, email or phone field. On a SyteOps that cuts them (1.7.230+), a connected tool gets landing, referrer, first_landing and originating_post without their query string and fragment, as leads.get does (the UTM tags and click ids stay in their own fields); a signed-in person gets them as stored. status_reason (SyteOps 1.7.093+, absent on older) is spam on an Unqualified lead marked spam, else empty. This tool returns at most 200 rows; SyteOps itself returns at most its export cap (2000 unless the site lowers it) and, from SyteOps 1.7.075, says when it cut; SyteOps 1.7.078+ also leaves test leads out unless include_test is JSON true. Returns &#123;rows[], count (rows returned here), returned_by_syteops, truncated, truncated_by[] (tool_cap, syteops_cut when SyteOps says it cut, or syteops_limit when an older SyteOps that does not say returned 2000 rows), note}. When truncated is true the set MAY BE INCOMPLETE: narrow it with since and read again. Use syteops_leads_list to page through leads instead. 409 module_unavailable when Lead Attribution is not loaded. SyteOps 1.8.038+: a lead whose linked callbacks are all hidden from the caller (never-rang or Likely Spam, only while call emails are not Off) is left out of lists and exports and answers like a missing one by id (404 not_found; found:false on delete_preview). An API key counts as outside every audience.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `since` | string | no | Only leads created at or after this date or datetime (UTC unless it names a zone). Use it to narrow a truncated export. |
| `include_test` | boolean | no | JSON true also exports test leads, each row saying test true (default false: test leads are left out of rows and count; any other value counts as false). Needs SyteOps 1.7.078 or newer; an older SyteOps has no test leads and ignores it. |


## `syteops_leads_form_map_set`

Set or clear ONE form's field map: which form field fills the lead's contact_name, contact_email, contact_phone, contact_office_phone and form_message (SyteOps leads.form_map_set; SyteOps 1.7.223+). provider (fluent, cf7, wpforms or gravity) and form_id are required, then map (it REPLACES that form's whole map; every other form stays) and/or enabled, or clear:true alone. Field keys exactly as syteops_leads_forms_list gives them. Needs confirm:true (a JSON true, on the operator's go) on EVERY call, else refused and nothing is sent: while form_email_reply_to is on, the mapped contact_email is where replies to that form's team emails go, and any call can move it (a map without contact_email drops the stored one, enabled:true switches a stored one back on, clear drops it and stops contact details being copied to its leads). Send the full map you want kept. Returns &#123;form (provider:id), map (none, enabled or disabled)}. 422 invalid_map (a target or field key it does not know) or invalid_params; 404 form_not_found; 409 busy; 500 write_failed. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `provider` | string | yes | fluent, cf7, wpforms or gravity, exactly so. |
| `form_id` | string | yes | The form id, digits as a string. |
| `map` | object | no | \{target: field key\}, targets contact_name, contact_email, contact_phone, contact_office_phone, form_message (exact). Replaces the form's whole map: a target left out is dropped, contact_email included. |
| `enabled` | boolean | no | Use the map (true; the default for a new one) or keep it but stop using it (false). |
| `clear` | boolean | no | true removes this form's map; send it alone. |
| `confirm` | boolean | no | A JSON true, on the operator's go: required here on EVERY call (an absent or false confirm is refused and nothing is sent), because any call can change where replies to the form's team emails go while form_email_reply_to is on. Anything but a JSON boolean is refused here. |


## `syteops_leads_form_refuse_status`

Read-only. The spam-wave refusal for Fluent Forms (SyteOps leads.form_refuse_status; SyteOps 1.7.223+): &#123;mode (off, preview or on), rules (how many are saved), ignored_rules (saved but failing the checks, never used), forms[] &#123;form_id, refused, last_refused_at, would_refuse, last_would_refuse_at}, by_rule[] &#123;form_id, rule (its number now, or null when the rule was edited or removed), rule_hash (8 hex characters, never a pattern), refused, last_refused_at, would_refuse, last_would_refuse_at} on a SyteOps that has it}; times are ISO 8601 UTC or null. Never a pattern, field value, address or IP, and only these fields pass here. In preview mode would_refuse counts what on would have refused: read it before turning refusal on. Change it with syteops_leads_settings_set: form_refuse_mode (on needs confirm:true), form_refuse_rules (the whole list; a new rule while the mode is on needs confirm:true) and form_refuse_message. Takes no parameters. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_leads_forms_list`

Read-only. Fluent Forms, Contact Form 7, WPForms and Gravity Forms forms with their field keys and stored field map (SyteOps leads.forms_list; SyteOps 1.7.223+): &#123;forms &#123;provider: [&#123;form_id, title, fields[] &#123;key, label, type}, map (null or &#123;enabled, map &#123;target: field key}, custom (a count)}), stale_fields [&#123;target, field}] (the lead map targets whose field the form no longer has; empty when the form cannot be read), contact_push (null, or for a Fluent form with the RingTonic contact push on &#123;checked, name (mapped, unmapped, stale or unknown), stale_fields [&#123;slot, field}], form_missing}; a newer SyteOps only)}]}, targets (contact_name, contact_email, contact_phone, contact_office_phone, form_message)}. SyteOps masks anything in a title or label that reads as an address, link or number, and this tool masks again; field keys stay exact (only one holding an address or a link reads ***), because syteops_leads_form_map_set needs them. provider and form_id narrow the list. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `provider` | string | no | Only this form plugin: fluent, gravity, wpforms or cf7 (anything else is 422 invalid_params). |
| `form_id` | string | no | Only this form id (digits, as a string). |


## `syteops_leads_get`

Read-only. One lead with its attribution, event timeline and hash-chain status (SyteOps leads.get; SyteOps 1.4.000+). Returns &#123;id, ref, source, campaign, status, event_count, first_seen, rt_contact_id, attribution&#123;}, events[], chain&#123;ok, count, broken_at, reason}, event_details_included, event_details_missing (only when include_event_details is true and an event row exists)}: no name, email or phone field. From SyteOps 1.7.093 it also has status_reason (absent on older SyteOps): spam on an Unqualified lead marked spam (a reason on Unqualified, never a sixth status), else empty. By default each event leaves out payload, visitor_id and ip_hash, because SyteOps returns them unfiltered: payload holds client-supplied page-goal text (phone, label, href, selector, form_id) and a call event's ids; visitor_id is a browser id kept in a one-year cookie; ip_hash is a per-site hash of the visitor's IP address. All three are pseudonymous, and a web goal's payload text is not validated, so it can hold personal data. Send include_event_details:true only when you need them for this lead, and do not copy them into logs or tickets. A SyteOps that withholds them from connected tools (an API key, an Application Password or MCP) sends no payload and no ip_hash whatever include_event_details says, and returns every page and referrer address without its query string and fragment (the utm fields and click ids stay in their own fields): event_details_included is then false, or true with event_details_missing naming what no event row carries. The events always keep id, session_id, goal_type, page_url (its query keeps only utm and click-id parameters), referrer, the utm fields and click ids, device, created_at and the chain hashes; attribution utm values are free text from the link that was clicked. id is the lead id (a WordPress post id) from syteops_leads_list. 404 not_found; 409 module_unavailable when Lead Attribution is not loaded. syteops_dispatch with leads.get returns the events unfiltered by this plugin (SyteOps itself may leave fields out for a connected tool). 409 module_unavailable when Lead Attribution is not loaded. SyteOps 1.8.038+: a lead whose linked callbacks are all hidden from the caller (never-rang or Likely Spam, only while call emails are not Off) is left out of lists and exports and answers like a missing one by id (404 not_found; found:false on delete_preview). An API key counts as outside every audience.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Lead id from syteops_leads_list. |
| `include_event_details` | boolean | no | true adds each event's payload, visitor_id and ip_hash back if SyteOps returns them: a SyteOps that withholds them from connected tools sends no payload and no ip_hash whatever this says, and event_details_missing lists what the reply lacks. Default false (left out). Must be a JSON boolean. |


## `syteops_leads_goal_create`

Add a conversion goal, which makes leads from phone taps or form submits (SyteOps leads.goal_create; SyteOps 1.7.223+). trigger_type is tel_click, reveal_number or form_submit; form_provider auto (default), fluent, cf7, wpforms, gravity or generic; label (at most 100 characters), selector (CSS, at most 200; default a[href^="tel:"] for tel_click), id (at most 32, generated if left out), enabled and automation (default true). It never names a recipient: its leads go to whoever the settings already name. SyteOps answers 409 confirmation_required, writing nothing, when the goal is enabled and its leads would be mailed or sent out with the current settings (instant email, the CRM or automation webhook, a RingTonic contact push); send confirm:true only after the operator approved. A value the settings screen would change is 422 invalid_goal; 409 goal_exists, busy; 500 write_failed. Returns &#123;goal} as syteops_leads_goals_list shows it. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `trigger_type` | string | yes | tel_click, reveal_number or form_submit. |
| `form_provider` | string | no | auto (default), fluent, cf7, wpforms, gravity or generic. |
| `label` | string | no | Plain text, at most 100 characters (default Form submission or Phone call). |
| `selector` | string | no | CSS selector, at most 200 characters (default a[href^="tel:"] for tel_click, else none). |
| `id` | string | no | Goal id: lowercase letters, digits, _ and -, at most 32 (generated when left out). |
| `enabled` | boolean | no | Record leads from this goal (default true). |
| `automation` | boolean | no | Feed its leads to the automation webhook (default true). |
| `confirm` | boolean | no | A JSON true, on the operator's go, when SyteOps says its leads would be mailed or sent out. Anything but a JSON boolean is refused here. |


## `syteops_leads_goal_update`

Enable, disable or relabel one goal (SyteOps leads.goal_update; SyteOps 1.7.223+): id (required, from syteops_leads_goals_list) and at least one of enabled, automation, label. It cannot change the trigger, provider, selector or any recipient. SyteOps answers 409 confirmation_required, writing nothing, when it disables the goal (its leads stop being recorded) or when it would start mail or a send (enabling the goal, or turning automation on, while its leads would be mailed or sent out); send confirm:true only after the operator approved. 404 goal_not_found; 422 invalid_goal, invalid_params; 409 busy; 500 write_failed. Returns &#123;goal} (changed false when nothing differs). 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Goal id from syteops_leads_goals_list. |
| `enabled` | boolean | no | true records leads from this goal; false stops it (needs confirm:true). |
| `automation` | boolean | no | Feed its leads to the automation webhook. |
| `label` | string | no | Plain text, at most 100 characters. |
| `confirm` | boolean | no | A JSON true, on the operator's go, to disable the goal or when SyteOps says the change would start mail or a send. Anything but a JSON boolean is refused here. |


## `syteops_leads_goals_list`

Read-only. The conversion goals that make leads (SyteOps leads.goals_list; SyteOps 1.7.223+): goals[] &#123;id, label, enabled, trigger_type (tel_click, reveal_number or form_submit), form_provider, selector_set (whether a selector is stored; never the selector), automation (whether its leads feed the automation webhook)}. With none stored, SyteOps lists the defaults goal_telclick and goal_form. Labels are owner text: anything in one that reads as an address, link or phone number reads *** here, and only these fields pass. Takes no parameters. Change goals with syteops_leads_goal_create and syteops_leads_goal_update. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_leads_held_delete`

DESTRUCTIVE and permanent: deletes one held form entry from Fluent Forms through Fluent's own delete (SyteOps leads.held_delete; SyteOps 1.7.173+); it cannot be brought back. Answers the row (state deleted) and entry_deleted (false: Fluent did not finish; the entry stays held and is deleted again at day 30). SyteOps refuses with nothing changed: 404 not_found; 409 not_held, entry_missing, entry_moved, busy; 503 fluent_unavailable. Call it ONLY after syteops_leads_held_preview with do delete for this entry and the operator's go in chat, with that preview's confirm_token and confirm:true. The token works once, for this user, this entry and this action; never retry after an error: report it, and start again with a new preview on the operator's say-so.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `form_id` | integer | yes | The form id, as syteops_leads_held_list gives it. |
| `entry_id` | integer | yes | The Fluent entry id, as syteops_leads_held_list gives it. |
| `confirm_token` | string | yes | The confirm_token syteops_leads_held_preview returned for this entry and this action, unchanged. |
| `confirm` | boolean | yes | Required (JSON true): the operator confirmed this in chat. |


## `syteops_leads_held_list`

Read-only. The held form entries: Fluent Forms submissions held instead of sent because reCAPTCHA v3 scored them below their form's bar or no score could be read (SyteOps leads.held_list; SyteOps 1.7.173+). Newest first, at most 500. Returns &#123;items[] &#123;form_id, form_title, entry_id, reason (low_score or unreadable), score, bar, held_at, deletes_at, state (held, queued, running, released or deleted), interrupted, by, changed_at, lead_id}, total, max, unreadable &#123;day: count}, form_hold (18 fields, 1.7.205+: bar, switches, counts and times, full, full_alert, reminders), history[] (at most 1000, newest first)}; never a field value, name, email, phone, message, IP or the held inbox, and only these keys pass here. A held entry's Fluent entry is deleted for good at deletes_at (30 days after it was held). To release or delete one: syteops_leads_held_preview, then syteops_leads_held_release or syteops_leads_held_delete on the operator's go. Takes no parameters. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_leads_held_preview`

Read-only. The first step of releasing or deleting ONE held form entry (SyteOps leads.held_list; SyteOps 1.7.173+): answers that entry's row (ids, form title, reason, score, bar, times, state, who acted, lead id; never a field value or contact detail) and, while its state is held, a confirm_token for that one action (do: release or delete) on that one entry, valid 10 minutes, once, for you only. Changes nothing. AFTER THIS CALL: show the operator the row and what the action does, and call syteops_leads_held_release or syteops_leads_held_delete only when the operator says so in chat. 404-like not_found when the entry is not among the newest 500 held entries.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `form_id` | integer | yes | The form id, as syteops_leads_held_list gives it. |
| `entry_id` | integer | yes | The Fluent entry id, as syteops_leads_held_list gives it. |
| `do` | string | yes | release or delete: the token works only for this action. |


## `syteops_leads_held_release`

DESTRUCTIVE (it sends contact details on): releases one held form entry (SyteOps leads.held_release; SyteOps 1.7.173+). A WP-Cron run within minutes sends it on once, as if it had just arrived: Fluent's email notifications (the visitor's auto-reply included), every form integration feed, the Leads capture and the RingTonic contact push. It cannot be unsent. Answers the queued row; read syteops_leads_held_list for the outcome. SyteOps refuses with nothing changed: 404 not_found; 409 not_held, entry_missing, entry_moved, entry_spam, entry_trashed, entry_awaiting, entry_declined, expired, busy; 503 fluent_unavailable; 500 schedule_failed. Call it ONLY after syteops_leads_held_preview with do release for this entry and the operator's go in chat, with that preview's confirm_token and confirm:true. The token works once, for this user, this entry and this action; never retry after an error: report it, and start again with a new preview on the operator's say-so.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `form_id` | integer | yes | The form id, as syteops_leads_held_list gives it. |
| `entry_id` | integer | yes | The Fluent entry id, as syteops_leads_held_list gives it. |
| `confirm_token` | string | yes | The confirm_token syteops_leads_held_preview returned for this entry and this action, unchanged. |
| `confirm` | boolean | yes | Required (JSON true): the operator confirmed this in chat. |


## `syteops_leads_internal_status`

Read-only. What browsers marked internal do on this site (SyteOps leads.internal_status; SyteOps 1.7.223+): &#123;skip_marked, mark_configured, param_set, param_source, mark_days, mark_words, dropped, last_dropped_at, signal_cookie, hide_tap_only, test_mail_route_all, test_mail_dropped, test_mail_last_dropped_at, user_agent_rules [&#123;rule, matches, short}]}. param_set (a marking query parameter is saved; its name is never shown, and mark_words is written here without it), param_source (leads, review_settings or none), mark_days and mark_words (what a mark does) are newer. skip_marked, signal_cookie and hide_tap_only are the settings internal_skip_marked, internal_signal_cookie and open_leads_hide_tap_only (syteops_leads_settings_set changes them; skip_marked on needs confirm:true). dropped counts submissions that made no lead because of the mark: check it after turning the skip on (a real inquiry could be among them). test_mail_route_all is form_test_route_all_mail; test_mail_dropped counts form test emails not sent. user_agent_rules: each rule, the requests it matched, and short (under the 6 characters a new rule needs). Times are ISO 8601 UTC or empty. Any other field or shape reads null. Takes no parameters. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_leads_list`

Read-only. A page of captured leads, newest first (SyteOps leads.list; SyteOps 1.4.000+, and page needs 1.6.764+). Each item is &#123;id, ref, source, campaign, status, event_count, first_seen, rt_contact_id}: no name, email or phone. From SyteOps 1.7.093 an item also has status_reason (absent on older SyteOps): spam on an Unqualified lead marked spam, else empty. Spam is a reason on the Unqualified status, never a sixth status. rt_contact_id is RingTonic's contact id (empty when the lead has none; SyteOps 1.5.080+). Items also carry, absent on older SyteOps: score (a whole number, or null when the lead was never scored, never 0; 1.7.075+), tier (the tier slug, or null when unscored or without a tier; 1.7.075+), tier_manual (true only when the tier was set by hand with leads.set_tier, which a re-score keeps; 1.7.076+), test (true only on a test lead, so false unless include_test; 1.7.078+) and test_marked (&#123;at, by, via} on a lead marked a test later, else null; 1.7.156+). From 1.7.088 the reply has schema 2 and items add deal_value_cents (whole cents, or null when no deal value was set), deal_currency (null exactly when deal_value_cents is) and last_status_change_at (ISO 8601 UTC, or null). Returns &#123;schema, items[], total, page, per_page}. per_page is clamped to 1 to 200 (default 25); page is 1 to 10000 (above is 422 invalid_page). source matches a lead's source exactly. since is a date or datetime compared with the lead's creation time (UTC), inclusive. Test leads are left out of items and total unless include_test is JSON true. 409 module_unavailable when Lead Attribution is not loaded. SyteOps 1.8.038+: a lead whose linked callbacks are all hidden from the caller (never-rang or Likely Spam, only while call emails are not Off) is left out of lists and exports and answers like a missing one by id (404 not_found; found:false on delete_preview). An API key counts as outside every audience.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `per_page` | integer | no | Leads per page, 1 to 200 (default 25); outside that range is clamped. |
| `page` | integer | no | Page number from 1 to 10000 (default 1); above is 422 invalid_page. |
| `source` | string | no | Only leads with exactly this source word. |
| `since` | string | no | Only leads created at or after this date or datetime (UTC unless it names a zone). |
| `include_test` | boolean | no | JSON true also lists test leads, each row saying test true (default false: test leads are left out of items and total; any other value counts as false). Needs SyteOps 1.7.078 or newer; an older SyteOps has no test leads and ignores it. |


## `syteops_leads_people_issue_link`

Issue, or return, the people link of the person in a Users slot: the stable slug a callback closure and a call are credited to (SyteOps leads.people_issue_link; SyteOps 1.6.776+). Idempotent: a repeat returns the same slug with issued false. No tracked link rows are generated. 404 not_found for an empty slot; 422 name_required unless the person has a first and a last name; 409 registry_busy when the registry could not be locked (retry); 409 module_unavailable when Tracked links are not loaded. Returns &#123;user_num, slug, name, issued}.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `user_num` | string | yes | Users slot number, one to three digits as a string, for example "007" or "7". |


## `syteops_leads_privacy_status`

Read-only. Whether the Leads eraser and exporter are registered as WordPress privacy hooks (Tools > Erase / Export Personal Data), what they search by and how many leads are held (SyteOps leads.privacy_status, 1.7.230+; only on a SyteOps that has it): &#123;eraser_registered, exporter_registered, switchable (always false), search (email_only), pii_mode (full, masked or off), leads_held, leads_unmatchable, notice_shown}. They are WordPress privacy hooks, not switchable: a site must always be able to answer an erasure request, and nothing runs until an administrator starts a request in the WordPress tool; there is deliberately no write or on/off operation. They work on an email address only: leads_unmatchable counts leads whose contact details are masked or empty, which no email search finds, and while it is above 0 or pii_mode is not full every erase and export result carries a notice (notice_shown) that finding nothing does not prove nothing is held. leads_held counts every lead in any status. Counts, words and flags only: no name, address, number or lead reference, and only these fields pass here. 409 module_unavailable when Leads is not loaded. Takes no parameters. SyteOps' read-only key cannot call it.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_leads_recipients_list`

Read-only. Who a call or form setting can name (SyteOps leads.recipients_list; SyteOps 1.7.223+): &#123;users[] &#123;ref (u:001 to u:020), name (the first name, in clear), email (masked, like t***@example.com, or empty), usable}, mailboxes[] &#123;ref (m:&lt;id>), label, email (masked), tag}}. Name people in a setting by ref (call_email_admin, call_email_default, call_test_inbox and the like), never by address. A masked address is not the address: never send it back in a write. Here an email that is not masked reads ***, a ref of another shape reads null, and text in a label or tag that reads as an address, link or phone number reads ***. Takes no parameters. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_leads_retention_preview`

Read-only. What the "blank call words after N days" job would blank, as counts (SyteOps leads.retention_preview, 1.7.232+; only on a SyteOps that has it). Counts only: no word, number or name. Works while the job is off, so a number can be judged before it is saved. days (a whole number, 30 to 3650) defaults to the saved number; 422 invalid_params when none is saved. Returns &#123;enabled, days_saved, days_effective, minimum_days, suggested_days, preview_days, would_blank &#123;rows, fields, by_kind &#123;kind: count}}, in_flight, scanned, complete (false: the counts are a lower bound), last_run &#123;last_run_at and last_complete_at (Unix times, 0 never), days, runs, rows, fields, last &#123;scanned, rows, fields, busy, raced, complete}}: no other key passes}. The job is OFF on every site; once on, it blanks the words of old calls for good (staff notes are kept). It is set with syteops_leads_settings_set (retention_blank_words_enabled, retention_blank_words_days), which needs confirm:true to turn it on. 409 module_unavailable when Leads is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `days` | integer | no | Whole days, 30 to 3650: count what a run with this many days would blank. Omit to use the saved number. |


## `syteops_leads_rt_contact_resend`

Send again: put one lead's FAILED RingTonic contact pushes (the ones whose retries ran out) back in the queue with a fresh set of attempts (SyteOps leads.rt_contact_resend, 1.7.230+; only on a SyteOps that has it). This sends the lead's contact details to RingTonic again, so it needs confirm:true (a JSON true), sent only after the operator approved it; without one nothing is sent here. The push keeps its external id, so RingTonic reads a repeat as the same contact. Only failed pushes are touched, never sent, partial, skipped or queued ones; a test lead is refused (409 test_lead), as is a lead marked spam in SyteOps (409 spam_lead) and a lead with nothing failed (409 nothing_to_send); 404 not_found, 409 module_unavailable. How many failed pushes there are comes from syteops_ringtonic_status contact_push. Returns counts only, never a name, number or address: &#123;id, failed (the lead's failed pushes), reset (put back in the queue), busy (left alone: an attempt was running)}; changed is true when any push was reset.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Lead id from syteops_leads_list. |
| `confirm` | boolean | yes | Required (true): this sends the lead's contact details to RingTonic again for each failed push. Send it only after the operator approved it. |


## `syteops_leads_set_name`

Rename a lead in the SyteOps New leads list (status New, not held, not a test lead): SyteOps leads.set_name, SyteOps 1.7.107+, refused on an older or unreadable version or when its manifest entry lacks dry_run or expect_name. SyteOps stores the name as one a person confirmed (a caller-ID or AI name never replaces it), updates RingTonic's contact shortly after when RingTonic is on, and sends contact_updated to the webhooks that already got the lead. PREVIEWS BY DEFAULT: SyteOps checks everything and answers would_save or unchanged, writing and sending nothing. A rename needs dry_run:false AND confirm:true (JSON booleans), only on the operator's go; otherwise it is refused and nothing is sent. A name typed into a repo session passes through the AI provider; when that matters, rename the lead on the SyteOps private page (New leads, Edit name). No read tool here returns a lead's name, so expect_name comes from the operator. Returns &#123;lead, result (would_save, saved or unchanged), dry_run, name}. Errors: 404 not_found; 409 not_in_new_leads, name_changed, busy, contact_details_not_full (pii_mode must be full), module_unavailable; 422 name_required, name_too_long, invalid_name, invalid_params. SyteOps 1.8.038+: a lead whose linked callbacks are all hidden from the caller (never-rang or Likely Spam, only while call emails are not Off) is left out of lists and exports and answers like a missing one by id (404 not_found; found:false on delete_preview). An API key counts as outside every audience.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `lead` | integer | yes | Lead id (a WordPress post id) from syteops_leads_list. |
| `name` | string | yes | The new name: plain text, 1 to 200 characters, spaces collapsed, split at the first space into first and last name (each at most 100). A name cannot be cleared. |
| `expect_name` | string | yes | Required: the name the lead holds now, as the operator reads it (an empty string when it has none). When the stored name is no longer that, nothing is written (409 name_changed). |
| `confirm` | boolean | no | Must be JSON true, with dry_run:false, to rename. Sent to SyteOps only if its leads.set_name declares confirm. |


## `syteops_leads_set_status`

Set one lead's pipeline status: new, contacted, qualified, unqualified or customer (SyteOps leads.set_status; SyteOps 1.4.000+, reason 1.7.093+). Needs confirm:true (a JSON true), sent only on the operator's go: the change is sent to RingTonic when that integration is on; pass expect (the status you last saw; SyteOps 1.8.036+) to avoid overwriting a newer one. reason spam marks the lead spam (status unqualified or left out; another status is 422 invalid_reason_status) and reason "" removes the mark, leaving it Unqualified; spam is a reason on Unqualified, never a sixth status. Without reason, a move to another status removes a spam mark and unqualified keeps it. not_spam is accepted and changes nothing (with a reason it is 422 reason_conflict). value_cents (whole cents) and currency (ISO 4217, default the site's deal currency) also set the deal value. On an older site asking for spam is refused: site too old for Spam (needs SyteOps 1.7.093). Errors: 404 not_found; 409 test_lead (a test lead cannot be marked spam), busy, state_changed, stale (expect differs from the stored status); 422 invalid_status, invalid_reason, invalid_expect. Returns &#123;id, status, label, reason, deal_value_cents?, deal_currency?}. 409 module_unavailable when Lead Attribution is not loaded. SyteOps 1.8.038+: a lead whose linked callbacks are all hidden from the caller (never-rang or Likely Spam, only while call emails are not Off) is left out of lists and exports and answers like a missing one by id (404 not_found; found:false on delete_preview). An API key counts as outside every audience.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Lead id from syteops_leads_list. |
| `status` | string | no | The new status. Required unless reason is sent. |
| `reason` | string | no | spam marks the lead spam; "" removes the mark. Leave it out to keep the old behavior. |
| `not_spam` | boolean | no | Accepted; changes nothing. |
| `expect` | string | no | The status you last saw ("" for a lead with no status). If the lead holds another one, nothing changes: 409 stale. |
| `value_cents` | integer | no | Deal value in whole cents (the smallest currency unit). |
| `currency` | string | no | ISO 4217 code, for example USD (default: the site's deal currency). |
| `confirm` | boolean | yes | Required (true): a JSON true, sent only after the operator confirmed the change ("true", 1 and false are refused, nothing sent). The status change is sent to RingTonic when that integration is on. Not sent to SyteOps. |


## `syteops_leads_set_tier`

Set one lead's tier by hand to one of the site's configured tiers (for example to park a vetted lead as Cold), or give it back to scoring with tier auto (SyteOps leads.set_tier; SyteOps 1.7.076+). A hand-set tier is kept: a re-score still updates the score but never the tier, and sends no tier change to the CRM or automation webhook. An unknown tier is 422 invalid_tier, which lists the valid slugs; 404 not_found. Returns &#123;id, tier, tier_label, tier_manual}; changed is false when the lead already held that tier by hand. 409 module_unavailable when Lead Attribution is not loaded. SyteOps 1.8.038+: a lead whose linked callbacks are all hidden from the caller (never-rang or Likely Spam, only while call emails are not Off) is left out of lists and exports and answers like a missing one by id (404 not_found; found:false on delete_preview). An API key counts as outside every audience.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Lead id from syteops_leads_list. |
| `tier` | string | yes | A configured tier slug exactly as the site defines it, or auto (clears the hand-set mark; an unscored lead ends with no tier). |


## `syteops_leads_settings_get`

Read-only. The Leads settings as the code uses them (SyteOps leads.settings_get; SyteOps 1.6.776+): &#123;settings, keys: &#123;key: &#123;type, writable, masked, egress, confirm}}, notes}; egress and confirm are 1.6.787+. confirm true: syteops_leads_settings_set needs confirm:true to change that key, but only for the value that sends or loses something: turning on ringtonic_contact_fallback, form_email_reply_to, form_test_route_all_mail or internal_skip_marked, form_refuse_mode on, call_email_unlisted admin, ringtonic_contact_internal push, a new form_refuse_rules rule while the mode is on. Pass keys to read only some (422 unknown_setting, invalid_params). crm_webhook_url, automation_webhook_url and internal_drop_cookie_value read "" or "[set]", never the value; so do the write-only internal_param, internal_cookie, internal_header, internal_drop_cookie_name and the _value keys ("[set]" means unchanged). pii_mode is the mode in force. Never returns a RingTonic secret. These come back in clear, but do not copy them elsewhere: recipient_emails, email_reply_to, ringtonic_caller_id_number, and form_refuse_rules (its patterns can hold addresses or domains) and form_refuse_message. 409 module_unavailable when the Leads settings are not loaded. Read it before syteops_leads_settings_set.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `keys` | array | no | Only these setting keys (default: all). A non-string entry is 422 invalid_params; an unknown key is 422 unknown_setting. |


## `syteops_leads_settings_set`

Set one or more Leads settings in one write, all or nothing (leads.settings_set; SyteOps 1.6.776+). Changes live lead routing; read syteops_leads_settings_get first. 422, nothing written: unknown_setting; screen_only_setting (ringtonic_noabort); invalid_setting (a value the screen refuses: a loopback, private or metadata webhook address, a sent-back "[set" placeholder, a bad recipient_emails entry); secret_setting (RingTonic secrets: `wp syteops systems-api set --stdin` or upload-plugin-release.sh set-secret; internal_drop_cookie_value: see settings); invalid_params (settings empty/list); 409 module_unavailable. 409 confirmation_required unless confirm is true for a key whose settings_get keys entry has confirm true (1.6.787+; see keys&#123;k}.confirm). Fallback: pii_mode, ringtonic_store_call_summary, crm_webhook_url, automation_webhook_url, recipient_emails, email_reply_to, callbacks_summary_slots, callbacks_reminders_enabled, callbacks_reminder_slots, callbacks_weekly_slots, callbacks_deal_summary_enabled, and from 1.6.804 automation_webhook_enabled, crm_webhook_enabled, email_instant_enabled, email_periodic_enabled, ringtonic_contact_forms, ringtonic_contact_field_names, ringtonic_contact_internal=push. Resending the same value needs none. Six internal_* keys are write-only.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `settings` | object | yes | A non-empty object of \{setting: value\}, all applied or none. Read syteops_leads_settings_get first for the keys, their types and which are writable. Lists and maps are JSON values. Call email keys (SyteOps 1.7.147+: call_email_mode, call_email_voicemail, call_email_missed, call_email_answered, call_email_admin, call_email_admin_copy, call_email_default, call_email_lines, call_test_inbox) name people by reference only, a Users slot (u:001) or a shared mailbox (m:\<id\>), never an address. call_email_lines replaces the whole list of line rows \{uuid, name, label, tell, to, lead, direct\} and one inexact row refuses it all: send rows exactly as syteops_leads_settings_get returns them, each with tell. call_test_numbers is screen only: use leads.test_callers_set. SyteOps 1.7.225 to 1.7.228 settings, checked here before anything is sent (a wrong JSON type is refused): US phone formatting on chosen form fields (form_phone_format_enabled, a JSON boolean; form_phone_format_fields, rows \{form_id, fields\}); six per-form rules, each a JSON boolean switch with its rows (form_allow_values_enabled / form_allow_values, form_pass_mark_enabled / form_pass_marks, form_autocomplete_enabled / form_autocomplete_fields, form_check_enabled / form_checks, form_privacy_enabled / form_privacy_lines, form_call_button_enabled / form_call_buttons); form_email_safe_mailto (a JSON boolean); SyteOps 1.7.235 (checked here, nothing sent when refused): form_email_safe_links (a JSON boolean, off by default: form notification tel: and address links are rebuilt from the submitted values) and published_phone_number (the site's one public phone number: a string SyteOps can dial: 10 digits not starting with 0 or 1, 11 digits starting with 1, or + and a country code with 8 to 15 digits not starting with 0 (+ with exactly 10 digits not starting with 1 is refused); at most 40 characters; "" clears it; no confirm; a refusal never repeats the number); SyteOps 1.7.237 (checked here, nothing sent when refused): three more JSON booleans, all off by default, no confirm, kept by an import: form_email_tidy_empty_message (drops the empty Message row from a form notification), form_call_buttons_use_published_number (a form_call_buttons row with no number takes published_phone_number) and form_markup_parity (the privacy line and call button markup of the hotelloans form layout). SyteOps 1.7.243 (checked here): callbacks_qualify_control, a JSON boolean, on by default (whether a Callbacks row and its lead panel may set the lead's status); no confirm. A form_call_buttons row is \{form_id, number, dial, text\}: number may be left out (3 to 30 characters of digits and + ( ) . - and spaces, at least 3 digits, when sent; null and "" are refused); dial needs a number (3 to 20 digits, a leading + allowed); text holds \{number\} once (at most 80 characters, no \< or \>); one row per form, at most 50 rows; a refusal never repeats a value. An older SyteOps answers unknown_setting for the three switches, and refuses the whole write for a row with no number (that needs SyteOps 1.7.237+). GA4-named events (ga4_events_enabled, a JSON boolean; ga4_event_form_start, ga4_event_form_submit, ga4_event_phone_tap, GA4 event names as text, "" clears one; ga4_events_transport gtag or datalayer; ga4_events_yield_to, a list of element ids). SyteOps asks confirm:true (409 confirmation_required) to turn on the phone format, the allow list, the checks or the GA4 events, to add a field or rule to them while on, and to move GA4 to datalayer while no consent signal is wired. None of them decides who receives an email. The consent fallback of 1.7.228 is not a setting. On a SyteOps that has it, call_email_lines_autobind (a JSON boolean, checked here; default off) gives each unbound call email line row the campaign id seen for its name, at the call that shows the id; it needs confirm:true for either value. Six internal_* keys are write-only: internal_param, internal_cookie, internal_cookie_value, internal_header, internal_header_value and internal_drop_cookie_name. A read shows each as "" (empty) or "[set]" (saved). "[set]" means unchanged (a sent "[set]" is taken out before the call). Send a new value to change one, or "" clears it. A value that is not a string is refused here, nothing sent. internal_drop_cookie_value is a secret SyteOps refuses (secret_setting); set it in the SyteOps Leads screen or with `wp syteops leads setting set internal_drop_cookie_value -`. The switches internal_skip_marked, internal_signal_cookie and internal_cookie_drops_form_lead are ordinary settings. internal_user_agents is printed in the consent config of every public page, so a private test-runner marker belongs in the drop cookie (masked), not in the user-agent list. Blank call words after N days (SyteOps 1.7.232; OFF on every site): retention_blank_words_enabled, a JSON boolean, and retention_blank_words_days, a JSON whole number (0 none, or 30 to 3650), checked here. Turning it on, or any number above 0, needs confirm:true (SyteOps asks its own too): once on, it blanks old call words for good. See syteops_leads_retention_preview. SyteOps 1.8.013 (checked here, nothing sent when refused): qualification_crm_send (a JSON boolean, on by default: while scoring is on, each scored lead's score, tier and answers go to the CRM and automation webhooks that are set; off, a scored lead and its later edits are not sent) and hot_warm_crm_send (a JSON boolean, off by default: while the Hot and Warm rule is on and scoring is off, each labeled lead, with its tier and no score, goes there). Turning either on needs confirm:true; confirm for them is taken only as a JSON boolean. hot_warm_more_rules (default [], no confirm) is a JSON list, the whole list of Hot and Warm rules for more forms: at most 9 entries \{rule: \{form_id, answered_fields, unanswered_values, text_field, patterns, ignore_case, max_chars, deal_field, tag_field, tag\}, subject: \{feeds, never_feeds, anchor\}\}; [] clears; SyteOps refuses two rules for one form, the first rule's form included. SyteOps 1.8.014 and 1.8.015 (JSON booleans, off by default, checked here): repeat_caller_links (the switch repeat_caller: Repeat Caller badge and Same person panel; no confirm) and ringtonic_call_status_inbound (a newer Qualified or Not qualified set on a call in RingTonic moves its lead; turning it on needs confirm:true, taken only as a JSON boolean). SyteOps 1.8.016: form_call_button_style (a JSON boolean, off by default, no confirm: a centered outline look for the form call button in the brand colors; the switch of the same name). |
| `confirm` | boolean | yes | A JSON true, on the operator's go, whenever settings carries a key that decides who receives: recipient_emails, email_reply_to, call_email_admin, call_email_default, call_email_lines, call_email_lines_autobind (either value), call_test_inbox, callbacks_summary_slots, callbacks_reminder_slots, callbacks_weekly_slots, a copy switch (call_email_admin_copy, callbacks_reminder_copy_enabled), or a held form entries setting (form_hold_inbox, form_hold_enabled, form_hold_forms, SyteOps 1.7.172+; form_hold_bar, 1.7.205+: the mail of a held submission goes only to that inbox), or call_email_unlisted (SyteOps 1.7.200+: exactly default, admin or ignore, checked here: admin sends an unlisted line's team mail to the call admin alone, ignore (1.7.242+): no lead and no call email for a call on a campaign with no line row (SyteOps refuses it unless call emails are Live and a line row exists); every value), or form_email_reply_to (SyteOps 1.7.223+: replies to a form's team emails go to the address in the field mapped as contact_email; either value) or form_test_route_all_mail (SyteOps 1.7.223+: every email of a signed test submission of a recognized form, Fluent Forms, Contact Form 7, WPForms, Gravity Forms or one the site's code names, goes to the test inbox alone; either value) (refused here otherwise, even unchanged, and nothing is sent). Also a JSON true for retention_blank_words_enabled true or retention_blank_words_days above 0 (SyteOps 1.7.232+: once on it blanks old call words for good); switching it off or days 0 needs none. Otherwise true only when this call changes a key that syteops_leads_settings_get marks confirm (check keys\{k\}.confirm first): pii_mode, ringtonic_store_call_summary or a data-egress key (crm_webhook_url, automation_webhook_url, recipient_emails, email_reply_to; SyteOps 1.6.786+ also callbacks_summary_slots, callbacks_reminders_enabled, callbacks_reminder_slots, callbacks_weekly_slots; SyteOps 1.6.804+ also the off-site switches automation_webhook_enabled, crm_webhook_enabled, email_instant_enabled, email_periodic_enabled, ringtonic_contact_forms, ringtonic_contact_field_names, ringtonic_contact_internal=push; SyteOps 1.6.967+ also the AI deal summary switch callbacks_deal_summary_enabled; SyteOps 1.7.147+ also the call_email_* keys and call_test_inbox; SyteOps 1.8.013+ also turning on qualification_crm_send or hot_warm_crm_send; 1.8.015+ also turning on ringtonic_call_status_inbound) and the operator approved it; false otherwise. |


## `syteops_leads_setup_apply`

The standard lead setup (SyteOps leads.setup_apply; SyteOps 1.7.223+; works with the Leads module off). Without confirm:true, or with dry_run:true, it only LISTS what it would change and writes nothing: a normal answer, not an error. With confirm:true it may turn the Leads module on, add a form goal for each form plugin that has none, set internal_cookie and internal_param when given and none is saved, set internal_signal_cookie when never saved, allow form test links when a test inbox is set, turn on the spam-check visitor messages, and set the email_look keys given that are not saved yet (logo_url, footer_text and the like go out in every email). It never replaces a set value, never turns on a switch saved off, never changes who receives and never starts mail, sends, holds or refusals: those come back in needs_a_yes with the command to run. Returns &#123;applied, dry_run, changes[] &#123;step, what}, needs_a_yes[] &#123;what, command}, skipped[]}. Show the operator the listing before sending confirm:true. 422 invalid_params, invalid_setting; 409 busy; 500 write_failed.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `confirm` | boolean | no | A JSON true, on the operator's go after they saw the listing, applies; false or left out only lists. Anything but a JSON boolean is refused here. |
| `internal_cookie` | string | no | Name of the cookie that marks an internal browser; set only when none is saved. |
| `internal_param` | string | no | Name of the query parameter that marks an internal browser; set only when none is saved. |
| `internal_signal_cookie` | boolean | no | true sets the syteops_no_count analytics cookie switch; skipped once a value was saved. |
| `email_look` | object | no | Email look keys, the ones syteops_email_look_set takes (enabled, layout, logo_url, logo_width, primary, link, footer_text, footer_bar and the like, and from SyteOps 1.7.227 form_credit, form_credit_dark_css and form_mobile_fixes, JSON booleans that change only Fluent Forms emails); only those not saved yet are set. An unknown key or a value of the wrong type is refused here before anything is sent. They show in every email SyteOps sends. |


## `syteops_leads_setup_status`

Read-only. The whole lead setup as states, never a value (SyteOps leads.setup_status; SyteOps 1.7.223+; works with Leads off). Returns &#123;schema, module &#123;active}, features &#123;setting: on, off, a listed choice or other}, values &#123;setting: set or empty}, goals &#123;total, enabled, by_trigger, form_by_provider}, forms &#123;fluent|gravity|wpforms|cf7: &#123;available, forms[] &#123;form_id, has_goal, map (none, enabled or disabled), mapped &#123;name, email, phone}, recaptcha and owns (Fluent only)}}}, inboxes &#123;test_inbox, held_inbox, call_admin: set, unusable or empty}, cron &#123;alive}, mail_sender &#123;present, name, configured}, email_look, indexnow &#123;switch, ready, reason, auto_indexing, key}, consent (SyteOps 1.7.233+) &#123;tool_enabled, not_seen_samples, not_seen_last, no_signal_refusals, no_signal_last, window_hours, problem, front_end, front_end_checked_at (last two 1.7.236+)}, ringtonic_keys &#123;api_key, calls_api_key, webhook_secret: set or unset}, owns &#123;call_source, call_summary}, stale_fields &#123;checked, count}, missing[] (what is lacking), notes[] (worth knowing)}. Only these fields pass: a features, values, inboxes or ringtonic_keys entry that is not one short lowercase word reads null; text that reads as an address, link or phone number reads ***. Takes no parameters. Read it before syteops_leads_setup_apply.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

_No parameters._


## `syteops_leads_stats`

Read-only. Counts of the published leads created in a date range, with no lead personal data: no email, name, phone, IP, visitor id, lead id or raw URL (SyteOps leads.stats; first shipped in SyteOps 1.7.073). Counts by source, campaign, tier, status, originating post (by_originating_post: the page that sent the visitor to the form) and first landing (by_first_landing), plus by_attributed_page, one page per lead (the originating post when it is a valid path, else the first landing), so only that list can be added up. from and to are strict YYYY-MM-DD dates in the site timezone, from not after to, at most 366 days; to defaults to today and from to 29 days before to. A lead counts on the day it was created. exclude_status is a comma list of new, contacted, qualified, unqualified and customer to leave out of every count; excluded says how many each removed. include_test is default false: test leads are in no count unless it is JSON true. include_test needs SyteOps 1.7.078 or newer; 1.7.073 to 1.7.077 refuse it (422 invalid_params), so leave it out there. Caps: each by_source, by_campaign, by_tier and by_status map names at most the 100 largest values and folds the rest into (other), which also holds values that are not short plain labels. Each page list has at most 200 &#123;path, count} rows (same-site paths, no query string except a plain-permalink /?p=N), and truncated&#123;originating_post, first_landing, attributed_page} says whether rows were dropped. Past 1,000 page lookups the rest count as (other) and path_lookups_capped is true. Returns &#123;schema, from, to, timezone, generated_at, exclude_status[], include_test, excluded&#123;}, total, by_source&#123;}, by_campaign&#123;}, by_tier&#123;}, by_status&#123;}, by_originating_post[], by_first_landing[], by_attributed_page[], truncated&#123;}, unattributed&#123;}, path_lookups_capped, coverage&#123;web_leads, attributed, ratio}}; include_test is echoed only from 1.7.078. From SyteOps 1.7.093 it also returns spam (the spam leads among those counted) and by_reason (that count by reason, &#123;spam: N}), both absent on older SyteOps; spam is a reason on the Unqualified status, so a spam lead is also counted under unqualified in by_status and exclude_status unqualified leaves spam out too. 400 invalid_from, invalid_to, range_inverted or range_too_long; 422 invalid_status or invalid_params; 500 query_failed (never zero counts for a failed read). 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `from` | string | no | First day, YYYY-MM-DD, site timezone (default: 29 days before to). |
| `to` | string | no | Last day, YYYY-MM-DD, site timezone (default: today). At most 366 days from from. |
| `exclude_status` | string | no | Comma list of statuses to leave out of every count: new, contacted, qualified, unqualified, customer. |
| `include_test` | boolean | no | JSON true also counts test leads (default false). Needs SyteOps 1.7.078 or newer. |


## `syteops_linkedin_groups_add`

Saves one LinkedIn group to one person's list and answers the updated list (SyteOps linkedin_groups.add; SyteOps 1.6.929+). Not destructive. address is the numeric group id (1234567) or the group page address (https://www.linkedin.com/groups/1234567/); only the numeric id is stored, and any other host, scheme, slug, extra path, port or spaces is 422 invalid_address. name is plain text of 1 to 80 characters with no angle brackets or invisible characters: blank is 422 name_required, anything else wrong is 422 name_invalid (refused, never cleaned). The same group twice is 409 duplicate_group; a 21st group is 409 list_full (20 per person). 409 busy means another write for that person held the lock and nothing was written: retry once or twice. Works before the person's dialog is offered, so groups can be staged. Returns &#123;user_id, groups[]: &#123;id, name, url}, count, max: 20}; groups is the whole list after the call in saved order, id is the numeric group id as a string, url is https://www.linkedin.com/groups/&#123;id}/; add and remove also return changed:true. 409 module_unavailable when the saved-groups feature is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `user_id` | integer | yes | WordPress user id of the person whose saved LinkedIn groups to use (404 user_not_found when no such user). Only that person's list is read or written. |
| `name` | string | yes | The group name as the person will see it: plain text, 1 to 80 characters. |
| `address` | string | yes | The LinkedIn group: its numeric id or its page address (https://www.linkedin.com/groups/1234567/). |


## `syteops_linkedin_groups_list`

Read-only. One person's saved LinkedIn groups, the list their Share to LinkedIn dialog offers (SyteOps linkedin_groups.list; SyteOps 1.6.929+). LinkedIn has no groups API, so the lists are typed in by hand; this reads the saved copy and works whether or not the dialog is offered to that person right now. Returns &#123;user_id, groups[]: &#123;id, name, url}, count, max: 20}; groups is the whole list after the call in saved order, id is the numeric group id as a string, url is https://www.linkedin.com/groups/&#123;id}/; add and remove also return changed:true. 409 module_unavailable when the saved-groups feature is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `user_id` | integer | yes | WordPress user id of the person whose saved LinkedIn groups to use (404 user_not_found when no such user). Only that person's list is read or written. |


## `syteops_linkedin_groups_remove`

DESTRUCTIVE: removes one saved LinkedIn group from one person's list and answers the updated list (SyteOps linkedin_groups.remove; SyteOps 1.6.929+). Needs confirm:true; without it SyteOps answers 409 confirmation_required and removes nothing. Read the list first with syteops_linkedin_groups_list. id is the numeric group id exactly as the list returns it (an address is not accepted): 422 invalid_group_id when it is not numeric, 404 group_not_found when it is not in that person's list. 409 busy means nothing changed: retry once or twice. The removal leaves an activity row in the Content Pipelines ledger. Returns &#123;user_id, groups[]: &#123;id, name, url}, count, max: 20}; groups is the whole list after the call in saved order, id is the numeric group id as a string, url is https://www.linkedin.com/groups/&#123;id}/; add and remove also return changed:true. 409 module_unavailable when the saved-groups feature is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `user_id` | integer | yes | WordPress user id of the person whose saved LinkedIn groups to use (404 user_not_found when no such user). Only that person's list is read or written. |
| `id` | string | yes | The numeric LinkedIn group id to remove, as syteops_linkedin_groups_list returns it. |
| `confirm` | boolean | no | Required (true): this removes the saved group from that person's list. |


## `syteops_listing_image_reprocess`

Rebuild the listing-card image for each image the article owns from scratch, even when one looks current (SyteOps listing_image.reprocess; SyteOps 1.6.758+): the failure memo is cleared and the paid repair re-queued. The live crop stays until the new one replaces it, so this is not destructive. At most 25 images per call; same refusals, 600-second per-article cooldown and 429 daily_limit site-wide daily allowance as syteops_listing_image_run.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |


## `syteops_listing_image_run`

Build the listing-card image for each image the article owns that lacks a current one; current images are left alone (SyteOps listing_image.run; SyteOps 1.6.758+). With the watermark repair on this queues paid image-model jobs. At most 25 images per call. 409 listing_image_disabled when the feature is off; 429 cooldown (600 seconds per article, shared with syteops_listing_image_reprocess, not used up when nothing was built or queued); 429 daily_limit (SyteOps 1.6.804+) when the site-wide daily allowance, 100 images by default across run and reprocess and refunded when nothing was built or queued, is used up; 404 post_not_found. Returns &#123;post_id, processed, queued, failed, skipped, items[]}.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |


## `syteops_manifest`

Discover the SyteOps Manage API: every resource and action with its summary, parameter schema, and whether it is destructive. Optionally filter to one resource. Use this to learn what syteops_dispatch can do.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `resource` | string | no | Optional — return operations only for this resource (e.g. 'modules', 'users'). |


## `syteops_pipeline_activity`

Read-only. The Log view activity feed, newest first (SyteOps pipelines.activity; SyteOps 1.6.758+). Filter by event or post_id. per_page is 1 to 100 (422 invalid_per_page) and page 1 to 10000 (422 invalid_page). Rows carry only id, created_at, event, status, actor, post and an allowlisted meta; never a review link or token. Returns &#123;items[], total, page, per_page}. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `per_page` | integer | no | Rows per page, 1 to 100 (default 25). |
| `page` | integer | no | Page number from 1 to 10000 (default 1). |
| `event` | string | no | Only this activity event (a key such as recipe_deleted). |
| `post_id` | integer | no | Post ID. |


## `syteops_pipeline_engine_get`

Read-only. The stored engine choice for each capability, or for one (SyteOps pipelines.engine_get; SyteOps 1.6.758+), the engine running for it, and the engines that can fill it. An unknown capability is 422. Returns capabilities[]: &#123;capability, label, choice, effective, engines[]}. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `capability` | string | no | Only this capability. Omit for all. Unknown is 422. |


## `syteops_pipeline_engine_set`

Choose the engine for a capability (SyteOps pipelines.engine_set; SyteOps 1.6.758+); an empty engine clears the choice. 422 unknown_capability; 422 invalid_engine when the engine does not fill it; seo and geo follow their integration toggles, so setting or clearing them is 409 engine_follows_integration. Returns &#123;capability, engine, previous}. 409 busy (SyteOps 1.6.804+; was 500 write_failed): another pipelines change is in progress, so retry. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `capability` | string | yes | Capability a stage engine fills, as listed by syteops_pipeline_engine_get. Unknown is 422 unknown_capability. |
| `engine` | string | yes | Engine ID from syteops_pipeline_stages; an empty string clears the choice. An engine that does not fill the capability is 422 invalid_engine. |


## `syteops_pipeline_geo_toggle`

Turn GEO generation on or off, the same switch as the provider card (SyteOps pipelines.geo_toggle; SyteOps 1.6.758+). Turning it off while LLMS Amplifier is the GEO engine is 409 amplifier_owns_geo. Returns &#123;enabled}. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | true turns GEO generation on, false off. |


## `syteops_pipeline_history_clear`

DESTRUCTIVE: clears ALL run history and the mirrored activity feed (SyteOps pipelines.clear_runs; SyteOps 1.6.758+). Needs confirm:true. The lasting deletion records are kept and a runs_cleared record with the count is written. Returns &#123;deleted}. A failed clear is 500 clear_failed and writes no record (SyteOps 1.6.804+). To delete one row use syteops_pipeline_run_delete. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `confirm` | boolean | no | Required (true): this clears all run history. |


## `syteops_pipeline_llms_amplifier_set`

Turn LLMS Amplifier on or off as the GEO engine (SyteOps pipelines.llms_amplifier_set; SyteOps 1.6.758+). Enabling without the Amplifier plugin is 409 plugin_not_installed. Returns &#123;enabled, engine}. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `enabled` | boolean | yes | true turns LLMS Amplifier on as the GEO engine, false off. |


## `syteops_pipeline_mode_get`

Read-only. The Content Pipelines operating mode (SyteOps pipelines.mode_get; SyteOps 1.6.758+): setup or production. Setup holds back run-history rows (activity rows are still recorded), forwarding to the workflow, social sends (held until production, not dropped) and the ingest reviewer, Now live, schedule-change and held-source alert emails, and forces new ingested posts to draft; review approvals and scheduled posts still publish in setup. Returns &#123;mode}. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_pipeline_mode_set`

DESTRUCTIVE: switches the Content Pipelines mode (SyteOps pipelines.mode_set; SyteOps 1.6.758+). Production starts workflow forwards and social sends and lets ingested posts publish. Setup holds back run history, forwards, social sends (held until production) and the ingest reviewer, Now live, schedule-change and held-source alert emails, and forces ingested posts to draft, but it does not stop syteops_review_approve or scheduled posts, which still publish. Needs confirm:true. Any other mode is 422 invalid_mode. Returns &#123;mode, previous}, plus pinned:true when a site filter keeps a different mode running. 409 busy (SyteOps 1.6.804+; was 500 write_failed): another pipelines change is in progress, so retry. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `mode` | string | yes | setup (holds back run history, workflow forwarding, social sends (queued until production) and the ingest reviewer, Now live, schedule-change and held-source alert emails; new ingested posts stay drafts; review approvals and scheduled posts still publish) or production (everything live). Anything else is 422 invalid_mode. |
| `confirm` | boolean | no | Required (true): this changes what the pipelines record, send and publish. |


## `syteops_pipeline_run`

Run a pipeline recipe against one post now, inline (SyteOps pipelines.run). dry_run:true previews without changing the post, but still writes a run-history row marked dry run and may call the paid AI provider, so it needs confirm:true (and sytewide_bulk refuses a dry run of this tool); force:true bypasses skip-unchanged. A missing, trashed, auto-draft or non-viewable post (post_id 0 included) is refused with 404 post_not_found, and a signed-in caller without edit_post on the post gets 403 forbidden; a refused run writes no run-history row. An unknown recipe_id errors unknown_recipe. The call returns ok even when the run fails: read data.status (error, or skipped/unchanged) and data.stages[*].status. dry_run:false cannot override a recipe whose policy.dry_run is true. Returns &#123;status, post_id, recipe, stages, run_id, changed}. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `recipe_id` | string | no | Recipe id (a slug). Defaults to 'default'. |
| `force` | boolean | no | Bypass the skip-unchanged check. |
| `confirm` | boolean | no | JSON true, required with dry_run, on the operator's go (the dry run writes a run-history row and may spend on the AI provider). Never sent to SyteOps; refused on a real run. |


## `syteops_pipeline_run_delete`

DESTRUCTIVE: permanently deletes ONE run-history row (SyteOps pipelines.delete_run; SyteOps 1.6.758+). Needs confirm:true. Leaves a lasting run_deleted record. 404 not_found when the row is gone; 409 deletion_record_protected for a deletion-record row, which is never removed. Returns &#123;run_id, deleted}. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `run_id` | integer | yes | Run ID from syteops_pipeline_runs. |
| `confirm` | boolean | no | Required (true): this deletes the run row. |


## `syteops_pipeline_run_get`

Get one pipeline run-history row with its decoded per-stage results (SyteOps pipelines.get_run). Read-only. Errors not_found for an unknown id. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Run ID from syteops_pipeline_runs. |


## `syteops_pipeline_runs`

List pipeline run-history rows, paginated; filter by post_id, recipe_id or status (SyteOps pipelines.list_runs). Read-only. Returns &#123;items[], total, page, per_page}; each item has id, source, post_id, recipe_id, status, trigger_kind, is_dry_run, changed, duration_ms, message, created_at. Use syteops_pipeline_run_get for per-stage results. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `per_page` | integer | no | Rows per page (default 25). |
| `page` | integer | no | Page number (default 1). |
| `post_id` | integer | no | Post ID. |
| `recipe_id` | string | no | Only runs of this recipe. Omitted means no filter. |
| `status` | string | no | Only runs with this status: 'ok', 'error' or 'skipped'. |


## `syteops_pipeline_stages`

Read-only. The registered stage engines (SyteOps pipelines.stages_list; SyteOps 1.6.758+): each &#123;id, label, capability, priority, available}. Use the ids with syteops_pipeline_engine_set. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_pipeline_stats`

Read-only. The run-history counters of the pipelines dashboard (SyteOps pipelines.dashboard_stats; SyteOps 1.6.758+). Returns &#123;total, last7, changed, errors}. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

_No parameters._


## `syteops_recipe_create`

Create a pipeline recipe (SyteOps pipelines.create_recipe). The id defaults to the slug of name, and a recipe whose id matches an existing one is refused with 409 recipe_exists (it never replaces; use syteops_recipe_update to change one), so call syteops_recipe_list first. A busy write lock answers 409 save_failed: retry. A recipe is a list of stages, a trigger and a policy; copy the shape from syteops_recipe_get. On publish only the single highest-priority matching auto_publish recipe runs. Returns the saved recipe. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | no | Recipe id (a slug). Omit to derive it from name. An id that already exists is refused with 409 recipe_exists. |
| `name` | string | yes | Recipe name. |
| `priority` | integer | no | Recipe priority (default 0). Only the single highest-priority matching auto_publish recipe runs on publish, so a priority above the default recipe displaces it. |
| `stages` | array | no | Ordered list of stages: \{stage_id, enabled (default true), options\}. An item without stage_id is silently dropped. On update the list REPLACES all stages, so send the full list (copy from syteops_recipe_get). |
| `trigger` | object | no | \{mode: 'auto_publish' (default) or 'manual', scope: \{post_types: [..] (default ['post']), tag_slugs: [..]\}\}. Omitted, it defaults to auto_publish on posts. Supplied on update, it replaces the whole trigger, so send every key. |
| `policy` | object | no | \{on_error: 'continue' (default) or 'stop', rerun: 'always' (default) or 'skip_unchanged', execution: 'async' (default) or 'sync', dry_run: bool\}. Supplied on update, it replaces the whole policy, so send every key. |


## `syteops_recipe_delete`

Delete a pipeline recipe (SyteOps pipelines.delete_recipe). Needs confirm:true. The 'default' recipe cannot be deleted (protected_recipe). Returns &#123;id, deleted}. The deletion leaves a lasting recipe_deleted row in the Content Pipelines activity log. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps. SyteOps requires a SyteOps Admin for this delete.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Recipe id (a slug). |
| `confirm` | boolean | no | Required (true): SyteOps refuses the delete without it. |


## `syteops_recipe_get`

Get one pipeline recipe by id (SyteOps pipelines.get_recipe). Read-only. Errors not_found for an unknown id. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Recipe id (a slug). |


## `syteops_recipe_list`

List all configured pipeline recipes (SyteOps pipelines.list_recipes). Read-only. Returns &#123;recipes[]}. Call it before syteops_recipe_create to see which ids exist. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

_No parameters._


## `syteops_recipe_update`

Update a pipeline recipe (SyteOps pipelines.update_recipe). A merge-patch at the top level only: omitted keys are kept, but a supplied trigger or policy replaces that whole sub-object, so send the full sub-object to change one field (read it with syteops_recipe_get first). This is the tool that replaces a recipe by id. Errors not_found (404) for an unknown id. Returns the saved recipe. Returns 409 module_unavailable when Content Pipelines are disabled in SyteOps.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Recipe id (a slug). |
| `name` | string | no | Recipe name. |
| `priority` | integer | no | Recipe priority (default 0). Only the single highest-priority matching auto_publish recipe runs on publish, so a priority above the default recipe displaces it. |
| `stages` | array | no | Ordered list of stages: \{stage_id, enabled (default true), options\}. An item without stage_id is silently dropped. On update the list REPLACES all stages, so send the full list (copy from syteops_recipe_get). |
| `trigger` | object | no | \{mode: 'auto_publish' (default) or 'manual', scope: \{post_types: [..] (default ['post']), tag_slugs: [..]\}\}. Omitted, it defaults to auto_publish on posts. Supplied on update, it replaces the whole trigger, so send every key. |
| `policy` | object | no | \{on_error: 'continue' (default) or 'stop', rerun: 'always' (default) or 'skip_unchanged', execution: 'async' (default) or 'sync', dry_run: bool\}. Supplied on update, it replaces the whole policy, so send every key. |


## `syteops_review_approve`

DESTRUCTIVE: approves a post for publishing (SyteOps review.approve; SyteOps 1.6.758+), as the Review Portal's Publish does with nothing edited. It publishes now, or schedules it when the post holds a reviewer's intended time or a reserved cadence slot at least a minute ahead. Needs confirm:true. Only posts sent for review (409 not_in_review). A post already live is ok with changed:false and already_live:true. SyteOps 1.6.804+: an already scheduled post keeps its date (it no longer publishes now): scheduling on and the date 1+ minute ahead is ok with changed:false and already_scheduled:true; scheduling off is 409 scheduling_off (unschedule it first to publish now); a date already due publishes with it. It acts with SyteOps Admin authority: the reviewer list and who_can_publish are NOT checked for this caller. Still enforced: in review, readiness (409 not_ready with failed[] requirements), 409 published_immutable, 500 publish_failed. Open notes do not block it; open_notes reports them. It takes no as_user_id: the approver is the API key (user 0) or the signed-in SyteOps Admin. Returns &#123;post_id, status, scheduled, permalink, emailed, notify, images, open_notes, approved_by, already_live, already_scheduled}. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `confirm` | boolean | no | Required (true): this puts the post live (or schedules it). |


## `syteops_review_bundles_delete`

DESTRUCTIVE: deletes one Page Bundle (SyteOps review.bundles_delete). This cannot be undone: its review link stops working and its reviewers lose what the bundle put on their My Portal (the posts stay). Preview with syteops_review_bundles_preview (do delete). No email is sent. Needs confirm:true. Returns &#123;bundle_id, losses[]}; an unknown id is 404 bundle_not_found; 409 busy means try again. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bundle_id` | string | yes | Bundle id (cpack_...) from syteops_review_bundles_list. |
| `confirm` | boolean | yes | Required (true): JSON true, on the operator's go: the bundle is deleted. |


## `syteops_review_bundles_get`

Read-only. One Page Bundle (SyteOps review.bundles_get), as &#123;bundle} shaped as in syteops_review_bundles_list. An unknown id is 404 bundle_not_found. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bundle_id` | string | yes | Bundle id (cpack_...) from syteops_review_bundles_list. |


## `syteops_review_bundles_list`

Read-only. Every Review Portal Page Bundle (SyteOps review.bundles_list). Returns &#123;bundles[], total, max_items}; a bundle is &#123;bundle_id, title, note, items[] in order (&#123;post_id, title, post_type, post_status}), reviewers[] (&#123;user_id, display_name, roles[]}), created, last_sent}; last_sent null means no send is recorded (sends made before SyteOps had these operations are not recorded). Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_review_bundles_preview`

Read-only. What an update or delete of one Page Bundle would take off people's My Portal (SyteOps review.bundles_preview). do is update (send the fields you intend to set, as for the update) or delete. Returns &#123;bundle_id, do, losses[]}; a loss is &#123;user_id, display_name, posts[] (&#123;post_id, title, post_status, still_has_access})}: posts this bundle stops putting on that person's My Portal; still_has_access true means they keep it through their own review or watcher access. Show the losses to the operator before writing. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bundle_id` | string | yes | Bundle id (cpack_...) from syteops_review_bundles_list. |
| `do` | string | yes | The write to preview: update or delete. |
| `title` | string | no | As in syteops_review_bundles_update. |
| `note` | string | no | As in syteops_review_bundles_update. |
| `items` | array | no | The whole ordered list of post ids in the bundle (1 to 20; to empty a bundle, delete it). |
| `reviewers` | array | no | The whole list of reviewer WordPress user ids. |


## `syteops_review_bundles_update`

DESTRUCTIVE: changes one Page Bundle (SyteOps review.bundles_update): title, note, items and reviewers; a field left out is unchanged and note "" clears it. items is the WHOLE ordered post-id list (add, remove and reorder by sending the list you want; 1 to 20) and reviewers is the WHOLE user-id list, so read the bundle first. A person listed in reviewers gets the pages on My Portal and may comment on them; people can also lose pages: preview with syteops_review_bundles_preview. No email is sent, and there is no send operation. Needs confirm:true. Returns &#123;bundle, losses[]}. Errors: 404 bundle_not_found; 422 nothing_to_change, invalid_title, invalid_items, too_many_items or user_not_selectable; 409 busy (try again); 500 write_failed. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `bundle_id` | string | yes | Bundle id (cpack_...) from syteops_review_bundles_list. |
| `title` | string | no | New bundle name. |
| `note` | string | no | New bundle note; "" clears it. |
| `items` | array | no | The whole ordered list of post ids in the bundle (1 to 20; to empty a bundle, delete it). |
| `reviewers` | array | no | The whole list of reviewer WordPress user ids. |
| `confirm` | boolean | yes | Required (true): JSON true, on the operator's go: it changes what reviewers see on My Portal. |


## `syteops_review_comment_add`

Add a review note as one person through the Review Portal's own writer (SyteOps review.comments_add; SyteOps 1.6.758+). Send exactly one target: parent_id (a reply to a top-level note; notify and resolve apply), attachment_id or image_url (a note on a picture), or element (a note pinned to a page element; element alone may add view_notes &#123;px: text}, up to 7, held until the author walks to that width, 1.6.886+). None is 422 target_required, more than one is 422 ambiguous_target; for an article-level note use syteops_review_request_changes. The note is marked as added via API. Through MCP omit as_user_id to act as yourself (the SyteOps Admin); pass it only to act on behalf of that user (SyteOps's own REST API key must send it; MCP need not). That person must be able to comment (403 forbidden); resolve needs edit rights. Returns &#123;post_id, as_user_id, kind, entry}; a reply adds &#123;resolve, notified, notify}; view_notes_queued appears only when view_notes was sent. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `body` | string | yes | The note, plain text. |
| `as_user_id` | integer | no | User ID to act as. Through MCP omit as_user_id to act as yourself (the SyteOps Admin); pass it only to act on behalf of that user. (The 422 as_user_id_required rule applies to the SyteOps REST API key, not to MCP.) |
| `parent_id` | string | no | Reply to this top-level note id (a reply target). |
| `notify` | boolean | no | Reply only: email the thread (default true). |
| `resolve` | boolean | no | Reply only: also resolve the parent note (needs edit rights). |
| `attachment_id` | integer | no | Attachment ID of the picture (a picture target). |
| `image_url` | string | no | The picture's URL, when it has no attachment ID (a picture target). |
| `element` | object | no | Element target (an element note). Keys: selector, sig, text, ox, oy, vw, media, src, name, breakpoint, tag, el_id, classes, heading, html, builder_path, rect, url, bld; any other key is 422 invalid_params. |
| `view_notes` | object | no | Element target only (SyteOps 1.6.886+): per-device-width notes as \{px: text\}, at most 7 entries, px 1 to 10000. Sent with any other target, or inside element, it is 422 invalid_params. Each is held until the note's author walks to that width in the portal. |


## `syteops_review_comments`

Read-only. One post's review notes and replies, oldest first, as the portal shows them (SyteOps review.comments_list; SyteOps 1.6.750+). Returns &#123;post_id, total, page, per_page, has_more, comments[]}; a comment is &#123;id, parent, user_id, user_name, note, created_at, kind, target_kind, att_id, resolved, via_api, views[]}; total counts visible notes only, never per-width copies (1.6.886+); views (1.6.886+, always present) is the per-width notes [&#123;px, text}], widest first, with queued:true (1.6.893+) while held and not yet tied to a measured width. bp_px, breakpoint and breakpoint_label (1.6.897+) appear only when stored. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `per_page` | integer | no | Notes per page, 1 to 100 (default 25). |
| `page` | integer | no | Page number from 1 to 10000 (default 1). |


## `syteops_review_email_options_get`

Read-only. The Review Portal's site-wide email options (SyteOps review.email_options_get; SyteOps 1.6.982+). show_photos is the site default for whether a review email card carries the article's featured photo (on unless switched off). A person's own choice (users.update email_photos, through syteops_dispatch) overrides it in either direction; people_showing and people_hiding count the active people who have made one, which is why flipping the default can change fewer inboxes than expected. Emails only: the photo on the site and in the portal is unaffected. Returns &#123;show_photos, people_showing, people_hiding}. Needs a WordPress administrator (manage_options).

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_review_email_options_set`

Sets the site default for article photos in review emails (SyteOps review.email_options_set; SyteOps 1.6.982+). false leaves the photo off the cards in every review email (digest, new and updated draft, reminders and the rest) sent to anyone who has not chosen for themselves; true puts it back. A person's own choice (users.update email_photos) is never changed by this and still wins. Takes effect on the next email built, including one already queued. Not destructive: no confirm, and calling it again reverses it. show_photos must be the JSON value true or false: the string "false", 0, 1 or null is 422 invalid_show_photos and nothing is written. Returns &#123;show_photos, people_showing, people_hiding} as stored. Needs a WordPress administrator (manage_options).

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `show_photos` | boolean | yes | JSON true (show the featured photo on review email cards, the default) or false (leave it off). Never a string or a number. |


## `syteops_review_get`

Read-only. One post's review status (SyteOps review.get; SyteOps 1.6.750+): post status, whether changes are requested, open and total note counts (visible notes only; per-width copies are never counted, 1.6.886+), the reviewers and watchers, and the latest recorded activity. A missing, trashed or non-viewable post is 404 post_not_found. Returns &#123;post_id, title, post_status, changes_requested, open_notes, total_notes, reviewers[], watchers[], last_activity: &#123;event, at} or null}; a person is &#123;user_id, display_name, roles[]}. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |


## `syteops_review_notify_status`

Read-only. The Review Portal notification outbox, counts and times only (SyteOps review.notify_status; only on a SyteOps that has it): &#123;pending (queued, not yet tried), retrying (failed at least once, waiting for the next try), people (how many have rows), oldest_pending_age (seconds since the oldest queued notice was queued, 0 when none), last_success and last_success_age (the newest routine digest that reached anyone; a direct or Now live send does not move it; the age is null when none yet), given_up and last_given_up (notices given up for good, and when the last one was), truncated (the row cap was hit)}. No person, address, article or note text; sign-ins and magic links are not counted; only these fields pass here. SyteOps 1.7.230 lets its read-only key call it (counts and times only). Takes no parameters. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_review_permissions_get`

Read-only. The Review Portal's Portal Permissions as the settings screen reads them (SyteOps review.permissions_get; SyteOps 1.6.758+): who_can_publish (any or author_approver), the per-area matrix (default row, role rows by SyteOps role slug, person rows by user number; an absent cell inherits), every area with its allowed values and whether this site shows it, and the role and person rows that may be set. Works before the portal is in use. Read it before syteops_review_permissions_set.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

_No parameters._


## `syteops_review_permissions_set`

DESTRUCTIVE: changes who can review and publish in the Review Portal (SyteOps review.permissions_set; SyteOps 1.6.758+). Needs confirm:true. Read syteops_review_permissions_get first. Partial, cell-level merge: only the cells sent change. In roles and users a cell of "inherit" or null clears it and a row of null clears the row; default takes real values only; only people linked to a WordPress account can be set. Send permissions, who_can_publish or both (422 nothing_to_change). 422 invalid_permissions (nothing is written) and invalid_who_can_publish; 409 no_publisher_left (author_approver with no administrator publish override); 409 busy (a concurrent set; retry). Returns &#123;who_can_publish, permissions, changes[]}.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `permissions` | object | no | Partial matrix: \{default?: \{area: value\}, roles?: \{slug: \{area: value\|"inherit"\|null\}\|null\}, users?: \{user_num: \{area: value\|"inherit"\|null\}\|null\}\}. Only the cells sent change; "inherit" or null clears a role or person cell, a null row clears the row; default takes real values only. |
| `who_can_publish` | string | no | any (any selected reviewer) or author_approver (the post author or an administrator). |
| `confirm` | boolean | no | Required (true): this changes who can publish. |


## `syteops_review_queue`

Read-only. One page of a person's Review Portal queue, as that person sees it (SyteOps review.queue_list; SyteOps 1.6.750+). list is pending (default), watching, live, live_posts, live_pages, coming_up or notes; per_page is 5, 10, 25 or 100; page on with the returned next_cursor. as_user_id is the person whose queue to read: SyteOps requires it on an API-key call (422 as_user_id_required), but this tool runs in-process as a SyteOps Admin, so it may be omitted and then reads that admin's own queue; an unknown user is 404 user_not_found, and an over-long cursor is 422 invalid_cursor. Rows carry no review links or tokens. Returns &#123;as_user_id, list, rows[], has_more, next_cursor, truncated, page_count}. A post row is &#123;post_id, title, source, received, scheduled_ts, modified_ts, feedback_count, changes_requested, qa}; a notes row is &#123;post_id, title, author, excerpt, created, note_id}. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `as_user_id` | integer | no | User ID whose queue to read. Through MCP omit as_user_id to read your own queue (the SyteOps Admin); pass it to read that user's. (SyteOps's own REST API key must send it; MCP need not.) |
| `list` | string | no | Which list: pending (default), watching, live, live_posts, live_pages, coming_up or notes. |
| `per_page` | integer | no | Page size: 5, 10, 25 or 100. |
| `cursor` | string | no | next_cursor from the previous page, at most 512 characters. |


## `syteops_review_request_changes`

Send a post back for changes as one person (SyteOps review.request_changes; SyteOps 1.6.758+): records message as their note, cancels a pending schedule when they may publish, and emails the author and co-reviewers. The note is marked as added via API. Through MCP omit as_user_id to act as yourself (the SyteOps Admin); pass it only to act on behalf of that user (422 as_user_id_required applies to SyteOps's own REST API key, not to MCP). That person must be able to edit the post (403 forbidden); 409 schedule_due when it is about to publish and they cannot cancel it. Returns &#123;post_id, as_user_id, entry, emailed, notify, unscheduled, status}. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `message` | string | yes | The note, plain text. |
| `as_user_id` | integer | no | User ID to act as. Through MCP omit as_user_id to act as yourself (the SyteOps Admin); pass it only to act on behalf of that user. (The 422 as_user_id_required rule applies to the SyteOps REST API key, not to MCP.) |


## `syteops_review_reviewer_add`

Add a reviewer to one post (SyteOps review.reviewers_add; SyteOps 1.6.758+). This grants that person edit rights on the post through the Review Portal, and publish rights too unless who_can_publish is author_approver (then only the author or an administrator can publish), and emails them; the review link gets a fresh expiry. user_id must be a SyteOps user linked to a WordPress account (422 user_not_selectable; 404 user_not_found). A post never sent for review is 409 not_review_managed. A watcher added as a reviewer stops being a watcher. Someone already listed is ok with changed:false and is not emailed again. Returns &#123;post_id, user_id, emailed, notify: &#123;outcome: sent|queued|failed|off|none, partial} (an object from SyteOps 1.6.804+, a bare string before), reviewers[], watchers[]}. Needs confirm:true as a JSON true (0.57.6): it adds a recipient of Review Portal emails. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `user_id` | integer | yes | User ID of a SyteOps user linked to a WordPress account. |
| `confirm` | boolean | no | A JSON true, sent only after the operator confirmed it, when the call adds or names who receives Review Portal emails ("true", 1 and false are refused, nothing sent). Not sent to SyteOps. |


## `syteops_review_reviewer_remove`

Remove a reviewer from one post (SyteOps review.reviewers_remove; SyteOps 1.6.758+). They lose portal access to it unless something else grants it (site administrator, watcher, bundle reviewer). The post's author cannot be removed (409 author_protected). The removal sticks: source default reviewers and CCs do not put them back. Someone not listed is ok with changed:false. No email is sent. Returns &#123;post_id, user_id, reviewers[], watchers[]}. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `user_id` | integer | yes | User ID of a SyteOps user linked to a WordPress account. |


## `syteops_review_reviewers`

Read-only. The people who may review one post and the people watching it (SyteOps review.reviewers_get; SyteOps 1.6.750+). Ids, display names and roles only; no email addresses. Returns &#123;post_id, reviewers[], watchers[]}; a person is &#123;user_id, display_name, roles[]}. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |


## `syteops_review_watcher_add`

Add a watcher to one post (SyteOps review.watchers_add; SyteOps 1.6.758+): they may open it, comment and get its routine review emails, but cannot edit or publish. user_id must be a SyteOps user linked to a WordPress account (422 user_not_selectable). A post never sent for review is 409 not_review_managed; a reviewer of the post is 409 already_reviewer. Someone already watching is ok with changed:false. No email is sent now. Returns &#123;post_id, user_id, reviewers[], watchers[]}. Needs confirm:true as a JSON true (0.57.6): it adds a recipient of Review Portal emails. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `user_id` | integer | yes | User ID of a SyteOps user linked to a WordPress account. |
| `confirm` | boolean | no | A JSON true, sent only after the operator confirmed it, when the call adds or names who receives Review Portal emails ("true", 1 and false are refused, nothing sent). Not sent to SyteOps. |


## `syteops_review_watcher_remove`

Remove a watcher from one post (SyteOps review.watchers_remove; SyteOps 1.6.758+). They can no longer open or comment on it unless something else grants that. The removal sticks: source default CCs do not put them back. Someone not watching is ok with changed:false. No email is sent. Returns &#123;post_id, user_id, reviewers[], watchers[]}. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `user_id` | integer | yes | User ID of a SyteOps user linked to a WordPress account. |


## `syteops_ringtonic_status`

Read-only. RingTonic receiver health (SyteOps leads.ringtonic_status): module and integration state, receiver_ready, observe_mode, delivery stats, and fingerprints of the stored API key and webhook secret, never the values. Also calls_api_key_present, calls_api_key_fingerprint, calls_api_key_id, calls_scopes &#123;checked_at, call_logs_read, tracking_numbers_read, calls_place}, each ok, missing_scope, invalid_key, rate_limited, error, not_checked, no_key or integration_off (calls_place is always not_probed: only a real call would test it), and caller_id &#123;number, state}. Those and probe need SyteOps 1.6.772+. 1.7.147+ adds events_required, events_seen, test_list, lines_seen [&#123;uuid, name}] (runs of 7 or more digits in a name read [number]: bind by uuid, never write such a name back), call_email, call_menu. Through 1.7.210 adds last_call_event_at, last_error_at, watchdog_beat_at (Unix times), queue &#123;queued, overdue, oldest_age}, cron_alive, spam_withheld (counts and times, never a caller), call_source, alerts (last_alert_at), unlisted, callbacks_checklist (fixed strings and field ids), landing_path &#123;enabled, last_shown_at}, ai_summary (counts, times, a reason word); 1.7.229+ adds call_email.counts.closed_no_email, call_email.closed_no_email_last_at, alerts.receiver_key (any of the 3 keys unset) and alerts.receiver_key_slots (slot names only, empty unless call_alert_receiver_key is on), no secrets; on a SyteOps with the call line binding also calls_recorded_check &#123;recorded, transcript_last_seen_at, note (transcripts_while_off when a call was written down while Record calls is off)}, unlisted.lines_unbound [&#123;row, name, state (bindable, no_id_seen, several_ids, id_claimed or duplicate_name), ids, uuid}] and unlisted.lines_autobind (apply with syteops_leads_call_lines_bind); 1.7.230+ also unlisted.last_autobind &#123;row, at} and alerts.receiver_key_unsure_slots (lost slots known only from a record, never seen readable), contact_push &#123;failed, queued, without_contact_id} (failed pushes: syteops_leads_rt_contact_resend; a lead with no contact id yet is not a failed push), attention [&#123;key, text}] (what on the push side needs a person) and contact_forms &#123;checked, forms[] &#123;form_id, form_missing, stale[] &#123;slot, field}, name}} (counts, words and field keys); each absent on older SyteOps. Without probe it never contacts RingTonic.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `probe` | boolean | no | true re-checks the calls key now with read-only GETs of /call-logs and /tracking-numbers (the latter paged, up to 10 requests; it also refreshes caller_id); it never places a call. At most once a minute per key: a repeat returns the last check. Default false: the last check of the current key. SyteOps 1.6.772+. |


## `syteops_seo_get`

Read one post's SEO title, description and focus keywords from whichever SEO plugin is active (SyteOps seo.get). Returns &#123;post_id, tool, tool_label, fields}. With no active SEO plugin it errors no_active_seo_tool. For Squirrly-only fields (canonical, Open Graph, robots) use sqseo_get_snippet.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |


## `syteops_seo_set`

Write one post's SEO title, description or focus keywords through the active SEO plugin's own writer (SyteOps seo.set). SEO writes for any SEO plugin go here, not update_content.meta. Send dry_run:true first: it writes nothing and returns each field's current and proposed value. A real write needs confirm:true. Only the fields you send change. Caps: title 300, description 1000, keywords 500 characters. A placeholder the SEO plugin fills from site data is refused unless allow_placeholders:true. On Squirrly the result carries a note: reload any block-editor tab that was open before the write, or its SEO Snippet box saves the old title back. For Squirrly-only fields use sqseo_set_snippet.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `title` | string | no | SEO title. Send an empty string to clear it. |
| `description` | string | no | Meta description. Send an empty string to clear it. |
| `keywords` | string | no | Focus keywords, comma-separated. Send an empty string to clear it. |
| `confirm` | boolean | no | Required (true) for a real write. |
| `allow_placeholders` | boolean | no | JSON true only. Allow placeholders the SEO plugin fills from site data (custom fields, options). Safe ones such as the post title need no opt-in. |


## `syteops_site_author_archives_get`

SyteOps 1.7.052+ (site.author_archives_get). Read-only. Which author archive pages (/author/&lt;name>/) the user enumeration defense lets through for visitors who are not logged in, and whether the defense is on. With it on, every other author page, ?author=N and the REST users routes stay blocked. Takes no params. Returns &#123;nicenames: string[], authors: [&#123;nicename, user_id, active, nicename_matches_login}], warnings: string[], hardening_enabled, note}. active is false when the listed user is gone or is no longer the person who was listed; nicename_matches_login true means the page address reveals that person's login. With hardening_enabled false the list has no effect. Read it before syteops_site_author_archives_set, which replaces the whole list.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_site_author_archives_set`

SyteOps 1.7.052+ (site.author_archives_set). LOOSENS A SECURITY CONTROL: it lets the named authors' public archive page (/author/&lt;name>/, with its feed and later pages) load for logged-out visitors, while ?author=N, every other author and the REST users routes stay blocked. Needs confirm:true; without it SyteOps answers 409 confirmation_required and changes nothing. REPLACES the whole list, so send every author that should stay; an empty array clears it (read syteops_site_author_archives_get first). nicenames are exact lowercase user_nicename values (the /author/&lt;name>/ part of the address) of existing users, not display names or logins; at most 50. 422 invalid_nicenames, too_many_nicenames or unknown_author write nothing; 500 write_failed. Read data.warnings in the reply: a warning appears when a nicename equals or derives from the user's LOGIN, because the page address then reveals the login (change the nicename first). Returns &#123;nicenames, authors[], warnings[], hardening_enabled, note}; when the list actually changed and at least one author page address was affected, also data.cache_purge and data.cache_purge_urls (the pages and feeds the cache was asked to drop; an unchanged repeat call has neither key; a cache that cannot purge by address may keep the old answer until it expires).

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `nicenames` | array | yes | The COMPLETE list of author archives to allow (it replaces the saved list; [] clears it). Each entry is the exact lowercase user_nicename of an existing user, the /author/\<name\>/ part of the page address: not a display name and not a login. At most 50. |
| `confirm` | boolean | no | Required (true): this loosens a security control: it opens the named authors' public archive pages to logged-out visitors. |


## `syteops_site_timezone_get`

Read-only. The site time zone from WordPress Settings, General (SyteOps site.timezone_get; SyteOps 1.6.776+). It decides when a callback follow-up is due today and the times the portal shows. Returns &#123;timezone_string, timezone, gmt_offset, city, note}: city is true for a region zone such as America/Detroit; note recommends one otherwise.

**Profiles:** `full`, `syteops`

**Parameters**

_No parameters._


## `syteops_site_timezone_set`

Set the site time zone the way the General settings screen stores a city zone (SyteOps site.timezone_set; SyteOps 1.6.776+). Takes one name from PHP timezone_identifiers_list(): a city zone such as America/Detroit is recommended (daylight saving follows it); UTC is accepted. A raw offset (UTC+5), an alias (US/Eastern) or anything else is 422 invalid_timezone and nothing changes. A save that did not stick is 500 write_failed and leaves the old value. A changed zone re-arms events pinned to a site-time hour. Returns &#123;timezone_string, timezone, gmt_offset, city, note}.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `timezone_string` | string | yes | A time zone identifier, for example America/Detroit. A raw offset (UTC+5) or an alias (US/Eastern) is refused. |


## `syteops_social_cancel`

Cancel one scheduled social send on an article by the job_id syteops_social_schedule returned (SyteOps social.cancel; SyteOps 1.6.758+). Works while Social Publishing is off. 404 post_not_found; 404 job_not_found when no such job is pending. Returns &#123;post_id, job_id, cancelled}. Returns 409 module_unavailable when Social Publishing is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `job_id` | string | yes | The job_id returned by syteops_social_schedule. |


## `syteops_social_schedule`

Queue one social send for one article to a configured destination (SyteOps social.schedule; SyteOps 1.6.758+). when is time (default; sends at fire_at) or on_publish (sends when the article first goes live; fire_at is then 422 invalid_params). 409 social_disabled while Social Publishing is off; 422 bad_destination; 422 already_published (on_publish for an article already live); a send due while the pipeline is in setup mode is held and retried hourly until production; 404 post_not_found; a signed-in caller also needs publish rights on the post type (403 forbidden). Returns &#123;post_id, job_id, when, fire_at, destination}; keep job_id to cancel. Returns 409 module_unavailable when Social Publishing is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |
| `destination_id` | string | yes | A configured social destination ID (unknown is 422 bad_destination). |
| `text` | string | yes | The final post text, at most 3000 characters (422 text_too_long; empty, or markup that sanitizes to nothing, is 422 empty_text). |
| `when` | string | no | time (default; send at fire_at) or on_publish (send when the article first goes live; fire_at not allowed). |
| `fire_at` | integer | no | Unix time in seconds, between one minute and five years ahead (422 bad_time / too_far). Needed when when is time. |


## `syteops_source_approve_mapping`

Approve a field mapping for a content source, activating it for live ingest (SyteOps content_sources.approve_mapping). Returns the source record. Credentials are masked: inside forward_url, in static fm_variables values (by the variable's key or a token inside the value) and in the stored sample. Sending a masked value back in a write is refused. 409 busy (SyteOps 1.6.804+; was 500 write_failed): another pipelines change is in progress, so retry.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Content source id. |
| `mapping` | object | yes | The field mapping to approve and activate for live ingest. |


## `syteops_source_create`

Create a content source (SyteOps content_sources.create); SyteOps generates its id and slug. Unless auth_mode is 'none', it generates a webhook secret (secret_source 'generated'); a non-empty secret of your own is refused here, nothing sent (0.57.6). A new webhook secret is withheld here (data.secret reads "[redacted by SyteWide MCP]" and data.secret_withheld says why): the operator gets one with Rotate secret on the source in the SyteOps admin (Admin > Content Pipelines > Content Sources), shown once there. Credentials are masked: inside forward_url, in static fm_variables values (by the variable's key or a token inside the value) and in the stored sample. Sending a masked value back in a write is refused. The slug comes from name and cannot be changed later. A supplied forward_secret is write-only.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Source name; the slug is derived from it. |
| `auth_mode` | string | no | Inbound verification: 'hmac' (default), 'bearer', 'both' or 'none' (no verification; the slug URL is the only gate). Switching from 'none' to a verifying mode with no stored secret errors secret_required. |
| `secret` | string | no | Inbound verification secret. Only an empty string (keeps the stored one) is sent: a non-empty value is refused here, nothing sent (0.57.6); rotate it in the SyteOps admin (Admin \> Content Pipelines \> Content Sources). |
| `default_author_id` | integer | no | Default author user ID. |
| `pin_author` | boolean | no | Pin the default author on ingested posts. |
| `target_post_type` | string | no | Post type the source creates. |
| `new_cpt` | object | no | Source-owned custom post type definition. Create-time only; not editable afterwards. |
| `meta_fields` | array | no | Native custom fields this source declares: a list of \{field_key, label, type\}. |
| `fm_variables` | array | no | Per-source FlowMattic config vars: a list of \{key, value, source: 'payload' or 'static'\}. An update replaces the whole list, and a list read back with a masked value (the redaction marker) is refused: send every static credential value in full, or leave fm_variables out to keep the stored list. |
| `forward_enabled` | boolean | no | Forward each ingest to a workflow URL. |
| `forward_url` | string | no | Workflow URL to forward to. Must pass wp_http_validate_url: private hosts and unusual ports are rejected. A URL read back with a masked token is refused: send the full URL, or leave forward_url out to keep it. |
| `forward_auth_mode` | string | no | Auth mode for the forward call. |
| `forward_secret` | string | no | Write-only forward secret; never returned on any read. |
| `sig_header_mode` | string | no | Signature header mode. |
| `sig_header_name` | string | no | Signature header name. |
| `author_match_mode` | string | no | How the incoming author is matched. |
| `target_tag_slug` | string | no | Tag slug applied to ingested posts. Changing it on update retags this source's existing posts. |
| `taxonomy_apply_mode` | string | no | How taxonomies are applied. |
| `strip_uncategorized` | boolean | no | Drop the Uncategorized term. |
| `category_exclude` | array | no | Category slugs the AI classifier may never choose: a list of strings. |
| `content_cleanup` | boolean | no | Clean up the incoming body. |
| `strip_inbody_toc` | boolean | no | Strip an in-body table of contents. |
| `strip_inbody_faq` | boolean | no | Strip an in-body FAQ. |
| `add_heading_anchors` | boolean | no | Add anchors to headings. |
| `wrap_tables` | boolean | no | SyteOps 1.7.227+: wrap each table of an ingested body in a scrolling box so wide tables fit a phone. JSON true or false. |
| `image_modify` | object | no | Portal image-modify mapping (tokens only). |


## `syteops_source_delete`

Permanently delete a content source (SyteOps content_sources.delete). Needs confirm:true. Returns &#123;id, deleted}. 409 busy (SyteOps 1.6.804+; was 500 write_failed): another pipelines change is in progress, so retry. SyteOps requires a SyteOps Admin for this delete.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Content source id. |
| `confirm` | boolean | no | Required (true): SyteOps refuses the delete without it. |


## `syteops_source_export`

Export one content source as a portable setup package (SyteOps content_sources.export). Read-only. The envelope &#123;format, schema_version, payload} never includes secret or forward_secret; feed it to syteops_source_import. Credentials are masked: inside forward_url, in static fm_variables values (by the variable's key or a token inside the value) and in the stored sample. Sending a masked value back in a write is refused. When it holds a masked credential, syteops_source_import refuses it: put each real value back (or drop that fm_variable, the token in forward_url, or sample) first.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Content source id. |


## `syteops_source_get`

Get one content source by id (SyteOps content_sources.get). Read-only. Secrets are never included. Credentials are masked: inside forward_url, in static fm_variables values (by the variable's key or a token inside the value) and in the stored sample. Sending a masked value back in a write is refused.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Content source id. |


## `syteops_source_import`

Import a content source setup package (SyteOps content_sources.import). When the slug is free it creates the source; when it exists SyteOps answers 409 already_exists. overwrite (any value PHP reads as true) is refused here before anything is sent (0.50.0): replacing an existing source clears its forward_secret and, for a verifying auth_mode, invalidates its webhook secret at once (live senders break) for a new one that would be withheld here. Rotate (or import over the source) in the SyteOps admin instead: Admin > Content Pipelines > Content Sources, Rotate secret on the source; the new secret is shown once there, to copy into the sender. A minted secret (secret_source 'generated') on a new source is not answered. A new webhook secret is withheld here (data.secret reads "[redacted by SyteWide MCP]" and data.secret_withheld says why): the operator gets one with Rotate secret on the source in the SyteOps admin (Admin > Content Pipelines > Content Sources), shown once there.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `envelope` | object | yes | A setup package from syteops_source_export. One holding a masked credential (the redaction marker in forward_url, a static fm_variables value or sample) is refused before anything is sent: put each real value back, or drop that field, first. |
| `overwrite` | boolean | no | Refused when PHP reads it as true (true, 1, "1", "yes", any other non-empty text): an overwrite rotates the webhook secret inside SyteOps. Leave it out. |
| `confirm` | boolean | no | SyteOps reads it only with overwrite, which is refused here; leave it out. |


## `syteops_source_learn`

Ask the Ingest AI area to propose a field mapping from the source's captured sample (SyteOps content_sources.learn_from_sample; SyteOps 1.6.758+). The proposal REPLACES the stored mapping and is never approved: on a source whose mapping was approved, new deliveries are held until it is approved again, so that call needs confirm:true (409 confirmation_required). Spends an AI call and shares the source's daily AI allowance (default 10 a day, UTC) with syteops_source_reprocess (429 learn_cap_reached). 404 not_found; 409 no_provider or no_sample; 422 invalid_sample; 502 ai_empty_response or invalid_json; 503 ai_unavailable. Returns &#123;mapping}.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Content source id. |
| `confirm` | boolean | no | Required (true) when the source's mapping is approved. |


## `syteops_source_list`

List all content sources, the inbound feeds that create posts for the pipelines (SyteOps content_sources.list). Read-only. Each has id, name, slug, enabled, status, auth_mode, target_post_type, mapping, mapping_status, defaults and forward settings. Secrets are never included. Credentials are masked: inside forward_url, in static fm_variables values (by the variable's key or a token inside the value) and in the stored sample. Sending a masked value back in a write is refused.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

_No parameters._


## `syteops_source_reprocess`

DESTRUCTIVE: replays a source's last captured payload through the ingest core (SyteOps content_sources.reprocess; SyteOps 1.6.758+). Needs confirm:true. It creates or updates the article with the source's own settings: a source set to publish publishes it, a source in overwrite mode overwrites reviewer edits on an article already live, and the draft core spends an AI call. Shares the source's daily AI allowance (default 10 a day, UTC) with syteops_source_learn (429 learn_cap_reached). 404 not_found (unknown or disabled source); 409 no_payload; 422 invalid_json. Returns &#123;outcome, message, post_id, created, edit_link}; changed is false for a held or protected article.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Content source id. |
| `confirm` | boolean | no | Required (true): this can publish or overwrite an article. |


## `syteops_source_resend_review_email`

Re-send the review email for a post to its own reviewers, never to a caller-supplied address (SyteOps content_sources.resend_review_email; SyteOps 1.6.758+). One resend per post every 120 seconds (429 resend_cooldown). 404 post_not_found; 400 no_recipients; 500 send_failed. Returns &#123;message, notify} with display names only. Returns 409 module_unavailable when the Review Portal is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `post_id` | integer | yes | Post ID. |


## `syteops_source_rotate_secret`

Always refused here, before anything is sent to SyteOps (0.50.0). SyteOps content_sources.rotate_secret invalidates the source's current webhook secret at once, so every sender using it fails, and the new secret would be withheld from this conversation, so nobody would hold it. Rotate (or import over the source) in the SyteOps admin instead: Admin > Content Pipelines > Content Sources, Rotate secret on the source; the new secret is shown once there, to copy into the sender.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Content source id. |


## `syteops_source_test`

Read-only preview of a mapping against a sample payload; nothing is written (SyteOps content_sources.test; SyteOps 1.6.758+). Omit mapping to test the source's stored mapping. An empty sample is 422 no_sample; 404 not_found. Returns &#123;normalized, empty_fields}.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Content source id. |
| `sample` | object | yes | The sample payload, as a non-empty JSON object (an empty one is 422 no_sample). |
| `mapping` | object | no | Optional field =\> \{path, transform\} rows to try; omit to test the source's stored mapping. |


## `syteops_source_update`

Update editable fields on a content source (SyteOps content_sources.update); only the fields you send change. The slug, new_cpt and the internal idempotency key are not editable. A non-empty secret is refused, nothing sent (0.57.6): rotate it in the SyteOps admin (Admin > Content Pipelines > Content Sources). A non-empty forward_secret overwrites the stored one (write-only, never returned); an empty value leaves either unchanged. default_reviewers or default_ccs (they receive the review emails of every post the source makes) need confirm:true as a JSON true, even unchanged. Returns the source without secrets. Credentials are masked: inside forward_url, in static fm_variables values (by the variable's key or a token inside the value) and in the stored sample. Sending a masked value back in a write is refused. 409 busy (SyteOps 1.6.804+; was 500 write_failed): another pipelines change is in progress, so retry.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Content source id. |
| `name` | string | no | Source name. |
| `default_author_id` | integer | no | Default author user ID. |
| `pin_author` | boolean | no | Pin the default author on ingested posts. |
| `default_reviewers` | array | no | Default reviewers for ingested posts: a list of WordPress user IDs (integers). |
| `default_ccs` | array | no | Default CC recipients for ingested posts: a list of WordPress user IDs (integers). |
| `default_post_status` | string | no | 'draft' (default) or 'publish'; anything else is stored as draft. |
| `auth_mode` | string | no | Inbound verification: 'hmac' (default), 'bearer', 'both' or 'none' (no verification; the slug URL is the only gate). Switching from 'none' to a verifying mode with no stored secret errors secret_required. |
| `secret` | string | no | Inbound verification secret. Only an empty string (keeps the stored one) is sent: a non-empty value is refused here, nothing sent (0.57.6); rotate it in the SyteOps admin (Admin \> Content Pipelines \> Content Sources). |
| `enabled` | boolean | no | Enable or disable the source. |
| `reingest_mode` | string | no | 'protect' (default; keeps a reviewer-published post) or 'overwrite'. |
| `target_post_type` | string | no | Post type the source creates. |
| `meta_fields` | array | no | Native custom fields this source declares: a list of \{field_key, label, type\}. |
| `fm_variables` | array | no | Per-source FlowMattic config vars: a list of \{key, value, source: 'payload' or 'static'\}. An update replaces the whole list, and a list read back with a masked value (the redaction marker) is refused: send every static credential value in full, or leave fm_variables out to keep the stored list. |
| `forward_enabled` | boolean | no | Forward each ingest to a workflow URL. |
| `forward_url` | string | no | Workflow URL to forward to. Must pass wp_http_validate_url: private hosts and unusual ports are rejected. A URL read back with a masked token is refused: send the full URL, or leave forward_url out to keep it. |
| `forward_auth_mode` | string | no | Auth mode for the forward call. |
| `forward_secret` | string | no | Write-only forward secret; never returned on any read. |
| `sig_header_mode` | string | no | Signature header mode. |
| `sig_header_name` | string | no | Signature header name. |
| `author_match_mode` | string | no | How the incoming author is matched. |
| `target_tag_slug` | string | no | Tag slug applied to ingested posts. Changing it on update retags this source's existing posts. |
| `taxonomy_apply_mode` | string | no | How taxonomies are applied. |
| `strip_uncategorized` | boolean | no | Drop the Uncategorized term. |
| `category_exclude` | array | no | Category slugs the AI classifier may never choose: a list of strings. |
| `content_cleanup` | boolean | no | Clean up the incoming body. |
| `strip_inbody_toc` | boolean | no | Strip an in-body table of contents. |
| `strip_inbody_faq` | boolean | no | Strip an in-body FAQ. |
| `add_heading_anchors` | boolean | no | Add anchors to headings. |
| `wrap_tables` | boolean | no | SyteOps 1.7.227+: wrap each table of an ingested body in a scrolling box so wide tables fit a phone. JSON true or false. |
| `image_modify` | object | no | Portal image-modify mapping (tokens only). |
| `confirm` | boolean | no | A JSON true, sent only after the operator confirmed it, when the call adds or names who receives Review Portal emails ("true", 1 and false are refused, nothing sent). Not sent to SyteOps. |


## `syteops_switches_list`

Read-only. The feature on/off switches (SyteOps switches.list, 1.7.231+; only on a SyteOps that has it). Review Portal: nine review_* ids (draft, update, publish, held, defer and note mail, reminder, scheduling, soft lock). Social Publishing: social_publish. Documents: documents, documents_notifications. visitor_check_email (emails the site admin). Site Code: site_code_header, _body, _posts_top, _posts_bottom. Also sendy_signup and sendy_signup_email_check (the newsletter sign-up and its Reoon email check), sendy_signup_verified_field (marks checked sign-ups verified in Sendy), newsletters (drafts in the mailing service and test emails to own people; never to a list), callbacks_call_total (Callbacks: "Called N times in total"), ringtonic_call_status_sync (RingTonic call status in step with the lead), ringtonic_call_status_inbound (a call's status in RingTonic may move its lead), repeat_caller (Repeat Caller badge and Same person), form_call_button_style (form call button look), qualification_crm_send and hot_warm_crm_send (whether a scored lead, or a Hot and Warm labeled lead, is sent to the CRM and automation webhooks), rest_restriction, auth_hardening, debug_log_guard, rest_logging. Optional switch: one id. Each row: &#123;id, area, label, state (on, off or unknown: a state that could not be read is unknown, never off), enabled (the EFFECTIVE state: a Review Portal flag nobody saved reads on; null when unknown), stored (true, false, or null when nothing is stored), default, confirm (on, off, both or none: the direction SyteOps itself asks to confirm), off_refused_over_connected_tools (this plugin's rule: true for rest_restriction, auth_hardening, debug_log_guard: OFF refused over MCP, use the SyteOps dashboard), off_over_connected_tools (SyteOps' own flag as sent, opposite sense: true = OFF allowed over a connected tool; absent unless a boolean), effect, note (for example kept on by a filter)}. Never returns saved Site Code text.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `switch` | string | no | One switch id, spelled exactly. Omit for all 32. |


## `syteops_switches_set`

Switch one feature on or off (SyteOps switches.set, 1.7.231+). The ids are the closed list in the switch parameter; read syteops_switches_list first: it gives each one's state and effect text, which says what changes. Some send data or mail off the site (review mail switches, social_publish, sendy_signup, sendy_signup_email_check, sendy_signup_verified_field, ringtonic_call_status_sync, qualification_crm_send, hot_warm_crm_send, newsletters: drafts and test emails, never to a list; visitor_check_email: mail to the site admin). ringtonic_call_status_inbound lets RingTonic change lead statuses. sendy_signup_email_check: turning it on sends each sign-up's email address to Reoon, a third-party verifier; only after the privacy policy names the service, a data processing agreement with Reoon exists, and the owner says yes for this site. Security: rest_restriction (on can break callers that do not sign in, such as FlowMattic's MCP server; either way clears Block All), auth_hardening, debug_log_guard, rest_logging (on also stores this tool's later calls: user, IP, sanitized body, 30 days). OFF is refused (dashboard_only) for rest_restriction, auth_hardening and debug_log_guard: use the SyteOps dashboard; ON is allowed. confirm:true (a JSON true) on every call, after the operator approved; no dry run. A state already stored (else the default) writes nothing, even when the effective state differs (changed false): read note. site_code_* never reads or writes the code text. After a site_code_*, social_publish or form_call_button_style change run syteops_cache_purge. Returns &#123;switch: the row}.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `switch` | string | yes | The switch id, spelled exactly. |
| `enabled` | boolean | yes | true switches it on, false switches it off. A real JSON boolean: "true", 1 and null are refused. |
| `confirm` | boolean | yes | Required (true): this changes the live site (mail, outbound posts, front-end code, a security control; for sendy_signup_email_check on, each sign-up's email address goes to Reoon). Send it only after the operator approved this change. |


## `syteops_tracked_link_add_alias`

Add another path that answers with an existing link's tagged destination (SyteOps leads.tracked_link_add_alias; SyteOps 1.6.915+). An alias is stored against the root link, so a link_id that names an alias answers with its root's id. 404 not_found (unknown link_id), 409 path_collision, 422 invalid_path. Returns &#123;link_id, alias: &#123;id, path}}. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `link_id` | integer | yes | Tracked link id from syteops_tracked_link_list. |
| `path` | string | yes | The new address, for example /meet/new-name. |


## `syteops_tracked_link_create`

Add an ownerless tracked link with no tags, for example /meet/ourteam to /about/ (SyteOps leads.tracked_link_create_ownerless; SyteOps 1.6.915+). destination is a path on this site (a same-host address is reduced to its path). 409 path_collision when a tracked link, page, post or archive already answers at the path; 422 invalid_path (not usable or reserved), invalid_destination, invalid_kind. It never creates a link that has an owner. Returns &#123;link: item}; item is as in syteops_tracked_link_list. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes | The address visitors use, for example /meet/ourteam. |
| `destination` | string | yes | A path on this site (with any query), or an address on this own host. |
| `kind` | string | no | Lowercase letters, digits and hyphens, up to 32 (default team). |


## `syteops_tracked_link_delete`

DESTRUCTIVE: permanently deletes a main tracked link and every alias of it, freeing their paths (SyteOps leads.tracked_link_delete; SyteOps 1.6.916+). Needs confirm:true; without it SyteOps answers 409 confirmation_required and deletes nothing, with no preview. Read the link first with syteops_tracked_link_list (with_clicks:true) to see its aliases and clicks. To change only the address, use syteops_tracked_link_rename: it keeps click history. Click events are not deleted but stop matching any link. Returns &#123;deleted, aliases_deleted, clicks_removed (always 0), clicks_orphaned (lifetime clicks no longer attributed to any link)}. 404 not_found; 422 alias_not_editable (delete the main link). 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `link_id` | integer | yes | Tracked link id from syteops_tracked_link_list. |
| `confirm` | boolean | no | Required (true): this permanently deletes the link and its aliases. |


## `syteops_tracked_link_list`

Read-only. The tracked links (root links with their aliases) in the Tracked links screen order, a page at a time (SyteOps leads.tracked_link_list; SyteOps 1.6.915+). owner_slug filters to one person's slug, or __none for the ownerless links (the shared team link). per_page is clamped to 1 to 200 (default 50). Send next_cursor back unchanged as cursor; any other cursor is 422 invalid_cursor. Returns &#123;items[], total, next_cursor?}; an item is &#123;id, path, destination, kind, owner_slug, active, aliases[]: &#123;id, path}, tags&#123;}, fragment, person_anchor, clicks? (only with with_clicks)}. Use with_clicks:true before a delete: delete has no preview of its own. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `owner_slug` | string | no | A person link slug, or __none for ownerless links. Omit for every link. |
| `with_clicks` | boolean | no | true to add each link all-time click count (default false). |
| `per_page` | integer | no | Links per page, 1 to 200 (default 50); outside that range is clamped. |
| `cursor` | string | no | The next_cursor of the previous page, unchanged. |


## `syteops_tracked_link_metrics`

Read-only. Tracked-link clicks, unique clicks and attributed leads per person and link kind, with no lead personal data (SyteOps leads.tracked_link_metrics; SyteOps 1.6.647+). from and to are strict YYYY-MM-DD dates in the site timezone, from not after to, at most 366 days; defaults are the last 30 days. group is person, kind or person,kind (default). Returns &#123;schema, from, to, timezone, group[], generated_at, people[], company, ownerless, totals, kinds?}. 400 invalid_from, invalid_to, range_inverted, range_too_long or invalid_group; the answer is never zero counts for a failed read. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `lean`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `from` | string | no | First day, YYYY-MM-DD, site timezone (default: 29 days before to). |
| `to` | string | no | Last day, YYYY-MM-DD, site timezone (default: today). At most 366 days from from. |
| `group` | string | no | person, kind or person,kind (default person,kind). |


## `syteops_tracked_link_rename`

Give an ownerless tracked link a new path, keeping its id so click history stays (SyteOps leads.tracked_link_rename; SyteOps 1.6.916+). PREVIEWS BY DEFAULT: dry_run defaults to true and changes nothing; it returns the before and after paths, whether the old path keeps answering as an alias, and the click count. Send dry_run:false to apply. keep_old_as_alias (default true) keeps the old path redirecting; false lets it fall through to WordPress. A new_path that is already an alias of this link is swapped in as the main path. Ownerless links only (the shared team link qualifies): a link with an owner is 422 rename_not_allowed. On apply: 409 path_collision, 422 invalid_path, alias_not_editable, 404 not_found, 500 write_failed (atomic: the old path keeps serving). Undo is a rename back. Older SyteOps has no rename: this tool is then absent. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `link_id` | integer | yes | Tracked link id from syteops_tracked_link_list (owner_slug __none finds the team link). |
| `new_path` | string | yes | The new address, for example /meet/our-team. |
| `keep_old_as_alias` | boolean | no | true (default) keeps the old path answering as an alias; false frees it. |


## `syteops_tracked_link_set_active`

Enable or disable a tracked link (SyteOps leads.tracked_link_set_active; SyteOps 1.6.915+). A disabled link and its aliases fall through to WordPress. changed is false when the link was already in that state. 404 not_found for an unknown link_id. Returns &#123;link_id, active}. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `link_id` | integer | yes | Tracked link id from syteops_tracked_link_list. |
| `active` | boolean | yes | true to enable the link, false to disable it. |


## `syteops_tracked_link_update`

Edit a main link's destination, fragment, tags and person anchor with the screen's own rules (SyteOps leads.tracked_link_update; SyteOps 1.6.915+). A key not sent keeps its stored value. tags is an object of the five utm_* tags (utm_source, utm_medium, utm_campaign, utm_content, utm_term): one left out or empty is removed, a stored tag beyond the five is kept, anything else is 422 invalid_tags. person_anchor true needs a link with an owner (422 person_anchor_needs_owner). The path never changes: use syteops_tracked_link_rename. 404 not_found; 422 alias_not_editable (edit the main link), invalid_destination. Returns &#123;link: item}; changed is false when nothing differed. 409 module_unavailable when Lead Attribution is not loaded.

**Profiles:** `full`, `syteops`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `link_id` | integer | yes | Tracked link id from syteops_tracked_link_list. |
| `destination` | string | no | A path on this site (with any query), or an address on this own host; a #fragment typed here is kept when fragment is not sent. |
| `fragment` | string | no | The part after #; empty clears it. |
| `tags` | object | no | utm_source, utm_medium, utm_campaign, utm_content and utm_term as text values. |
| `person_anchor` | boolean | no | true to anchor the destination to the owner's slug (links with an owner only). |

