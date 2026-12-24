---
title: WordPress REST
description: MCP tools provided by WordPress REST (provider id wp-rest).
---

{/* GENERATED — do not edit by hand; run `npm run docs:generate` */}

# WordPress REST

Provider id: `wp-rest` · 2 tool(s).

## `wp_list_routes`

List the WordPress REST REST routes registered under /wp/v2 and their HTTP methods. Optional "search" substring filter and "limit" (1-500, default 200). Use this to find a path for wp_request.

**Passthrough router** — available in every toolset profile.  
**Profiles:** all profiles

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `search` | string | no | Only return routes whose path contains this substring. |
| `limit` | integer | no | Max routes to return (1-500, default 200). |


## `wp_request`

Call any WordPress REST REST route (scoped to /wp/v2). GET runs immediately; POST/PUT/PATCH/DELETE require "confirm": true. "dry_run": true (or a dry_run in body or query) previews any method, GET included, and sends nothing. Use wp_list_routes to discover available paths. It never changes an existing user's email, dry run included: use update_user with confirm: true. It never changes the site admin email (/wp/v2/settings email) or creates an application password, dry run included: the operator does those in WordPress. Replies never carry a post password (it reads as the redaction marker; sending that back is refused). /wp/v2/plugins is refused: use the plugin tools.

**Passthrough router** — available in every toolset profile.  
**Profiles:** all profiles

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `method` | string | yes | HTTP method: GET, POST, PUT, PATCH, or DELETE. |
| `path` | string | yes | Route path within /wp/v2, e.g. /wp/v2/\<resource\> for a collection or /wp/v2/\<resource\>/42 for one item. Call wp_list_routes for the real resource names — do not guess them. |
| `body` | object | no | Request body for writes (JSON object). |
| `query` | object | no | Query-string arguments (JSON object). |
| `confirm` | boolean | no | Required to execute a write (POST/PUT/PATCH/DELETE). |

