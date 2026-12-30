---
sidebar_position: 17
title: Sendy Integration
description: Store your Sendy API key and primary list ID for FlowMattic workflows, and accept newsletter sign-ups from your own site's popup straight into Sendy.
---

# Sendy Integration

**Tier: Extended** — Stored credentials plus a newsletter sign-up endpoint with its own settings. Keeps your API key and list ID available to FlowMattic, and lets a sign-up popup on your site add visitors to your Sendy list directly.

The Sendy integration signals that your operation uses Sendy for newsletter and campaign delivery. Sign-ups from your site's own popup go straight to Sendy through the sign-up endpoint below. Newsletters can be handed to Sendy as drafts (below). Everything else (subscriber syncing from other sources, campaign sending) is still done by FlowMattic workflows using SyteOps-synced variables that hold your Sendy credentials.

## What the toggle does

- Marks Sendy as a supported email channel inside SyteOps.
- Keeps your Sendy API key and primary list ID available to FlowMattic as variables.
- Hides the credential fields from client-facing admin views when toggled off (your saved values are preserved).

## Setup

1. Navigate to **SyteOps → Integrations**.
2. Find **Sendy** in the **Email & Messaging** category.
3. Toggle it **ON** and click **Save Integrations settings**.
4. Open the **Systems/API** tab, go to the **Sendy** card (the **Sendy** button under On this page jumps there) and fill in, under **Connection**:
   - **Sendy API Key** — generated in your Sendy admin under Settings.
   - **Sendy Primary List ID** — the list ID you want to treat as the default destination.
5. Save. Both values are encrypted at rest and pushed to FlowMattic as variables.

Sendy is a SaaS / self-hosted app — there's no WordPress plugin to detect, so turning the toggle on is enough.

## Newsletter sign-ups from your own popup

Your site can take a newsletter sign-up from a popup you build (for example in Elementor) and send it to Sendy itself. The API key stays on the server; the popup never sees it. There is no shortcode or block: you build the popup and it calls two addresses on your site.

### Settings

On **Systems/API**, in the **Sendy** card (shown while the Sendy integration is on). **Connection** holds the key, list ID and installation address, **Newsletter Sign-Up** the switch and limits, **Sign-Up Fields** the optional name, offer and field settings, and **Email Check (Reoon)** the optional check:

- **Sendy installation address** — the https address of your Sendy, for example `https://newsletter.example.com`. It must be https, with no port, query or login, on a public host other than this site. It can be set only on this screen (not through the API or MCP), because it decides where your API key is sent. A name that points to a private or reserved network address (IPv4 or IPv6) is refused: a new one is not saved, and nothing is sent to a saved one while it does. The same goes for a name your server cannot find. A visitor whose sign-up could not be sent for either reason sees an error and can try again.
- **Newsletter sign-up endpoint** — the on/off switch, off by default. It refuses sign-ups until the integration, API key, list ID and address are set; the note under it says what is missing.
- **Sign-ups per visitor per hour** — default 5.
- **Sign-ups per hour for the whole site** — default 30. Past it, sign-ups wait for the next hour.
- **Sendy Name format**, **Extra offers** and **Field map** — optional. See [Sign-up fields](#sign-up-fields).
- **Email check on sign-ups (Reoon)**, **Refuse disposable addresses** and **Email checks per day** — the optional email check, off by default. See [Email check before Sendy](#email-check-before-sendy).

Each email address can sign up once a day. Your Sendy list must have the custom fields `SignupPage`, `SignupSource` and `LoanMaturity` (a date field), plus `FirstName` and `LastName` if the popup sends names, and every field named in the field map. Sendy sends its own confirmation email (double opt-in stays on).

After turning it on, make one test sign-up and check the new subscriber in Sendy.

### What the popup sends

1. When the page loads, fetch a ticket: `GET /wp-json/syteops/v1/sendy/signup-ticket`. Keep `ticket` from the reply.
2. On submit, send JSON to `POST /wp-json/syteops/v1/sendy/signup` from the same site:
   - `email` (required), `consent` (required, `true` when the visitor ticked the consent box), `offer` (`brief`, `countdown`, or a word from **Extra offers**)
   - `maturity_month` (1-12) and `maturity_year` for the countdown offer, this month or later; Sendy receives the last day of that month
   - optional `name` (up to 100 characters, no links or web addresses) and `page_url` (an address on your site)
   - optional `first_name` and `last_name` (the same rules as `name`), and any key listed in the **Field map**
   - `hp`, a hidden field left empty, and the `ticket`

Every reply is `{ok, result, code, message}`. Show `message` to the visitor. A body that is not valid JSON gets WordPress's own 400 error instead; treat any reply without `result` as `error`, and any `result` you do not know as `error` too.

While the popup waits, show a spinner: with the email check on, a reply can take up to about 12 seconds in the worst case (4 for the check, 8 for Sendy). Do not send again automatically.

| Result | Meaning |
|---|---|
| `ok` (200) | Done. The same reply is given whether or not the address was already on the list. |
| `invalid` (400) | Check the email address or the form. `code` says which part: for example `invalid_email`, `invalid_first_name`, `invalid_last_name` or `invalid_field` (a mapped value that does not fit its row). |
| `consent_required` (400) | The consent box was not ticked. |
| `retry` (409) | Fetch a new ticket and send again. |
| `rate_limited` (429) | Too many tries from one visitor; wait and try later. |
| `undeliverable` (422) | Returned only while the email check is on: Reoon found the address invalid (for example its domain cannot receive mail). Show the message, keep the form filled so the visitor can fix the address, and do not retry automatically. Message: "We could not verify that email address. Please check it and try again." |
| `error` (502 or 503) | Try again later. |
| `disabled` (503) | Sign-ups are switched off or not set up. |
| `forbidden` (403) | The request did not come from your site's own page. |

### Sign-up fields

All three are optional and are checked when you save: a value that breaks a rule is not saved, and the screen says why. They can also be read and changed through the API or MCP (`sendy.settings_get`, `sendy.settings_set` with `name_format`, `extra_offers` and `field_map`). Through the API, a field map that adds or changes a row needs `confirm: true`, because more of what visitors type would go to Sendy; removing rows or clearing the map does not.

**Sendy Name format.** How Sendy's Name is built when the popup sends `first_name` and `last_name`. Use `{first_name}` and `{last_name}` with letters, digits, spaces and `, . ' -`, up to 60 characters. The two names cannot touch or be joined only by a dot, and the format cannot look like a web address (such as `{first_name}.com`). A name that would come out looking like a link is refused with `invalid_name`. Empty means `{first_name} {last_name}`. For example `{first_name}` sends only the first name; `{last_name}, {first_name}` sends "Smith, Pat". If neither name is posted (or the format uses only a name that was not posted), the popup's `name` is used as before. The first and last name also go to Sendy's `FirstName` and `LastName` fields, so emails can greet by first name.

**Extra offers.** More words the popup may send as `offer`, separated by commas: lowercase letters, digits, `_` or `-`, up to 10 words. Each is recorded in Sendy as `SignupSource` `popup-` plus the word (for example `popup-webinar`). `brief` and `countdown` always work.

**Field map.** Sends more of the popup's fields to Sendy custom fields. Only keys listed here are sent; anything else the popup posts is ignored. One row per line:

```
deal | DealPurpose | enum | buy, build, refi, pip, gap, none
notes | Notes | text | 200
```

- The first part is the key the popup posts: lowercase letters, digits and `_`, starting with a letter, up to 32.
- The second is the Sendy custom field: letters and digits, starting with a letter, up to 32. Create it in your Sendy list.
- `enum` accepts only the listed values (up to 20, exactly as written). `text` accepts plain text up to the length given (1 to 255), with no links, web addresses, `@`, `<`, `>`, `"`, backticks, percent codes such as `%ab` or repeated spaces; a line break becomes a space.
- Up to 20 rows. A key or field cannot be used twice, and cannot be one the sign-up already uses: Sendy's own parameters (such as `list`, `email`, `name`, `silent`), the fields SyteOps sends (`SignupPage`, `SignupSource`, `LoanMaturity`, `FirstName`, `LastName`, `Verified`, `VerifiedBy`) or the popup's own keys (such as `offer`, `consent`, `ticket`, `first_name`). Letter case does not matter for that check.
- A value that does not fit its row refuses the sign-up with `invalid_field`, so the visitor can fix it. An empty value sends nothing.
- Keep the popup's whole request under 4 KB.

Nothing the visitor sends is stored on your site: it goes to Sendy in the one sign-up call.

## Email check before Sendy

Optionally, each sign-up's email address can be checked with [Reoon Email Verifier](reoon.md) before it goes to Sendy, so a typo in the domain (such as `@gmail.con`) is caught while the visitor is still on the page and fewer confirmation emails bounce. Sendy's double opt-in stays on either way.

It runs only when all three are on:

1. the **Reoon Email Verifier** integration, with its API key saved on **Systems/API**;
2. the **Sendy** integration and the **Newsletter sign-up endpoint** switch;
3. **Email check on sign-ups (Reoon)** in the **Sendy** card on **Systems/API** (MCP: `switches.set` with switch `sendy_signup_email_check`, which needs `confirm: true` to turn on). Off by default.

Turn the third switch on only after your privacy policy names the verification service (Reoon) and a data processing agreement with Reoon exists: the visitor's address is sent to Reoon when they submit. With it off, nothing is sent to Reoon.

What happens with it on:

- An address Reoon finds **invalid**, or a known **spam trap**, is refused with `undeliverable` (422) and the same message for both. It is not sent to Sendy.
- A **disposable** (throwaway) address is accepted, unless **Refuse disposable addresses** is on (MCP: `sendy.settings_set` with `email_check_reject_disposable`).
- Role addresses such as `info@` and free webmail addresses are always accepted.
- If Reoon is slow (over 4 seconds), unreachable, out of credits, or answers anything unexpected (including an answer that does not name the address checked), or the day's check limit is reached, the sign-up goes to Sendy as if no check ran. The visitor sees nothing different; the reason is counted in the sign-up's health record (MCP `sendy.settings_get`, `email_check` and `state`).
- **Email checks per day** (default 40, from 1 to 5000; MCP `sendy.settings_set` with `email_check_daily_cap`) limits the Reoon credits the sign-up can spend. Past it, sign-ups go ahead unchecked until the next day (UTC). Someone sending many sign-ups can use up the day's checks; sign-ups then simply go ahead unchecked, with double opt-in still in place.
- The note under the **Email check on sign-ups (Reoon)** switch says whether the check is off, skipped (and why), or on, with today's checks against the limit and the last problem.
- An answer is remembered for 24 hours, so the same address sent again gets the same answer without using another credit. Only the answer is kept, under a scrambled key, never the address.
- The `undeliverable` answer is only about whether the address can receive mail. It never says whether the address is already on your list.

### Mark checked sign-ups as verified

Sendy has no tags, so SyteOps can fill custom fields instead. Add custom fields named `Verified` and `VerifiedBy` to your Sendy list, then turn on **Mark checked sign-ups in Sendy** in the **Sendy** card (MCP: `switches.set` with switch `sendy_signup_verified_field`, which needs `confirm: true` to turn on). Off by default.

A sign-up is sent with `Verified` = `yes` and `VerifiedBy` = `Reoon` only when the email check above found the address valid. Disposable addresses, sign-ups that went ahead unchecked and sign-ups made while the check is off are sent without them (MCP `sendy.settings_get`, `verified_field.blockers`, says why nothing is being marked). A visitor cannot set them, and your field map cannot use either name. People already on the list are not checked or marked by turning this on.

## Newsletters (drafts only)

Newsletters let an admin hand a newsletter to Sendy as a **draft**. The site never sends or schedules a newsletter: you open the draft in Sendy, check it, and send or schedule it there. Newsletters are off until you switch them on, only admins can use them, and they appear only while the Sendy integration is on. You write them in My Portal: see [Newsletters](../features/newsletters.md). The settings below set up the connection and the sender.

### Settings

On the **Systems/API** tab, **Sendy** card, under **Newsletters (Drafts Only)**:

- **Newsletters** turns the feature on (off by default; MCP `switches.set` with `newsletters`, which asks for `confirm: true` to turn it on). While it is off the site makes no newsletter request to Sendy at all.
- **Newsletter brand ID**: the Sendy brand drafts are filed under. In Sendy, open the brand: its ID is the number in the address.
- **From name**, **From email** and **Reply-to email**: the sender every draft gets. Use a From address your Sendy sending service has verified. A blank Reply-to email uses the site-wide Reply-To.
- **Allowed lists**: Sendy list IDs, separated by commas. A draft can name only these lists, because the API key can reach every list in your Sendy.

- **Greeting** (off by default) starts every newsletter with "Hi [FirstName,fallback=there],". Sendy fills in the reader's first name from a custom field named exactly `FirstName` on the list. The site's own sign-up popup fills that field when the visitor gives a first name; a reader without one sees "there". Sendy's own name field is `[Name,fallback=there]` (the full name). If your design already greets the reader, no second greeting is added.
- **Web version link** (off by default) adds a "View in Your Browser" link at the top, which Sendy points at the online copy. A design with its own `[webversion]` link gets no second one.

A value that does not fit is not saved, and the message under the tab says why. The Connection settings above (API key and installation address) are the ones Newsletters use.

### Newsletter email design

Every newsletter uses the built-in template (your logo, the title, the text and a footer with your address) until you save a design of your own. Under **Email design** in the same card, paste your email HTML and choose **Save Design**. The preview, your test emails and every new Sendy draft then use it.

**This is this site's copy of the design.** It is not read from Sendy and not saved in Sendy, so it may not match a template you keep there. The field and the preview both say so.

Your design needs three things, or it is not saved, and the message says which is missing:

- `{{content}}` once, where the newsletter goes.
- A link to `[unsubscribe]` that readers can see, for example `<a href="[unsubscribe]">Unsubscribe</a>`.
- Your postal address where readers can see it: `{{address}}` (the company address from the company settings), or the address typed in with your company's postal code.

An empty link, or a link or address hidden with styles such as `display:none` or `font-size:0`, does not count.

Every email made with your design also gets a small Unsubscribe line at the very bottom, added by the site. Your design's styles cannot hide it.

Optional slots: `{{title}}`, `{{preview_text}}`, `{{featured_image}}`, `{{author}}` and `{{date}}`. When the design has no slot of its own for the picture, the title or the author and date, they go at the top of `{{content}}`, before the text. Slots work only in the text, not inside an attribute such as a link address.

Sendy's tags in your design stay as you wrote them: `[unsubscribe]`, `[webversion]`, `[FirstName,fallback=there]`. Text a writer types in a newsletter never becomes a tag or a slot: square brackets are removed from it, as before.

When you save, the design is cleaned: scripts, forms, frames, embedded objects, event handlers, `javascript:` and `data:` addresses, page refreshes, `<base>`, `<link>`, HTML comments (Outlook's conditional comments, `<!--[if mso]>`, too; the card says so) and CSS `expression()`, `@import` and `content` are removed. Tables, inline styles, `<style>` blocks and media queries stay, and a declared character set becomes UTF-8. The message lists what was removed or changed.

- **Preview** shows the design with sample text. "Hi there" stands in for the reader's name and the Sendy links do not open.
- **Restore Built-In** deletes this site's design; newsletters use the built-in template again.
- A design can be up to 250 KB. Over 102 KB the field warns you: Gmail cuts long emails, footer and unsubscribe link first. A draft is still refused when the finished email is over 95 KB.
- Changing the design, the greeting or the web version link cancels the approval of every newsletter it changes. Approve them again before creating a draft.

From MCP: `newsletter.design_get` reads the design and `newsletter.design_set` with `html` and `confirm: true` saves it (`html` "" restores the built-in template). The answer gives the size and SHA-256 of the HTML as you sent it and as it was kept. A large design is more reliable as a file: `wp syteops newsletters design set --file=design.html --yes` (and `design get`, `design clear --yes`).

### From MCP

- `newsletter.settings_get` shows the settings and what is still missing. It calls nothing.
- `newsletter.settings_set` changes the brand, sender, reply-to, allowed lists, `greeting` and `webversion` (true or false). It works while Newsletters are off or the integration is off, so you can set everything up first.
- `newsletter.list`, `newsletter.get`, `newsletter.save` and `newsletter.preview` work on saved newsletters. `newsletter.test` emails a saved newsletter to people on your site (by user id, up to 10) and needs `confirm: true`. `newsletter.create_draft` creates one as a Sendy draft and needs `confirm: true`.
- `newsletter.brands` and `newsletter.lists` ask Sendy for your brands and a brand's lists, and say which Sendy address they called. `lists` marks the allowed lists and names any allowed list Sendy no longer has.

If Sendy does not answer clearly (for example it times out), the answer is "Unknown: check Sendy". The site never tries again on its own.

## Sign-up counts for reports

SyteOps can read how many people signed up, unsubscribed, bounced or complained over a period, so your weekly report can show them. It is **off by default**: nothing is requested from your Sendy server until you turn on **Sign-Up Counts** in the **Sendy** card on **Systems/API** (MCP: `switches.set` with switch `sendy_signup_counts`, which needs `confirm: true`).

- It reads counts only, never email addresses or names, from a small `report-counts.php` page on your Sendy installation, using the Sendy API key already saved above. The key is sent in the request body only, to your own Sendy address over HTTPS.
- The period is whole days in your site's time zone. If you give no dates it is the last 7 full days; the longest period is 400 days. Asking for the previous period of the same length gives you the comparison.
- If Sendy cannot be reached, refuses the key or answers something unexpected, the report says the numbers are unavailable. It never shows zeros in place of a failed read. Good answers are kept for 10 minutes.
- MCP: `sendy.signup_counts` with optional `from`, `to` (YYYY-MM-DD) and `previous`.

## Connect Sendy to your FlowMattic workflow

1. In FlowMattic, open the workflow that should add a subscriber or send a campaign.
2. Add a **Webhook / HTTP Request** step:
   - Reference the SyteOps-synced Sendy API key and list ID variables.
   - Build the Sendy subscribe or campaign request per the Sendy API docs.
3. Save and run a test.

## Common use-cases

- Take newsletter sign-ups from a popup on your site straight into your Sendy list.
- Add new SyteOps users to a Sendy list for onboarding drip campaigns.
- Send campaign handoffs from form submissions captured by Fluent Forms.
- Maintain a transactional Sendy list for system notifications.

## Resources

- [Sendy](https://sendy.co/?ref=J23hM) — vendor site.

## Related

- [FlowMattic Integration](flowmattic.md) — how your Sendy credentials reach workflows
- [Integrations Overview](overview.md) — all supported integrations
