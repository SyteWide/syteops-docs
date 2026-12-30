---
sidebar_position: 12
title: Content Pipelines
description: Automate content processing workflows that run on publish — cross-linking, SEO, and llms.txt — with Content Pipelines.
---

# Content Pipelines

Content Pipelines is a built-in SyteOps feature that automatically runs a sequence of content-processing stages when a post is published. Each pipeline recipe defines which stages run, in what order, and under what conditions.

## Getting Started

Content Pipelines is built in to SyteOps — there's nothing to upload or activate. It's available out of the box, and you'll find it on its own **Content Pipelines** screen in the SyteOps admin.

## The Content Pipelines Tab

Open Content Pipelines from the **Content Pipelines** link in the SyteOps admin sidebar (or the Content Pipelines link in the SyteOps settings tab bar). It opens as a page of its own, without the settings tab bar or a page-wide Save button. Its views are reached from the pills at the top; a saved link to one view still opens that view.

The pills are in four labeled groups. **Activity** holds **Log**, **Calendar** and **Coverage**; **Content** holds **Recipes**, **Content Sources** and **Page Bundles**; **Media** holds **Removed Pictures** and **AI Image Cleanup**; **Settings** holds **Review Portal**, **Social Publishing**, **AI Models**, **Images** and **Answer Engine**. The five under **Settings** are settings views: each is a stack of cards you can open and close, with an **On This Page** bar that jumps to a card (see [Review Portal settings](review-and-publish-your-post.md#review-portal-settings-for-site-owners)). **Log** and **Content Sources** carry the same bar, with a pill for each part of the view; there a pill only takes you to that part, and nothing opens or closes. On Content Sources each source has its own pill, or one **Your sources** pill once you have more than six. A pill appears only for a part that is on the page, and a view with a single part shows no bar. On the Log, the link on a content source's card (**Edit Settings** or **Finish Setup**) opens Content Sources at that source. **Page Bundles** is where you group several pages or posts under one review link; how a bundle is sent and reviewed is covered in [Review and publish your post](review-and-publish-your-post.md).

### Log

The Log is the tab's landing view, and it keeps two records, one above the other: every pipeline run, and beneath it everything the people reviewing your articles did to them.

The first card covers the automated half — one entry each time a pipeline processed a post:

- **Stat cards** show total runs, runs in the last 7 days, posts that were changed, and error counts.
- **Filter pills** let you filter by recipe, status (OK, Errors, Held), or source (**Direct** — post-processing runs you trigger or that fire on publish — or each content source you've registered). Recipe and Source narrow the runs list only. **Status** narrows both cards, so picking one also filters the Editorial activity below.
- **Run Now** lets you trigger a pipeline manually for any post — choose a recipe, enter a Post ID, and optionally enable dry-run mode to preview changes without writing them.
- **Recent Runs** lists each execution with the source (**Direct** for post-processing runs, or a content source), the recipe used, post, status, which stages ran, whether the post was changed, and the trigger type. A delivery that couldn't be mapped shows an amber **Held** status rather than a misleading "OK," and a **Reprocess** button appears on held rows once you've fixed and re-approved the source's mapping — see [Reprocess last payload](#reprocess-last-payload) below. An amber **Held** can also appear against an individual stage inside the drawer, which means something different: that stage is waiting on a setting only you can fix, and re-running will not clear it. The stage's message says what to fix. Held stages have no **Reprocess** button, because there is nothing to reprocess until the setting is corrected.
- Each processed row keeps its actions in a stacked list on the right: **Resend Email**, **Re-run**, **Open in Portal** (when the portal can open that article), and **Delete**. The labels line up on the left so the rest of the row has room. **Resend Email** and **Re-run** ask you to confirm first. **Delete** asks you to confirm, then removes just that entry and updates the counts on the page. Use it to clear a test delivery or a failure you've already dealt with without losing the rest of the record — **Clear All History**, at the top of the view, still empties the run record and the editorial activity recorded alongside it at once. The entries that say a recipe or a run was deleted, or that history was cleared, are kept; they show in the log under their own labels.
- Click the expand arrow beside the actions to open the **stage drawer**, which shows the result of each stage with its message and duration. Its **View Full Log** button reopens this view narrowed to that one article, so you get its whole history — the runs and the editorial activity together. A run that never produced an article has nothing to narrow by, so the button is switched off on those rows.

#### Editorial activity

Underneath the runs, the **Editorial Activity** card lists what people did to your articles, newest first: **When** it happened, **Who** did it, which **Article** it was, **What Happened**, and any **Details** recorded alongside it.

It covers publishing decisions — published, reverted to draft, changes requested, sent to a colleague — along with notes raised, resolved and reopened, schedule changes, image work, and the refusals in between: a publish declined because the article wasn't ready, or because the person who pressed the button wasn't allowed to. Every entry keeps the name the person had at the time, so renaming or removing an account later never rewrites the record.

Two things on a row filter the list: the person's name, and what happened. Clicking either narrows the **Editorial Activity** card to that person or that kind of event — the runs list above it is left as it was — and the choice stays with you as you page through. Whenever anything is filtered, a summary line near the top of the view names every filter that is on — including the ones set from a row rather than from a pill — and lets you drop them one at a time or clear the lot. To pull the whole view down to one article instead, use **View Full Log** in a run's stage drawer, which scopes the runs and the activity together.

Not every row offers both. Work that ran on a schedule rather than by hand has nobody behind it, so its **Who** column reads **System** as plain text — that is the record being accurate, not a name that failed to load. An event SyteOps has no name of its own for is shown as plain text too. Rows whose article the portal can open also carry an **Open in Portal** button, which opens that article in a new tab rather than filtering anything.

The first time somebody opens an article's Review Portal is listed here too, so you can tell whether a review email was ever acted on. Only that first open is listed — later visits by the same person deliberately add nothing, so one reviewer working through an article over a week is a single entry rather than a row for every reload.

The two cards page independently — moving to page 2 of the activity leaves the runs above it where they were — and each keeps its own limit: the most recent 500 runs, and the most recent 2,000 activity entries. When the activity list is full, routine autosaves are dropped first, so the records of what was actually decided are the last to go.

**While you're in Setup mode, this reads oddly on purpose.** Setup records no new pipeline runs, but it does record editorial activity — so **Recent Runs** stands still, or sits empty on a site that has never left Setup, directly above a filling activity list. Nothing already recorded is removed. The card says so on screen for as long as Setup is on. It's expected, not a fault.

### Provider status cards

At the very top of the Log, above the stat cards, a row of cards shows whether each pipeline provider is wired up:

- **Content Sources** — one card for each content source you've registered, shown by its name, indicating whether it's connected and receiving content.
- **Link Engines**, **SEO**, and **GEO** — the processing stages.

Each card shows a status — **Ready**, **Off**, **Needs setup**, or **Not installed** — and a
link that takes you straight to that provider's settings to finish wiring it up. Use it as a
quick checklist: every card should read **Ready** before you rely on a recipe that uses that stage.

The **GEO** card adds a one-click **Turn On** / **Turn Off** button that enables or disables AI Search Discovery right from the card — no need to leave the page. When the LLMS Amplifier plugin is installed, the card also shows a button to switch which engine generates your `llms.txt` — see [Choosing a GEO engine](#choosing-a-geo-engine) below.

### Recipes

Recipes define how your pipeline behaves:

- The **default recipe** runs all available stages in sequence. It cannot be deleted.
- **Custom recipes** let you configure stage order, enable or disable individual stages, adjust LinkCentral dial-in settings, set trigger conditions (post types, tags), and define policies (skip unchanged posts, stop or continue on error, dry-run mode).
- Use the **Add Recipe** button to open the recipe builder.

## Recipe Builder

The builder walks you through four sections:

1. **Recipe name and priority** — Give the recipe a name and set its priority. When a post is published, only one automatic recipe runs: of the recipes that match the post, the one with the highest priority number. If two matching recipes share the highest number, the one listed first runs. Recipes set to manual trigger never run on publish.
2. **Stages** — Enable or disable individual stages and drag them into the order you want. The Link Engines stage includes LinkCentral dial-in settings to fine-tune cross-linking behavior.
3. **Trigger** — Choose when the recipe fires: on auto-publish or manual trigger only. Optionally restrict to specific post types or tag slugs.
4. **Policy** — Control what happens when content hasn't changed (skip it), when a stage errors (stop or continue), and whether to run in dry-run (preview) mode.

## Available Stages

| Stage | What it does |
|---|---|
| **Link Engines** | Adds cross-links to published content based on your LinkCentral keyword index |
| **SEO** | Writes SEO metadata into whichever SEO plugin you have connected — Squirrly SEO, Yoast SEO or Rank Math |
| **GEO** | Regenerates your llms.txt file to reflect the new content |

Stages that depend on other integrations (LinkCentral, and your SEO plugin) are available only when those integrations are active and configured. Only one SEO plugin can be connected at a time, and the SEO stage follows whichever one that is.

### Choosing a GEO engine

GEO is an either/or step — your site's `llms.txt` is generated by exactly one engine at a time:

- **Native** — the built-in generator. On by default.
- **LLMS Amplifier** — a richer alternative (`llms.txt` plus `llms-full.txt`, drawing from more content sources) from the [LLMS Amplifier](../integrations/llms-amplifier) integration, once its plugin is installed.

You don't pick the engine per recipe — it's one site-wide switch on the **GEO** provider status card at the top of the Log. When the LLMS Amplifier plugin is installed, the card shows a button to switch engines: **Use LLMS Amplifier engine** (or **Use native engine** to switch back). Turning the LLMS Amplifier integration on or off from the Integrations tab has the same effect.

Turning LLMS Amplifier on takes care of the rest of the setup for you — it automatically sets Amplifier's own update frequency to **Manual** (so it regenerates only when your pipeline tells it to, not on a separate schedule of its own) and turns AI Search Discovery on. Turning it off switches straight back to the native engine; AI Search Discovery itself is never turned off as a side effect of switching engines.

Switching engines doesn't change the per-article **Analyze GEO** check in the [Review Portal](./review-and-publish-your-post.md#geo--ai-search-and-answer-engine-visibility) — that readiness score and the **Include in llms.txt / AI Answer Feed** toggle work the same way no matter which engine generates the file.

You can also have GEO analysis run automatically (Review Portal settings → **Analyze GEO automatically**): once when a new article first arrives, and again a few minutes after the text of a draft or scheduled article changes. It is **off** by default, it needs a GEO provider, and each run is a paid AI call. See [Review and publish your post](review-and-publish-your-post.md) for exactly when it runs.

## Social Publishing

Social Publishing's **Enable Social Publishing** switch and its full configuration — AI provider, voice profiles, and destinations — live together on the **Social Publishing** view of this tab. See [Social Publishing](./social-publishing.md) for setup.

## Dry-Run Mode

Enable **dry-run** on a recipe or on a manual run to preview what would change without actually writing to the database. Dry-run results appear in the Log with a "Preview" badge.

## Content Calendar

The **Calendar** view gives you a month-at-a-glance look at your content: recent, draft, scheduled, and published posts, all in one place.

Open it from the quick-nav pills at the top of the Content Pipelines tab, alongside Log, Recipes, Review Portal, Page Bundles, and Content Sources.

Reviewers reach the same calendar from two places of their own: the **Calendar** button inside an article's [Review Portal](review-and-publish-your-post.md#step-6-use-the-content-calendar), and a matching button on the [review queue](review-and-publish-your-post.md#your-review-queue) page — the page the **Open My Review Queue** button on **Log** opens, and the one every reviewer email links to. That queue button shows only for accounts allowed to use the calendar, and what a reviewer can move there follows the same permissions as anywhere else.

Each post appears as a chip with a colored bar on the left showing where it is in its life. A **color key** is shown on the calendar itself, above the grid, in the same order:

| Color | Key label | What it means |
|---|---|---|
| Gray | Draft | Not submitted for review yet |
| Amber | Pending review | Waiting on a reviewer |
| Violet, dashed edge | Slot held | Holding a reserved publishing slot — the date is provisional until someone approves the article, which is what the dashes say |
| Teal | Scheduled | Will publish on its own at that time |
| Green | Published | Already live |

The **Slot held** row appears in the key only when [Reserve publishing slots](#reserving-slots-for-new-articles) is switched on — with it off, there is nothing on the calendar that color could describe.

Drafts that don't have a publish date yet appear in the **Unscheduled Drafts** list beside the grid, instead of on a specific day. On a narrower screen that list moves below the grid. An article holding a reserved publishing slot is the exception: it is drawn on the grid on the day it is holding, not in that list, because an article holding a date is not unscheduled.

### Reviewing from the calendar

Select any post and its card opens with **Review Content** and **Review Appearance** buttons at the top, each opening in a new tab. They are there for scheduled, draft, pending and published posts alike, so you can review a scheduled article before it goes live. A button appears only for a review you are already allowed to open: pages offer **Review Appearance** only, and a post you cannot review shows neither. On a phone the buttons stack and are sized for a thumb.

### Rescheduling and scheduling posts

- **Pick a date and time** — select any post to open a picker and choose exactly when it goes live. This works on every device, including phones and tablets.
- **Move a scheduled post** — drag its chip from one day to another. Dragging needs a mouse or trackpad; on a touchscreen, select the post instead.
- **Schedule a draft** — drag a post from the **Unscheduled Drafts** list onto a day to give it a publish date.
- **Turn a held slot into a schedule** — drag an article that is holding a publishing slot onto a day. It keeps the time the slot reserved, so only the day moves. Selecting one instead opens its card with the held date filled in, labeled **Slot held**; there is no **Unschedule** button, because there is no schedule to cancel yet.

### On a phone or tablet

- On a **smaller tablet screen** (and in portrait), the Unscheduled drafts list moves below the month grid so the grid keeps its full width. On a large tablet in landscape it stays beside the grid, just narrower.
- On any **touchscreen**, buttons and posts grow to comfortable tap sizes.
- On a **phone**, the month grid becomes a compact overview — each day with something scheduled is marked with a dot — and a **schedule list** appears below it with every post for that month, plus your unscheduled drafts. The date picker opens from the bottom of the screen.

A few rules apply:

- You can only move posts you have permission to edit.
- Scheduling a draft (turning it into a scheduled post) requires permission to publish, following the same **Who can publish** rule used in the [Review Portal](./review-and-publish-your-post.md#review--approval-rules).
- Published posts are read-only on the calendar — they can't be dragged or rescheduled.
- A past date publishes immediately and keeps that date as the post's publish date. A time less than a minute away publishes now. Cadence warnings apply only to times at least a minute in the future.
- Turning a held slot into a real schedule needs that same publish permission, and raises the same cadence warning as any other date you pick.
- A slot whose moment has already gone by is never drawn on the grid — nothing will publish the article at that time any more, so it waits in **Unscheduled Drafts** instead.

### Showing all content

By default, the calendar shows only content your pipeline has touched — posts imported from a content source, plus posts a recipe has run against. Turn on **Show all content** at the top of the calendar to also include every post, page, or other content type, whether or not the pipeline has touched it, so you can see everything on your editorial schedule in one view.

## Publishing cadence

Describe how often your site publishes, and the [content calendar](review-and-publish-your-post.md#cadence-warnings) will warn anyone who schedules an article that breaks the rhythm. The settings live on the **Content Pipelines** tab, in the **Review Portal** settings view, in the **Publishing Cadence** card. If you type a value outside the range a setting accepts, it is ignored and the previous value is kept.

| Setting | What it does |
| --- | --- |
| **Cadence warnings** ("Warn when a schedule breaks the rhythm") | Turns the whole feature on. Off by default — with it off, the calendar behaves exactly as it always has. |
| **Publishing days** | The days you normally publish on. Leave every box unchecked if any day is fine; the per-day limit and the minimum gap still apply. |
| **Usual publishing time** | Used only to build the suggested slot the warning offers. Picking a different time is never itself a conflict. |
| **Most articles in one day** (1–10) | Scheduling beyond this on a single day raises the warning. Counts articles already published or scheduled that day, any draft holding a reserved slot, and any draft where a reviewer has already typed in a publishing time — even before it's approved (see [Setting a time without publishing yet](review-and-publish-your-post.md#setting-a-time-without-publishing-yet)). A draft with no date at all is not counted. |
| **Reserve publishing slots** ("Give each new article the next open slot") | Off by default. See [Reserving slots for new articles](#reserving-slots-for-new-articles) below. |
| **Smallest gap between articles** (in **hours**, 0–168) | Two articles closer together than this many hours raise the warning, even on different days — 11:55pm and 12:05am are ten minutes apart. Set it to 0 to switch this rule off. |

The warning is **always advisory**. It reports what it found and offers the next clean slot; whether to take it is your call, and nothing here can prevent a schedule.

Reviewers working in the portal see warnings about the articles their own calendar shows; as the site owner you see them across all your content, so the two can differ for the same date.

If the warning cannot find a free slot ahead, it says so rather than suggesting one. And if so many articles are scheduled close to that moment that the check cannot read them all, it tells you the answer may be incomplete.

### Reserving slots for new articles

The cadence settings above only warn you when *you* pick a date. Turn on **Reserve publishing slots** and they start doing the work for you: each newly arriving article is given the next moment that fits your rhythm, across all your sources at once. (Slots are given to articles as they *arrive*; a later update to one keeps the date it already has. Nothing is reserved while Content Pipelines is in **Setup** mode.)

So if you publish Monday, Wednesday and Friday at 10:00 and five articles arrive on a Tuesday morning, they are handed five different dates rather than piling up on one afternoon.

**What you will see as a reviewer.** The email letting you know an article is ready shows its **Publishing Slot**, marked *held until you approve* — because nothing publishes on its own; the date is simply waiting for you. Open the article and the **Schedule** box is already ticked with that date filled in. Approve it and it goes out then.

**And you will see it on the calendar.** The article sits on the day it is holding, in violet with a dashed left edge — dashed because the date is provisional until somebody approves it — rather than in the **Unscheduled Drafts** list. Select it to open its card with the held date already filled in, or drag it to a different day to turn the hold into a real schedule, keeping the time the slot reserved. A slot whose moment has already passed is not drawn at all; that article waits in **Unscheduled Drafts**, and approving it publishes right away. A slot further ahead than the month you are looking at simply isn't on screen that month, exactly like a post scheduled for next month.

You are never locked into it:

- **Change the date.** Type a different one. Your choice wins, and you get the usual warning if it clashes with something.
- **Publish immediately.** Untick **Schedule** and approve. The article goes live right away.
- **Change your mind later.** A scheduled article can be moved or cancelled from the calendar at any time before it publishes.

**If the slot has already passed** — say the article sat unreviewed for a week — approving it publishes straight away. The date field is left empty in that case rather than offering a moment that has gone by, so you can either publish now or pick a new date yourself. If publishing right then would break your rhythm, the article still goes out — nothing here blocks you — and the fact is recorded in the article's history so you can see later why two articles landed close together.

**Sources that publish on arrival.** If a content source is set to publish immediately rather than send articles for review, its articles are *scheduled* for their slot instead of going live the moment they arrive. This is where the setting does the most work: an automated feed spaces itself out with nobody watching it.

**Before you can turn it on**, two things must already be set: **Cadence warnings** (above) and **Scheduled publishing** in the Review Portal settings. Until both are on, the checkbox stays grayed out and tells you which one is missing. Scheduling matters because it is also what gives reviewers the buttons to move or cancel a schedule — without it, they would receive scheduled articles they could not change.

If your rhythm is so tight that no free moment can be found in the months ahead, nothing is reserved and the article behaves exactly as it would have before the setting existed — a review-bound article waits as an ordinary draft, and a source set to publish on arrival still publishes on arrival.

### Rescheduling a slot nobody reviewed in time

A reserved slot can pass with the article still unreviewed. Nothing publishes late on its own — but left alone, the article would simply keep pointing at a moment that has already gone by. Turn on **Auto-defer stale drafts**, in the same **Publishing Cadence** card, and SyteOps rolls a missed reservation forward for you: on an hourly check, any reservation whose moment has passed is moved to the next open slot that still fits your rhythm, so the article keeps a place on the calendar without anyone having to notice it slipped. This only does anything once **Reserve publishing slots** is also on — there is nothing to roll forward without a reservation to begin with.

A few things worth knowing:

- **It only ever moves reservations, never approves or publishes anything.** An article you or a colleague has already scheduled, or given your own publishing time (see [Setting a time without publishing yet](review-and-publish-your-post.md#setting-a-time-without-publishing-yet)), is left alone — auto-defer never overrides a time a person chose.
- **Maximum automatic deferrals** (1–20, default 3) caps how many times a single article can be rolled forward this way. Once it hits that limit, SyteOps stops trying: the reservation is released, and the article goes back to being an ordinary draft with no publishing date — waiting for someone to give it a new one.
- **Draft auto-rescheduled emails aren't sent on every roll-forward** — only when an article reaches that limit and is handed back to a person. Turn this on or off under **Email Notifications** in the Review Portal settings (it's labeled **Auto-defer limit reached**, and is on by default); when it fires, the author and reviewers get an email explaining that the article missed its slot too many times and needs to be scheduled again by hand.

## Remix presets

Choose which [instruction chips](review-and-publish-your-post.md#formatting-and-links) the **Remix with AI** dialog offers a reviewer, in the **Content Pipelines** tab, in the **Review Portal** settings view, in the **Remix Presets** card; a reviewer can always type a free-form instruction instead, and clearing every box hides the chip row entirely.

## Content Sources

Content Sources let **any** external application — not just ContentPen — send finished articles into SyteOps as review-ready drafts. Each source you register gets its own **Ingest URL** and a **webhook secret**. When the app posts an article to that URL, SyteOps maps the incoming fields onto the editor and creates a draft in the [Review Portal](./review-and-publish-your-post.md), where your team reviews and publishes it.

Open the **Content Sources** view from the quick-nav pills at the top of the Content Pipelines tab.

### Receiving content from an external app

Any external content app can deliver finished articles straight into a content source — **ContentPen** is the built-in example, and existing ContentPen setups are carried over for you automatically. The app posts each article to the source's **Ingest URL**; unless you turn verification off, it signs each request with the source's **webhook secret** so SyteOps can confirm the request is genuine before mapping the fields onto the editor and creating a [Review Portal](./review-and-publish-your-post.md) draft for your team — nothing is published without a human approving it.

You can tailor how each source proves and processes its content, and every option below is set per source, so different apps can be handled differently:

- **Verification secret** — the shared secret used to check each request. Leave it blank and SyteOps generates one for you (shown once), or paste the sending app's own signing secret if it supplies one (for example, a ContentPen webhook secret). If a sender can't sign at all, you can turn verification off entirely (see **None** below).
- **Signature header** — choose which request header the sending app signs with, so a source can match whatever your app already sends.
- **Author matching** — match the article's stated author to one of your registered team members (by email or last name). On a **new** article, if that value is blank or does not match a WordPress user, the source's **Default author** is used (instead of the first administrator). On an **update** of an existing draft, a blank inbound author leaves the credited author as it is, unless you tick **Always use this author**. That pin ignores the payload author on every delivery.
- **Target tag** — automatically add a tag of your choosing to every post from this source, so you can find and group its content later.
- **Strip "Uncategorized"** — remove your site's default category from drafts when WordPress added it automatically. If the AI chose the default category for the article (some sites use a real topic as their default), it stays.
- **Categories AI must not use** — category slugs, separated by commas, that the AI never files this source's drafts under — for example an old catch-all such as `blog`. "Uncategorized" is always left out.
### How the article is displayed

These options change **only how the article is shown on your site**. Your stored article is
never modified, so you can switch any of them on or off at any time and nothing is left behind —
turn one off and the page goes straight back to how it looked before.

- **Content cleanup** — tidies the article's markup when the post is shown. A bare image is wrapped
  so your theme styles it like any other image, and an image the sending app already framed itself
  (usually one with a caption) is given the same styling rather than being left plain. A frame that
  already has its own styling, holds more than the picture, or sits in a gallery or a list is left as it is.

- **Strip in-body contents list** — hides a contents list the sending app placed inside the article,
  for sites that already show their own. Turn this on if a post shows two tables of contents.

- **Strip in-body FAQ** — hides an FAQ section the sending app placed inside the article, for sites
  that already show their own. Turn this on if a post shows the same questions twice.

  The section is found by its heading. The whole heading must read "Frequently asked questions" (at
  any size) or the shorter "FAQ" / "FAQs" (main headings only). A heading that merely mentions the
  words — "FAQs about pricing" — is left alone. Everything from that heading down to the next
  heading of the same or larger size is hidden, so a call-to-action written as a smaller heading
  after the FAQ is hidden too. Keep anything that must stay visible **above** the FAQ heading.

- **Add heading anchors** — gives each heading a short, predictable name so a contents list can link
  straight to it.

  Without this, most contents-list widgets invent their own names. Those names are unpredictable,
  they change whenever headings are added or reordered (so a shared link quietly stops working), and
  if your page shows two contents lists both widgets invent the **same** name — which can confuse
  browsers and break "jump to section" links.

  The names come from the heading text, so "What is DSCR?" becomes `what-is-dscr` — readable, and
  stable enough to share. Two headings with the same wording get `-2`, `-3` after them. A heading
  that already has a name keeps it, so anything you set by hand is safe. Main headings and their
  first two levels of sub-heading are covered.

  The FAQ block SyteOps adds to an article always carries its own stable name, whether or not this
  option is on.

- **Scroll wide tables** — puts each table in a box that scrolls sideways, so a wide comparison table
  stays inside the article column instead of running under a sidebar.

  A table nested inside another table is left in its parent's box. A table that already sits in a box
  that scrolls sideways (your theme's or your site's own) is left alone, so scroll boxes never nest.
  The box carries the class `syteops-table-scroll` and works with no stylesheet; style it in your theme
  if you want shadows or striping.

### Register a content source

1. In the **Content Sources** card, enter a **Source name** (for example, "Marketing CMS").
2. Choose an **Auth mode** — how the sending app proves each request is genuine:
   - **HMAC signature** (recommended) — the app signs every request with the secret.
   - **Bearer token** — the app sends the secret in an `Authorization` header.
   - **HMAC or bearer** — accept either.
   - **None (no verification)** — accept requests with no signature, token, or secret at all. Choose this only for a sender that can't sign; the unguessable Ingest URL becomes the only thing protecting the source, so treat that URL like a password.
3. *(Optional)* If the sending app supplies its own signing secret, expand the verification fields and paste it into **Verification secret** — leave it blank to have SyteOps generate one for you. You can also set a **custom signature header** here if the app signs with its own header name (for example, `X-Contentpen-Signature`). These fields are hidden when Auth mode is **None**.
4. Click **Add Source**.

What SyteOps shows next depends on how the secret was set:

- **SyteOps generated the secret** — a highlighted box labeled **Save this secret now — it is shown only once** displays the **Ingest URL** and the **Webhook secret**. Copy the secret and store it somewhere safe (a password manager, or the sending app's settings). If you ever lose it, use **Rotate Secret** on the source to generate a new one — the old secret stops working immediately.
- **You pasted your own secret, or chose None** — there's no secret to reveal (you already have it, or there isn't one), so the box shows just the **Ingest URL** and a **Done** button.

### Export and import a content source

You can copy a source's **setup** (name, mapping, custom fields, forwarding, and related settings) onto another WordPress site that also runs this plugin.

1. On the source card, click **Export**. Your browser downloads a JSON file. It does **not** include webhook secrets, assigned authors or reviewers, or already-ingested posts.
2. On the destination site, open **Content Sources** and click **Import**, then choose that file.
3. If a source with the same slug already exists, confirm overwrite. The destination keeps its own identity; a **new** webhook secret is issued (unless the source uses no verification). A forwarding credential you saved here stays, but it is sent only to the address you typed it for. Enter it again if the file brings another address.
4. Copy the new Ingest URL (and secret, when shown) into the sending app.

An imported mapping that was already approved stays live when it still maps at least one field.

### Point your app at the Ingest URL

Configure the sending application's webhook to POST its article as JSON to the source's **Ingest URL**. How it authenticates depends on the **Auth mode** you chose.

Some sending apps check the URL with GET or HEAD before the first POST. SyteOps answers those checks with a short "use POST" response and does not require a signature for them. Real article deliveries must still POST.

If you need to paste a signing secret or switch to a custom signature header after the source exists, expand **Settings** on the source card (Verification secret and Inbound signature header).

| Auth mode | What the app sends |
|---|---|
| **HMAC signature** | An `X-SyteOps-Signature` header (or your chosen custom header) in the form `t=<timestamp>,v1=<hex>`, signed with the secret. If your secret begins with `whsec_`, drop that prefix and sign with the remaining characters. |
| **Bearer token** | An `Authorization: Bearer <secret>` header using the **full** secret string, including any `whsec_` prefix. |
| **None** | Nothing extra — just the POST to the Ingest URL. SyteOps accepts it without any check, so keep the URL secret. |

You can copy the URL again at any time with **Copy URL** on the source card.

### Send a sample and approve the mapping

Before content flows automatically, SyteOps needs to learn how the app's JSON maps onto editor fields (title, body, excerpt, and so on).

1. Have the app send one article to the Ingest URL. SyteOps captures it and holds the source in a **pending** state — no draft is created yet. (You can also paste an example into the **Sample payload (JSON)** box on the source card.)
2. Click **Learn from Sample**. SyteOps proposes a **Field Mapping**, filling each row's **Path** (a location inside the payload), an optional **Transform**, and a **Confidence** score. You can hand-write or adjust any row yourself.
3. Click **Test with Sample** to preview what each field would receive.
4. When the mapping looks right, click **Approve Mapping**.

If a source doesn't send a summary, you don't have to map one. When an article arrives without an
excerpt, SyteOps writes a short summary of it and stores that as both the excerpt and the meta
description — otherwise WordPress falls back to the first words of the article, which for most
sources means the card repeats the opening heading. A summary already written for an article is
never replaced. And once an article exists, a source that maps an excerpt field of its own keeps
control of it: SyteOps fills the gap on the first delivery, then stops competing with the app
sending the article. Scheduled articles are left alone entirely.

This needs the **Content** AI area configured. Without it the excerpt is left empty for a reviewer
to write by hand; the **Generate with AI** button in the Review Portal uses the same AI area, so it
will not work either until that is set up.

Once approved, the source goes **active**: every future post to its Ingest URL becomes a Review Portal draft automatically, using the same mapping. Any field the mapping doesn't fill — because that particular delivery genuinely has no value at the mapped location — is simply left blank for the reviewer to complete. SyteOps only pauses (holds) the source when an entire delivery doesn't match the mapping at all, so one article missing a single field never blocks the ones behind it.

Categories and tags are not part of the mapping: SyteOps reads each incoming article and files it with AI under **exactly one** of your site's existing categories, using each category's **description** to decide which fits best, and adds up to **six** of your existing tags. It never creates a new category or tag — anything the AI names that your site does not already have is ignored. If the AI cannot name a usable category, the draft keeps the category WordPress gave it and the source's run log says why. "Uncategorized" is never chosen, and you can keep the AI away from other categories with the source's **Categories AI must not use** setting. Reviewers can adjust the choice in the Review Portal before publishing, and the source's **Target tag** (if set) is always added on top.

Because the AI uses each category's description, write a short description for every category on your site (**Posts → Categories**) saying what belongs in it.

The **Author** mapping row also has a **Default author** picker (the same list as in Settings). Use it when the mapped author is often blank or does not match a WordPress user. It stays in sync with the one in Settings, and like every other field on the card it is stored when you click **Save source**.

### Reprocess last payload

If a source's field mapping stops matching what the sending app is actually delivering — for example, the app changes its JSON structure — SyteOps holds further deliveries rather than creating incomplete drafts from them, and (if the "Source held" email is switched on) alerts the site admin. Once you've fixed and re-approved the mapping, you don't have to wait for the app to send another article to confirm it worked:

- **From the source card** — a **Reprocess Last Payload** button appears whenever SyteOps has a remembered payload for that source (see [Visual payload mapper](#visual-payload-mapper) below) and it isn't too large to replay. Click it to run that payload through the corrected mapping and create the draft right away.
- **Right after approving a mapping** — clicking **Approve Mapping** offers to reprocess the last captured payload immediately, so you can confirm the fix worked without leaving the page.
- **From the Log** — a held row's **Reprocess** button (see [Log](#log) above) does the same thing from the run history.

Each reprocessed draft is recorded in the run history as a **manual** trigger, separate from the automatic deliveries the source normally receives.

:::warning Reprocessing an already-active source overwrites the existing draft

Reprocessing a **held** or never-approved source is the low-risk case — there's no draft yet, so the replay simply creates one.

If the source is already **active**, its last payload has already become a draft (or a published post), and replaying it writes over that draft: any edits made since are replaced, the AI re-reads the article and re-picks categories and tags, and — with the default **Replace** taxonomy mode — categories and tags a reviewer curated by hand can be swapped for the new AI suggestions. Because of that, SyteOps asks you to confirm before reprocessing an active source. Published posts are protected separately: unless the source is set to overwrite, a replay leaves live content untouched.

:::

### Visual payload mapper

Instead of typing a **Path** into a mapping row by hand, you can point and click.

Every source has a sticky **Payload** panel on its card that shows a real payload as a clickable tree:

- If the source has received content before, the panel shows the **last payload it received** — SyteOps automatically remembers the most recent one for each source. This is visible only to you in the SyteOps admin; it's never exposed anywhere public.
- If the source hasn't received anything yet, paste an example into the **Sample payload (JSON)** box and the panel shows that instead.

To map a field visually, use whichever is quicker:

- **Dropdown (fastest):** click into the **Path** box for the field you want to map (in **Field Mapping** or a **FlowMattic config variable** — see below). A dropdown of every path in the current payload appears right there — start typing to filter it, then click a row (or use the arrow keys and Enter) to fill it in.
- **Tree:** click into the **Path** box, then in the sticky **Payload** panel click through the tree to find the value you want and click it.

Either way, SyteOps fills in the *location* of the value you picked, not the value itself. That means the mapping keeps working correctly on every future payload, even though the specific text you saw was only ever from one example — nothing is frozen to that one sample.

**Clearing remembered payloads.** Each source's Payload panel has a **Clear** button that forgets just that source's last payload. To forget them all at once, use **Delete All Captured Payloads** at the top of the Content Sources page (it appears once at least one source has a remembered payload).

### Saving a source

Each source card has one **Save source** button. It stays pinned to the bottom of the window while you scroll through the card, and one click saves everything on the card together: **Settings**, **Custom Fields**, **FlowMattic Config Variables**, **Forward to Workflow** and, where it is shown, **Modify Images with AI**.

The line next to the button tells you where you stand: **Unsaved changes** as soon as you edit anything, **Saving…** while the request is out, then **Saved**.

- **Field mapping is separate.** Editing a path or a transform is not an unsaved change; **Approve Mapping** applies it.
- **Nothing is half saved.** If the save is refused — for example, you switch **Auth mode** away from **None** without a verification secret — nothing on the card is stored. The line says why, and the fields to fix are outlined.
- **Rows that cannot be saved are pointed out.** A custom field or variable whose key is not valid, or repeats another row, is not stored. Everything else is, the line says so, and those rows are outlined until you fix or remove them and save again.
- **Leaving asks first.** With unsaved changes on any card, SyteOps asks before you close the page, and before a button that reloads it (**Enable**/**Disable**, **Delete**, **Approve Mapping**, **Reprocess Last Payload**, **Clear**, and **I Have Saved It** after a new secret).
- After a save that changes custom fields or stores a secret, the page reloads so the mapping table and the secret's status are current. The line still reads **Saved** when it comes back.

### Per-source settings

Expand **Settings** on a source card to control:

| Setting | What it does |
|---|---|
| **Source name** | The label shown for this source. |
| **Default author** | The WordPress user credited when the mapped author is blank or does not match a user. Tick **Always use this author** to override whatever the payload suggests. The same picker also sits under the Author mapping row. |
| **Default post status** | **Draft** or **Publish**. This is set here only — the incoming payload can never publish content on its own. |
| **Auth mode** | Change the accepted authentication style (**HMAC**, **Bearer**, **HMAC or bearer**, or **None**). |
| **Verification secret** | Paste a new secret to replace the current one (for example, when the sending app rotates its own key). Leave it blank to keep the existing secret — for security it's never shown here, only a **(configured)** or **(not set)** indicator. Ignored when Auth mode is **None**. |
| **Inbound signature header** | Whether the sender signs with the standard `X-SyteOps-Signature` header or a custom header name of your choosing. |

Use **Rotate Secret** to have SyteOps generate a brand-new secret (and reveal it once), **Verification secret** to paste one the sender gave you, **Disable** to pause a source without deleting it, and **Delete** to remove it permanently.

### Choose where drafts land

By default, every source's drafts are created as regular **Posts**. You can point a source somewhere else instead — either when you register it, or later from its card.

- **Send into an existing content type** — Expand **Settings** on the source's card and choose from **Land drafts into**: Posts, Pages, or any other content type already on your site (including a type created by another content source).
- **Define a brand-new content type** — When registering the source, set **Land drafts into** to **Define a new type**, then fill in:

| Field | What it does |
|---|---|
| **Singular name / Plural name** | What the content type is called (for example "Listing" / "Listings"). |
| **Supports** | Which editing features it has: Title, Content editor, Excerpt, Featured image, Custom fields, Author. |
| **Taxonomies** | Whether it uses Categories, Tags, or both. |

SyteOps creates the content type for you, and every draft from this source lands there from then on. A new type's name, supported features, and taxonomies are locked in when the source is created and can't be changed afterward, so plan them before you register the source. (You can still switch the source to a different **existing** content type later from its card — only defining a brand-new type is a one-time choice.)

### Add custom fields

If a source's articles carry information beyond the standard title, body, and excerpt — a SKU, a price, a source URL — expand **Custom Fields (Post Meta)** on its card and add one row per field:

| Column | What it does |
|---|---|
| **Field key** | A short internal name (lowercase letters, numbers, underscores). |
| **Label** | The friendly name shown in the mapping table. |
| **Type** | How the value is handled: Text, Text area, Number, Yes/No, URL, or Date. |

Click **Add Field** for each one you need, then **Save source**. Every field you define shows up as its own row in **Field Mapping**, so you can point it at the right location in the incoming payload just like the built-in fields. Once mapped, the values are saved as custom fields (post meta) on the draft.

### FlowMattic config variables

Expand **FlowMattic Config Variables** on a source's card to define named values that automations can read for that specific source — a brand name, a campaign id, a routing tag, or anything else your workflows need.

1. Enter a **Key** (lowercase letters, numbers, and underscores) and a **Value**.
2. SyteOps shows the resulting **FlowMattic variable** name next to each entry — copy that exact name to reference it in your FlowMattic workflows.
3. Click **Add Variable** for each one you need, then **Save source**.

Because each source's variables are named after that source, two sources can use the same key (for example, both defining a `brand` value) without colliding.

### Dynamic FlowMattic variables

Each FlowMattic config variable row has a **Source** setting, so its value can either stay fixed or change with every article:

- **Static** — a value you type once, same as above. Good for things that never change, like a brand name or a routing tag.
- **From payload** — instead of typing a value, use the payload picker (the same clickable tree described in [Visual payload mapper](#visual-payload-mapper)) to choose where in each incoming article the value should come from. SyteOps resolves it fresh for every article as it arrives, so something like a campaign id or a source URL that's different on every article stays accurate automatically — no manual updates needed.

**From payload** variables are only useful once they're actually sent somewhere, so they travel along with each mapped article to your **Forward to Workflow** webhook (see below) — one resolved value per article, per variable. Because of that, **From payload** requires **Forward to Workflow** to be turned on for the source. A **Static** variable doesn't have that requirement — it works whether or not forwarding is enabled.

### Forward to a workflow

Expand **Forward to Workflow** on a source's card to also send each mapped article to a FlowMattic workflow webhook, in addition to creating the Review Portal draft.

1. Turn on **Enable forwarding**.
2. Enter the **Workflow webhook URL** from FlowMattic.
3. Pick an **Auth mode** — **None**, **Bearer token**, **Basic auth**, or **Bearer + Basic** — to match what the workflow expects, and enter the matching **Auth secret** (leave it blank to keep whatever secret is already saved).
4. Click **Save source**.

If you change the address to another host, enter the **Auth secret** again. Until you do, nothing is sent to the new address, and the card and the **Log** say so. Putting the old address back works without typing. An address on a private network, or one that cannot be found, is not saved; a workflow on this same site is fine.

With any **Auth mode** other than **None**, nothing is sent while the **Auth secret** is missing or cannot be read. The draft is still created, and the **Log** says to type the secret. If the workflow needs no sign-in, choose **None**.

Forwarding is optional and never gets in the way: SyteOps always creates the Review Portal draft first, then sends a copy of the mapped content to your workflow in the background. A slow or unreachable workflow endpoint never delays or blocks the draft.

## Listing image

Blog and archive cards force pictures into a fixed shape and still download the full-size file. **Listing image** crops a card-sized copy so those cards do not stretch or clip the original. Article pages keep the original.

You will find it on the **Content Pipelines** tab, under **Images → Article Images → Listing image**. The model that repairs a watermark is chosen under **AI Models → Image Generation**.

### Setting it up

1. Turn on **Crop a copy for listings**.
2. Set the **Card size**. Measure your card and double it for retina screens. If a card is 410 by 308 pixels, enter **820** by **616**. Smaller pictures are not stretched.
3. Choose **Keep this part**. For a corner watermark, crop the opposite side — or use **Remove a watermark** below.
4. Decide **Which pictures get a copy** and **When copies are made** (below).
5. Save.

### Choosing what gets a copy, and when

Two settings decide how much work — and, with **Remove a watermark** on, how much spending — SyteOps
does on its own. Both start switched on.

**Which pictures get a copy → Featured images only.** A post's featured image is the one a card
shows. Pictures inside the article body never appear on a card, so cropping them buys nothing, and
with the watermark repair on it costs a picture request each. Turn this off if you also choose the
listing size by hand for images inside articles.

It applies wherever SyteOps works out a post's pictures for you: **Reprocess Images** in the review
portal, **Rebuild Copies for Chosen Posts**, and **Rebuild Listing Copies**. It does not override a file you
pick by name in the media library — that is you asking for that exact picture.

Deleting is never narrowed. **Delete Listing Copies** and **Delete Copies for Chosen Posts** still reach every
copy a post has, including ones made before you switched this on. Otherwise those files would have
nothing left that could remove them.

**When copies are made → Only rebuild existing pictures when I ask.** Visits to your blog and archive
pages will not remake copies on their own. This is the setting that stops a surprise bill: with the
watermark repair on, every copy an unattended page view remakes is another picture request, a few per
visit, so deleting your copies and then loading the blog page a handful of times can quietly repair —
and re-charge for — the whole first page.

Two things still happen on their own, because neither is unbounded and both are how new work stays
correct:

- WordPress crops every **new upload** to the card size itself. That has always been WordPress's job,
  not SyteOps', and it costs nothing.
- Setting a **featured image** on an article queues that one picture's watermark repair. It is one
  request, caused by you publishing, not by traffic — and without it every article you publish from
  now on would keep its watermark on the card while your older ones did not. This includes a
  reviewer swapping the featured image for a new version in the review portal: the replacement is
  cropped and repaired exactly like the picture it replaced, and neither setting on this page
  changes that.

Swapping a picture **inside the article body** is the one case that waits. The replacement is
cropped to the card size by WordPress straight away, but its watermark is only removed the next time
that picture is rebuilt — with **Rebuild Copies for Chosen Posts**, or with this setting switched off. Body
pictures are not what a card shows, so there is usually nothing to do.

The trade is that changing the card size, the crop, or the repair settings no longer fixes existing
pictures by itself. SyteOps tells you when that has happened: save a change that affects how copies
are cropped or repaired, and a note appears under the buttons saying how many copies were made with
your previous settings, with **Rebuild Listing Copies** beside it. You can also rebuild a handful of
articles instead with **Rebuild Copies for Chosen Posts**.

The note only appears when a change actually reached the pictures. Saving the panel after editing
something else — including the two settings on this page, which decide *which* pictures get a copy
rather than what they look like — leaves it alone. Turn this setting off to go back to copies being
remade as pages are visited.

### Removing a watermark

Cropping a watermark out of frame costs you a quarter of every picture. If you would rather keep the
whole composition, SyteOps can repair the corner on the cropped copy instead, so the watermark is gone
and the framing is untouched.

The article page, the media library and social previews all keep the watermark. Only the card loses
it, so your branding still appears wherever the picture is seen at full size.

**This is done by SyteHero's image AI**, which reconstructs what the background behind the watermark
should look like. It repaints only the area you mark and cannot alter the rest of the picture.
**Crop a copy for listings** must be on first — the watermark controls stay gray until it is. Without
SyteHero installed and an image AI key saved in it, the setting is switched off and tells you what is
missing.

1. Turn on **Remove a watermark**.
2. Choose **Where the watermark sits** — which corner of the picture carries it.
3. Set the **Area to repair**. Leave a little room around the watermark — the default allows for
   this, and a box sized tightly to the logo tends to leave its top edge behind.
4. If more than one image API is connected in SyteHero, choose **Image API** under **Image Generation**. With only one connected,
   that row stays hidden. API keys stay in SyteHero either way — SyteOps does not store them.
5. Choose a **Repair model** under **Image Generation**. The list is only the models that repaint a marked area and leave every
   pixel outside it untouched. Models that redraw the whole picture are not offered. A cost line
   under the list names the per-picture estimate when SyteHero can provide one.
6. **Seed** appears only when the chosen model supports it under **Image Generation**. `0` lets the model pick at random; any
   other number makes the same repair repeatable.
7. Save, then look at a few cards.

**When a repair is refused.** SyteOps checks the result against the picture around it before using it.
If the repair does not belong there — a flat block of color where the corner should continue, or a
patch much blurrier than its surroundings — it is thrown away and the card keeps the original photo.
A picture that has no watermark is normally refused this way, so it is checked once and then left
alone rather than being altered and charged for on every pass.

**You are told when it happens.** A rebuild used to report success whenever the cropped copy was
written, which it is even when the repair itself did not happen — so a card could come back with its
watermark still on it and nothing on screen said why. Now the rebuild window names the reason, and the
Media Library has a **Listing copy** column showing the same thing after you close it:

- **Repair declined — retrying.** The image service timed out, errored, or refused the request.
  SyteOps tries once more on its own; nothing to do.
- **Repair declined.** Either the safety check above rejected the result, or something needs your
  attention — no image API key saved in SyteHero, a repair model that cannot repaint a marked area, a
  picture in a format that cannot be repaired. The message says which.

**Repair anyway.** When the safety check was what stopped it — and only then — a **Repair anyway**
link appears beside that picture in the Media Library. It asks you to confirm, then runs the repair once
more and uses whatever comes back without checking it. That is another image request, and the check exists because a bad
result reaches every visitor, so look at the card afterwards. The permission is spent on that one
repair: the check is back on for the next.

**Already-repaired pictures.** Turning this on, or updating SyteOps after a repair already ran, does
not rebuild pictures that already have a cropped copy. Use **Reprocess** (below) on those so they
pick up the current repair.

Changing the model or seed later rebuilds the cropped copies, which is another image request per
picture. Saving the rest of this panel without changing those choices does not.

**Watching what it costs.** The balances popup in the top right of the SyteOps screens lists your AI
providers, and with SyteHero installed it also shows the balance of the image API these repairs are
charged to — so you can check it before starting a rebuild rather than afterwards.

**What it costs.** Each picture is one image request against your own SyteHero balance, charged once
per picture rather than once per visit — a card that has been repaired stays repaired. Repairs happen
in the background, so a card may show its original crop for a minute after you turn this on, and a
busy archive warms up over a few page loads rather than all at once.

It is off unless you turn it on, because only you know what your pictures look like and what you are
willing to spend. With it on you can set **Keep this part** back to centered and keep the full
composition.

### Using it on listing pages automatically

Turning on **Use it on listing pages automatically** uses the cropped copy on blog, archive, and search pages. Article pages keep the original.

This covers themes two different ways. Most themes render cards through WordPress's featured-image function; those are handled directly. For a theme that builds cards some other way — or asks for an exact pixel size, which no theme setting can redirect — the cropped copy is supplied by recognizing the article's featured image.

It is off unless you turn it on, because it changes what live pages render.

### Where cards use this copy

The settings screen reports whether listing cards on the pages it has checked are using the cropped copy. Visit your blog, home, or an archive page once, then reload the settings screen.

This reading only appears while **Crop a copy for listings** is on. With it off there is no cropped copy for a card to be using, so the whole reading is hidden rather than left standing with nothing to say. Switch it back on and save, then reload the screen to see the reading again.

- **Not checked yet.** No listing page has been seen. Visit one and come back.
- **Using the cropped copy.** The pages checked are serving the cropped copy. If automatic use is on, leftover theme sizes (for example Thumbnail on the blog page) are a note, not a warning — visitors already see the cropped copy. You can still point those pages at the listing size in the theme if you want them to keep working with automatic use off.
- **Not using the cropped copy yet.** Automatic use is off, and those pages asked for a different size. Turn automatic use on, or set those pages to the listing size in your theme.
- **Some listing pages use it; others do not.** Automatic use is off, and only some checked pages are on the listing size. The note names both.

Home page is the front of the site. Blog page is the posts list — often `/blog/`.

On Blocksy the theme setting is **Customizer → Blog → post card → Featured Image → Image Size**. If you used 820 × 616, the card's ratio is 4/3.

The message calls out one case separately, naming the page it means: a card asking for an exact pixel size rather than a named one. There is no theme setting to change in that situation, because there is no size name to point anywhere — so if **Use it on listing pages automatically** is on, SyteOps supplies the cropped copy there itself and the message says so. With it off, the message tells you that turning it on covers the case. Either way, if those pixels happen to match your card size above, SyteOps counts it as working and says so.

### When your theme expects a different shape

Because a fixed pixel request states the shape your theme is expecting, SyteOps can compare it against the card size you entered. When the two disagree it says so, naming both — for example a theme asking for 1920 × 1080 (1.78:1) against a card set to 820 × 616 (1.33:1).

This matters because the shapes have to agree. If they do not, the browser crops or letterboxes the copy you just arranged to have cropped correctly, and the card looks wrong for a reason nothing else on the screen would explain. Fix it from whichever end you prefer: change the card size here to match your theme, or change the card's ratio in your theme to match the size you entered.

The warning only appears when there is a real disagreement. The same shape at a different size — 410 × 308 against a card of 820 × 616 — is exactly what you get by following the advice to double your measurement, so it is not flagged. And a theme asking for a named size is never flagged, because a name says nothing about shape.

A few things worth knowing about the reading:

- **It reports what it saw, not a verdict on your site.** It can only tell you about pages it managed to watch, so "using the cropped copy" does not mean every template is wired — only those it checked.
- **Some themes cannot be followed.** A featured post above the grid, a recent-posts widget, or a page builder that prepares its images in advance can all hide the real card request. On those themes the reading may name the wrong page or stay quiet. SyteOps errs toward saying the cropped copy is not in use rather than claiming success it cannot back up — so if you see that on a site you believe is set up correctly, check the theme setting directly.
- **It updates itself.** Once you fix your theme and load the page again, the reading changes. It does not need clearing, and there is nothing to reset.
- **Only blog posts count.** Product, portfolio and other custom content types are laid out by their own plugin rather than by your blog card setting, so they are left out — naming them here would send you looking for a setting that does not exist.
- **A static front page is watched as "on your home page".** If your home page shows latest posts (for example in a Query Loop), load that page once so the reading can record what size those cards asked for.

SyteOps never changes a theme setting for you. It only reads your pages and reports what it saw.

### Using the same cropped copy elsewhere

The listing size is a normal WordPress image size, so once it is switched on you can choose it anywhere WordPress offers you a size. Look for it by the name shown on the settings screen — it appears in:

- Your theme's blog or archive card image size — the setting the reading above is about.
- The **Image** block in the editor, under **Image size**.
- The media picker, under **Attachment display settings**.
- Any related-posts or recent-posts block that lets you choose an image size.
- Related-post and post-grid cards **below an article** also use this copy when **Use the listing size on blog and archive cards** is on — the article's own featured image stays the full original.

Wherever you choose it, it is the same file — cropped once and reused, watermark repair included.

### Rebuilding one picture

Sometimes a single picture comes out wrong: the repaired corner looks smudged, a leftover logo
fragment sits on the true rim, or the repair could not run at the moment it was tried. SyteOps
records that attempt so it does not keep retrying and charging you for the same failure — which also
means it will not try again on its own.

**Reprocess** is how you ask it to. It forgets the previous failed attempt and starts over, keeping the current cropped copy on cards until the new one is ready.

- **In the Review Portal**, the **Reprocess Images** button beside the publish bar does this for the article's featured image — and, if you switched **Featured images only** off, every picture it imported as well.
- **In your media library**, each picture has a **Reprocess listing image** link in its row, and you can select several and use **Reprocess listing image** from the bulk actions menu.

A progress window shows a spinner and one picture at a time while that image rebuilds. Reload the listing page when it finishes so cached copies update. If you close the window before every picture is done, remaining work continues in the background. With **Only rebuild existing pictures when I ask** turned off, unattended archive visits also prepare listing copies in the background the first time a page asks for them.

It also gives a picture still named after its file a real name, taken from the article it belongs to.

### Before you rename a picture

Giving a picture a better file name is easy to ask for and hard to undo. The old web address stops
working the moment the file moves, and anything still pointing at it — a page you wrote last year, a
widget, a page-builder layout, another site linking to your image — breaks quietly.

So SyteOps starts with a report instead of a rename. In your media library, each picture has an **SEO
rename: impact report** link in its row, and you can tick up to ten pictures and run the same report
from the bulk actions menu. Only administrators see it.

The report tells you the name it would give the picture, lists every place the current name is used,
says what changing each one would take, and finishes with a plain list of what it cannot promise to
fix: other sites linking to your image, copies held by caches and content networks, and addresses
written into your theme's own files.

**Nothing is renamed by the report.** It is a plan you read before deciding.

### Renaming the picture

Under each picture the report says it can handle, there is an **Execute Rename** button with a tick
box beside it. Nothing happens until you tick the box: the button on its own does nothing, and so
does a link anyone sends you.

When you confirm, SyteOps runs the report again from scratch — the plan you read is a snapshot, and
the site is live — and only then renames. **The old files stay on the site for 30 days** and the old
addresses redirect to the new ones, so a page you missed, a cached copy or another site linking to
your image keeps showing the picture instead of breaking. After 30 days the old files are tidied away
and the redirect keeps answering. Caches SyteOps can reach are cleared straight away.

If any part of your own content cannot be rewritten, the whole rename is undone and nothing is left
half-changed. Where the report said someone has to decide — a search that ran out of room, a setting
stored as a structured record, a row in another plugin's table — that decision gets its own tick box
and the rename is refused until you tick it. One case cannot be ticked at all: when the media
registry reports the picture as in use, renaming it could get the file deleted as unused, so SyteOps
will not do it from here.

You can rename up to ten pictures in one go, and only administrators can do it.

### Existing pictures

With **Only rebuild existing pictures when I ask** on — the default — pictures already in your media
library are left alone until you ask for them, with **Rebuild Listing Copies** or **Rebuild selected
posts**. Cards that have no copy yet show your theme's usual image in the meantime.

**Rebuild Listing Copies** covers pictures that have no copy yet as well as ones that do, so it is
how you get started on a library that predates the feature — and how you get copies back after
deleting them.

Turn that setting off and the older behavior returns: pictures are cropped the first time a listing
asks for them, a handful per page view, and reused from then on. A site with ten pictures and a site
with ten thousand then behave identically — there is no batch job to start and nothing to wait for.

If you later change the size or the part you keep, existing copies are replaced on the next rebuild —
or, with that setting off, the next time each one is shown. A picture is only ever cropped when it is at least as large as your card in **both** directions — so a wide, short banner is left alone even though it is not "small", because cropping it to a taller shape would mean stretching it. Those cards keep behaving exactly as they do now. Vector images (SVG) are always left alone too, since they resize by themselves.

If a picture was uploaded at a very large size, WordPress keeps a full-resolution copy of it alongside the one it normally uses. SyteOps will fall back to that copy when your card size is larger than the everyday one — so asking for a big card still works. The one exception is a photo that carries rotation information from a camera or phone: those are skipped rather than risk cropping a portrait photo sideways.

With **Remove a watermark** off, copies are a plain crop with nothing to pay for. If you also turn **Only rebuild existing pictures when I ask** off, they are made a handful per page view rather than all at once, so the first few visits to a large archive warm it up gradually. Cards still waiting for a first crop show the full-size picture in the meantime.

Turning **Remove a watermark** off does **not** delete listing copies that already exist. Cards that already use the listing size keep showing the repaired corner until you delete those copies (see below). Waiting for a page view will not restore the original photo.

With **Remove a watermark** on, the cropped copy is prepared in the background together with the repair — listing pages keep your theme's usual image until that repaired file exists. With **Only rebuild existing pictures when I ask** on, that background work happens for a newly uploaded featured image but not for pictures already in your library; use **Rebuild** for those. **Use the listing size on blog and archive cards** stays gray until **Crop a copy for listings** is on, so it cannot look like it works on its own.

### Delete or rebuild every listing copy

On **Content Pipelines → Images**, the listing-image block has two site-wide actions (SyteOps administrators only):

- **Delete Listing Copies** removes every listing-size file. Cards go back to the original photo (logo included). Article pages are unchanged — they never used this copy.
- **Rebuild Listing Copies** makes new card-sized files from the original using the settings currently on that card. If **Remove a watermark** is still on, confirm first: this bills the image-AI repair again for each picture. If it is off, you get a plain crop and the logo is kept.

A progress window shows one picture at a time, the same way **Reprocess** does in the media library. After either action, reload the listing to see the new copies. Each rebuild is saved under its own filename, so browsers and CDNs pick it up on their own — there is nothing to purge.

If you turn **Remove a watermark** off and save while listing copies still exist, the card offers **Delete Listing Copies** with the count so you do not have to hunt for the buttons. Saving never deletes files on its own.

### Delete or rebuild only the posts you pick

Most of the time only one or two cards look wrong, and acting on the whole library to fix them is heavy-handed — and, for a rebuild with **Remove a watermark** on, expensive. **Delete Copies for Chosen Posts** and **Rebuild Copies for Chosen Posts** on the same card each open a list of your posts so you can choose.

Each row shows the date, the title, and how many card pictures that post has alongside how many already have a rebuilt copy. Drafts and scheduled posts are listed too, so you can fix a card before the article goes out.

- Type in the search box to narrow the list by title, and use **Load More** to go further back.
- Ticks are remembered while you search, so you can gather posts from several searches before starting.
- The line above the buttons keeps a running count of what you have selected.
- Each button confirms with the exact number before anything happens.

Only the pictures belonging to the posts you picked are touched. For a rebuild that is their featured
image, plus any pictures SyteOps imported into the article if you switched **Featured images only**
off. A delete always reaches every copy those posts have. Everything else is left alone.

Because the two act on different pictures, the list itself differs: a post whose only pictures are
inside the article body has nothing to rebuild, so it is offered when you are deleting and not when
you are rebuilding.

**Rebuild Copies for Chosen Posts** remakes those pictures from the original using the settings on the card, then shows the same progress window as the site-wide rebuild. A post marked **no copy yet** has none — often because an earlier rebuild failed — and picking it is how you get SyteOps to try again. There is a limit of 50 pictures per rebuild; past that, **Rebuild Selected** switches off until you deselect some posts.

**Delete Copies for Chosen Posts** removes those posts' listing copies so their cards go back to the original photo, logo included. It is quick and there is no 50-picture limit — so putting a season of articles back the way they were does not mean deleting every copy on the site. Here a post marked **no copy yet** has nothing to remove, so its row is grayed out and cannot be ticked, and the running count is of copies to delete rather than pictures. The count in the confirmation is the number of copies that will actually go.

With **Only rebuild existing pictures when I ask** on — the default — deleting is free and it sticks: no visit to your blog or archive pages remakes those copies. (Setting an article's featured image again still prepares that one picture, as it always does for new articles.) If you have turned that setting off, SyteOps prepares a fresh copy the next time someone views those cards, and while **Remove a watermark** is also on, preparing each of those copies is a paid call. The confirmation tells you which of the three situations you are in before anything is deleted, so read it if you are not sure.

### If you turn it off again

Switching **Crop a copy for listings** off stops SyteOps preparing any more copies, but it does not remove the ones already made — and your theme may still be set to ask for that size. WordPress will keep handing cards the copy it already has, while pictures added from then on have none and fall back to a larger file. The result is a mix of sizes across your cards.

**Delete Listing Copies** is the immediate revert: cards request the original (or your theme's other size) as soon as those files are gone. Then change your theme's blog card back to whichever image size it used before if you do not want it asking for the listing size again.

Order matters. Deleting copies while **Crop a copy for listings** is still on is temporary — SyteOps prepares a fresh copy the next time a visitor loads a page asking for that size, and with **Remove a watermark** on that fresh copy is a paid call. Switch the setting off first, then delete, and the copies stay gone at no cost. The same applies to **Delete Copies for Chosen Posts**.

Turning off **Use the listing size on blog and archive cards** only stops automatic substitution. If the theme itself is saved as the listing size, cards still request the remixed file until you delete those copies or change the theme setting.
