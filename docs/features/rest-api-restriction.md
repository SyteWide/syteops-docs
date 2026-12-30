---
sidebar_position: 7
title: REST API Restriction
description: Controlling and securing WordPress REST API access with SyteOps.
---

# REST API Restriction

SyteOps provides a security feature that restricts access to the WordPress REST API, protecting your site from unauthorized API access.

## Options

### Enable REST Restriction

Blocks anonymous (unauthenticated) REST requests while allowing:
- Requests that end up signed in: logged-in users, and API callers that WordPress signs in, such as application passwords or WooCommerce keys
- Built-in allowlisted endpoints (see below)
- Requests that carry the secret key of an enabled third-party integration, such as PhantomStudio (see below)
- Browser preflight (OPTIONS) requests, so other plugins' browser calls keep working. A request is judged by the method WordPress will actually run. For a route that visitors who are not signed in could not otherwise reach, the preflight is answered with an empty description, the same as for a route that does not exist, so it never lists the route's details.

### Block All REST API

Blocks **all** REST API requests with no exceptions, including authenticated requests and browser preflight (OPTIONS) requests. Use this for staging or development sites that should not process any external API calls.

Saving **Access Control** with Block All newly on asks you to confirm first. It also stops the block editor, the portals, MCP and the license server's remote control.

### Custom Allowlist

Add specific endpoints that should be allowed even when restriction is enabled. Each endpoint is managed one at a time:

- Type a path in the input and click **Add** to save it — the row appears in the list immediately.
- Click the **×** next to any saved path to remove it — removal takes effect immediately.
- You do not need to click **Save Access Control** for allowlist changes; the Access Control save button only covers the Restrict REST API and Block All toggles.

Path rules:
- Must begin with `/`
- Wildcards allowed as suffix: `/wp-json/myplugin/v1/*`
- Non-REST paths supported: `/wc-auth/v1/*`
- Paths already covered by a built-in rule are rejected with a message — you don't need (and can't add) duplicates of the read-only list above.
- An entry that would allow every path, such as `/*` or `/wp-json/*`, is refused, because it would switch the restriction off. This applies wherever the list is saved, including from the management server. If such an entry was saved by an earlier version, it is ignored.
- Paths with accented letters (for example `Å`) are kept whole.

## Built-In Allowlist

These endpoints stay reachable when REST restriction (not Block All) is enabled. Rows marked conditional apply only when their integration is enabled or their plugin is active:

| Endpoint | Purpose |
|---|---|
| `/wp-json` | REST API discovery |
| `/wp-json/syteops/*` | SyteOps plugin endpoints |
| `/wp-json/flowmattic/v1/*` | FlowMattic workflow automation |
| `/wp-json/google-site-kit/*` | Google Site Kit — conditional: allowed while its integration is enabled |
| `/wp-json/wordfence/v1/*` | Wordfence security — conditional: allowed while its integration is enabled |
| `/wc-auth/v1/*` | WooCommerce OAuth — conditional: allowed while its integration is enabled |
| `/wp-json/sytehero/v1/jurisdiction` | SyteHero consent — conditional: allowed whenever SyteHero is active |
| `/wp-json/sytehero/v1/touch` | SyteHero attribution — conditional: allowed whenever SyteHero is active |
| `/wp-json/sytehero/v1/impression` | SyteHero slide impressions — conditional: allowed whenever SyteHero is active |
| `/wp-json/sytehero/v1/click` | SyteHero slide clicks — conditional: allowed whenever SyteHero is active |
| `/wp-json/sytehero/v1/install-echo` | SyteHero's check used when moving a license to a new address — conditional: allowed whenever SyteHero is active |

## What the Route List Shows

With the restriction on, the route list a visitor receives at `/wp-json` shows only the routes on the allowlist, plus SyteOps's own. A tool that finds a route from that list must have the route allowlisted before it can use it. Signed-in users see everything. The list no longer names WordPress's own `wp/v2` namespace unless one of its routes is allowlisted, and a third-party route whose address has an optional part is not listed even when allowlisted (it still works).

## Third-Party Secret Keys

PhantomStudio reads your content over the REST API without a WordPress login, so it presents a project secret key in the `X-PhantomWP-Secret` header instead. When the PhantomStudio integration is on and a key is saved, a request whose header matches that key is let through. Nothing opens until a key is saved, and a missing, empty, or wrong key is blocked as usual. Block All still blocks everything. A matching key also gives PhantomStudio read-only access to your WordPress content routes, including drafts, private and password-protected items, but never user emails, and it can change nothing. Treat the key like a password. See the [PhantomStudio integration](../integrations/phantomstudio.md).

## What Gets Blocked

When REST restriction is enabled:
- Anonymous requests to WordPress core endpoints (`/wp-json/wp/v2/*`)
- Anonymous requests to unrecognized plugin endpoints
- Any endpoint not in the built-in or custom allowlist

When Block All is enabled:
- Everything, with no exceptions, including browser preflight (OPTIONS) requests

## Query-Style REST Addresses

WordPress can also be asked for REST data with a `rest_route` value in the address (`/?rest_route=/wp/v2/posts`) or in a submitted form. Sites with plain permalinks use that form for their own REST address, always on the home page or its `index.php`. A request that carries `rest_route` anywhere else (for example `/robots.txt?rest_route=/wp/v2/users`) is refused with HTTP 403 before WordPress routes it, whatever spelling it uses, and the refusal is marked so that no cache keeps it. Normal `/wp-json/...` addresses, admin pages, scheduled tasks and command-line tools are not affected.

There is nothing to switch on. If a tool of yours must call the REST API with the query form on a page other than the home page, change it to the `/wp-json/` address, or ask your developer for the site-level exception.

## Re-routed Requests and Method Overrides

WordPress lets a submitted form name a different REST route than the address it was sent to, and lets a header or a `_method` value change the request method. A firewall rule that lets a webhook address through cannot see either, so SyteOps answers these requests with HTTP 400 before any route runs:

- A request to a `/wp-json/...` address whose form or query names a different route. Spellings such as `/wp%2Djson/` or `/WP-JSON/` count as the `/wp-json/` address.
- A form that names a route on any address other than `/wp-json/...`, the home page or its `index.php`.
- On the home page or its `index.php`, a form that names one of SyteOps' webhook addresses (with no `rest_route` in the address itself).
- A method override on one of SyteOps' webhook addresses (RingTonic events, content source ingest, Kitchen events, lead ingest and the licensing addresses).

Normal `/wp-json/...` requests, the plain-permalink form `/?rest_route=...` (webhooks included), forms on the home page that name another plugin's or WordPress's own route, and method overrides on every other route are not affected. The refusal message is the same every time and repeats nothing from the request; with debug logging on, each refusal is written to the debug log with its code only.

There is nothing to switch on. To stand this check down on one site, your developer can add `define( 'SYTEOPS_REST_REROUTE_GUARD_OFF', true );` to `wp-config.php`.

## Signed In, Not Just a Header

With the restriction on, a request is served only if it ends up signed in once WordPress has finished authenticating it, or is on the allowlist. A credentials header, a login cookie sent without a REST nonce, or another plugin's approval without a signed-in user is not enough by itself: the request is treated like any other anonymous request.

An integration that checks its own token inside its route, instead of signing in through WordPress, needs an allowlist entry. Add its path under **Security → REST API → Custom Allowlist**. A sign-in that WordPress completes only after the restriction has already refused the request, and leaves the refusal in place, does not count; neither does a custom sign-in that is not attached to the request's `Authorization` header or login cookie. Both need an allowlist entry. With debug logging on, such a refusal is recorded as "REST BLOCKED (nobody signed in after authentication)", which helps you find the route to add.

## Security Details

- Blocked anonymous requests receive a randomized delay (200-800ms) before the 401 response to discourage automated probing
- Legitimate signed-in users experience no change
- REST API access logs are available for monitoring (see below)

## Clean JSON From Content Routes

Some plugins print HTML while WordPress is building a REST response, for example a wrapper element printed while a page's content is rendered. That output lands in front of the JSON, and the response can no longer be read by anything that expects JSON, such as a headless front end.

SyteOps discards that stray output on the WordPress content routes (`/wp-json/wp/v2/...`), so the response is the JSON document and nothing else. This is always on and has no setting. It applies to every caller and works with REST restriction on or off.

- **Only the content routes are covered.** Other plugins' routes and SyteOps' own routes are untouched.
- **A route that sends its own body is not cleaned.** A file or an image a route serves itself is passed on unchanged and in order. If the route pushes it out in pieces while keeping its output buffer open, the pieces are passed on at the end of the request, or as a stream once they pass 1 MB, rather than one by one. One unusual pattern is not delivered: a route that pushes output out that way, then discards every output buffer, then tells the server to finish the request early gets an empty body.
- **`HEAD` requests are not covered.**
- **Nothing that was printed is ever stored.** SyteOps keeps only a small internal note of which routes were affected, how many bytes and when, for the 20 most recent routes, updated at most once every five minutes per route.
- **It cannot catch everything.** If a plugin closes the output buffer SyteOps opened, what was printed up to that point is passed on as it would be without SyteOps, and so is what that plugin prints next, until SyteOps takes over again a moment later. Output that another plugin deliberately processes through its own output handler is left alone, and so is stray output larger than 1 MB.

A developer filter can switch it off or extend it for a single request.

## User Enumeration Defense

WordPress leaks usernames to unauthenticated visitors through three well-known surfaces that anyone scanning your site can use to harvest valid login names. **User Enumeration Defense** is an independent toggle on the same REST API admin page that closes all three.

The card lives under **Security → REST API → User Enumeration Defense**. It is **on by default** for new installs and turns on automatically after the upgrade.

### What it blocks

When the toggle is on, unauthenticated visitors receive HTTP 404 from these three surfaces:

| Surface | What attackers normally see | With defense on |
|---|---|---|
| `?author=N` | 301 redirect to `/author/<login_slug>/` — leaks the actual login field | 404, no redirect |
| `/author/<slug>/` | Author archive page confirming the username exists | 404 |
| `/wp-json/wp/v2/users` | JSON list of users with login + display name | 404 with `rest_no_route` |

It also strips `author_url` from OEmbed responses (the URL contains the login slug).

One exception: a request that carries a matching PhantomStudio key can read authors who have published, and the authors embedded in posts. Author pages and `?author=` stay hidden.

### Author addresses of new accounts

WordPress makes the public author address of an account (the last part of `/author/<slug>/`) from its sign-in name, and many themes and SEO plugins print that address on your pages. While the defense is on, every **new** account gets a random author address instead.

- **Existing accounts are not changed.** They keep the address they have, and saving a profile keeps it too.
- An author address that is chosen when the account is made stays, unless it is the sign-in name or made from it.
- With the defense off, WordPress makes the address from the sign-in name again.
- **The display name is not covered.** WordPress shows the sign-in name as the display name when no name is filled in, so give every author a first and last name or a display name.
- For a public author page with a readable address, set the address you want on that account first, for example with WP-CLI: `wp user update <id> --user_nicename=<address>`.

### Independent of REST Restriction

This is a **separate** control from **Enable REST Restriction** and **Block All REST API** above. Use it when you want enumeration protection without locking down the rest of the REST API — for example, on a marketing site where you still want `/wp-json/wp/v2/posts` to work for headless previews but you do not want `/wp-json/wp/v2/users` exposed.

### When to turn it off

The toggle is safe to leave on for almost every site. Turn it off only if you have a legitimate need for:

- Public `?author=N` URLs (rare; some legacy themes and SEO setups)
- A public `/wp-json/wp/v2/users` endpoint (common on **headless WordPress** sites where a Next.js / Nuxt / static-site frontend fetches the public author list)
- Public `/author/<slug>/` archive pages indexed by search engines

Logged-in users with the `list_users` capability are never affected — admins previewing author archives or legitimate REST consumers with valid auth still see the full content.

## REST API Monitoring

SyteOps includes a built-in REST API logging system to monitor API access on your site. Settings are on the **REST API** page under the Logging Settings card.

### Enabling Logging

Toggle **Enable REST Logging** to start capturing REST API requests. Logging is disabled by default.

### Logging Settings

| Setting | Default | Description |
|---|---|---|
| **Sampling Rate** | 100% | Percentage of requests to log (1–100). Lower values reduce database usage on high-traffic sites |
| **Retention** | 30 days | Logs older than this are automatically deleted daily (1–365 days) |
| **Hash IP Addresses** | Off | Stores HMAC-SHA-256 pseudonyms instead of raw IPs (GDPR-friendly) |

### Route Exclusions

High-volume routes can be excluded from logging to reduce noise. Three common routes are excluded by default:

- `/wp-json/wp/v2/` — WordPress Core REST
- `/wp-json/wc/store/` — WooCommerce Store API
- `/wp-json/oembed/` — oEmbed

You can add additional route prefixes to exclude (one per line). Excluding a route only stops it being logged. A request that presents a matching PhantomStudio key and is not signed in to WordPress is always recorded, even on excluded routes, labeled as shared-secret access.

### Log Table

The log table shows these columns by default:

| Column | Description |
|---|---|
| **Time** | Request timestamp in site timezone |
| **Route** | REST endpoint path (click to copy) |
| **Method** | HTTP method (GET, POST, PUT, DELETE) |
| **User** | Username or "Guest" |
| **IP Address** | Full IP or hashed value |
| **Auth Type** | Authentication method (logged-in, application password, JWT, unauthenticated, etc.) |
| **Outcome** | Result (allowed, allowlisted, blocked, failed auth, etc.) |
| **Status** | HTTP status code |
| **Time (ms)** | Request execution time |
| **User Agent** | Client identifier |

Additional columns (Site URL, Blog ID, User ID, Roles, Query String, Request Body, Referrer, Allowlist Pattern) are available via **Screen Options** at the top of the page.

### Filtering

Use the filter bar to narrow results by:
- **Route** — Search by endpoint path
- **IP Address** — Filter by specific IP
- **User** — Filter by username or user ID
- **Date** — Filter by calendar date
- **Outcome** — Filter by result type (allowed, blocked, etc.)

### Exporting Logs

Click **Export CSV** or **Export JSON** to download the currently filtered log data. Exports include up to 5,000 rows and respect all active filters.

### Clearing Logs

Use the **Clear All Logs** button to permanently delete all log entries. This action cannot be undone.

## Configuration

Settings are found on the **REST API** page. The page has three independent cards:

**Access Control** (REST restriction):
1. **Enable REST Restriction** — Toggle on to activate
2. **Block All REST API** — Toggle for full blocking
3. **Save Access Control** to apply the two toggles above
4. **Custom Allowlist** — Add paths one at a time using the input + **Add** button; remove any saved path with its **×** (you are asked to confirm). These changes save immediately and do not require the Save Access Control button.

**User Enumeration Defense** (independent of Access Control):
- Single toggle, default ON. Save with **Save Enumeration Defense**.

**Logging Settings** (REST monitoring):
- Sampling, retention, IP hashing, and route exclusions. See below.

## Troubleshooting

**A plugin stopped working after enabling restriction:**
Add the plugin's REST endpoint to the Custom Allowlist. Check the plugin's documentation for its REST namespace (usually `/wp-json/pluginname/v1/*`).

**WooCommerce issues:**
WooCommerce OAuth paths (`/wc-auth/v1/*`) are automatically allowed. If you have custom WooCommerce integrations, add their specific REST routes to the allowlist.

**A content route returns HTML in front of the JSON:**
SyteOps removes output other plugins print into `/wp-json/wp/v2/...` responses (see Clean JSON From Content Routes above). If you still see stray output there, another plugin is closing the output buffer; if it is on a different route, that route is outside what SyteOps cleans.

**Block All is too restrictive:**
Block All is intended for staging/development. Switch to standard REST restriction for production sites that need selective endpoint access.

## Related

- [REST Logging](rest-logging) — record and review the REST requests your restriction is (or isn't) blocking
- [White Label & Client Protection](white-label) — pair REST restriction with white-label mode for fully curated client admins
- [Troubleshooting](../troubleshooting) — REST-related troubleshooting flows
