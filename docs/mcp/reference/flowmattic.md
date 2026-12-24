---
title: FlowMattic
description: MCP tools provided by FlowMattic (provider id flowmattic).
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# FlowMattic

Provider id: `flowmattic` · 22 tool(s).

## `fflow_create_connection`

Create a FlowMattic connection (bearer/basic/api-key) from a secret REFERENCE, not the literal. Stage the credential out-of-band (a SyteOps api_ variable or a WP option) and pass its name as "secret_ref"; the MCP resolves it server-side and never returns or logs it. OAuth-redirect connections must be created in the FlowMattic UI. Returns the new connection id to reference as a step's connect_id.

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `app` | string | yes | App slug this connection is for. |
| `name` | string | yes | Human label for the connection. |
| `auth_type` | string | yes | bearer \| basic \| api. |
| `secret_ref` | string | yes | Reference name of the staged secret (SyteOps api_ var or WP option). NOT the secret itself. |
| `secret_ref_user` | string | no | For basic auth: reference for the username (resolved server-side), or a literal non-secret username. |
| `key_name` | string | no | For api auth: the header/query parameter name. |
| `add_to` | string | no | For api auth: header (default) or query. |


## `fflow_create_workflow`

Author a new FlowMattic workflow from a trigger + ordered actions (each naming an app/action slug from fflow_list_apps with a config object). Validates required fields (use fflow_describe_action); unknown fields pass through with a warning. A webhook/capture trigger's webhook_response defaults to "No" when omitted (FlowMattic 7.3.2 requires it; the reply says so). A keyed create that reaches a workflow with extra triggers (the FlowMattic 7.2+ "triggers" list) is refused, since the rewrite would drop them. Provide an optional "key" for idempotent re-runs (fleet-safe): the same key on the same site always reaches the same workflow, and a new keyed workflow's id is mixed with a per-site secret so its webhook address cannot be computed from the key (an existing workflow keeps its id); omit for a one-off. Ships disabled (status off) by default; pass status:"on" to create AND activate it (this also registers the trigger — schedule/polling cron, plugin-action hooks), or activate later with fflow_set_workflow_status. The result's "registration" field reports what was registered; schedule_cron_failed or polling_cron_failed means the cron event did not stick, so re-run fflow_set_workflow_status with status on. Note: a webhook-triggered workflow created with status:on begins accepting unauthenticated POSTs at its capture URL immediately. WARNING: a webhook/capture trigger without webhook_security "Yes" (exactly) has NO authentication: anyone who can reach its address starts a run, so a workflow that writes must set webhook_security "Yes" with webhook_auth_method "key" or "signature"; the reply warns every time it is not set, and more strongly when signature settings were sent without it. "key" (the default, and any method other than "signature") is a per-workflow shared key. On FlowMattic 7.3.2 an EMPTY key means NO check: the trigger is open to anyone even with webhook_security "Yes" (7.3.2 code reading, not reproduced live; FlowMattic 7.0 code refuses every request when the key is absent but also checks nothing when it is an empty string). So SyteWide MCP issues the key itself: 32 characters (0-9a-zA-Z, a secure random draw), written only to workflow_settings.workflow_auth_key and the trigger step's webhook-auth-key; a keyed create of an existing workflow keeps its stored key (never rotated). The key is never returned, previewed or logged: the reply's "shared_key" says issued, kept or none, and the operator reads the key in the FlowMattic editor (the trigger's Authentication Key) to give to the sender (Authorization: Bearer &lt;key>, or Basic auth with user flowmattic). Do not send webhook-auth-key or workflow_auth_key, at any depth (refused). The workflow is written off and switched on only after the key reads back at the level FlowMattic 7.3.2 checks (code reading: the step's settings block over its root, an empty webhook-auth-key wins); if it is not there the call fails and says whether the workflow is confirmed off. fflow_trigger_workflow sends no key, so the sender must trigger a key-mode workflow. With "signature" (FlowMattic 7.3.x), webhook_signature_secret is required (not blank) and, for the custom provider (the default), webhook_signature_header; the provider is a lower-case name, webhook_signature_algo sha1|sha256|sha512, webhook_signature_encoding hex|base64. Otherwise the signature fields are optional and not checked. The secret is stored in the workflow and never returned (previews and fflow_get_workflow mask it; refusals name the field only). A step's connect_id is saved as text at the step root and under actionAppArgs (where FlowMattic's editor and custom-app runner read it); the result's "connects" reads each one back from the saved workflow (&#123;step, connect_id, saved, known}) and warns when it is missing or not a saved connection. Caller text in a filter step or a joined condition is not a safe input check (FlowMattic 7.3.1 code reading, not verified live): see "Writing safe input checks" in the FlowMattic authoring guide.

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `title` | string | yes | Workflow title. |
| `key` | string | no | Optional logical key for an idempotent upsert: re-running with the same key updates the same workflow. A new keyed workflow gets an id mixed with a per-site secret (not guessable from the key). Surrounding spaces are removed; a key that is blank after that is refused. |
| `trigger` | object | yes | Trigger step: \{ app, action, config? \}. |
| `actions` | array | yes | Ordered action steps: [ \{ app, action, config?, connect_id? \} ]. |
| `status` | string | no | on or off (default off). |
| `folder` | string | no | Optional folder name to organize the workflow under (FlowMattic folders; stored in workflow settings). |
| `allow_php` | boolean | no | Permit executable PHP config (php-functions/code apps or PHP: values); default false. |


## `fflow_delete_variable`

Delete a NATIVE FlowMattic custom variable by "name". Refuses syteops_* names (delete those via syteops_dispatch variables.delete), dry run included. SyteOps' copies of a user slot's email or role membership decide who receives SyteOps emails and are never deleted here: change the slot with syteops_dispatch users.update instead.

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Variable name to delete (must not start with syteops_). |


## `fflow_describe_action`

Describe one app trigger or action: its input fields (name, label, type, required, options, repeatable), whether it requires a connection, and the field source (parsed/override/merged). Use this before fflow_create_workflow to know each step's config keys.

**Profiles:** `full`, `lean`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `app` | string | yes | App slug (from fflow_list_apps). |
| `action` | string | yes | Trigger OR action slug within the app. |


## `fflow_expose_workflow`

Expose a FlowMattic workflow as a tool on FlowMattic's MCP server (calling the tool runs the workflow via the engine — so this works for ANY workflow, not just webhook-triggered ones). Identify the workflow by "id"/"key", or pass an explicit "workflow_id". Idempotent: re-exposing the same tool_name updates rather than duplicates (it replaces the tool, so pass input_schema again). Pass "input_schema" (a JSON Schema object: type "object", "properties" mapping each argument name to its schema, optional "required" list of property names) so MCP clients know the arguments the workflow takes; without it the tool takes no arguments. A property not listed in "required" is optional. The workflow's tags are filled by argument NAME (undeclared ones too) and it also runs from its webhook address without sign-in, so check each input in its own trigger condition (FlowMattic 7.3.1 code reading, not verified live): see "Writing safe input checks" in the FlowMattic authoring guide.

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | no | Numeric workflow id (from fflow_list_workflows). |
| `key` | string | no | SyteWide logical key or FlowMattic workflow_id. |
| `workflow_id` | string | no | Explicit FlowMattic workflow_id (alternative to id/key). |
| `tool_name` | string | no | Optional MCP tool name (defaults to a slug of the workflow title). |
| `description` | string | no | Optional tool description shown to MCP clients. |
| `input_schema` | object | no | Optional JSON Schema for the tool arguments: \{"type":"object","properties":\{"board":\{"type":"string","description":"..."\}\},"required":["board"]\}. Top-level keys: type, properties, required, description, additionalProperties. At most 50 properties, 8 levels, 16 KB. |


## `fflow_generate_workflow`

Generate a FlowMattic workflow from a natural-language "prompt" using FlowMattic's built-in Workflow AI (requires the AI Agent integration + a configured AI connect). The workflow is created DISABLED — review it, then activate with fflow_set_workflow_status. IMPORTANT: AI generation is NOT bound by SyteWide's allow_php guard, so review the generated steps (they may include code-execution apps) before activating. Pass "provider" and/or "connect_id" to choose the AI connect when more than one exists (the error lists the available providers).

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `prompt` | string | yes | What the workflow should do (at least 10 characters). |
| `title` | string | no | Optional workflow title (defaults to a summary of the prompt). |
| `provider` | string | no | Optional AI provider slug (openai, anthropic, google, groq, mistral, xai, perplexity, deepseek, openrouter, straico). Auto-selected when unambiguous. |
| `connect_id` | integer | no | Optional AI connect id (the error lists available connects/providers). |
| `model` | string | no | Optional model override (defaults to the provider default). |


## `fflow_get_variable`

Get a single FlowMattic variable by exact "name" (without braces), including its origin and the value FlowMattic would substitute for &#123;&#123;name}}. A credential reads as "[redacted by SyteWide MCP]".

**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Variable name without braces, e.g. syteops_std_systm_company_name_001. |


## `fflow_get_workflow`

Read one saved FlowMattic workflow by "id" or "key" (logical key or FlowMattic workflow_id): title, status, folder, key, guessable_id (true when the id is the pre-0.52.1 formula of its key or of a bundled template key, so its webhook address can be computed from the key name; "unknown" for a sytewide-prefixed id with no key stamp), builder version, and its steps in order, each with app, action, connect_id (the id only, from the first of fields, actionAppArgs or the step root that holds one; apps differ in which they read, so connect_id_conflict is true when those hold different ids or a fields/actionAppArgs block lacks it) and config; "extra_triggers" lists the FlowMattic 7.2+ extra triggers (the workflow-level "triggers" list), each with trigger (its position), app, action, webhook_security, webhook_auth_method, open (FlowMattic checks nothing) and its config masked as a step's. "warnings" flags a webhook trigger (main or extra, by number) with no authentication, and one saved with webhook_security "Yes", the shared-key method and an empty key, which is OPEN on FlowMattic 7.3.x (read as 7.3.2 reads it, from code: the step's settings block over its root, and an empty webhook-auth-key wins over workflow_auth_key; where 7.3.2's visual (v2) builder keeps every setting is not reproduced live, so an OPEN warning there may be a false positive, never a false negative). Read-only. Credentials are masked as [redacted by SyteWide MCP]: credential-named fields (tokens, secrets, passwords, auth headers, *_key), credential query parameters and any credential-shaped value, so a long id can read masked too. Sample data from the editor's test runs (capturedData, captureResponse, capturedResponses, responses, webhook_capture, measured) is left out at every depth and its paths listed under "omitted"; key names shaped like a credential or an email read masked too. Output is bounded: at most 100 steps and 64 KB for the steps, plus at most 20 extra triggers, and a step or extra-trigger config over 8 KB is summarized as its keys ("truncated": true when steps were cut). "extra_triggers_readable" is false when the stored steps or the triggers list cannot be read (never shown as no extra triggers).

**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | no | Numeric workflow id (from fflow_list_workflows). |
| `key` | string | no | Logical key or FlowMattic workflow_id (alternative to id). |


## `fflow_list_apps`

List the FlowMattic integrations (apps) available on this site to build workflows from — each tagged core or integration, with its triggers and actions and whether it requires a saved connection. Includes a field_map drift block (installed vs reviewed FlowMattic version + unreviewed apps). Filter by "type" (trigger/action), "base" (core/integration), or "search".

**Profiles:** `full`, `lean`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `type` | string | no | Filter: all (default), trigger, or action. |
| `base` | string | no | Filter: all (default), core, or integration. |
| `search` | string | no | Filter by app name/slug substring. |


## `fflow_list_connections`

List saved FlowMattic connections (id, name, app, auth_type) that workflow steps can reference by id. Never returns the stored credential. Filter by "app".

**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `app` | string | no | Filter by app slug. |


## `fflow_list_templates`

List the SyteWide FlowMattic workflow templates available to provision (key, version, title, and required plugins). Use a key with fflow_provision_workflow.

**Profiles:** `full`, `flowmattic`

**Parameters**

_No parameters._


## `fflow_list_variables`

List the FlowMattic variables available to reference in workflows as &#123;&#123;name}} — FlowMattic system variables, the custom pool, and SyteOps-synced variables — each tagged with its origin (fm_system, fm_custom, syteops). Filter by "origin", "search" (name/description substring), or omit values with include_values:false. Credential values read as "[redacted by SyteWide MCP]".

**Profiles:** `full`, `lean`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `origin` | string | no | Filter by origin: all (default), fm_system, fm_custom, or syteops. |
| `search` | string | no | Filter by name/description substring. |
| `include_values` | boolean | no | Include current values (default true). |


## `fflow_list_workflows`

List FlowMattic workflows on this site: id (numeric), workflow_id (FlowMattic string id), title, status (active/inactive), trigger application (e.g. "webhook"), the derived webhook capture URL, folder (FlowMattic v7 workflow folder, "" if none), the SyteWide logical_key + version (when the workflow was provisioned by SyteWide), extra_triggers (the FlowMattic 7.2+ extra triggers: trigger position, app, action, webhook_security, webhook_auth_method, open; never their settings) with extra_triggers_readable (false when the steps or the triggers list cannot be read, so an empty list is then not "none"), and guessable_id: true when a workflow still has the pre-0.52.1 id computed from its key name alone (its key stamp, or a bundled template key, which is public), so anyone who can guess the key can compute its webhook address; "unknown" for a sytewide-prefixed id with no key stamp. Nothing changes an id automatically: rebuild an authored one under a new key and delete the old one; remove a provisioned template and provision it again. Use this to find a workflow to trigger or remove.

**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `search` | string | no | Filter by title substring. |
| `status` | string | no | Filter by status: active or inactive. |


## `fflow_mcp_server_status`

Report FlowMattic's built-in MCP server: whether it is provisioned, active, whether auth is required, its public URL, and which workflows are exposed as MCP tools. Never returns the auth token.

**Profiles:** `full`, `flowmattic`

**Parameters**

_No parameters._


## `fflow_provision_mcp_server`

Provision (create + activate) FlowMattic's built-in MCP server. SECURE BY DEFAULT: pass "auth_token_ref" (a secret REFERENCE staged out-of-band — a SyteOps api_ variable or WP option; resolved server-side, never echoed) to require a static bearer token. To deliberately run it OPEN (no auth), pass require_auth:false — the result warns about the exposure. Note: FlowMattic's MCP server lets requests whose Origin/Referer contains "claude.ai" through WITHOUT a token, even when auth is enabled.

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `auth_token_ref` | string | no | Reference name of the staged bearer token (NOT the token itself). Enables token auth. |
| `require_auth` | boolean | no | Default true. Pass false to provision an OPEN server (no token). |
| `name` | string | no | Optional server display name. |


## `fflow_provision_workflow`

Idempotently install a FlowMattic workflow from a SyteWide template "key" (see fflow_list_templates). Re-running is safe: it creates the workflow if absent, updates it if the template version is newer, and is a no-op if already current. Skips with a warning if the template's required plugins are not active. A new workflow's id is mixed with a per-site secret (not guessable from the template key); one provisioned before 0.52.1 keeps its id.

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `key` | string | yes | Template key to provision. |


## `fflow_remove_workflow`

Remove a SyteWide-keyed FlowMattic workflow by its logical "key" (its current or pre-0.52.1 id, or a sytewide-prefixed workflow stamped with that key; a FlowMattic Duplicate copy is never removed). Remove then provision again to move a template off its guessable pre-0.52.1 id.

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `key` | string | yes | Logical key of the provisioned workflow to remove. |


## `fflow_set_variable`

Create or update a NATIVE FlowMattic custom variable (referenced in workflows as &#123;&#123;name}}). Refuses syteops_* names (those are SyteOps-managed — use syteops_dispatch variables.set), dry run included. SyteOps' copies of a user slot's email or role membership (syteops_std_systm_contact_*_all_emails, syteops_user_*_email, syteops_std_systm_email_*, syteops_user_NNN_is_*) decide who receives SyteOps emails: change the slot with syteops_dispatch users.update (email, confirm: true) instead. Refuses values starting with "PHP:" unless allow_php:true (FlowMattic eval()s such values at runtime). Refuses a value holding the redaction marker "[redacted by SyteWide MCP]" in any casing, dry run included: the fflow_* reads answer a credential value with it, and sending it back would overwrite the real value.

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Variable name (letters/digits/underscore; must not start with syteops_). |
| `value` | string | yes | Variable value. |
| `description` | string | no | Optional human description. |
| `allow_php` | boolean | no | Permit a leading "PHP:" executable value (default false). |


## `fflow_set_workflow_status`

Activate (status on) or deactivate (off) a FlowMattic workflow by "id" or "key". Registers the trigger correctly for ALL trigger types: webhook/integration-event run on activation with no extra setup; schedule/polling register a WP-Cron event; plugin-action hooks register their dynamic hook. Closes the gap where workflows had to be toggled in the FlowMattic UI. registration schedule_cron_failed or polling_cron_failed means the cron event did not stick after one retry (another write to WordPress's cron list can drop it): run this again with status on.

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | no | Numeric workflow id. |
| `key` | string | no | Logical key (alternative to id). |
| `status` | string | yes | on or off. |


## `fflow_trigger_workflow`

Trigger a FlowMattic workflow on demand by numeric "id" or "key", posting an optional JSON "payload" to its webhook capture URL. The workflow must be active (status on) and its trigger must be a webhook — event-triggered workflows fire on their own event, not on demand. Returns a run acknowledgment; the workflow then runs asynchronously in the background. It sends NO Authorization header: a workflow whose trigger uses the shared key (webhook_security "Yes" without the signature method) answers 401 here and must be triggered by its sender with the key read in the FlowMattic editor; SyteWide MCP never reads or sends the key.

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | no | Numeric workflow id (from fflow_list_workflows). |
| `key` | string | no | SyteWide logical key of a provisioned workflow, or the FlowMattic workflow_id string (alternative to id). |
| `payload` | object | no | JSON body delivered to the workflow webhook. |


## `fflow_unexpose_workflow`

Remove an exposed workflow tool from FlowMattic's MCP server by "tool_name" or "workflow_id".

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `tool_name` | string | no | Exposed tool name to remove. |
| `workflow_id` | string | no | Or remove every tool exposing this workflow_id. |


## `fflow_update_workflow`

Re-author an existing FlowMattic workflow by "id" or "key" — including hand-built ones. The prior version is auto-backed-up first. The trigger is rewritten whole and a stored webhook secret cannot be read back, so resend webhook_security and the signature settings; a webhook/capture trigger's webhook_response defaults to "No" when omitted (FlowMattic 7.3.2 requires it). A workflow with extra triggers (the FlowMattic 7.2+ "triggers" list beside its steps) is refused and nothing is written: the v1 rewrite would drop them, so edit it in the FlowMattic editor. The shared key (webhook_security "Yes" without the signature method) is carried over from the stored workflow server side, never rotated and never returned, or issued when the workflow has none ("shared_key": kept or issued); when the stored workflow or its key cannot be read, nothing is written. A saved key-mode trigger with an empty key (OPEN on FlowMattic 7.3.x) is warned, here and in fflow_get_workflow. An update that turns webhook authentication off is warned loudly (warning only: this tool has no confirm step). If the workflow was built in FlowMattic's visual (v2) canvas, the rewrite emits a v1 flat graph: it still runs and re-lays-out when reopened, but loses saved canvas positioning (a warning is returned). The result includes a "previous" snapshot (before/after) and, as for fflow_create_workflow, "connects": each step's connect_id read back from the saved workflow.

**🔴 Destructive** — supports a `dry_run` preview flag.  
**Profiles:** `full`, `flowmattic`

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | no | Numeric workflow id (from fflow_list_workflows). |
| `key` | string | no | Logical key (alternative to id). |
| `title` | string | no | New title. |
| `trigger` | object | yes | New trigger: \{ app, action, config? \}. |
| `actions` | array | yes | New actions: [ \{ app, action, config?, connect_id? \} ]. |
| `status` | string | no | on or off (default: keep current). |
| `folder` | string | no | Optional folder name (default: keep the workflow's current folder). |
| `allow_php` | boolean | no | Permit executable PHP config (php-functions/code apps or PHP: values); default false. |

