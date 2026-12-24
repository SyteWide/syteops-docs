---
sidebar_position: 16
title: Lead Attribution
description: Prove which website visits generated your phone-call and form leads, capture them as a verifiable record, and get notified the moment one arrives.
---

# Lead Attribution

Lead Attribution captures the moments a visitor shows intent to contact you — tapping a phone number, clicking a "show number" button, or submitting a form — and ties each one back to *how that visitor found your site* (the page they landed on, the referring site, and the campaign/UTM tags). Every captured lead becomes a tidy, timestamped record you can review, export, share, and get alerted about.

It's built for anyone who needs to **prove a lead came from the website** — for example, to document the leads your marketing produced.

## What it can (and can't) track

- **Phone-call clicks** — when someone taps a `tel:` link on mobile (tap-to-call), that's captured along with where they came from.
- **"Reveal number" clicks** — if your site hides the number behind a button, clicking it counts as call intent (useful on desktop).
- **Form submissions** — contact and quote forms (Fluent Forms, Gravity Forms, Contact Form 7, WPForms are auto-detected; you can also target a form by CSS selector).
- **Completed phone calls, when the RingTonic integration is connected** — a `tel:` click only proves someone *tapped* the number; it can't tell you whether the call actually connected, how long it lasted, or whether it was a first-time caller. Once RingTonic's [live notifications](../integrations/ringtonic#4-live-notifications-set-up-by-your-hub-operator) are set up, a call that actually completes (or is missed) is captured too, with that richer detail attached.

Without RingTonic, tracking a call placed by someone who reads your number off the screen and dials from a different phone is not possible — no website tool can see that without a special tracking phone number, which the built-in `tel:`/reveal capture above deliberately avoids. To help bridge that gap either way, every lead gets a short **reference code** (e.g. `WEB-7K2QF`) you can ask callers to mention.

## Turn it on

Lead Attribution ships with SyteOps as a built-in module. Enable it from **SyteOps → Modules**, then open the new **Leads** menu item.

## Find your way around Settings

**Leads → Settings** is one form with one **Save Settings** button, which stays at the bottom of the window.

- Cards are folded except the first; press a card's header to open it. Your browser remembers your choice.
- **Jump To** at the top lists every card by topic and opens the one you pick.
- A card with a change you have not saved shows an amber dot on its header and in **Jump To**, and the page asks before you leave.
- Every on/off setting is a switch. The **Testing** card holds test callers, form test links and the test call tag.
- Blocked IPs are managed on the **Site Health** tab; the Settings screen links there.

## Set up your goals

If the settings were changed somewhere else after you opened this page (another tab, a connected tool or a terminal command), saving is refused and nothing changes. Make your change again on the reloaded page.

On the **Leads → Settings** tab, choose which actions to capture:

- **Phone (tel:) link clicks** — on by default. Fires whenever a visitor taps or clicks any `tel:` link on your site, capturing their source and the page they were on.
- **"Reveal number" clicks** — turn this on and enter the CSS selector of your reveal button (e.g. `.reveal-phone`). Useful when your site shows a button like "Show phone number" instead of a raw `tel:` link. See the [CSS selector cookbook](#css-selector-cookbook) below for help finding the right selector. Leave **Only count reveal clicks on desktop** on (the default) to ignore taps on phones, where the number is already tap-to-call.
- **Form submissions** — pick your form plugin (or "auto"), or enter a specific CSS selector to target one particular form (e.g. `#gform_1` or `.wpcf7-form`). Auto-detection covers Fluent Forms, Gravity Forms, Contact Form 7, and WPForms.
  With Fluent Forms, an entry the form marks as spam records no lead. An entry the form holds until it is confirmed (double opt-in), approved by an admin, or paid on the payment provider's page records its lead when that happens, with the visitor and campaign details from the moment they submitted, so the person approving is never mistaken for the visitor.

### Consent

Choose between two modes to match your privacy requirements:

- **Opt-out** (default) — tracking runs for all visitors unless they actively withdraw consent. Works well if your analytics consent banner already covers tracking.
- **Opt-in** — tracking only starts after a visitor grants consent. Use this if you need explicit permission before recording any data.

When you save a change to the consent mode, the cookie settings, the internal traffic cookie, query parameter or user agents, your goals, or your qualification form, your page cache is refreshed automatically, so visitors see the change right away. Saving without a change leaves the cache alone. Changing WP Full Picture, or the review link parameter that internal traffic reuses, does not refresh it; clear your cache after those.

### Email reports

Stay informed without watching a dashboard:

- **Per-lead emails** — get an email the moment a new lead is captured. You can set a short digest window (e.g. 15 minutes) so that several leads arriving in quick succession are bundled into one message.
- **Lead type** — each lead in these emails starts with what happened, such as "Phone number click on /about/. No call matched yet.", "Email link click on /contact/", "Form submission: Contact Us (Fluent Forms)" or "Phone call (answered)". A lead with several kinds of activity lists up to five. Pages show their path only, never the tracking codes in the address.
- **Scheduled summaries** — choose daily, weekly, or monthly digests for a periodic overview of lead volume and sources. Pick the send hour, and (for weekly/monthly) the day it goes out. Each summary is sent once per period: a site update or cache clear no longer sends the same summary again, and a send that may already have gone through is never repeated.
- **Held leads** — when one network sends more than 20 new leads in an hour, its further leads are still saved but marked **Held** in the Leads list, and their webhook, emails and CRM push are not sent, so a flood of automated submissions cannot bury real ones. Leads from other networks are not affected. If more than 300 new leads arrive across the whole site in an hour, further new leads are held too, and the report recipients get one email saying so. You can still send a held lead to your automation webhook from its row.
- **Who got it** — every lead email to your team (new lead, digest, summary, held leads and the test email) says **This email was sent to:** and lists the addresses, with a name where SyteOps knows one. If any report address is not saved on a user or a shared mailbox, the line is left off.
- **Reply-To address** — replies to any lead report email can go to a person (for example, your sales lead) instead of the site's sending address. Set it under **Leads → Settings → Email Reports**; leave it blank to use the site-wide Reply-To, or the sending address when none is set.

### Email branding

The new-lead alert, the digest and scheduled summary emails, the "new leads are being held" alert and the test email use the same layout as your callback and contact-form emails: your logo on the left, a dark label on the right (**New Lead** or **Lead Summary**), a line in your brand color under the header, a tinted box for the totals and a button in your brand color. Your colors come from **Site → Branding**, and **Site → Branding → Advanced Email Look** can change the logo, colors, font and footer for these and your other branded emails.

You can put your own logo at the top of these emails:

1. Go to **Leads → Settings → Email Reports**.
2. Next to **Email logo**, click **Select Logo** and choose an image from your Media Library.
3. Save settings.

Your logo appears at the top of every lead email, on a white background, and it displays correctly in both light and dark email apps. For best results use a logo that reads on white — a **transparent PNG** is ideal (many email apps don't display SVG). Leave the field empty to show your site name as text instead.

The logo is embedded directly in each email, so it shows even in inboxes that block remote images.

## Qualify your leads (scoring)

Beyond capturing *that* a lead arrived, you can capture *how good it is*. Under **Leads → Settings → Label Leads**, choose **By points** and define a short set of questions — each answer carries points, and the totals roll into tiers you control (Hot / Warm / Cold by default).

### How points and tiers work

Every question you define has answer options, and each option carries a point value. When a lead submits the form, SyteOps adds up the points from each answer. The lead is then assigned the **highest tier whose `min` threshold the total reaches**.

For example, if you configure:

```json
[
  { "id": "hot",  "label": "Hot",  "min": 60 },
  { "id": "warm", "label": "Warm", "min": 30 },
  { "id": "cold", "label": "Cold", "min": 0 }
]
```

A lead who scores 70 points gets the **Hot** tier. A lead who scores 45 gets **Warm**. A lead who scores 10 gets **Cold**.

The score and tier attach to the lead, show on the dashboard and proof packet, and travel to your CRM via webhook.

### Setting a tier by hand

A tier normally follows the score, but a connected tool or the site's API key can set a lead's tier by hand to any tier you have configured. For example, park a vetted lead that is not ready as **Cold**. A tier set by hand is kept: if the same visitor submits the form again, the lead's score and answers update, but its tier does not change, and nothing about the tier change is sent to your CRM or automation webhook. The lead list, lead detail and export in the API say whether a tier was set by hand. You can hand a lead back to scoring at any time, and its tier is then worked out from its score again (a lead that was never scored has no tier). SyteOps keeps who set the tier and when, but not a history of earlier tiers. Only the tiers you configured can be set; anything else is refused.

### Changing the setup from a connected tool

A connected tool or the site's API key can read the whole qualification setup (the questions and their points, the tiers, the qualification form and the form field mapping) and change it, which is useful when you manage several sites from one repository. A change names only the parts it wants to replace; a tier list or a question list that is named is replaced as a whole. The checks are the ones the settings screen applies, with one difference: where the screen quietly corrects a value (trims it, lowercases an id, cuts a long list, turns an unknown question type into a dropdown), the tool is refused instead, told where the problem is, and nothing is saved. A repeated question id, a repeated answer value, two tiers with the same minimum score and a tier named `auto` are refused too, because each would make scoring ambiguous. What a tool reads can be sent back unchanged.

A change does not re-score anything. Leads that already have a score and a tier keep them; only answers that arrive afterward are scored with the new setup. To move one lead onto the new tiers, give it the tier `auto` through the tier-by-hand tool, which works its tier out again from the score it already has.

### Building questions with the visual builder

The **visual builder** lets you create your question set without writing any JSON. Click **Add Question**, give it a label, choose a type, and add answer options with their point values.

Valid question types are:
- **`select`** — a dropdown; answers carry points.
- **`radio`** — single-choice buttons; answers carry points.
- **`checkbox`** — multi-select; answers carry points.
- **`number`** — a numeric input; no point values (used to capture data like budget figures).
- **`text`** — a free-text input; no point values (used to capture open-ended answers).

For each question you can also set a **CRM field name** — a short key like `budget` or `timeline`. This maps the answer to a named field in the webhook payload your CRM or automation receives (see [Send leads to your tools](#send-leads-to-your-tools-webhooks) below).

### Advanced: raw JSON

If you prefer to work directly in JSON — or want to paste a configuration from another site — use the **Advanced (raw JSON)** toggle to edit the questions array directly. Here is a complete example:

```json
[
  {
    "id": "budget",
    "label": "What's your budget?",
    "type": "select",
    "crm_field": "budget",
    "options": [
      { "value": "under_1k", "label": "Under $1,000", "points": 0 },
      { "value": "1k_5k",    "label": "$1,000–$5,000", "points": 20 },
      { "value": "over_5k",  "label": "Over $5,000",   "points": 40 }
    ]
  },
  {
    "id": "timeline",
    "label": "When do you need this done?",
    "type": "radio",
    "crm_field": "timeline",
    "options": [
      { "value": "asap",     "label": "As soon as possible", "points": 30 },
      { "value": "browsing", "label": "Just researching",    "points": 0 }
    ]
  }
]
```

And the matching tiers array:

```json
[
  { "id": "hot",  "label": "Hot",  "min": 60 },
  { "id": "warm", "label": "Warm", "min": 30 },
  { "id": "cold", "label": "Cold", "min": 0 }
]
```

### Two ways to ask the questions

- **Fluent Forms** — if you already build forms with Fluent Forms, point SyteOps at the form (enter its form ID) and map each Fluent Forms field to a question ID. When someone submits that form, SyteOps scores their answers and attaches them to the lead automatically. No extra form widget needed.
- **Native form** — drop the built-in questionnaire anywhere with the `[syteops_lead_form]` shortcode or the **Lead Form** block, or configure it as a pop-up (see [Shortcode & block reference](#shortcode--block-reference) below).

## Save contact details on the lead (form field mapping)

By default a form submission is counted as a lead with its source and campaign, but the visitor's **contact details** (name, email, phone, office phone, and message) aren't copied onto the lead. **Form Field Mapping** turns that on — with no code.

On **Leads → Settings**, open the **Form Field Mapping** card and:

1. Click **Add Form Mapping**.
2. Choose your **form plugin** — Fluent Forms, Gravity Forms, WPForms, or Contact Form 7.
3. Choose the **form** (the list loads automatically once the plugin is selected).
4. For each of **Name, Email, Phone, Office phone, and Message**, pick which form field it comes from. Leave any you don't need on "Not mapped". (Office phone is a second, separate number — handy when a form asks for both a mobile and a business/office line.)
5. Turn on **Enabled** and **Save Settings**.

From then on, every submission of that form copies the mapped details onto the lead. You can add a mapping for as many forms as you like. First names and last names that a form keeps in separate boxes are joined automatically. Attribution (source, campaign, UTMs) is always added for you — you don't map it.

Mapping copies details onto the lead **when the submission is captured as a lead**, so make sure form-submission tracking is turned on (in **Conversion Goals** above) and set to cover the form's plugin — if it's limited to a specific plugin, submissions from the others won't be captured or mapped.

### How contact details are stored (privacy)

On **Leads → Settings**, the **Consent & Privacy** card has a **How to store contact details** control (it used to sit in the Form field mapping card; the setting and its saved value are the same):

- **Masked** (recommended) — stores only non-identifying hints of the contact details (initials, a partial email, the last four digits of each phone — mobile and office alike). The message isn't stored.
- **Full** — stores the exact name, email, phone, office phone, and message. Choose this only where your privacy policy allows.
- **Off** — stores no contact identity or message at all.

**Changing the setting later.** Leads already saved keep what was stored under the setting in force when they arrived. The lists in wp-admin (the Dashboard, New leads, a lead's page, Suggested spam, Same person, Deleted leads, and Add lead's duplicate list) always follow the **current** setting: after a move from Full to Masked, a lead saved under Full shows initials, a partial email and the last four digits, and no company; under Off it shows none. RingTonic's AI call summary and qualification reason can name the caller, so those screens show them only under Full. Outside Full, a lead page's Landing page, First landing page, Originating post and Referrer rows show only the address and its campaign tags, as the public proof page does (a form can put an email in an address). The **CSV export with personal details** still contains what each lead stored, in full for a lead saved under Full; the export without personal details contains none.

Whichever you choose, contact details are **never** written to the tamper-evident activity log behind each lead — only to the editable lead record, so they remain easy to remove for data-erasure requests.

**Callbacks need Full.** With the RingTonic integration on, Leads keeps one callback record per caller so your team can call them back. That record needs the caller's full phone number (and the name a form supplied), so it is kept **only while this setting is Full**. Under **Masked** or **Off**, no callback record is created or updated. Records made while Full stay until the lead behind them is deleted, and deleting a lead deletes its caller's callback record once no other lead of theirs remains.

There is **one exception to what Masked removes**, and only if you switch it on: RingTonic's AI call summary, described in [What lands on the lead](../integrations/ringtonic#what-lands-on-the-lead). It is stored as readable prose with phone numbers and email addresses replaced, so a name spoken during the call can remain in it. It is **off by default**; turn it on with **Store RingTonic's AI call summary on the lead** in the RingTonic: calls card, or choose **Off** above to store no summary at all.

The **Consent & Privacy** card also has a **Default deal currency** field — a three-letter ISO code (e.g. `USD`, `EUR`, `GBP`; defaults to `USD`) used whenever a deal value is recorded without a currency of its own (from the Leads list, the RingTonic integration, or the management API). See [the dashboard](#the-dashboard) above and [RingTonic integration → Deal Value](../integrations/ringtonic#deal-value).

### Messages kept on the lead

With **How to store contact details** set to **Full**, each lead keeps what the person said, each entry with its date:

- every message sent through a form, later submissions included;
- the words of each voicemail (from the [RingTonic integration](../integrations/ringtonic));
- the note typed when a lead was added by hand or by a connected tool.

The lead's page lists them under **Messages**. When you store RingTonic's call summary, **Call Summaries** lists the summary of every call on the lead, newest first. Full call transcripts are never kept on a lead.

They also show where you work the lead:

- **New leads on your private page** shows the latest message on one line, and the call summary, to people whose access is set to see who the lead is, while the history is on.
- **View Lead** in [Callbacks](callbacks) lists them under **Messages**.
- **New-lead emails** (one per lead, or bundled) carry the latest message, about 600 characters, and say how many earlier ones are in Leads. Daily, weekly and monthly summaries never carry message text.
- **The CSV export with personal details** ends with a `messages` column holding every message, oldest first. A very long history keeps the newest ones. The file with no personal details does not have it.

The automation webhook, Kitchen cards and connected tools receive no message text.

The history is on by default. To stop it, turn off **Keep each lead’s messages**, under **How to store contact details** in **Leads → Settings**. That hides the history and deletes nothing.

- **Under Masked or Off** nothing new is kept and the history is hidden. Nothing is deleted: set **Full** again and it shows.
- **A form with no Message field mapped** keeps the text of every filled multi-line box. Boxes mapped as name, email or phone, and custom fields marked **Sensitive**, are left out.
- **A form with no mapping at all** has nothing marked Sensitive, so every multi-line box is kept. Map the form and tick **Sensitive** to leave a box out.
- **Gravity Forms entries marked as spam** are not added to the history. A mapped message from one is still saved on the lead, as before, and shows there.

### Map any form field (custom fields)

Beyond Name, Email, Phone, Office phone and Message, you can map **any** of a form's fields to a **custom field** on the lead. In a mapping's **Custom Fields** section, click **+ Add Custom Field**, type a name (e.g. "Budget" or "Company"), and pick the form field it comes from. Tick **Sensitive** for anything that shouldn't be stored in the clear — a sensitive field is masked under **Masked** storage and dropped under **Off**, while ordinary business fields like "Budget" are kept as-is.

Custom fields appear on the lead, in the CSV export, in lead emails, and in the outgoing webhook (under a `custom` object). You don't need to map UTM or campaign fields — those are captured automatically and already sent.

A custom field named like a page address that Lead Attribution itself fills in (for example `landing_page`, `first_landing_page` or `referrer_url`) is stored without any tracking parameters other than the campaign tags and click IDs, the same as the lead's own landing page. A web address a visitor types into any other field, such as a website, is kept exactly as they typed it.

### Let AI map the form for you (Auto-map with AI)

Instead of mapping each field by hand, you can let AI do the first pass. On a mapping row, once you've picked a form plugin and a form, click **Auto-map with AI**. It reads that form's fields and fills the row in for you:

- It sets **Name, Email, Phone, Office phone, and Message** to the fields that best match.
- It **creates a custom field** for every other meaningful field (e.g. "Budget", "Company", "Timeline"), and flags anything that looks personal or confidential as **Sensitive**.
- It skips buttons, section headings, and spam-protection fields.

Nothing is saved yet — the suggestions are pre-filled so you can review them, change any dropdown, rename or delete a custom field, then click **Save Settings** as usual. Each AI-suggested value shows a small confidence hint that clears once you edit it.

To use it, first choose your AI provider and model in the **AI for Leads** card lower on the same settings screen. (If you haven't set a provider, the button tells you so — Auto-map is an optional helper; you can always map by hand.)

The card's first provider choice is **Use site default**, with the provider it uses today in brackets, for example "Use site default (OpenAI)". It follows the site default provider set on **Systems/API**, so changing that default moves Leads too. Picking it clears the model, so that provider's own default model runs. A site that never chose a provider for Leads was already on the site default; the card now says so instead of showing the first provider in the list.

### Pull data from RingTonic into the lead

When the RingTonic integration is on, SyteOps can bring the CRM's contact data onto the lead. It works as an **overlay**: the lead keeps the details it originally captured, and RingTonic's **extra** fields (custom fields, tags, stage) plus anything RingTonic has that **differs** are added alongside — nothing you already have is stored twice or overwritten. This happens automatically the first time a lead syncs with RingTonic, and you can pull the latest anytime with the **Refresh from RingTonic** button on the lead. RingTonic data rides the outgoing webhook under a `ringtonic` object.

When RingTonic's live notifications are set up, the same `ringtonic` object also carries what RingTonic knows about each **call** — duration, how the call ended, the caller's city and state, the tags, and RingTonic's AI call summary. The full field list, and how the summary follows your PII storage setting, are in [What lands on the lead](../integrations/ringtonic#what-lands-on-the-lead).

### Fill in leads you already have (Backfill)

Mapping only copies details onto leads captured **after** you set it up. If you added or changed a mapping later — or just turned on the new office phone field — your earlier leads won't have those details yet. The **Backfill Existing Leads from Saved Mappings** button (on the same card) fixes that in one click.

1. Set up and **Save** your mappings first.
2. Click **Backfill Existing Leads from Saved Mappings** and watch the running count.

It reads each mapped form's **stored submissions**, matches each one to an existing lead by contact identity (email, then phone — using the same privacy setting as above), and fills in any contact details that are still blank. It **never overwrites** anything already on a lead, and it never creates new leads. If a stored submission could match more than one lead, it's skipped rather than guessed. Contact Form 7 and WPForms Lite don't keep stored submissions, so mappings for those are skipped and reported at the end.

Under **Masked** storage the lead only holds a partial email/phone, so matching is approximate: the backfill guards against obvious mismatches (it skips when a lead's other stored detail contradicts the submission), but for the most precise matching, run the backfill while **Full** storage is selected.

### Leads created by a connected tool

A connected tool (or the site's API key) can also create a lead directly, for example when someone replies to your outreach and the reply should count as a lead. The tool gives the lead a source, and optionally a campaign, the team member whose tracked link brought the person in, a short note and the person's name, email and phone. The lead is then treated exactly like a captured one: it gets an entry in the activity record, the contact storage setting above decides whether the contact details are kept in full, masked or not at all (the note, like a form message, is kept only with **Full** storage, and then also shows under [Messages](#messages-kept-on-the-lead)), and your new-lead email and automation webhook go out as usual. Such leads show **API** in the channel column and are never scored.

The tool can send the same request again safely: a request key it has used before returns the existing lead instead of creating a second one. The site stores only a one-way hash of the key, so a key should be an opaque reference and never contain a person's name, email address or other personal data. A tool can also preview a request, which checks everything without saving or sending anything; a preview does not use or check the hourly limit, so a request that previews fine can still be told to wait. To stop a runaway tool, each site accepts at most 60 created leads per hour by default; the tool is told how long to wait.

### What a connected tool sees of a visitor's pages

When a connected tool (an AI assistant using the site's API key or connection, or a program signed in with a WordPress application password) reads one lead or exports the lead list, every page address and referrer is shown without anything after the question mark or the hash, so an email address or a private token in a link never reaches it. The raw event body and the hashed visitor address are left out of the event list. The campaign tags (source, medium, campaign, term, content) and the ad click ids still arrive in their own fields. People signed in to wp-admin and the portal see the full record as before.

### Sources and campaigns for leads added by hand

A lead that never came through a tracked call or form (a LinkedIn conversation, a referral, an event) can be added by hand. The **Manual Leads** card in **Leads → Settings** decides what those leads look like:

- **Manual leads send notices** is off by default, so a lead added by hand is a quiet record: no new-lead email and no automation webhook. Turn it on and such a lead sends both, like a lead from a call or a form.
- **Source List** is where a lead added by hand came from, and **Campaign List** is the outreach it belongs to. Each row has a **label**, which the lead stores and reports group by (lowercase letters, digits, spaces, `_`, `.` or `-`; anything you type is lowercased), and a **display name**, which the form shows. Use **Add a Row** and **Remove** to change a list, or fill in the empty row at the end of each list, then **Save Settings**. An empty row left empty is ignored. A list holds up to 50 rows.
- **None** is always offered as a campaign and is never stored, so the Campaign list can be empty. The Source list cannot: remove every row and the default list comes back, because a lead needs a source.

Renaming or removing a label leaves the leads already filed under it unchanged; the old label is simply no longer offered. If a row is not accepted (a label with other characters, a label used twice, a row with a label but no display name), that list keeps its saved rows, the rest of the form is saved, and a notice names the row to fix in each list, even when another notice shows at the same time.

### Test leads

A lead can be marked as a test so you can try the whole flow without anything reaching a client or another service. Only a signed call from RingTonic that says it is a test, a call from a number on your [test callers](#test-callers) list, a form submitted from a browser that opened a [form test link](#form-test-links), or a connected tool that creates the lead with test turned on, can do this; a visitor on your site never can. A test lead is saved with its activity record and status history, so you can see the flow work, but it opens no callback in your client's list, is not sent to RingTonic, fires no automation or CRM webhook and sends no new-lead email (a [test caller](#test-callers) is the one exception: its email goes to your safe inbox). (The **Send to Webhook** button on the Leads screen still works for a test lead, because that is your own click.)

Test leads are left out of the lead counts, the dashboard figures, the summary emails, the CSV exports and the tracked-link counts. On the Leads screen they are hidden until you press **Show test leads** (mixed in with the others) or **Test leads only** (nothing else, so you can clear them out); they show with a **Test** mark, and deleting one never touches RingTonic. A connected tool can ask for them back when it lists, exports or counts leads.

#### Marking a lead as a test later

You can also mark a lead that is already in Leads as a test, for example one you made while trying the site yourself, and take that mark off again. Only a SyteOps Admin gets these buttons.

- Press **Mark as Test** on the lead's row or on its own page, or tick several rows and press **Mark Selected as Test**. You are asked to confirm, and told what will change.
- Press **Not a Test** to take the mark off. A marked lead is hidden until you press **Show test leads** or **Test leads only**.
- Point at the **Test** mark to see who marked the lead and when.

On the Callbacks card you can mark a whole caller at once: see [Mark a test caller](./callbacks#mark-a-test-caller).

A connected tool can do the same. It must confirm the mark; before it does, it is told what the mark would change for each lead.

- From then on the lead is treated like any test lead: it drops out of the counts, reports, exports and your client's lists, and nothing more is sent for it (no RingTonic update, webhook, CRM push or email that was still waiting).
- Nothing already sent is taken back: a new-lead email, webhook or RingTonic contact that went out while it was real stays. If the lead was marked spam and its call was already marked junk in RingTonic, that stays in RingTonic too.
- Its callback is closed when no real lead is left on it, and opens again when the mark comes off. A real call from the same number later is a new, real lead and opens the callback again.
- Only a lead marked this way can be unmarked. A lead that arrived as a test (from RingTonic, a test caller, or a connected tool) always stays a test.
- Deleting a marked lead leaves its RingTonic contact in RingTonic. To remove it there too, take the test mark off first, then delete the lead.

### Test callers

To try the whole call path from your own phone, add the phone's number under **Leads → Settings → Testing → Test Callers** (shows while the RingTonic integration is on) and pick one person or [shared mailbox](./user-management#shared-mailboxes) as the **safe inbox** (a person's email is the one saved on their user slot in **Users**).

- A call or voicemail from a listed number becomes a [test lead](#test-leads): no real lead, no callback, no AI read, no webhook or CRM push, and reports leave it out.
- Its new-lead email goes only to the safe inbox, with **[TEST]** in the subject. It follows **Email me on each new lead**, is sent on its own even when you use a digest, and is not sent at all while no safe inbox is set. It carries no reply-to address.
- Its [call emails](./callbacks#call-emails) go only to the safe inbox too, whether or not **Email me on each new lead** is on. They also say what a real call would do: **Counts as a Lead**, **Would Go to** and **Phone Line Setting**.
- On a line marked [not a lead or private direct](./callbacks#call-emails), a call from a listed number makes no test lead either, while call emails are in Preview or Live.
- Only an incoming call from exactly that number matches. A number that merely ends in the same digits is a normal lead, and a withheld or short number never matches.
- Do not list your business numbers (tracking numbers, the caller ID number or the call-back number). Calls forwarded through them arrive with that number, so saving refuses them and says how many, and a call from one is always a normal call.
- Enter the whole number. Outside the US and Canada, start with **+** and the country code. After saving, only the last four digits are shown, and the number itself is not kept.
- Importing a settings file from another website never replaces this site's list or safe inbox.
- A connected management tool can add and remove numbers too, after you confirm each change. It is told only how many were added, removed or refused, never a number.
- The list is off until you add a number. Tick a number and save to remove it. Up to 20 numbers can be listed.
- If the site cannot read the list, calls are treated as normal calls, so a real lead is never hidden. A call that already made a real lead stays real, even if you add its number afterward.
- If the site's security keys change, the listed numbers stop matching and calls from them count as real calls. The card marks them, the Leads screens show a warning and the call admin gets one email. Tick the old numbers to remove them, type each number again and save.

The test call still shows on the Leads screen, marked **Test**, and in the dashboard's event count. Email or automations that your own website sends outside SyteOps are not affected.

### Form test links

To try your real Fluent Forms the way a visitor does, without the submission reaching your team or any connected service, use a form test link.

1. Under **Leads → Settings → Testing → Form Test Links**, turn on **Allow form test links** and save. This part shows while Fluent Forms is active. Links also need the **safe inbox** from [Test callers](#test-callers): while it is not set, the card says so and no link can be made.
2. Make a link from a terminal with the plugin's WP-CLI command `leads form-test-link`. A connected management tool can turn the switch on or off but never makes a link. Add `--page=<id>` to land on the page that holds the form, and `--minutes=<5-60>` to choose how long it works (30 minutes unless you say otherwise).
3. Open the link in the browser you will test with, then submit the form as a visitor would.

If a link does not work (expired, cut off or changed while being copied), you get a page that says so. That browser is **not** in test mode, so anything submitted from it is a real lead. Make a new link first.

While the link is valid, every form submission from that browser is a test:

- Its emails go only to the safe inbox, with **[TEST]** in the subject. Nobody else gets them, and no email is sent at all while no safe inbox is set.
- No connected service runs for it (webhooks, CRM, Slack and the like), and the lead is a [test lead](#test-leads).
- The entry stays in Fluent Forms with a note saying it was a test. Do not resend its notifications.

**Testing RingTonic too.** Add `--full` to the command to make a full path link. On top of the above, each submission creates a RingTonic contact whose name starts with your test tag name in brackets (for example **[Test Call]**) and records its `form_submitted` conversion. The test lead stays out of your reports, nobody is alerted, and a second note on the entry says what happened in RingTonic. Use an email and phone no real contact has: if RingTonic answers that a contact already holds them, the test is marked failed and no conversion is sent.

- Use an email and phone number no real contact has. If they belong to a contact without the test mark, nothing more is sent to it.
- With a blank test tag name, or RingTonic contacts not set up for the form, the test lead is made but nothing is sent to RingTonic.
- Automations you set up inside RingTonic also run for the test contact. Delete the test contacts in RingTonic when you are done.

Good to know:

- **Turning the switch off stops new links only.** A link that was already made keeps working until it expires (an hour at most), so a test in progress still goes to the safe inbox.
- To stop every link at once, run the command with `--rotate`. This works even while the switch is off or links cannot be made: the old links stop and no new one is made.
- Anyone who opens a link gets the same test behavior in their browser until it expires, so share it only with the person testing.
- Payment, double opt-in and approval forms are not supported for testing. Code your own website runs outside SyteOps (a CRM push, an analytics tag) must check for a test itself.
- Importing a settings file never changes this switch.

**Send all mail from a test submission to the safe inbox** (off by default, same part of the card) also covers every email sent while a test browser submits a Fluent Forms, Contact Form 7, WPForms or Gravity Forms form, whatever code sends it: they go to the safe inbox only, marked `[TEST]`, and are not sent at all when no safe inbox is set. A custom-built form is **not** covered until your developer marks its submission for SyteOps. Everything else that browser does (checkout, password and account emails, work in the admin screens) is left alone, and emails sent later by a schedule or a queue are not covered. Only the emails change for forms other than Fluent Forms: those still record a real lead.

**Test where leads come from.** Add `--attributed` when you make the link, so the test lead keeps the source, campaign, landing page and referrer of your visit. Visit your site the way you want to test first, then open the link in the same browser and submit. The lead stays hidden from lists, reports and counts; press **Show test leads** to see it.

### Held form entries

Instead of refusing a doubtful form submission, SyteOps can hold it: the submission is kept so you can look at it, but it never reaches your team, your leads or any connected service.

Under **Leads → Settings → Held Form Entries**:

1. Turn on **Hold doubtful submissions**.
2. Choose the **Held entries inbox**, a person or shared mailbox from your Users list. Every email a held submission sends goes there only.
3. Set the **Site-wide bar**, the reCAPTCHA score below which a submission is held: 0 to 1, 0.3 until you change it. A score exactly at the bar is not held.
4. Tick each form to hold. A form follows the site-wide bar unless you give it a **Bar** of its own. A bar of 1.0 holds every submission of that form, which is handy for a short live check.
5. Optionally turn on **Email the call admin when scores cannot be read** and **Email the call admin when holding is off or not working** (both off until you turn them on).

Holding needs Fluent Forms set to Google reCAPTCHA v3, and each ticked form must carry the reCAPTCHA field: a ticked form without one is marked **not held**. If Fluent Forms is set to load hCaptcha or Turnstile on every form, reCAPTCHA never runs and nothing is held. While anything is missing, the card says what.

A submission to a ticked form is held when Google scores it below the form's bar, or when no score can be read at all. A number outside 0 to 1, or with more than two decimals, is refused, never rounded. A submission Google rejects outright is still refused by Fluent Forms, as before. A held submission:

- Sends its emails, the visitor's auto-reply included, only to the held entries inbox, with **[HELD: ...]** in the subject. The original recipients are kept in a header of that email.
- Is not added to Leads, is not pushed to RingTonic by SyteOps, and runs no other connected service (webhooks, CRM, Slack and the like).
- Stays in Fluent Forms with a note saying it was held. Do not resend its notifications: release it instead (below).

Good to know:

- **A held Fluent Forms entry is permanently deleted 30 days after it was held.** Deleting the plugin's Leads data, or uninstalling the plugin, removes SyteOps's hold records but leaves the Fluent Forms entries in place.
- A form that takes payments is never held, and a form test link always wins over a hold.
- The unreadable-scores email goes to the call admin once when the last five scores could not be read, and then at most once a day while it keeps happening. The other email goes once for each problem while forms are ticked, such as holding switched off, no inbox chosen, Fluent Forms not set to reCAPTCHA v3 or or any one ticked form that was deleted, takes payments or lost its reCAPTCHA field (the email says how many forms, not which), and again when a different problem appears. SyteOps checks every ten minutes and whenever you save. Neither holds a name, an address, a phone number or a message, only counts and times. While holding is off the card shows a warning, whether or not the email is ticked.
- The held entries report that connected management tools read shows the bar, the last hold, the holds in the last 24 hours and the times of both emails.
- **The list keeps 500 waiting entries.** When it is full, a doubtful submission is not held: it goes to your team as a normal lead, with a "Not held" note on the Fluent Forms entry and a **Not held** badge on the lead, and the call admin gets one email that the list is full (at most once a day; turn off **Email the call admin when the held entries list is full** to stop it). Releasing or deleting a held entry makes room at once. The 500 counts entries still waiting; released ones do not count. If SyteOps ever cannot save a doubtful submission to the list, it is sent on the same way, marked "Not held", instead of being held where nobody could release it.
- Turn on **Remind the call admin of held entries still waiting** to send the call admin one email when held entries have waited a week, and another 5 days before they are deleted. It holds counts only. Off until you turn it on.
- A form SyteOps does not hold (not ticked, no reCAPTCHA field, takes payments, or holding is off) is left to your website: if your website's own hold has been turned off for forms SyteOps handles, keep it for every other form.
- Keep each bar at 0.3 if your website has its own hold or CRM push that still judges with 0.3; the card warns when a bar differs, because the two could then disagree about which submissions are doubtful.
- Some things are outside the hold: Fluent Forms' **Resend** button on the entry, other plugins that act on every new entry (for example FluentCRM automations), tracking scripts on the page such as a Google Analytics lead event, and RingTonic's own page script.
- The switch, the bar, the forms, the inbox and both emails can also be set from a terminal (`leads setting`) or a connected management tool, which must confirm a change of inbox. Importing a settings file never changes the switch, the bar or the forms.

#### Telling a refused visitor to call

When a ticked form refuses a visitor, you can show your own message with your phone number instead. Under **Messages to the Visitor** on the same card, each choice is off until you turn it on, and works whether or not holding is on:

- **Show my message when reCAPTCHA refuses a submission** replaces the form's "reCaptcha verification failed" text.
- **Show my message when the spam trap refuses a submission** replaces the form's honeypot refusal.
- **Show my message when reCAPTCHA is blocked or does not answer** covers a visitor whose browser or network blocks Google: without it, pressing Submit does nothing. The message appears under the form after the wait you set (8 seconds by default, 3 to 60). Saving a change to it clears your page cache.

Write the **Message** in plain text, up to 200 characters, or leave it blank for "Sorry, we could not send your form. Please call us at \{call_back_number\}." The `{call_back_number}` part is the **Callback number to give** on the RingTonic card of the same screen. Until that number is set, a message that uses it is not shown and the form behaves as before.

These can also be set from a terminal (`leads setting`) or a connected management tool. Importing a settings file never changes them.

#### Releasing or deleting a held entry

The **Held Entries** card on the Leads dashboard lists every held submission: its entry number, form, why it was held, its score and the form's bar, when it was held, when it will be deleted, and what happened to it since. It also counts the submissions held because no score could be read, today and over the last 7 days: many of those usually mean Google stopped answering or the reCAPTCHA keys changed. The card is shown only to SyteOps Admins.

- **Release** sends a held entry on once, as if it had just arrived: your team's emails, the visitor's auto-reply, every connected service, Leads and RingTonic. It runs from WP-Cron within a few minutes, and the card then shows it as released, with its lead. If a release waits more than an hour, the card warns that WP-Cron may not be running on your site. It is refused for an entry that is marked spam, is in the trash, is still waiting for approval or confirmation in Fluent Forms, or is past its 30 days. A released entry can never be sent again. If a release is cut short, the card shows it as interrupted and it is never repeated: check what reached your team before doing anything by hand.
- **Delete** permanently removes the Fluent Forms entry at once. It cannot be brought back.
- Both ask you to confirm first, and only an entry that is still held has the buttons.
- **A held Fluent Forms entry you neither release nor delete is permanently deleted 30 days after it was held.**
- The same list, release and delete are available from a terminal (`leads held`) and to a connected management tool, which must confirm each release and delete.
- Each release, delete, 30-day deletion and not-held submission also leaves a line in a history that stays after the entry leaves the list, so you can still see what happened to it later: entry number, what happened, when and who, never what was typed. Read it from a terminal (`leads held history`) or a connected management tool.

### Call back link in form emails

Your team's email for a Fluent Forms lead can carry a one-tap **Tap to Call Back** button. Each team member gets their own link, so the call back is placed as that person. Tapping the button opens the call page, and the call is placed on its own as soon as the page is on screen, so only tap it when you are ready to call. Opening the same link again within 12 hours shows a **Call Again** button instead of calling a second time.

Under **Leads → Settings → Call Back Link in Form Emails**, choose a mode:

- **Off** (the default): nothing changes. The two tags below show a plain phone link (the link tag) or nothing (the button tag).
- **Preview**: only the call admin's copy gets the link, which is how to test it before your team sees it. The call admin is the person chosen under Call emails.
- **Live**: every copy that goes to one team member who may place calls gets that person's link.

Then put one tag in your form's email template (Fluent Forms lists both in its merge tag picker):

- `{syteops.call_back_button}` draws a finished button.
- `{syteops.call_back_url}` gives just the link, for your own button or text.

Good to know:

- The link appears only in your team's email. In the visitor's confirmation message, a redirect address, a Slack or webhook message and an email subject, the tags show a plain phone link (the link tag) or nothing (the button tag). The button tag is a piece of HTML: in an email set to plain text, use the link tag.
- A link is drawn only when the site can place calls (call back calling set up, contact details stored in full) and the form's phone field is set in its field map under Forms. Otherwise the link tag shows a plain phone link and the button shows nothing.
- The email must go to exactly one address that belongs to a person in Users (their work, alternate or personal address) with calling allowed. The visitor's auto-reply, an outside address, a list of recipients, a copy with a Cc or Bcc, and the copies of held or test submissions get the plain phone link, or no button.
- A link is valid for 16 weeks. Mail-logging plugins on your site store the email body, link included.
- The card warns when Preview names a call admin who has no WordPress account or may not place calls, when calling is not set up, and (in Live) when nobody in Users has a WordPress account, an email address and permission to place calls. While calling is not set up, your emails show the plain phone link and no button, so finish the calling setup or turn the setting off.
- If another plugin or your own code adds a recipient to the email after SyteOps has looked at it, the link is taken back out of that email.
- If the Leads module is turned off, both tags print nothing instead of the tag's raw text. A template that wraps the link tag in its own anchor is left with an empty link, so keep a phone number in the text around it, and remove the tags before deactivating SyteOps, because nothing of ours can run then.
- The mode can also be set from a terminal (`leads setting`) or a connected management tool. Importing a settings file never changes it.

### Website source of calls

If your website shows a phone number as a tap-to-call link, SyteOps can keep one small record each time a visitor taps it, so SyteOps can tell you which marketing a phone call followed. It is off by default.

Under **Leads → Settings → Website Source of Calls**, turn on **Keep taps on these numbers**, then add each number with the phone line its calls arrive on (pick it from the list; a phone line appears after its first call) and how many seconds before a call to look back (30 to 900, 180 if left blank). The setting can also be changed from a terminal (`leads setting`) or a connected management tool.

Good to know:

- A tap is kept only when the visitor has explicitly agreed to analytics through your consent tool (a tool that switches analytics on before the visitor answers, or on its own without a click, does not count; with WP Full Picture the tap is recorded only after the visitor accepts, and a visitor who ignores the banner is not recorded); a site with no consent tool keeps none. Nothing is kept when the browser sends a Global Privacy Control signal, for your own team's visits (see Internal traffic), or for a number that is not on the list.
- A record holds the time, where the visitor came from, the page they were on and the page they first arrived on. It holds no name, phone number, email address, IP address or other identifier, and any long run of digits is replaced by `#`. The page address keeps its path only, never the tags after the question mark.
- At most 20 taps a minute and 500 at once are kept, each for two hours, then removed by an hourly clean-up, so a record is gone within three hours. Switching the setting off stops new records and the remaining ones are removed the same way. A single address is limited to 5 taps a minute on a site with a persistent object cache, so one script cannot use up the limit. Deleting the plugin's data removes them at once. They are never part of a settings export.
- When a call comes in on one of those campaigns, SyteOps takes every unused tap from the minutes before the call began (the look-back you set, plus 15 seconds for clocks that differ) and uses them up, so no tap answers two calls. One source is the answer. Taps from different sources make the answer **Uncertain**, and no tap makes it **No tap recorded**. (That wording cannot tell a visitor who declined tracking from one who never tapped, so it does not say which. Calls from before this change still read Unknown.) The answer is settled once, using the call's own start time, at the first notice of the finished, missed or voicemail call once your site has accepted the call: a call your site turns away, or one the spam block holds back, uses up no visitor's tap. A call waiting on the phone menu's decision is settled when it arrives. Every email about that call shows the same answer. It appears as a **Likely Website Source** line in the call emails and the callback summary email, and on the lead (in the lead's API and export data). Keep the RingTonic integration on: the matching runs on its notices.
- A line with the same name that your site adds to the call email is left out while this setting is on, so a call never shows two different answers. If your site has its own call source code, switch it off when you turn this setting on (it stands down by itself where it checks SyteOps' handshake).
- Known limit: a tap is a hint, not proof. A script on the page can fake a tap, which makes a real call read Uncertain, and a call dialed by hand just after another visitor's tap takes that visitor's tap. Calls are matched when they end: when two calls overlap and the later one ends first, it can take the earlier call's tap too, so it may show the earlier caller's source (or Uncertain) while the earlier call reads No tap recorded. That is why the answer says "Likely". Answers for calls are kept for a week, then removed; the answer on the lead stays with the lead.
- A row needs both a ten-digit number and a phone line: a row with only one, or a number listed twice, is refused with a message, and nothing is saved.

You can add this paragraph to your privacy page:

> When you tap the phone number on our website, and you have agreed to analytics, we keep a small record for up to three hours: the time, where you came from (for example an advertisement, a search engine or a website that linked to us), the page you were on and the page you first arrived on. The record holds no name, phone number, IP address or other identifier. When a call then comes in on that number, we match it to the records made in the minutes before the call, only to tell which of our marketing the call followed. The records used are removed, and the result (a source, or that it is uncertain or unknown) is kept with the call and its record, without anything that identifies you. If your browser sends a Global Privacy Control signal, or you have not agreed to analytics, nothing is kept.

### Spam in your counts and reports

Leads marked as spam (Unqualified with a spam-type reason) are left out of lead counts, lists and reports by default. The periodic summary email shows the clean total and an **Excluded as spam** line. If every lead in a period was spam, the summary still sends, showing **Leads 0** and the **Excluded as spam** line, so you can see the period was not skipped by mistake. Spam leads stay in the CSV export.

### Spam suggestions and bulk cleanup

SyteOps only suggests spam. Nothing is marked, blocked or deleted automatically. Optional rules list likely spam on the **Suggested Spam** view of the Leads screen; you tick leads and press **Apply Selected**, then confirm in a dialog that states how many leads will be marked. The rule for calls that hung up at the phone menu only looks at calls finished after the 1.8.030 update; older calls are not checked again.

Each row shows the lead, the person's name when known, their number, how the lead came in, when it was first seen and the rule. What name and number show follows your contact storage setting.

A SyteOps Admin can also delete old spam in bulk from a card on that view:

- It deletes only leads that are **Unqualified** with a spam-type reason. Qualified and Customer leads, test leads and leads with a deal value or retained profit are never deleted.
- It shows a preview first, then deletes in batches of 25 after you type the confirmation word.
- Before each lead is deleted, one row for it (including its contact details) is written to a CSV ledger. If the ledger cannot be written, the cleanup stops and deletes nothing more.
- The ledger is kept in the private store and a SyteOps Admin downloads it from the card. It is never removed automatically; only the card's **Delete Ledger** button removes it.
- With the Kitchen integration on, a deleted lead's own Kitchen card is removed too, in the background, and the ledger records that card's id and board. See [Kitchen](../integrations/kitchen).
- A deleted spam lead's callback for that caller number is kept, so a number marked Spam stays marked.
- When you choose how SyteOps removes its data on uninstall, the Admin tab shows a notice while a ledger exists. Uninstall removes the ledger with the private store, but it may not be able to remove that store (for example when it cannot confirm the store belongs to this site); in that case the ledger stays. Download and delete it first if you need it gone.

### Catch never-rang calls

Some calls never ring anyone: the caller hangs up at your phone menu. **Catch Never-Rang Calls**, on the Suggested spam settings, can keep those calls out of your lead counts and lead emails until something shows the caller is real. **Nothing is deleted.** The call, its callback and its history stay.

It has three settings:

- **Off** (the default): nothing changes.
- **Shadow**: nothing is held. When the daily call count email is sent, it says how many calls **On** would have caught.
- **On**: the calls are held.

**On** works only while all four are true, and the settings screen shows which ones are: the setting is **On**, call emails are **Live**, the rule for calls that left the menu with no choice is on, and **Who Sees Never-Rang Calls** names at least one person.

What is held: a new call on a **phone menu** line where the caller chose nothing and nobody picked up. Calls on other lines, test calls and calls on a line set to tell nobody are never held.

While a call is held, no lead email, automation, CRM, webhook or RingTonic push goes out for it, no Kitchen card is made, and it is not counted as a lead. It still counts as a missed call, and the lead stats show how many are held as **caught**. The call email for it is not changed by this setting.

A held call becomes a normal lead when something shows it is real: a voicemail with words or a longer one, a later call from the same number that is answered or gets past the menu, a form from the same caller, a deal value, someone moving its status forward (not to Unqualified), or **Not Spam**. It is then counted and its email goes out once, possibly some time after the call. It stays visible only to the **Who Sees Never-Rang Calls** people.

The people on that list see held calls in the **Suggested Spam** view with a **Held** label, and in Callbacks. Pressing **Apply Selected** marks one as spam; it stays held. So does marking it **Not a Lead** or Unqualified: nothing is sent about it unless someone later moves it back to New, Contacted or higher. So a real caller who hangs up without leaving words and never calls back is seen only by those people. When the daily call count email is sent, it says how many are held.

**To turn it off**, choose **Off**. The next background runs release and send the calls still waiting; calls already judged likely spam count again, without an email.

### Label leads: Hot and Warm by rule

Marks a Fluent Forms entry **Hot** or **Warm** without scoring. It is off until you fill it in and turn it on, under **Leads → Settings → Label Leads**.

The **Label Leads** card holds both ways of giving a lead a tier:

- On a site where scoring by points is on, it asks you to choose **Off**, **By points** or **By rule**, and shows that method's fields. Switching never erases the other method's questions, tiers or rule.
- If both were already on, it says **Both, as saved now** and leaves both on until you pick one. Points set the tier then, and the rule only writes its fields and subject tag.
- On a site where scoring is off, the card shows only the rule. Your saved scoring settings are not changed or deleted. If you choose **Off** or **By rule** on a site with scoring on, **By points** is no longer offered on the screen afterwards; it can be turned on again with the management tools or the command line.

**Tell my CRM** sends each labeled lead to the CRM and automation webhooks you set under Notifications & webhooks. By points it is on, as scored leads were always sent. By rule it is off until you turn it on; a lead is then sent with its tier and no score. With it off, that method sends nothing, including later contact edits, status changes and deal values of a lead only it had sent. The new-lead webhook and your emails are separate settings and are not affected. While points scoring is on, the rule's switch has no effect.

You pick rather than type: the form by name, the fields that must be answered from a checklist of that form's fields, the message field from a list, and the emails to tag by their notification names. A saved choice that the form no longer has stays ticked and is marked **not on this form**. Each form can have its own rule, up to 10: open **Add a Rule for Another Form**, and tick **Remove this form's rule when saving** to take one away. A form without a rule is left alone.

An entry is Hot when every field you tick is answered (a blank, or a value you list such as "Not sure yet", is not an answer) **and** one of your patterns matches the free-text field, such as the message. Everything else is Warm. Text longer than the limit you set (2,000 characters by default) is not read.

Patterns are regular expressions, one per line, without slashes around them. They are under **Advanced**, with case, the length limit and the two fields the result can be written into. For example `\bunder contract\b` matches those words, and `\b\d+\s*rooms\b` matches "120 rooms". A pattern that cannot run is refused when you save.

- The result can be written into two of the form's fields that you pick. Whatever a visitor sends in them is replaced.
- The lead shows the Hot or Warm tier. A lead that was Hot stays Hot when it later sends a Warm form, and an entry released from held, approved or confirmed later still gets its tier. A tier you set by hand stays, and while scoring is on, scoring decides the tier.
- No "qualified" webhook is sent unless **Tell my CRM** is on.
- **Add the Hot tag to email subjects** puts the tag after words you choose, such as `New Sample Lead [HOT] — Name`, in the email notifications you tick. Those ticked under **Emails never to tag** are left alone.

After a Fluent Forms update, send one test entry that should be Hot and check the subject.

### Repeat callers

Turn on **Leads → Settings → Repeat Callers** to see who has called before. It is off by default.

- A **Repeat Caller** badge and a call count show on the Leads list, the lead page, the portal (New leads, Callbacks and the lead panel) and the CSV export.
- A **Same Person** panel lists the caller's other leads, matched on the whole phone number, the same RingTonic contact or, with Full contact details, the same email.
- **Link** and **Unlink** correct the list by lead reference.

Nothing is merged, moved, hidden or deleted, and no form submission joins an existing lead. Masked digits alone, your own numbers and email addresses, withheld callers, made-up numbers, placeholder emails and values shared by more than 10 leads never link two leads. Portal people see only leads they already have access to.

### Sent-to line in form emails

Your team's email for a Fluent Forms lead can show who else got it: **This email was sent to: Name (address), Name (address).** The line appears wherever your form's email template carries the merge tag `{syteops.sent_to}` (Fluent Forms lists it in its merge tag picker, under General). It is off by default.

Under **Leads → Settings → Sent-To Line in Form Emails**, turn on **Show who the team email was sent to**. The form needs a team email notification: turned on, with no conditions, and sent to addresses you typed in, each of them a person in Users or a shared mailbox.

Good to know:

- The line names only your team. It is left out of the visitor's own copy (the auto-reply), the confirmation message, and any email that goes to an address that is not a person in Users or a shared mailbox. If one of your team notifications names such an address, the line is left out of every copy, and the tag shows nothing rather than a placeholder.
- It names every address your team notifications for that form send to, so each team member sees the same list.
- A held or test copy names only the inbox it was sent to, never the team.
- If another plugin or your own code changes who the email goes to after SyteOps has looked at it, the line is taken back out of that email.
- With the switch on, the card lists each form whose email uses the tag but draws no line, and why (no team notification, or one sent to an address that is not a person in Users or a shared mailbox). The same note shows when you read the setting from a terminal or a management tool.
- The tag always shows nothing rather than its own name when it cannot draw the line. If you deactivate the plugin, take the tag out of your form's email first.
- The switch can also be set from a terminal (`leads setting`) or a connected management tool. Importing a settings file never changes it.

### Form email extras

Four switches for your Fluent Forms emails, each off until you turn it on:

- **Pictures inside the email:** your logo and other site images show even when the reader blocks remote pictures.
- **Reply button:** team emails get a button that opens a new email to the person who sent the form.
- **Hide empty fields:** blank rows leave the all-fields table, and rows or heading blocks you built yourself, in team emails. A zero is kept.
- **Reply-To the sender:** pressing reply in your mail app answers the person who sent the form.
- **Drop the empty Message box:** when nobody wrote a message, the Message heading and its empty box leave the email, and so does the empty Message line of a reply link. A message with text is never touched. It applies to every notification of a form, and a test submission with the message left blank shows the result.

The last three change team emails only, meaning notifications sent to addresses typed into them, never the visitor's confirmation.
Notifications sent by routing rules or to a form field are left as they are. The Reply button and Reply-To need to know which field is the sender's: use an Email field on the form, or map the email field for that form. Send yourself one test submission after turning one on.

### Phone number format

Shows a 10-digit US phone number as `(555) 123-4567` while the visitor types, so the form entry and its email hold the same text. It is
off by default: turn it on in the Leads settings and list the Fluent form ID and phone field names. Numbers with a `+`, a leading 1, an
extension or more than 10 digits are left as typed. International and masked phone fields are left alone. Other form plugins and
conversational forms are not formatted. A field limited to fewer than 15 characters is left alone. A change requests a page cache
purge; clear any other cache by hand, then send one test submission.

### Per-form rules for Fluent Forms

Six small rules you can set for each Fluent form, each with its own switch and all off by default. They are set with a connected tool or
`wp syteops leads setting set`, not on the settings screen.

- **Allowed values**: a hidden or choice field can take only the values you list (or its own options). Anything else is saved empty. The
  entry itself is always kept. Turning it on asks you to confirm.
- **reCAPTCHA pass mark**: lowers the score a visitor needs on that form (never above Fluent's own 0.5). While the held entries feature
  judges the form, its own bar decides instead.
- **Autocomplete**: tells browsers what each field is, so they can fill it. A value set in the form editor wins.
- **Checks**: a US phone number must have 10 digits, and a text box can be limited in length. These refuse a submission, so turning them on
  asks you to confirm; the messages are plain.
- **Privacy line** and **call button**: a short line with a link above the submit button, and a phone link under the form. Neither is drawn if
  the form already shows the same link. Your theme styles them, unless you turn on the call button's default style.
- **Call button: use the published phone number**: a call button row that has no number of its own shows and dials your published phone number.
  A row with its own number keeps it, and with no published number set the row draws nothing.
- **Privacy line inside the disclaimer, and a phone icon**: moves the privacy line into the form's own disclaimer text, in front of the
  reCAPTCHA notice, with a full stop after the link, and adds a phone icon to the call button. A form with no disclaimer keeps the line above
  the button.
- **Call button: default style**: a centered outline button in your two brand colors (Site → Branding) that fills on hover, shows a ring
  when reached by keyboard, has no underline and keeps the number on one line. To change it, your theme sets the
  `--syteops-form-call-color`, `--syteops-form-call-ink` or `--syteops-form-call-ring` variables, or uses a two-class rule. A connected tool
  can also switch it (`form_call_button_style`).

The last three switches are also on the settings screen, in the card **Form Call Button and Privacy Line**.

A page cache purge is requested when a change alters what the form prints.

### GA4 events

Sends a form start, a sent form and a phone tap to your site's Google tag under the event names you choose, so GA4 key events keep their
history when you move from your own tracking code. It is off by default and every name is blank (a blank name sends nothing): turn it on in
the Leads settings and type the exact names GA4 already counts. No form entries are sent (a phone tap sends the tapped link's number and words), and nothing is sent for visitors who have not
given analytics consent under your consent setting, for your own team or for form tests. If another script still sends the same events,
list its element ID so nothing is counted twice. While events are on and that list is not empty, the settings say so, so an ID left behind from a script you removed cannot silence the events unseen. It works with the Google tag (gtag) or a Tag Manager data layer, and never adds a tag.

### Spam-wave refusal

When a wave of junk hits a Fluent form, write a rule that describes it and matching submissions are refused before anything is saved:
no entry, no email, no lead. The visitor sees one short message you can change. **A refused submission cannot be recovered**, so run
**Preview** first: it blocks nothing and counts what would have been refused. The card counts each rule on its own too, so you can
see which rule is catching submissions; a rule you change starts a new count. Only numbers and times are kept, never what was typed.

A rule names a form ID and up to five conditions, and all of them must match. Patterns match the whole value and ignore case: `*` is
any text, `?` one letter or digit, `#` one or more digits. For example, email domain `avtovoz-av#.ru`, or a location of `Russia` with
a name of `*_????`. A rule that could match nearly anything is not saved. A form test link is never refused, unless it was made
to try the refusal (the `--refusal` option of the `leads form-test-link` command); the outcome is recorded without any submitted value.

## Fill form fields from first touch

Some forms carry **hidden fields** for campaign details (for example `utm_source`, `utm_campaign`, `gclid`, a landing page or a referrer) so that the form's notification emails and webhooks can print them. Lead Attribution can fill those hidden fields for you when the visitor submits, from the same first-touch details it records on the lead. The stored entry, the entry screen, the emails and the webhooks then all show the visitor's first campaign, with no extra script on your pages.

This works with **Fluent Forms** today. On **Leads → Settings**, open the **Fill Form Fields from First Touch** card. Every form is listed by title and ID. For each one, choose:

- **Off** (the default): the form is left exactly as it is.
- **Match by field name**: a hidden field whose name is a first-touch value gets that value: `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`, `landing`, `referrer`, the click ids (`gclid`, `fbclid`, `msclkid`, `gbraid`, `wbraid`, `ttclid`, `li_fat_id`), `first_landing` (the first page the visitor landed on) and `originating_post` (the post that sent them to the form). A few common names are understood too: `landing_page`, `landing_page_url` and `landing_url` get the landing page, `referer` and `referrer_url` get the referrer, `first_landing_page` and `first_landing_url` get the first landing page, and `originating_url` gets the originating post. The card lists the fields that will be filled.
- **Custom**: pick, for each of the form's hidden fields, which first-touch value it gets, or leave it on "Not filled".

**When a field already has a value** decides what happens when a hidden field already has a value, such as a fixed default you typed into the field. Each form has its own choice:

- **Fill empty fields only** (the default): only empty fields are filled, so a field's own default is kept.
- **Replace when first touch has a value**: a chosen field takes the first-touch value whenever there is one. When the first touch has nothing for it, the field keeps what it has. A visitor without a first-touch cookie has no first landing page or referrer, so those fields stay as the form had them.
- **Replace all, blanks included**: every chosen field takes the first-touch value, even a blank one, so the entry carries one complete first-touch set and never a mix of the form page's tags and the first visit's. A field the first touch has blank is emptied.

### Clear `{get.*}` campaign defaults

A hidden field default such as `{get.utm_source}` is read while the page is built, and page caches usually keep one copy of a page whatever its campaign tags are (LiteSpeed Cache ignores `utm*`, `gclid`, `fbclid` and `_ga` by default). The cached form can then send an empty value, or the tags of whoever was visiting when the page was cached. The card warns on each form that still has such a default, with filling on or off. First turn filling on for those fields (**Match by field name**, or **Custom** with each one picked), then clear their defaults in the form builder. A cleared field that is not filled stays empty, so the warning lists the ones not filled yet.

A field then holds the first visit's campaign, not the tags of the page the form is on. A visitor without the first-touch cookie gets the form page's tags only when [the no-cookie setting](#when-a-visitor-has-no-first-touch-cookie) allows it.

A site that had **Replace values already present** switched on before this choice existed now shows **Replace all, blanks included**, and one that had it off shows **Fill empty fields only**. Nothing changes for a form until you pick a different choice.

Good to know:

- Only **hidden** fields are filled. A field the visitor can see and type into is never changed.
- Nothing is filled when the visitor sends Global Privacy Control, when the visit is [internal traffic](#internal-traffic-your-own-team-and-tools), or when the visitor has no first-touch cookie and neither a site integration nor the [no-cookie setting](#when-a-visitor-has-no-first-touch-cookie) supplies details. The submission then goes through exactly as it would without this setting.
- With the no-cookie setting on **Use the form page's own tags**, a visitor without the cookie gets the campaign tags of the page the form was sent from, in the fields and on the lead alike.
- The values are the same first-touch details the lead capture reads for that submission: plain text, with web addresses kept exactly as recorded. A visitor who already has a lead keeps that lead's earlier first touch, so the two can differ then.
- A hidden field the form left out of the submission (for example because its conditional logic hid it) stays out.
- If Fluent Forms is not active, or its forms cannot be read, the card says so and keeps your saved choices.

## Send leads to your tools (webhooks)

Lead Attribution can fire webhooks to any tool that accepts an incoming HTTP POST — an **automation webhook** (FlowMattic, Make, Zapier, n8n, or any other platform), a CRM, a custom endpoint, or a combination.

There are two distinct webhooks:

### Automation webhook (every new lead)

This fires the moment a new lead is captured, before qualification. Use it for **speed-to-lead** flows — text or email your team while the visitor is still warm.

Paste any URL into the **Automation webhook URL** field to activate it. The switch can only be on while a URL is set: a switch you never saved reads on only when a URL is stored, a save with no URL leaves it off, and turning it on with no usable URL is refused with a notice (the rest of the form is still saved). If it was already on with no URL, a save simply turns it off without a notice. Use the **Which conversions to send** switches to choose which first actions trigger it (phone clicks, reveal clicks, form submissions) — based on the lead's *first* action. The payload sent to your tool looks like this:

| Field | Meaning |
|-------|---------|
| `event` | `new_lead` (or `contact_updated` after a contact edit; see [When a contact is edited](#when-a-contact-is-edited-contact_updated); `qualified` when answers are scored, and `status_changed` / `spam_changed` / `deal_value_changed`, see [Status and deal value changes](#status-and-deal-value-changes)) |
| `ref` | Short reference code, e.g. `WEB-7K2QF` |
| `lead_id` | Internal lead ID |
| `test` | `true` on a [test lead](#test-leads), `false` on every other lead. The new-lead webhook never fires for a test lead, so you only see `true` when you use **Send to Webhook** on one. |
| `source` | Attributed source |
| `campaign` | Campaign / UTM campaign |
| `status` | Lead status |
| `deal_value_cents` | Deal value, in whole cents (e.g. `123456` for $1,234.56) — `null` when no value is set. Not gated by your privacy setting; money isn't personal contact data. Set from the Leads list, sent to and received from RingTonic — see [RingTonic integration → Deal Value](../integrations/ringtonic#deal-value). |
| `deal_currency` | Three-letter ISO currency code for the value above (e.g. `USD`) — `""` when no value is set. |
| `first_seen` | First-touch timestamp |
| `name` | Contact name, if captured (stored per your privacy setting) |
| `email` | Contact email, if captured (stored per your privacy setting) |
| `phone` | Contact phone, if captured (stored per your privacy setting) |
| `office_phone` | Mapped office phone, if any (stored per your privacy setting) |
| `landing` | Landing page URL |
| `referrer` | Referring URL |
| `utm_source` | UTM source tag |
| `utm_medium` | UTM medium tag |
| `utm_campaign` | UTM campaign tag |
| `gclid` | Google Ads click ID |
| `fbclid` | Facebook Ads click ID |
| `msclkid` | Microsoft Ads click ID |
| `gbraid` | Google consent-mode click ID (app-to-web) |
| `wbraid` | Google consent-mode click ID (web-to-app) |
| `ttclid` | TikTok click ID |
| `li_fat_id` | LinkedIn click ID |
| `first_landing` | The first page the visitor landed on (full address, campaign and click-id parameters only), or `""` |
| `originating_post` | The last post the visitor read before the conversion (see [Originating post types](#first-landing-page-and-originating-post)), or `""` |
| `link_owner` | The person whose [tracked link](#tracked-links) brought the visitor (their link name, such as `chet-bohley`), or `""` |
| `link_owner_slot` | That person's team slot when the link was made (for example `001`), or `""` |
| `link_kind` | Which of their links it was (`featured`, `my-work`, `contact`, `post` or `msg`; links not yet moved to the current shape may still say `deals`), or `""` |
| `link_id` | The tracked link's internal id, or `""` |
| `custom` | Object of your mapped custom fields, if any (`{ key: value }`) |
| `ringtonic` | Object of RingTonic overlay data, if any (extra/differing CRM fields) |
| `admin_url` | Deep link to the lead in WP admin |
| `proof_url` | Shareable read-only proof link |

The contact fields (`name`, `email`, `phone`, `office_phone`) are sent exactly as they're stored on the lead, so they follow your **How to store contact details** setting — masked values under Masked, exact values under Full, and empty under Off. They're populated by [form field mapping](#save-contact-details-on-the-lead-form-field-mapping); without a mapping they're blank.

#### Status and deal value changes

The automation webhook can also be told when a lead's pipeline status or deal value changes, so a workflow can keep a sheet or CRM in step without polling. **These messages are off until you turn them on**: switch on **Also send status and deal value changes**, under the automation webhook URL in the Leads settings. A site that already sends new leads to a webhook gets none of them until someone turns this on, and turning it on sends only changes made from then on. The same switch also sends the spam message below. These messages carry no contact details: only the lead's reference, its tier and score, and what changed.

- `status_changed`: `from` and `to` (status names such as `contacted` or `qualified`), `by` (who changed it: a user number such as `user:12`, `manage:key` for a connected tool, `callbacks:user:4` for someone in the Callbacks portal, `portal:user:12` for someone in the New Leads section of their private page, `ringtonic`, or `system`), `via` (which screen or path), `changed_at`, and `reason` (`spam` when the lead is now marked spam, otherwise empty).
- `spam_changed`: sent when a lead is marked spam or the mark is taken off, even when its status did not change (a lead that was already Unqualified). It carries `spam` (`true` or `false`), `from` and `to`, `reason`, `by`, `via` and `changed_at`. A lead that moves to Unqualified as it is marked spam sends both `status_changed` and `spam_changed`.
- `deal_value_changed`: `from_cents` and `to_cents` (`null` when there was or is no value, so clearing a value sends `to_cents: null`), `from_currency` and `currency`, `by`, `source` and `changed_at`.

Every one of them also carries `event_id`, `ref`, `lead_id`, `tier` and `score`. They follow the same switch, URL and **Which conversions to send** choices as the new-lead message, are never sent for a test lead or a held lead, and are sent only when something actually changed (saving the same status or value again sends nothing).

#### Signed deliveries

Every message to the automation webhook is signed, so your receiver can check it really came from your site and was not changed on the way. Three headers are added (the body itself is unchanged, so a workflow that ignores them keeps working):

| Header | Meaning |
|--------|---------|
| `X-SyteOps-Signature` | `t=<time>,v1=<signature>`: an HMAC-SHA256, in hex, of the time, a period, and the exact body |
| `X-SyteOps-Event` | The message's `event` |
| `X-SyteOps-Event-Id` | A stable id: the same message sent again (for example with **Send to Webhook**) has the same id, so a receiver can ignore a copy |

To check a message, compute `HMAC-SHA256(secret, time + "." + raw body)` and compare it with the `v1` value, and reject a time more than five minutes old. The signing secret is made for your site the first time a message is sent. To see it, press **New Webhook Signing Secret** under **Keys and Tokens** in the Leads settings: the new secret is shown once, to you, and the old one stops working at once, so update your receiver straight away. The settings screen shows only a short fingerprint of the secret after that. A new secret made through a connected tool (the Manage API) is never shown anywhere, so every receiver that checks signatures rejects messages until you make a new one on the settings screen: a quick way to stop a checking receiver from acting on messages without changing the webhook URL. The CRM webhook below is not signed with this secret.

If the signing secret can no longer be read (the site's security keys may have changed), or a first secret could not be created and stored (the site could not encrypt it, or the database did not save it), nothing is sent from that moment and a notice on the Leads screens says since when. Leads that arrive in the meantime are not sent again afterwards. Make a new signing secret under **Maintenance** and give it to your automation; if creating one fails too, the site cannot encrypt secrets: check the PHP sodium or OpenSSL extension and that the site can write to its database.


### CRM webhook (qualified leads only)

This fires only after a lead has been scored, or labeled by the Hot and Warm rule, with **Tell my CRM** on for that method (see [Label leads](#label-leads-hot-and-warm-by-rule); the automation webhook receives the same message, signed). A lead labeled by the rule has `score` set to `null` and no answers. Use it to push enriched lead data — including the score, tier, and individual answers — directly into your CRM or a workflow that routes hot leads to a rep.

Paste any URL into the **CRM webhook URL** field to activate it. The payload includes all of the fields listed above **except `proof_url`**, plus:

| Field | Meaning |
|-------|---------|
| `event` | `qualified` (or `contact_updated` after a contact edit; see below). **`qualified` means the answers were scored**: it is sent for every scored submission, whatever the score or tier, and it is not the **Qualified** status. The same message also carries `event_alias` set to `scored`, its clearer name; the `qualified` name is kept so existing workflows keep working. To act when a lead's status becomes Qualified, use `status_changed` with `to` set to `qualified`. |
| `score` | Total points, or `null` for a lead labeled by the Hot and Warm rule |
| `tier` | Tier id (e.g. `hot`) |
| `tier_label` | Tier display label (e.g. `Hot`) |
| `answers` | Array of `{ id, label, value, points }` for each answered question |
| `fields` | Object mapping each question's `crm_field` key → the answer value |

The `fields` object is what most CRMs consume directly — for example, `{ "budget": "over_5k", "timeline": "asap" }` — so you can map the values straight to CRM contact properties without extra transformation in your automation.

### When a contact is edited (`contact_updated`)

When someone edits a lead's contact in the [Callbacks](callbacks#edit-a-contact) panel, the lead is sent again, with `event` set to `contact_updated`, to each webhook that **already received it**: the automation webhook when the lead was sent there and its goal still sends to automation, and the CRM webhook when the lead was qualified and sent there. A webhook that is off, has no URL, or never received this lead gets nothing. Match it to the lead you already have by `ref` or `lead_id` and update that record.

Each webhook gets the lead in the shape it already knows, **without `proof_url`**: the automation webhook the lead payload above, the CRM webhook the qualified payload (with `score`, `tier`, `answers` and `fields`). Both carry the edited values in `name`, `email` and `office_phone`, plus:

| Field | Meaning |
|-------|---------|
| `first_name` | First name |
| `last_name` | Last name |
| `company` | Company |
| `note` | The note saved with the contact |
| `changed_fields` | The fields that changed, by name (for example `["company", "email"]`) |
| `changed_by` | Who made the change: `human` for a person in the portal |
| `updated_at` | When, as an ISO 8601 time |

A contact can be edited only while contact details are stored in **Full**, so these values are exact.

## CSS selector cookbook

A CSS selector tells Lead Attribution exactly which element on the page to watch. The table below covers the most common goals:

| Goal | Selector | Notes |
|------|----------|-------|
| All phone links | `a[href^="tel:"]` | Default; covers tap-to-call on all `tel:` links |
| A specific "call" button | `.btn-call` | Use your button's class |
| Reveal-number button | `.reveal-phone` | Whatever class your theme uses |
| A specific form (Gravity Forms) | `#gform_1` | Replace `1` with your form's ID |
| A specific form (Contact Form 7) | `.wpcf7-form` | Targets any CF7 form on the page |
| A specific form (Fluent Forms) | `.fluentform` | Targets any Fluent Forms form |
| Elementor button | `.elementor-button` | Narrow with a section ID if needed |

**Finding a selector:** right-click the element on your page, choose **Inspect** (or "Inspect Element"), and look for a class name or `id` attribute in the highlighted HTML. Classes start with `.` and IDs start with `#`.

## Shortcode & block reference

The native qualification form can be placed anywhere on your site:

- **Shortcode:** `[syteops_lead_form]` — paste into any post, page, or widget area.
- **Block:** search for **Lead Form** in the Gutenberg block inserter and drop it where you want the form to appear. The block shows a live preview and a settings panel (Title, Button label) right in the editor.
- **Pop-up:** configure the pop-up options in the qualification settings — choose a trigger (time delay, scroll percentage, or exit intent) and optionally set a title for the pop-up overlay. The pop-up appears automatically without any shortcode or block.

## The dashboard

**Leads → Dashboard** shows your totals (all-time, last 7 and 30 days) and your most recent leads. Each row shows the lead's **name**, **how it was received** (form, phone tap, reveal-number click, or call), **email**, **phone**, and **office phone**, plus a **status** you can set right from the list. While **How to store contact details** is **Full**, a full phone number or email address is a link: click it to call or write. Under **Masked** the row shows masked values and under **Off** none, even for a lead saved under **Full**, and nothing is a link.

**Lead Status** is a simple pipeline: **New → Contacted → Qualified → Unqualified → Customer**. Pick a status from the drop-down on any row and it saves instantly. The drop-down also has **Spam**, listed right after Unqualified: a spam lead is Unqualified with the reason Spam (the row shows **Unqualified · Spam**), so it is counted as Unqualified wherever statuses are counted. Pick a different status to take the mark off; picking plain **Unqualified** on a spam lead removes the mark and keeps it Unqualified. A filter above the list shows all leads, one status, or only spam. A test lead cannot be marked spam. Marking a call lead as spam also closes that caller's open callback and marks their other open leads, except a Qualified or Customer lead. (This is separate from the optional *scoring tiers* — Hot/Warm/Cold — which come from your qualification questions.)

**Deal Value** — a closed deal's value — is right next to it. Type a value (in ordinary currency units, e.g. `1234.56`) into the **Deal Value** column on any row and it saves instantly, the same way status does. If you use the [RingTonic integration](../integrations/ringtonic#deal-value), this value is sent there automatically, and a value closed in RingTonic can fill this field in too when it's empty.

**Retained profit** is a second, private figure beside it: what the business kept on the job after costs. It can be negative (a loss), is stored in the lead's one currency, appears in the CSV export, and is never sent to RingTonic, your webhooks or any portal page. If you enter a deal value or retained profit in a different currency than the lead already holds, it is refused and a notice tells you so; change the currency on both figures together or use the lead's existing one.

### Search your leads

The search box on **Recent Leads** looks through **all** your leads, not only the 50 newest. Type part of a reference code (with or without `WEB-`), name, email, phone or office phone, company, source, campaign, or how the lead was received (such as Call, Form or Phone tap). Capitals do not matter, and a phone number matches however you type it.

- The newest 50 matches are listed; if there are more, you are told how many.
- The status filter and the test lead links still apply, and the row controls work as usual. **Clear** returns to the recent list.
- What you type is sent privately, not in the page address, and is not saved.
- With [contact details](#how-contact-details-are-stored-privacy) **Masked**, newer leads can only be found by initials, part of the email and the last 4 phone digits. With **Off**, they have no name, email or phone to find.

### See only your test leads

Press **Test leads only** above the list to see every test lead and no real one, so you can delete them one by one. Up to 200 show at a time, with the total; delete some to see older ones. **Back to Leads** returns to the normal list.

### The Dashboard list

One line above the list shows how many leads arrived in the last 30 days and how many are waiting at **New**. The list shows the newest leads first, with the date each was first seen beside the name, in your site's time zone. Status and deal value save as soon as you change them: the row then says **Saved.**, and names the webhook or RingTonic when the change is also being sent there. If a change is refused, the reason shows in the row and the old value comes back.

### Row actions

Each row has one **Actions** menu.

- **Send to Webhook** — push that single lead to your automation webhook on demand (in addition to the automatic send for new leads). Shown only when a webhook URL is set; it asks first, because the lead's contact details are sent.
- **Delete** — move the lead to the **Deleted** list. Nothing else changes: the lead's RingTonic contact is not touched. To remove a lead for good, use **Delete Permanently** from the **Deleted** list (see below).

### Add a lead by hand

Some leads never come through a tracked call or form: a LinkedIn conversation, a referral, someone you met at an event. Administrators (users who can manage the site's options) and SyteOps admins can record one with the **Add Lead** card on **Leads → Dashboard** (below the list; press its heading to open it):

1. Choose **Where the lead came from** (the Source list), and optionally a **Campaign** (the Campaign list, or **None**) and a **Starting status** (New, Contacted or Unqualified).
2. Fill in at least one of **Name**, **Phone** or **Email**. The name is optional, but it is what the lead is listed under. The phone formats itself as you type, as (555) 010-0100; a number from another country starts with + and its country code. If you paste a number with an extension, such as x12, the card keeps the number and asks you to put the extension in the note.
3. Optionally pick the **Tracked-link person** who brought the lead in and add a **Note** (up to 1,000 characters).
4. Press **Preview Lead**. Nothing is saved yet: the card shows what will be saved and checks the phone and email against the leads you already have. A lead that matches is named, with its reference, and you can still add yours as a second, separate lead.
5. Press **Add This Lead**. The card shows the new lead's reference. If a matching lead was added in the meantime, the card names it instead; press **Add This Lead** again to add yours anyway.

A lead added by hand shows **By hand** in the channel column, joins **New Leads** and the lead pipeline, and is recorded as added by you. It sends no new-lead email and no automation webhook unless the **Manual leads send notices** setting is on. When the [contact details setting](#how-contact-details-are-stored-privacy) is **Masked** or **Off**, the card says so: the details you type are reduced or dropped when the lead is saved, and duplicates cannot be checked.

### Work through your New leads

**Leads → New Leads** shows every lead still at **New** on one screen, newest first (up to 200; if there are more, it says how many older ones are waiting). The number on the tab is how many leads are at New. Test leads are not listed.

Each lead is a card: how it came in (**Call**, **Form**, **Phone tap**, **By hand**, **API** and so on, or **Lead** when nothing says), who it is (name, phone and email, as your contact-details setting allows now), where it came from (source, campaign, landing page), when it arrived, and for a call the caller's last call (when and how long) and the call summary if one was saved. As on the dashboard, a full phone number or email address is a link in **Full** only.

On each card, pick a new status (or leave it as is) and, if you like, type a deal amount. A bar at the bottom of the screen counts the leads you changed. If an amount cannot be read, its box turns red, a message right under it says how to type it, and **Review** waits until it is fixed. Press **Review** to see only those leads, and for each one exactly what the change will set off on this site:

- a line in the lead's status history, with your name;
- a message to your automation webhook, but only when **Also send status and deal value changes** is on and the lead is one the webhook receives;
- an update to the contact in RingTonic, sent within about a minute, when RingTonic is connected (it takes the amount only in your site's deal currency);
- no email.

If the caller has a waiting callback, the same switch as on the portal applies here: with **New leads closes the callback when the caller's last New lead is set** turned on (Leads, Settings, the RingTonic: Callbacks card, under **Not a Lead**; off by default), setting a lead to Qualified or Customer closes that caller's callback as Done when it was their last New lead, and setting it to Contacted does the same only when a call has been recorded on that callback since it was last opened (otherwise: "Callback left open: no call recorded."). The review step lists, for each lead, what Apply will do to the callback (for example "This will also close the callback for" the lead's reference, or why it stays open), and the result line under the lead says what happened, or why the callback was left open, for example "Callback left open: 2 more New leads from this caller." A callback that was already closed is named as such. It needs your own place in the people list with Callbacks access; without it the lead moves and the callback stays open. See [Callbacks](callbacks#new-leads-and-callbacks).

Press **Apply** to save. The changes are saved in order, and **saving stops at the first lead that does not go through**: for example a lead someone else changed after you opened the screen. Nothing is overwritten. The results table then says, for each lead, whether it was saved, already had that status, was changed by someone else meanwhile, was busy, or was not reached. Leads that were saved leave the list; your picks on the others stay on the screen so you can review them again. If the table says a change **may not have landed**, open that lead and check its status before trying again.

### Deleted leads and Delete permanently

Once a lead has been deleted from the dashboard, a **Deleted** tab appears next to **Tracked Links**, with the number of deleted leads. It lists them, each with a **Restore** button and a **Delete Permanently** button. Use **Restore** to put a lead back on the dashboard exactly as it was; it does not change anything in RingTonic. Use **Delete Permanently** for test data, or when a person asks you to erase what you hold about them.

**Leads in Deleted are removed for good after 30 days, or sooner when you delete them.** (WordPress sets the 30 days; your site administrator can change it.) That automatic removal takes the same data as **Delete Permanently**, but it does not ask about RingTonic: the contact there is left as it is. It adds an entry to the activity history, so you can see that it happened. A lead restored from WordPress's own trash screen also returns to the dashboard as it was.

If you have more than 100 deleted leads, the list shows the newest 100 and says so; restore or delete some to see the rest. A very long name is shortened in the list; hover over it to read more.

**Delete Permanently** opens a window that checks the lead first and shows, in plain numbers, what would be removed: recorded events, phone calls, call transcripts and summaries, messages the person left, callback requests, attachments, scheduled items and emails or updates still waiting to be sent. It never shows the person's name, email address or phone number. Then:

- If the lead is in the middle of something (a call, a callback held for review, a send that is running), the window says so and offers no delete button. Try again in a few minutes.
- If some scheduled sends or syncs for the lead have not run yet, the window says so. If one runs before you press **Delete Permanently**, the delete is refused and nothing is removed. Many run within minutes, but some are set later; wait, then open the window again.
- If the lead has a [RingTonic](../integrations/ringtonic) contact, you must choose what happens to it, and neither choice is selected for you: **Also delete the contact in RingTonic (RingTonic keeps a copy it can restore)**, or **Leave the RingTonic contact**. **Delete Permanently** stays grayed out until you choose.
- **Delete Permanently** removes the lead and everything listed. This cannot be undone. The window then tells you what happened, including anything that only partly worked, and an entry is added to the activity history.

The window's check is good for 10 minutes. If anything about the lead changes while it is open (often a scheduled send or sync running), the delete is refused and nothing is removed; close the window and open it again.

### Export your leads to CSV

The **Export CSV** menu on **Recent Leads** has two buttons that download all your leads (test leads left out; the search and filters do not narrow the file):

- **Export CSV (With Personal Details)** includes name, how received, email, phone, office phone, status, deal value (as `deal_value_cents` + `deal_currency`) and the attribution columns. `status_reason` holds `spam` for a lead marked spam. The last column, `messages`, holds what the person said (see [Messages kept on the lead](#messages-kept-on-the-lead)).
- **Export CSV (No Personal Details)** has only: reference code, how received, status and reason, deal value and currency, tier, source, campaign, first seen, last event, event count, and the UTM source, medium and campaign. No names, emails, phones, companies, custom fields, page addresses or click ids.

Source, campaign and UTM values come from link addresses, so they can hold any text. In the file with no personal details, a value containing an email address, or seven or more digits that could be a phone number, is replaced with `(removed)`. That also removes an ad platform's numeric campaign id and a label holding a full date; the file with personal details keeps them. A status, currency, date or number that does not look like one is left empty. A person's name typed into a link cannot be detected, so check those columns before you share the file.

Click a lead's name to open its page: who it is and how to reach them (as your contact-details setting allows now: **Masked** shows initials and masked values without the company, **Off** shows none, even for a lead saved under **Full**), the status and deal value (saved as you change them), the stored details, and a folded **Proof** section with the integrity line, the event timeline and the shareable proof link. **Regenerate** asks first, because the old link stops working at once.

### Blank the words of old calls (optional, off by default)

Under **Leads → Settings → Consent & Privacy → Old Call Words**, a site can have SyteOps remove the **words** of old calls: call transcripts, voicemail words (those in a lead's [messages](#messages-kept-on-the-lead) too; form messages stay), the AI's reasons and quotes, and the AI call summaries (the caller's summary and the call summary on a lead). **Staff notes are kept** exactly as written. Turn on **Blank the words of old calls** and enter **Days to keep call words**. It does nothing until both are set: the switch is off and the number is empty on every site, and the switch with no number does nothing. The smallest number is 30 (a smaller one is raised to 30). The screen suggests 180 days; that is only a suggestion and is never saved for you.

- **Only those words go.** Notes your team wrote stay. The lead, the call record, phone numbers, durations, statuses and deal values stay. A call that is still in progress, waiting on an email or on its AI read is skipped until it finishes.
- **It cannot be undone.** Blanked words are gone for good. A saved quote that can no longer be checked against its call means an AI answer can only suggest a change, never close a callback by itself. A caller's AI summary shows as empty until a new call or a Refresh builds one from what remains. A call summary is counted from the day this site stored it; one that RingTonic sends again is removed after the same number of days.
- It runs once a day in small batches and picks up where it left off. Importing a settings file never changes either field.
- A connected tool can read and set both fields. Turning it on, or lowering the number while it is on, needs an explicit confirmation and leaves an audit line with counts only. A tool can also ask for a count of what a number would blank before you save it (`leads.retention_preview`), and `wp syteops leads retention blank-words` prints the same counts from a terminal (`--apply --yes` is the only way it blanks anything by hand).

Leads themselves are never deleted by age by this setting.

### Erase or export one person's data (WordPress privacy tools)

Leads takes part in WordPress's own **Tools > Export Personal Data** and **Tools > Erase Personal Data**. Start a request for the person's email address there, and **Leads** is one of the lists WordPress works through. There is nothing to turn on, and it cannot be turned off: a site must always be able to answer an erasure request. Nothing is removed unless an administrator starts a request in WordPress's tool; an administrator can also force-erase a pending request, and a third-party privacy (GDPR) plugin may run the erase on its own once the person confirms.

- **Export** lists each lead that holds that email address, or a message sent through a form with it: the contact details, every [message kept on the lead](#messages-kept-on-the-lead), the attribution, and the call transcripts and summaries held only for that person. Call records shared with another lead are counted, not listed, because they hold other people's words. Staff notes are counted and the file says they exist; ask your site administrator for them.
- **A shared device:** when the address was only typed on a form that landed on another person's lead, the export lists, and the erase removes, just the messages typed with that address. That lead is kept, and the result says so.
- **Erase** permanently removes each of those leads and the call and form records held only with them, the same removal as **Delete Permanently**. A lead that is in the middle of something (a call, a held callback, a send that is running) is **kept**, and the result says which and why; run the erase again when that is over. Each erased lead is added to the activity history, with counts only.
- **What it does not reach.** WordPress asks for an email address only, so a lead that holds only a phone number is not found; the result counts other leads that share a phone number with the erased ones and points you to the Delete permanently check. It does not delete the person's contact in RingTonic: it lists each contact so you can delete it there yourself. It also leaves the form plugin's own entries (use that plugin's own privacy tool), the blocked addresses (the form details kept with them are removed), the person's profile, and a call record that another lead also holds.
- When RingTonic contacts or shared call records remain, the result lists them and WordPress reports that some data was kept, so a finished erase is never shown as complete while something is left.
- When the [contact details setting](#how-contact-details-are-stored-privacy) is **Masked** or **Off**, or some leads hold masked or empty details, those leads cannot be matched to an email address, and the result says so. A result of nothing found then does not prove nothing is held.

## Proof packets and shareable links

Each lead's proof packet shows its full story: the source, campaign, landing page, first landing page, originating post, and a timeline of every event in your site's time zone — with an **integrity check** that confirms the record hasn't been altered since it was captured. A lead with no recorded events says **No events recorded** and is not marked verified, since there is nothing to check. For a form submission, the timeline shows the page the form was on, with only its campaign tags and click IDs kept; the referrer on the lead is where the visitor first came from, and stays empty when no tracking was allowed. Events recorded before this was added are left as they were.

A lead with a phone call has a **Call Details** card, also shown on your private page: the caller's number, caller ID name, city and state, likely website source, campaign and line, whether it was a first-time caller, and for each call (newest first) the time, length, whether it was answered, the menu choice, call ID and call SID. Anything unknown is left out, and a referrer is shown without its query. With contact details **Masked** only the last four digits show and no name; with them off, neither. A lead with no typed name or phone is listed by the caller's, under the same rule. Calls recorded before this was added show less. The card is not part of the shareable proof link.

The proof packet also has a **Status History** card: each time the lead's status changed, newest first, with when it happened, the change (for example **New → Contacted**), who made it and how (the Leads screen, a connected tool, the Callbacks section or RingTonic). A person is shown by name only when contact details are stored in **Full**; otherwise they are shown by account number, such as "User #12". A lead from before the history began shows none until its status next changes. The card is for site administrators only and is not part of the shareable proof link.

Need to show a client the evidence without giving them admin access? Use the **shareable proof link** — a read-only web page for that single lead. **Copy** puts the link on your clipboard. You can regenerate the link at any time to revoke the old one. Unless contact details are stored in **Full**, every address on that page (landing page, referrer, event pages) keeps only its campaign tags and click IDs, as your team's portal shows them, so a form that put an email in its address never passes it on.

### Moving leads to another site

A normal data export (**Modules → Lead Attribution → Export Data**) restores cleanly on the same site. On a *different* site, the integrity check can't be re-run, because each site signs its records with its own secret **verification key**.

To keep leads verifiable after a move, a SyteOps admin can choose **Export Data + Verification Key** instead:

1. Choose a passphrase of at least 12 characters. The key is encrypted with it; the file never contains the key in readable form.
2. Note the **fingerprint** shown when the export finishes.
3. On the new site, choose **Import Data** and pick the file. You'll be asked for the passphrase. A wrong passphrase stops the import before anything is saved, so you can try again. You can also import without the key; the leads then show as imported records that can't be re-verified.
4. Check that the fingerprint in the import message matches the one from step 2.

When the file may come from another site, **Import Data** first asks whether to **Also apply this file's lead contact settings** (the webhook addresses, email recipients and phone numbers). The box is unchecked every time. Leave it unchecked and the import keeps this site's own contact settings and says which ones it kept; everything else in the file is imported. A file this version exports names its site, so importing it back on the same site asks nothing. An older file counts as this site's only when it was exported from this site.

Imported leads then show **Integrity verified with the source site's key**. Leads the old site had itself imported from a third site can't be re-verified, because the file carries only one site's key; they show as imported records. Visits the new site has already recorded are skipped, and the import message says how many. The new site keeps its own key. It uses the imported key only to *check* the records that import brought in, never to sign new ones.

:::warning
The export file plus its passphrase lets anyone create lead history that verifies as your site's. Never send the passphrase with the file, and delete the file from both sites once the move is done — the export copy stays on the server otherwise. "Verified with the source site's key" means the records are unchanged since they were signed with that key. It is only as trustworthy as the file you imported, so import only files you exported yourself.
:::

### Copy your settings to another site

On the **Backup** page, choose **Leads settings** under **Export the settings of one area**, then click **Export Settings**: the file is saved under **Saved Backups**, where you can download it. To bring the settings in, restore that file on the other site (or on this one, to go back). Only the Leads settings are replaced: goals, qualification, consent, notifications and emails, form field mapping, the RingTonic contact push, internal traffic, and the AI provider and model used by **Auto-map with AI**. A setting the file does not hold (for example one added in a later version) keeps this site's value, and everything else on the site stays as it is. Forms are checked against the site you restore on: a RingTonic contact push or a form field fill set up for a form that site does not have is left out, and an email logo that is not an image in that site's media library is cleared.

The file never holds your RingTonic API key, the RingTonic webhook signing secret or any other key, so the site you restore on keeps its own. It does hold your webhook addresses, which work like passwords, so keep the file private. It holds no leads, tracked links or counts either; to move those, use **Export Data** above. **Let the contact push finish after the visitor's page responds** is turned on again only where its rule can be added to that site's `.htaccess`; otherwise it is restored off. The same happens when you undo a restore or restore a full backup. The Leads module must be on to export or restore these settings, and the link shows only to administrators who can open the Backup page.

## Tracked links

Tracked links give each team member short links such as `/ops/chet-bohley`, `/ops/chet-bohley/my-work` and `/meet/chet-bohley`. A visitor who opens one is sent to the page you chose with one set of campaign tags added, and the click is counted in your lead events. The default **LinkedIn** set creates five links per person: featured (`/ops/<name>`), my work (`/ops/<name>/my-work`, the second Featured card), contact, post and message (`/ops/<name>/msg`, also reachable as `/meet/<name>`), plus the company pair `/ops/company` and `/ops/company/contact`. Its paths, campaigns and tags are stored per site and edited on the **Tracked Links** tab; the shipped campaigns are generic (`linkedin_profile`, `linkedin_outreach`).

- **The redirect is temporary and never cached,** so a link can be changed or turned off at any time.
- **A click is counted without identifying the visitor** unless your consent mode is **Opt-out** and the visitor has not sent a "Global Privacy Control" signal. In Opt-in, By location and Full Picture setups, clicks are counted anonymously and the visitor's own consent choice is applied by the page they land on.
- **A new link will not take over an existing page.** A path that matches an existing page, post or category, a WordPress route (such as the login, search or author pages) or a reserved file such as `/wp-admin` or `/sitemap.xml`, is refused. A link wins over a page created later at the same path, so turn the link off if you want the page to show.
- **Link previews and checks are not counted.** A LinkedIn or Slack preview of a link, and a check that only asks for the headers, get the same redirect but are not recorded as clicks.
- **Your own team's clicks are not counted.** A click from [internal traffic](#internal-traffic-your-own-team-and-tools), such as a logged-in editor testing a link, still goes to the page but is not recorded and sets no first-touch cookie.
- **Link addresses stay out of search results.** Under **Leads**, **Settings**, the **Tracked Links** card has three switches. **Ask search engines not to index link addresses** (on by default) sends a "noindex" header when an address under a link folder such as `/ops/` or `/meet/` matches nothing (a 404), for example a link pasted into a post with the next word stuck to its end. A real page, post or category of your site that lives under such a folder, like a `/meet/` page, is never marked. **Disallow link directories in robots.txt** (on by default) adds a Disallow line for each folder to the "User-agent: *" part of your robots.txt, except a folder that is itself a published page, post or category of your site; the card names it. It works with WordPress, Yoast SEO, Rank Math and Squirrly SEO (with Squirrly's Robots File turned on, the lines are added to the list in its Robots File settings, and the card says where they are). A line you added yourself that is exactly the same as one SyteOps adds is treated as SyteOps's own and is removed along with the feature; any line that differs is never changed. SyteOps removes only its own lines, when you switch the setting off, rename a folder, or turn Lead Attribution off. If your site has a real robots.txt file in its main folder, add the lines to that file yourself.
- **Forgive stray letters after a link** (off by default). When on, two typos go to the link that was meant and count as a click: a person's link with 1 to 32 stray letters stuck to its end, such as `/ops/chet-bohleyThanks`, and a person's link, typed exactly, followed by one of their real link names with stray letters, such as `/ops/chet-bohley/my-workI`. It only applies where the person's link name is at least 6 characters, it never guesses when two links (or two link names) could be meant, and not when the typed text is the beginning of a longer link or link name (a cut-off address is not a typo), it does not apply when the extra text holds a slash, a hyphen, a digit or a symbol, a link that is turned off is not matched, and the destination always comes from the saved link, never from the address typed. An address that matches nothing still tells search engines not to index it.
- **Headless sites** (a separate frontend) do not use tracked links, because WordPress does not serve the public pages there. The Tracked Links tab says so at the top when your site is set up that way.
- **Each lead shows its link owner.** When a visitor who arrived through someone's link becomes a lead, by a call click or a form, the lead records that person as its **Link owner**. The owner appears on the lead page, the proof page, the lead emails, the CSV export, the automation webhook (`link_owner`, `link_owner_slot`, `link_kind`, `link_id`) and the Manage API. The person's name is shown, including on the shareable proof page, and it keeps showing after the person leaves the team. The link name (such as `chet-bohley`) is shown only when this site has no record of the person, for example on a lead imported from another site.
- **The owner comes only from a link you created.** It is found by matching the visitor's campaign tags exactly against your links, whether the visitor arrived by the link or with the same tags in the address. Tags that differ in any way (one letter, a missing tag, a different case) credit no one, and two links with the same tags credit no one.
- **Share channels credit the person too.** An article address copied with **Copy Link** carries the person's post-link tags with the chosen channel's source and medium (for example Facebook and social). The built-in channels appear in the menu only while their Social sharing switch is on (see Share channels above). Those tags credit the person as long as that channel is listed on the link set; a source and medium that no channel uses, or a changed campaign or content, credit no one. A link whose own tags match the visitor's exactly always comes first, so channels never take credit away from another link. Removing a channel stops crediting addresses already shared with it.

### Tracked links screen

Open **Leads**, then the **Tracked Links** tab. It is open to anyone who can manage Lead Attribution. The tab has two views, **Links** and **Templates**.

**Links**

- **Groups by person.** Each team member has one group, and the links with no owner sit in **Company & team**. Every group starts closed: click a name to open it. The group line shows the person's link count and their clicks and leads for the last 30 days, with a **Copy All** button at the top of the opened group that puts every active link on your clipboard as `Where it goes: address` lines, ready to send to the person. A bar above the groups totals people, active links, clicks and leads for 30 days.
- **Search and set filter.** Type a name, a link name or a path to show only the matching groups, which open while you search; clear the box and they close again. The set filter narrows the rows to one link set; **Copy All** still copies every active link of the person. Neither reloads the page.
- **Generate links for a person.** Choose a team member and a link set, then **Preview**. The preview shows the person's slug (a person who already has one keeps it), every path with the address it sends visitors to, and anything that cannot be created, such as a path that is reserved, taken by a page or category, or already used. Nothing is saved until you press **Create**.
- **One line per link.** Each row shows what the link is for, its short address, a copy button, its clicks (last 30 days and all time) and an **On/Off** switch. Off turns the link off, so it falls through to your site. The **...** menu holds **Edit**, **Add Alias** and **Delete**; Delete asks you to confirm on the spot.
- **Old addresses.** The friendly `/meet/` address for messages shows as **Message address** with its own copy button. Addresses a link used before it was moved are folded under **+N old addresses**, where each can be copied or deleted.
- **Tags for article links.** Under each person who has an active post link, **Tags for article links** (one line per link set if there are several) shows the campaign tags to paste after the address of an article, with a copy button. They are taken from the person's own post link exactly as stored, so a visitor arriving with them is credited to that person.
- **Edit.** Change a link's destination (a path on your site), its campaign tags in labeled fields (Source, Medium, Campaign, Content and Term), its fragment, or whether the owner's name is used as the page anchor. A tag the link carries beyond those five is kept.
- **Links without an owner** such as `/meet/our-team`, and the two company links, are added inside **Company & team** with **Add Link** and **Add the Company Links**. An active ownerless link of the Team kind also appears on every person's **My Links** card and in their **Copy My Links** menu as a tile with a copy button and its own numbers: clicks and leads for 30 days and all time, counted for the whole team and the same for everyone, not per person.
- **Not trackable from Featured.** Links of the Featured and My work kinds carry this badge. LinkedIn's Featured section does not let a click be traced back, so zero clicks there is not a fault.

**Templates**

- **Link set templates.** Each link set has its own card. Edit the prefix, source and, for each kind, the path after the name (empty for the bare name, `/my-work` for a sub-path, or `-msg` joined to the name), destination, medium, campaign, content pattern and **Label**. The label is the name shown for that kind on this screen, in **Copy All** and on each person's own page; leave it empty to use the built-in wording. Under each kind a preview shows the address and campaign tags it will produce, updating as you type. Changes apply to links generated afterward. A visitor who clicked before a tag edit keeps the old tags, so their later form is not credited to the person. Paths never change on save. A **More** section holds the longer explanation.
- **Save and apply to existing links.** Saves the template and then shows how many existing links would change to the new destination and tags; you confirm before anything is written.
- **Share channels.** Each link set lists where people share article addresses: by default LinkedIn, Facebook, X and Instagram (medium social), Email (email) and Text message (sms). Each channel has a name and the source and medium that replace the post link's own; add, rename or remove channels (up to 12) and save with **Save Templates**. The list is what everyone sees under **Copy Link** and in the article-tags menus. **Plain address** (no tags) is always offered. The six built-in channels (LinkedIn, Facebook, X, Instagram, Email and Text message) are listed only while their switch under **Content Pipelines → Review Portal → Social Sharing** is on; channels you add always show.
- **Move existing links.** Puts a set's existing links on the paths its template builds, for example from the older `/li/<name>-deals` shape to `/ops/<name>/my-work`. **Check What Would Move** shows the plan without changing anything; confirming moves each link in place, so it keeps its clicks and leads, and every old address keeps working as an alias. Leads already recorded under the old kind name are renamed to the new one, their campaign tags stay as captured, and a visitor who clicked an old link before the move is still credited to the same person. Each link keeps its own campaign tags: only the tag that names the old kind (such as `chet-bohley_deals`) follows the rename, and the check lists any link whose tags differ from the template, which **Apply to existing links** can change if you want. A site that never edited its templates keeps its own campaigns and destinations through the move. The same move runs from WP-CLI (`move-set` in the `leads tracked-links` group; see the plugin README).

### Metrics for reports

A read-only metrics endpoint is available for reports and dashboards. It gives, for each person and link kind, the clicks, the unique clicks, the leads that came through the person's links and the pages those leads first landed on, for a date range you choose (up to 366 days, in your site's timezone). It never includes a lead's name, email, phone or address, and a landing page is shown only when it is a real page of your site. "Unique" counts visitors the site could identify; clicks counted without identifying the visitor add to the total only. Access needs a SyteOps Admin sign-in (an application password works) or the management key. Zero clicks on Featured and My work links is expected (see above). The developer documentation describes the endpoint and its fields.

### My links (your page)

Each person who has tracked links sees a **My Links** section on their own private page. It lists only that person's links, in the order of the link set. The links appear as compact tiles in a three-column grid (two columns on a narrow window, one on a phone). Each tile shows the full address with a Copy button joined to it, a short note on where to put it (the link set's own wording for that kind, which you can edit in the link set templates), the message address for messages, and the clicks and leads from the last 30 days and all time for that exact link. The numbers can be up to five minutes old. If they cannot be read, the page shows a dash rather than a zero. Featured and My work links carry a "Not trackable from Featured" badge with the reason ("LinkedIn replaces the link with the page address") printed under it, so a zero there is expected. A disabled link stays listed with a Disabled tag and its address, but no Copy button. The section shows counts only, never a lead's details, and it does not appear for a person without links. On a headless site it says the links do not redirect there.

At the top of the page, next to Sign out, a **Copy My Links** menu copies any one of your active links, the friendly message address, or all of them at once (one line each, with where it goes). Disabled links are never in it. When you share an article, paste the article's address into **Tag an article link** and copy the result. Or copy **Tags for article links** and add them to the end of an address that has no `?` or `#` in it. It works only for addresses on this site and keeps any other parts of the address. Both the menu and the My links card start closed; the card's heading line shows your active link count and your click and lead totals for the last 30 days. **Posting on** lets you pick where you are sharing (LinkedIn, Facebook, email and so on); the tags and the tagged address then carry that channel's source and medium and still credit you.

**Copy link on your live pages and posts.** Every published page and post on your page (Published Content, items waiting on you, items you watch and Content health) has a **Copy Link** menu on its card, at the right edge (under the text on a phone), closed until you open it. Pick a channel and it copies the article's public address with tags that credit you, or pick **Plain address** for the address alone. Drafts, scheduled and private items have no public address, so they have no menu; a small **Draft**, **Pending**, **Scheduled** or **Private** pill next to the title tells you why. Without an active post link of your own, only **Plain address** is offered.

### Callbacks (your page)

With the RingTonic integration on, the people you give access to see a **Callbacks** list on their private page: everyone waiting for a call back, with Done, Not a lead and Reopen. See [Callbacks](callbacks).

### New leads (your page)

The people you give access see a **New Leads** list on their private page: the leads that still have no status, newest first, with a count such as "7 new" beside it. The section starts closed each time the page opens; press its heading, which keeps showing the count, to open or close it. Test leads and leads held back by the hourly limit on new leads are never listed, and the list shows at most 200, with a note when older ones are not shown. It works on any site that uses Lead Attribution, form leads included, and does not need RingTonic.

Each lead is a card in the same look as a Callbacks card. Its shaded header shows the person's name and number when their access allows it (otherwise the lead's reference), a small pill that says what type of lead it is (**Form**, **Call** or **Manual**), and when it arrived; the line below has how it was received (with the source and campaign when it has them). Under that, the person picks a status (or leaves it as is) and can type a deal amount, in the lead's own currency; an amount the lead already has is shown and can be changed. If an amount cannot be read, its box turns red and a message right under it says how to type it; that lead is not counted until it is fixed. **Review Changes** then lists every change and what applying it sets off, before anything is saved:

When contact details are stored in **Full** and the [message history](#messages-kept-on-the-lead) is on, people who may see who the lead is also get the latest [message](#messages-kept-on-the-lead) on one line and, when RingTonic's call summary is stored, the summary.

- Each change is added to the lead's status history as made by that person.
- The automation webhook is sent for leads that send it, and once more for each new deal amount (when [status and deal value changes](#status-and-deal-value-changes) are on).
- RingTonic is told the new stage of each call lead, when RingTonic is on.
- No email is sent.

**Apply Changes** saves them. If someone else has already changed a lead's status or amount, that lead is left alone and the person is told to reload. A run stops at the first change that does not go through and keeps the picks after it; a lead that could not be changed is set aside so it is never sent twice. Each outcome looks different on the lead: saved in green, not changed in gray, a change that may not have landed in a bold warning that asks you to check the lead, and not reached with a dashed edge. A page left open past its sign-in check renews it by itself, as long as the person still has access, so they do not need to reload.

**Linked to Callbacks.** For a person who also has access to Callbacks, a lead's saved line can add a sentence about the caller's callback, and after **Unqualified** or **Spam** a button appears under the lead: **Close the callback as Not a lead** or **Mark the Caller Spam**. With the optional switch on, setting the caller's last New lead to Contacted, Qualified or Customer closes their callback as Done. When the person changes a lead here or in Callbacks, the other list on the page updates within a moment. All of it is described under [New leads and Callbacks](callbacks#new-leads-and-callbacks).

**Fix a lead's name.** A person at the **Set status and see who** level, on a site that stores contact details in full, has an **Edit Name** button beside each lead's name (**Add Name** when the card shows only the reference). It opens a Name box under the header: type the name (up to 200 characters) and press **Save** or Enter; **Cancel** or Escape closes it. The name saves on its own: it is not one of the changes you review and apply, and the status and amount you picked on that lead stay as they are. Saving does everything a contact edit in Callbacks does: the name becomes one a person confirmed, so a caller-ID or AI name never replaces it; RingTonic's contact is updated shortly after, when RingTonic is on; and the automation and CRM webhooks that already received the lead get a `contact_updated` message, which carries the lead's other details again, not only the name. A name cannot be cleared here (use **Edit Contact** in Callbacks). If someone changed the name since the page loaded, nothing is saved and the card shows the current name. Each person can save up to 60 names an hour.

**Test Caller.** When **Portal people can mark a lead Test Caller** is on (Leads, Settings, Manual leads; off by default), the last choice in a lead's status list is **Test Caller**. It marks the lead a test instead of giving it a status: the lead leaves the list and reports, no status change, email or webhook is sent, and it takes no deal amount. The lead's callback closes if no real lead is on it, and its call is tagged in RingTonic when the test call tag setting is on. An administrator can take the mark off on the Leads screen. In the **Add a Lead** form, **Test Caller** at the end of the Source list adds a test lead the same way, stored under the **Other** source (or the first source on your list when it has no Other).

**Delete lead.** When **Portal people can delete a New lead** is on (Leads, Settings, Manual leads; off by default), each lead has a **Delete Lead** button. It needs the WordPress trash to be on, so a deleted lead can be restored. It asks first; choosing Yes moves the lead to **Deleted** on the Leads screen and shows "Moved to Deleted." with an **Undo** button that puts it back for 15 minutes. Only people with New leads access see it, only the person who deleted a lead can undo it from the page, and nothing is sent to RingTonic. An administrator can restore or permanently delete the lead from the Deleted list.

**Reconcile.** **Reconcile** at the top of the open list gives a status to leads nobody will work from the list, in one step: leads whose callback was already closed (marked Spam, closed as Not a lead, or Done with a call on record become Spam, Unqualified or Contacted), and older leads with no callback that arrived on or before a date you pick (yesterday unless you change it; you can pick up to today): Spam when RingTonic marked every call from them junk, Unqualified otherwise. It shows the counts first, each group with its own tick box, the date of the newest lead included, how many arrived today (left as they are unless you pick today), and what was left alone and why; nothing changes until you press **Confirm**, and it changes up to 10 leads a press (press **Continue** for the rest; a group you unticked stays out). Nothing is deleted, a lead with any callback still waiting, returned or on follow-up is left alone, leads that arrive after you opened it are left alone, and Qualified and Customer leads are never touched. Each change is written to the lead's status history as made by you, with the same run marker (`reconcile:` and 12 letters and digits) on every lead of one run, every **Continue** included, so a run's leads can be found with that one marker and set back by hand; opening Reconcile again starts a new run with a new marker. Reconcile shows only for people who also have Callbacks access, while Callbacks is on, and it needs contact details stored in full. **Portal people can reconcile New leads** (Leads, Settings, Manual leads) turns it off; it is on by default.

**Set the level per person.** Go to **Roles & Users**, open the person's card, and on its **Leads** tab set **New leads access**, under **Callbacks access**. This level is separate from Callbacks access:

- **Off**: no list on their page. This is where everyone starts.
- **Set status**: they work the list without seeing who the leads are.
- **Set status and see who**: they also see each lead's name and phone, as far as your [contact details setting](#how-contact-details-are-stored-privacy) stores them: in full, as initials and the last four digits, or not at all. They never see an email address, a note or a message.

Administrators get no access unless it is set here. The level stays with the person if you swap people between slots, is cleared when someone leaves a slot, and is never copied to another site when you export or import a person.

### Adding a lead by hand (your page)

A person you give the **Add leads** right sees an **Add a Lead** section on their private page, right after New leads. Like New leads, it starts closed each time the page opens; press its heading to open it. Use it for a lead that did not come through a tracked call or form: a LinkedIn conversation, a referral, someone you met.

1. Choose **Where the lead came from**, and optionally a **Campaign** (or **None**) and a **Starting status** (New, Contacted or Unqualified). Both lists are the ones in the Leads settings.
2. Fill in at least one of **Name**, **Phone** or **Email**. The phone formats itself as you type, as (555) 010-0100; a number from another country starts with +. Add a **Note** if you like (up to 1,000 characters).
3. Press **Check and Preview**. Nothing is added yet: you see what will be saved, and the phone and email are checked against the leads you already have. A match is shown by its reference (and by name too for a person whose New leads access is **Set status and see who**). It warns, it never blocks: you can still add the lead as a second, separate lead.
4. Press **Continue**, read the summary (it says whether the new-lead email and webhook will be sent), then **Add This Lead**. The section shows the new lead's reference and where you will find it.

A lead with status New shows in the New Leads section right away, without reloading the page. If the connection drops while you add a lead, the section says it may have been added: press **Add This Lead** again. It will not be added twice; if it was already added, you see its reference.

The lead is recorded as added by that person, by hand, and shows **By hand** in the Leads list. It sends no new-lead email and no automation webhook unless **Manual leads send notices** is on. When your [contact details setting](#how-contact-details-are-stored-privacy) is **Masked** or **Off**, the section says so before anything is typed: the details are reduced or dropped when the lead is saved, and duplicates cannot be checked. Pressing **Add This Lead** twice still makes one lead.

**Set the right per person.** Go to **Roles & Users**, open the person's card, and on its **Leads** tab set **Add leads** to **Add**. It is **Off** for everyone until you turn it on, and it does not let them see who a lead is or set statuses; that is New leads access. Administrators get no access unless it is set here (they can use the **Add Lead** card on **Leads → Dashboard**). A person can check up to 40 leads an hour.

### Import existing redirects (Squirrly)

If your short links are Squirrly SEO redirects under `/li/` and `/meet/`, a WP-CLI command copies them into tracked links with the same destination and campaign tags for a plain visit. They are created at their `/li/` paths; run **Move existing links** afterward to put them in the `/ops/` shape, keeping every `/li/` address working. It only reads Squirrly; it never changes or deletes a Squirrly rule. Two things differ from Squirrly: if a visitor's address carries a query key that the link also sets, the link's tag wins (Squirrly appends the visitor's value), and the host the link sends follows your site address.

1. Try it on a staging copy first, once its Squirrly destinations point at the staging address.
2. Run a dry run (the default): the `import-squirrly` command in the `leads tracked-links` WP-CLI group, with `--people=linkedin-people.json` (the full command is in the plugin README). Nothing is written. Each rule is listed with what would happen to it, and the report ends with "Would be covered after --apply (do NOT delete yet)".
3. Run it again with `--apply` to create the links. It reads every link back and exits with an error if anything could not be written or verified. Running it a second time changes nothing and reports "already present".
4. Open every link, with and without the trailing slash, and check where it lands. Also check a response header only a tracked link sends (`Cache-Control: no-store, private`).
5. After an applied run, the report lists the Squirrly rule ids that are covered. Delete only those, yourself. Rules listed as **NOT covered** (a permanent 301, a disabled, regex or post-tied rule, a different host, a path that matches nobody in the people file) stay in Squirrly.
6. If your theme blocks `/li/` and `/meet/` so Squirrly can answer, remove that block only when NOT covered lists none of those paths, then check every link again.

The people file lists each person's name, link name (`slug`), older first-name link names (`aliases`) and the date issued. A first-name link such as `/li/chet-msg` becomes an alias of the full-name link only when it sends exactly the same destination; otherwise it is kept as its own link and flagged. A destination on another host or scheme (www, http, staging) is not covered unless you add `--accept-host`. If Squirrly is not installed, the command says so and does nothing.

## Consent & privacy

Lead Attribution is **consent-aware**. Nothing is recorded, no cookie is set, and no first-touch attribution is stored until the visitor's consent and jurisdiction allow it.

**Global Privacy Control (GPC) is always honored** — a visitor whose browser sends GPC is never tracked, in any region.

If a visitor who is not being tracked (consent withheld, GPC on, or no tracking cookie) fills in the built-in qualification form, their answers are still saved as a lead, but with no tracking attached: no session, no visitor ID, and no source, landing page, referrer or campaign data. Each such submission is its own lead. This applies only to the built-in form; a qualification form that comes from a form plugin is not covered by this change and is handled as before.

How consent is decided depends on your setup:

- **Using WP Full Picture (recommended):** enable the [WP Full Picture integration](./../integrations/wp-full-picture.md#consent-gating-lead-attribution) and SyteOps follows Full Picture's consent choices automatically — a lead is recorded only after the visitor grants **Statistics** consent. That page also has the exact Full Picture settings and how to register SyteOps's cookies.
- **Using another consent tool (or none):** set a **Consent mode** on **Leads → Settings → Consent & Privacy**:
  - **Opt-out** (default) — track unless a visitor withholds consent. Grant can be signaled by a consent cookie/value you configure, a JavaScript consent flag your tool sets, or a consent-update event your tool dispatches.
  - **Opt-in** — track only after consent is given (via the cookie/value, flag, or event above). A consent cookie name needs its value: a name saved with a blank value would read every visitor as declining, so the settings screen, the API and the command line refuse it. Fill in both, or clear the name.
  - **By location** — treat EU/EEA/UK visitors as opt-in and everyone else as opt-out, based on the visitor's country. A visitor whose country cannot be told (no country header, a VPN or Tor exit) is treated as opt-in, so they are asked first.

### Cookies this feature sets

Lead Attribution sets three first-party cookies: a **visitor-id cookie** (1 year — a random id with no personal data, linking a visitor's conversions), a **session cookie** (30 minutes — groups conversions within a visit) and a **first-touch cookie** (90 days by default — described below). Register them with your consent tool so its scanner keeps them — an undeclared cookie is often auto-deleted, which breaks attribution. The exact cookie names to register are on the [WP Full Picture integration page](./../integrations/wp-full-picture.md).

Suppressing tracking never breaks a form submission or call the visitor initiated — only the *analytics record* is withheld.

### The first-touch cookie

The first-touch cookie remembers how a visitor first reached your site: the landing page, the referring site, the campaign tags, any ad click id and, when they came through a [tracked link](#tracked-links), which link it was. It keeps only the page address and its campaign and click-id parameters, and only the referring site's address without its parameters, so no name, email, phone number or other parameter is stored. A lead created later, including one that starts with a form, a call click or the Q&A form, gets this whole set as its source.

- **Its source is written once.** A later visit never changes the source, and it is never mixed with a later visit's tags. Only the originating post (below) is updated as the visitor reads. The one exception: a first visit with no campaign tags or click id (typed in, or from a plain link) is replaced, as a whole, by the first visit that has them. It is written again after it expires.
- **It follows your consent rules.** It is never set for a visitor sending Global Privacy Control, or before consent where your mode needs it (Opt-in, By location for EU/EEA/UK visitors, a Full Picture denial, or a consent cookie you configured that is not set). A tracked link sets it at once only in **Opt-out** mode; otherwise the page the visitor lands on sets it after they consent. If the visitor later withdraws consent through your consent tool or Full Picture, the cookie is removed.
- **A consent tool that only sends a browser event** (no consent cookie and no Full Picture) cannot be seen when a tracked link is opened. In **Opt-out** mode the link then sets the cookie before the tool's choice is known. If your tool works that way and you need consent first, use **Opt-in** or set the consent cookie name and value.
- **A form lead from a visitor sending Global Privacy Control** gets no source at all: not from the cookie, and not from the form page.
- **Its lifetime** is the **First-touch cookie lifetime (days)** setting under **Leads → Settings → Consent & Privacy**, 90 days by default (1 to 395).
- **An existing lead keeps its source.** The cookie fills in a lead's source only when the lead was created without one.

If another plugin on your site keeps its own first-touch cookie, the two can disagree, for example when that plugin's cookie is older. Lead Attribution uses its own cookie when it creates a lead.

### First landing page and originating post

The first-touch cookie also remembers two pages, and every new lead records them:

- **First landing page:** the first page of your site the visitor landed on, kept with only its campaign and click-id parameters. It is written once and never changes, even when a later visit through a tagged link becomes the lead's source. Where tracking waits for consent (Opt-in, By location for EU/EEA/UK visitors, or a consent tool that has not answered yet), it is the first page after the visitor consented.
- **Originating post:** the last post the visitor read before they converted, for example the article that sent them to your contact form. Each post they read replaces the one before; other pages leave it alone. A form placed on a post counts that post. Private and password-protected posts never count.

Choose which kinds of content count as an originating post under **Leads → Settings → Consent & Privacy → Originating post types**. Blog posts are checked by default; check any other public content type (such as pages or a custom type your theme adds) or clear them all to stop recording it.

On a headless site (a separate frontend builds the public pages), each eligible post tells the frontend it counts when the frontend builds that page, so the originating post is recorded there too once the frontend passes it to the lead tracker (see [PhantomStudio](../integrations/phantomstudio.md#originating-post-for-lead-attribution)). Changing **Originating post types** asks the frontend to rebuild.

Both pages follow the same consent rules as the rest of the cookie and are removed with it. They appear in the lead's proof packet, the shareable proof link, lead emails, the CSV export (`first_landing`, `originating_post`) and the automation webhook. A lead created before this feature, or from a visitor whose cookie predates it, has them empty.

### When a visitor has no first-touch cookie

A visitor can send a form without the first-touch cookie: they never allowed tracking, their browser blocks the cookie, or they sent the form on the first page before it was written. **Leads → Settings → Consent & Privacy → When the visitor has no attribution cookie** decides what such a form lead gets:

- **Automatic** (the default) follows your consent mode. In **Opt-out** the lead takes the campaign tags of the page the form was sent from; in **Opt-in** it is left blank; **By location** does one or the other per visitor (blank for EU/EEA/UK visitors and for a visitor whose country cannot be told). With WP Full Picture as your consent tool, the visitor's region decides the same way, and a visitor whose region cannot be told is left blank.
- **Use the form page's own tags** takes them whatever the region, including for visitors your consent mode would treat as opt-in.
- **Leave blank** never does.

Whatever you choose, a visitor who **declined** is never given the form page's tags: one who turned statistics off in WP Full Picture's banner, or, when you set a consent cookie, one whose cookie does not hold the consent value. A consent tool that only signals inside the browser cannot be seen when the form arrives; with such a tool use **Opt-in** or set its consent cookie.

What the form page gives is only what the submission itself says about that page: its address, kept with only its campaign and click-id parameters, the campaign tags and click id read from it, and, when the page is a post of a type you count as an originating post, that post. No referring site and no first landing page are recorded, because the submission does not carry them. Only a page of your own site counts; an address from another site is ignored. A visitor sending Global Privacy Control, or [internal traffic](#internal-traffic-your-own-team-and-tools), never gets this.

Each lead's page shows **Attribution from**: the first-touch cookie, the browser tab, the form page's own tags, a site integration, or none, so you can tell a lead whose source came from the form page apart from one with a full first touch. Leads created before this setting show nothing there.

The same **Attribution from** value is in the CSV export and the automation webhook (`ft_via`) and on the shareable proof page. When a site integration later fills in the campaign of a lead recorded with none, it shows the site integration.

### Internal traffic (your own team and tools)

Visits from your own team, test tools and automation should not count as leads' sources. **Leads → Settings → Internal Traffic** lists the signals that mark a visit as internal; any one is enough:

- **Cookie name** and **Cookie value**: a browser holding that cookie.
- **Query parameter**: a visit to any page with that parameter set to the cookie value, for example `?site_internal=1`. It also sets the cookie for 90 days, so the same browser stays internal on later visits without the parameter. Give your team a bookmark with it.
- **Request header** and **Header value**: for scripts and test tools that can add a header to every request, such as a header your proxy or test runner sets (for example `X-Site-Internal` with the value `1`). It is checked on the server only.
- **User agents containing**: one per line, for example `HeadlessChrome` (headless Chrome and Puppeteer) or `Playwright` for automated browsers (at least 6 characters for a new line, any case, matched anywhere in the user agent). A shorter line saved before stays and keeps working, marked as short, because a short word can match real visitors' browsers. Under the field, each line shows how many requests it matched on your server.
- **Logged-in users who can**: logged-in users with this capability. The default, `edit_posts`, covers contributors, authors, editors and administrators; customers and subscribers are still tracked. Choose **Nobody** to turn it off.

**Editorial links parameter**: the parameter added to review links sent to reviewers and authors, so their visits are not counted. Each site has its own (for example `sw_internal`); blank turns it off. While Leads is active this card is the one place to edit it: Content Pipelines shows it read-only with a link here. With Leads off it is edited in Content Pipelines as before. Saving other settings never changes it.

While **Cookie name** and **Query parameter** are blank, the editorial links parameter is used for them too, and the card says which one.

Internal traffic is never tracked or attributed: no cookie is set, no events are recorded, tracked-link clicks still redirect but are not counted, and no form fields are filled. **Form submissions from internal traffic** decides what a form or qualification your team sends does:

- **Record the lead without attribution** (the default): it is recorded as a lead with no source and no link to any earlier visit, so a test submission still shows up.
- **Don't record a lead**: no lead is made for a signed-in team member or a request carrying your internal header. The form itself still saves its entry and sends its own notification emails as usual. A visit that is internal only because of the cookie, the query parameter or a user agent is still recorded as a lead with no source: the parameter is public, so a link you forward to a prospect would otherwise make their enquiry disappear.

**Private Drop Cookie** (off by default) is for a site whose own test and automation sessions cannot send the staff login or the internal header. You pick a **Drop cookie name** and a long secret **Drop cookie value** (16 to 64 letters, digits and `. _ ~ -`), switch on **Drop the lead when a form comes with the private drop cookie**, and set that cookie yourself in your own browser or test tool. With it on, a form submit that carries the cookie makes no lead, no event and no CRM contact from SyteOps; the form still saves its entry and sends its own emails, and a signed form test still makes its test lead. The site never sets this cookie, never prints it on a page and never accepts it from a link, so an internal link or a reviewer link cannot drop anyone's lead. Whoever holds the value is dropped: keep it private, and change the value to rotate it. The value is saved encrypted, is never shown again, and is never copied by an import or written through the Manage API. If the switch is on but the name or value is missing, nothing is dropped.

**Record no lead from a marked browser** (off by default): a browser carrying your internal cookie, or one that opened a link with your query parameter, makes no lead and no CRM contact from SyteOps when it sends a form or the questionnaire. **The form itself still saves its entry and sends its own emails** (this is true of the private drop cookie as well). User agents are never dropped this way, signed-in team members stay under the choice above, and signed form tests always make their test lead. Anyone who opens an internal link is marked for 90 days. While this is on (and you have named an internal cookie), the parameter is removed from the address bar after the browser is marked, so a link copied from there marks nobody. The original link still marks whoever opens it, so watch the count the card shows (submissions that made no lead, and the latest). From a connected tool, turning it on needs a confirmation.

Your internal query parameter is always removed from the page addresses and referrers stored on leads.

**Tell your analytics not to count them.** Turn on **Set the syteops_no_count cookie for analytics code** and have your analytics code skip a visit when the cookie `syteops_no_count` is `1`. It is set for marked browsers and for form tests, and cleared when the test ends or the mark expires. Nothing is excluded from your analytics until your code checks it. On a cached page the cookie is set by the SyteOps script, so check it at the moment you send the data.

**Taps on your open lists.** **Leave tap-only leads off the open lists** (Manual leads card, off by default) hides New leads that are only a tap on a phone number, email link or button (no form, call or contact details); one you set to Contacted or Qualified stays listed. It hides them from New leads on private pages and from the Kitchen running card. They keep their status, stay on the Leads screens, and come back if a call or form follows.

This works on cached pages too: the page itself checks the cookie, the query parameter and the user agent, and the server checks every signal again when a form, a click or an event arrives. A headless frontend gets the cookie, parameter and user-agent settings with its site settings and is rebuilt when they change.

**What changes when you update:** the **Logged-in users who can** signal is on for every site, set to `edit_posts`. From this version, a logged-in team member's clicks and visits are no longer counted, and a form they send records a lead with no source. The other signals do nothing until you fill them in.

The internal-traffic cookie (only when you set a cookie name) is an operational cookie: it stops tracking and carries no identifier. You can list it in your cookie policy as necessary.

## WP Full Picture

With [WP Full Picture](./../integrations/wp-full-picture.md) on, the **Push conversions to the data layer** option adds a `syteops_lead` event to the data layer for each conversion, with the goal id and goal type. Only a Tag Manager container (or another data layer listener) acts on it: Full Picture itself does not act on it. It's entirely optional — Lead Attribution works on its own. (Full Picture is also the recommended **consent** authority — see [Consent & privacy](#consent--privacy) above.)

## Troubleshooting

- **Leads not captured** — check that the goal (phone, reveal, or form) is toggled on, that the CSS selector matches the actual element on the page, and that consent mode isn't set to opt-in without a consent signal being present.
- **Webhook not received** — verify the URL is entered correctly and the webhook toggle is on. Webhooks are sent in the background (fire-and-forget), so a failed delivery won't show as an error on the lead record — check your receiving tool's logs.
- **Integrity check failed** — the record was altered after it was captured, or it was imported from another site. Records imported from a different site can be re-verified only if they were exported with the verification key (see [Moving leads to another site](#moving-leads-to-another-site)); otherwise the proof packet says they were imported and can't be re-verified here. If the proof packet adds that two events were recorded at the same instant, nothing was altered: an older version could save two simultaneous events against the same earlier one. Each event is still intact, and current versions always put simultaneous events in order.
- **Pop-up not showing** — its trigger conditions (delay, scroll depth, or exit intent) haven't been met yet, or lead qualification is turned off in settings.
