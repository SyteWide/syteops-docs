---
sidebar_position: 2
title: Configuration
description: Settings reference for all SyteOps options, defaults, and what they control.
---

# Configuration Reference

This document covers the key settings available in SyteOps and their effects.

## Finding your way

The settings tabs and the sidebar list the same screens in the same order, under the same names. Under a tab's title, **On This Page** links to each card on that screen. **Content Pipelines** opens as a page of its own: it shows no settings tab bar, and its view pills are its tabs.

## Saving settings

Most settings tabs have one Save button at the bottom of the page, named for what it saves (for example **Save Site settings**). It saves the open tab only.

- A tab with unsaved changes shows a dot. Switching tabs, or saving while another tab has unsaved changes, asks first.
- Leaving or reloading the page with unsaved changes also asks first.

The **Backup** tab hides that footer: it uses its own backup and restore actions. People are managed on [Roles & Users](../features/user-management), where each person card has its own Save.

Admin connection and domain buttons say what they save, rather than a generic Save.

Whatever brand color you set on the **Site** tab, admin buttons, heading bars, and role badges on user cards pick **black or white text** from your brand color so the label stays readable.

## Admin Tab

The Admin tab is the primary configuration surface. Its cards, in order: **Access**, **Licensing & Updates**, **Modules**, **Features**, **Advanced**, **Uninstall** and **Danger Zone**.

### Access

Who is a SyteOps Admin, which plugins are restricted, whether plain administrators see the Roles & Users menu, the All Settings screen restriction and (when the White Label integration is on) the white-label names.

### Licensing & Updates

The product license, the Management Server Connection and the source of plugin updates.

### Modules

Toggle modules ON/OFF. Modules must be uploaded as ZIP packages before they can be enabled. When toggled OFF, FlowMattic variables are cleaned up but all settings data is preserved for easy re-activation.

### Configuration Management

- **Export Master** — Export all settings as a master configuration file
- **Export Scoped** — Export settings for a specific tab or area
- **Import** — Import a configuration file (master or scoped)
- **Full Backup** — Create a complete ZIP backup including all settings, module data, and licensing records (keys, tokens and passwords are never included)

### Features

The **Portal Documents** switch and its email notifications. Only a SyteOps Admin sees this card. See [Portal Documents](../features/documents).

### Advanced

- **Debug Mode** — Enables the Debug Tool and structured logs under wp-content. Required for destructive wipes.
- **Label FlowMattic variables with a description** — Off by default. When on, every variable the plugin writes carries a short "… Setting/Variable" label in FlowMattic's Variables screen. Leaving it off keeps that Description column blank so the list is easier to scan. Only these auto-generated labels are added or removed — any description you wrote yourself is left alone.
- **REST API Restriction** — See [REST API Restriction](../features/rest-api-restriction)
- **Manage API Key** — See [Manage API](../features/manage-api)
- **Run This Site as a License Server** — A closed section; see [Server Connections](../features/server-connections). Not shown once Server Mode is on.

### Uninstall and Danger Zone

**Uninstall** chooses what deleting the plugin does with FlowMattic variables. **Danger Zone** holds **Reset All Settings**.

## Roles & Users

**SyteOps → Roles & Users** is where people are managed (there is no Users settings tab; its old address forwards there). The **Site** tab only shows who holds each contact role, with a link to it. Manage users with 31+ fields per user:
- Identity (name, email, phone)
- Contact information
- CRM IDs (15 supported CRM systems)
- Profile pictures
- Role assignments
- Module data (when modules are enabled)

### System Roles

Single-assignment roles (only one user per role):

| Role | Purpose |
|---|---|
| Site Owner | Primary site owner/administrator |
| Technical Contact | Primary technical contact |
| Marketing Contact | Primary marketing contact |

### Custom Roles

User-defined roles with flexible assignment. See [User Management](../features/user-management).

## CRM Tab

Centralized CRM system configuration. See [CRM Management](../features/crm).

- CRM count selector (0–15 systems)
- Per-CRM fields: name, code, URL, admin-only flag, encrypted API credentials
- Platform selection: Primary Communication Platform, Primary Booking Platform
- CRM Variables (RSVS) are on the [Variables tab](#variables-tab)

## Site Tab

Named **General** before. Its cards, in order:

### Business profile

This is where you tell SyteOps who your business is. These fields become part of your site's shared business identity, used across automations, the Review Portal and (where applicable) AI-facing surfaces.

- **Company Name** and **Agency Name**. The agency name is filled in for you: it follows the company name, or reads "Multiple Agencies" when you turn on **Is Marketing/Tech handled by another agency?**
- **Company Address**: Street Address 1 and 2, City, State, **Zip / Postal Code** and **Country**. International postal formats are accepted, so UK, Canadian, Japanese and other non-US codes save exactly as you type them.
- **About the Business**:
  - **Description**: one or two sentences about what the business does. This feeds single-line AI surfaces, so keep it short; line breaks are collapsed on save.
  - **Entity Type**: Organization, or Person for a personal brand. Leave it unset if you'd rather not specify.
  - **Business Hours**: free text, e.g. `Mo-Fr 09:00-17:00`.
- **Time Zone**, the Ticketing, Portal and Site Monitor addresses, and **Contacts** (who holds each contact role, with a link to Roles & Users).

### Branding

- **Wide logo** (login screen and person hub), its link, and **Box logo** (admin area, and review cards with no picture).
- **Email and portal logo**: used by emails, the Review Portal and My Portal.
- Colors, each with a picker: **Dark brand color** (portal headers, email header text), **Button color** (emails and portal buttons), **Accent color**, **Warning color** and **Heading text color**.
- **Advanced Email Look** (closed until you open it): button, link, text and footer settings for emails only. See [Callbacks](../features/callbacks).
- **Overrides** (closed, read only): the logo, colors and Reply-To each surface uses right now, what each falls back to, and a link to the screen that changes it.

### Email sending

- **Send Transactional Emails From**: the address SyteOps emails come from. Leave it blank to use `noreply@` your site's domain.
- **Default Reply-To Address**: where replies go for any SyteOps email whose feature has no Reply-To of its own (Leads, Review Portal and Newsletters each have one). Blank keeps replies going to the sending address.
- **Add Site Name to Email Subjects**: on by default. Prefixes every SyteOps email subject with `[Your Site Name]`, so a mailbox that receives mail from more than one site can tell at a glance which one an email is about. Turn it off to leave subjects exactly as each email already builds them.
- Every SyteOps email also shows your site's name as the sender rather than a generic fallback, and Review Portal mail about the same article threads together in your inbox instead of arriving as unrelated messages.

### Links

Home Page, Blog, Facebook, Instagram, TikTok, YouTube, **LinkedIn**, **X (Twitter)**, Trustily, Proof of Insurance, Image Storage, the map address prefixes and five custom links.

### Environment

**Production** or **Staging**. Staging asks search engines to stay away and shows a red admin theme, so use it only on a test copy.

### Where this is used

- **FlowMattic automation variables**: the profile and link fields sync to FlowMattic variables your workflows can reference, so a change here reaches your automations automatically.
- **Review Portal Branding**: if a reviewer's branding override doesn't set its own company name, the Review Portal falls back to the Company Name set here.
- **Answer-engine publishing (LLMS Amplifier)**: if the LLMS Amplifier integration is installed and active, your business profile (name, description, entity type, logo, address, social links and hours) can be published into Amplifier's own AI index file, so AI agents reading it learn who the site belongs to. This is a separate on/off switch under **Content Pipelines → Answer Engine → Answer-Engine Publishing → "Business identity in the LLMS Amplifier index."** Anything already configured directly in LLMS Amplifier's own settings always takes priority; SyteOps only fills in what's missing.
- **Contact emails and phone numbers are never published** by any of the above. They are excluded from this shared identity and stay private however these settings are configured.

## Integrations Tab

- Integration toggles (enable/disable individual integrations)
- Team communication (Slack)
- Booking platform integration (Fluent Booking)
- Code injection textareas with CodeMirror syntax highlighting

## Systems/API Tab

A per-integration configuration surface organized as collapsible cards — one card per integration or feature that needs credentials, endpoints, or AI configuration. Cards only appear for integrations that are currently toggled ON, so the page stays focused on what you're actually using.

Each card contains sections:

- **Credentials / API keys** — provider tokens, secret keys, webhook tokens. All secrets are encrypted at rest and masked after save.
- **Endpoints / Webhook URLs** — copy-ready URLs your external services should call.
- **Feature-specific settings** — link density, keyword matching mode, enrichment tier, etc. Varies by integration.
- **AI Providers** (for AI-using features) — the per-feature AI provider, model, and max-tokens selectors described on the [AI Providers](../features/ai-providers) page.

There is also a top-level **API Keys** tile that lists all six AI providers side-by-side with live balance display and per-provider refresh.

Navigate via the admin menu: **SyteOps → Systems/API**.

## Site Health Tab

The state of the site itself. Its **Save** button stores the settings on these cards.

- **Page Cache** (below).
- **Private Storage**, with the protected upload folders. See [Private Storage](../features/private-storage).
- **Storage Paths** — the site address and the private storage folder and address, each with a copy button (display only).
- **Integration Compatibility** — the email to SyteOps Admins when an integration change may break a feature.
- **Blocks** — the blocked IPs. See [Lead IP Block](../integrations/lead-ip-block).
- A link to the REST API log.

These cards were on Systems/API before. Nothing about your settings changed, and old backups still restore them.

### Page cache

The **Page Cache** card keeps public pages in step with your changes. When you publish, update, schedule, trash or permanently delete a post or page, SyteOps clears that page from the LiteSpeed Cache and Cloudflare caches, along with its old address after a slug change, the home page, the blog index, the category and tag pages the post is in or has just left, the author page, the main feed, the post type archive and your SEO plugin's sitemaps. The purge runs in the background about 30 seconds after the last change, once for a burst of changes. A page saved in the Review Portal is cleared at once, and the pages that show it follow in the background. Saving a navigation menu, a header, footer or site-settings template, a block template or a reusable block, or changing the web address of a category or tag, clears the whole site, at most once every five minutes; a page you save while that wait is running is still cleared on its own after about 30 seconds. Changing the address of a page that has child pages, or publishing a draft page under a new address while it has published child pages, clears the whole site too, because the child pages move with it. Saving any other kind of Elementor template, such as a section or a popup, clears only that template's own address. Pagination pages and custom taxonomy pages are not cleared one by one; a whole-site purge covers them. Changes made in the WordPress Customizer or in a theme's own options page are not detected: clear the cache by hand after changing them.

LiteSpeed Cache is told to drop a page through a message that travels with a visitor's page load, so a background clearing cannot deliver it by itself. When you save a page yourself, LiteSpeed is told right away, and Cloudflare is cleared about 30 seconds later, after LiteSpeed has let go of the page. A whole-site clearing, a clearing asked for by an integration and the Purge caches button of the Visitor check work the same way: Cloudflare is cleared only after LiteSpeed has been told. When the change happens in the background, SyteOps keeps a note that LiteSpeed still has to be told, sends it with the next visitor's page load, and holds the Cloudflare clearing until then, so Cloudflare cannot copy the old page back from LiteSpeed. If no visitor loads a page within about a minute, Cloudflare is cleared anyway and the Last purge table says SyteOps could not confirm LiteSpeed was told. A page gets at most three Cloudflare clearings for one change. If Cloudflare is briefly unavailable, SyteOps tries again about a minute and then about three minutes later; a refused token or a missing zone is not retried, and the error shows in the Last purge table.

- **Related-page purge** — **Automatic** (the default) turns the related pages on when LiteSpeed Cache is active or the Cloudflare integration is on. **On** always clears them. **Off** clears only the page you changed, on every trigger (publish, update, Review Portal save, SEO write and the management API). A menu or template save has no page of its own, so it still clears the whole site while LiteSpeed Cache or Cloudflare is in use. Pagination, custom taxonomy pages and Customizer or theme option changes are not covered by the related-page purge.
- **Cloudflare purge mode** — **URLs** (the default) clears only the changed pages. **Entire zone** clears everything Cloudflare has cached for the site, even for a single page, and counts as a whole-site purge, so it also happens at most once every five minutes; the changed pages are still cleared in LiteSpeed Cache (at once, or after about 30 seconds for a page saved during the wait) and the Cloudflare clearing follows when the wait is over. If Cloudflare refuses the clearing, the Last purge panel shows the error and the clearing is not repeated until a later change books another. **Off** never calls Cloudflare: it is left out of every purge, including the robots.txt, media hold and media rename purges, and the Last purge panel shows it as off.
- **Rebuild Elementor styles after a clear** — **Automatic** (the default) turns it on when Elementor is active. **On** always rebuilds after an Elementor clear. **Off** does nothing after an Elementor clear, so a page cache can keep pointing at a stylesheet that was removed until it expires or you clear it by hand.
- **Purge after updates** — **Automatic** (the default) turns it on when a cache layer is active, that is LiteSpeed Cache or the Cloudflare integration. **On** always purges after an update. **Off** never does.
- **Visitor Check** — **Automatic** (the default) turns it on when a cache layer is active, that is LiteSpeed Cache or the Cloudflare integration. **On** always runs it. **Off** stops it. A problem counts once two runs in a row find it; it then shows on the card with a button to purge the caches (the check never purges by itself), and goes to Slack only when a Slack webhook is configured.
- **Visitor Check Email** — on by default. Emails the site admin (the address under WordPress **Settings → General**) once per confirmed problem, with the affected paths and a link to Site Health. A problem that returns within six hours of the last email waits until that time is up, and a refused send is retried a few times. No email is sent when the problem clears. **Off** sends nothing.
- **Hide LiteSpeed purge buttons** — **Automatic** (the default) turns it on while LiteSpeed Cache is active. **On** always hides, **Off** shows LiteSpeed's items again. While it applies, LiteSpeed's toolbar items Purge All, Purge All - LSCache, Purge All - CSS/JS and Purge All - Cloudflare are hidden, and LiteSpeed's icon opens its dashboard instead of purging, but only for a person who sees the Purge All button on their own toolbar; everyone else keeps LiteSpeed's items, so nobody is left without a way to purge. LiteSpeed's Manage and Settings links and its optimizer purges stay (its Purge this page - LSCache item hides only for a person who sees the Purge this page button, see below; Purge this page - UCSS stays), and LiteSpeed's own pages and shell commands can still purge, so this guides people to the ordered Purge All rather than blocking LiteSpeed.
- **Last Purge** — a read-only panel that shows the result of the most recent purge for each layer, so you can check that LiteSpeed Cache and Cloudflare cleared what was asked. LiteSpeed Cache never confirms a purge, so it reads **Asked to purge**, not Purged.

Cloudflare clears the address of a page, not the copies of it that were requested with extra parameters on the end, such as campaign links that carry tracking parameters. Each of those is kept separately until it expires. To have them cleared with the page, set Cloudflare (outside SyteOps) to ignore tracking parameters when it caches, or use the entire-zone mode.

When Elementor's stylesheets are cleared, whether from Elementor's tools page, by a SyteOps tool or by a media rename, SyteOps rebuilds the stylesheets for your Kit and every page built with Elementor, in small batches in the background, and clears the page caches only after the last batch. A visitor is never served a cached page that points at a stylesheet that no longer exists. If a rebuild fails or runs too long, the page caches are still cleared and the Page Cache card notes it, with how many pages could not be rebuilt. Clearing the cache for one edited Elementor page rebuilds only that page's styles, and clears that page's cached widgets, before the clearing, instead of rebuilding every page's styles. Changes to the Kit, headers, footers and other site-wide templates still clear everything.

The **Purge All Caches** button at the top of the card, and the **Purge All** item in the admin toolbar (next to LiteSpeed's icon, on every screen and on the public site while you are signed in), clear everything in a fixed order: first the page builder's generated styles (Avada, Divi or Elementor; a Headless or None site has none), then LiteSpeed Cache, which is asked for its complete Purge All, then Cloudflare. LiteSpeed's own Cloudflare clearing is held back for that one press so that Cloudflare is purged only after LiteSpeed has been told, and the press ignores the five-minute pause between whole-site clearings. Anyone who can manage options (an administrator) or who is a SyteOps Admin can press it, including on sites where LiteSpeed's menus are hidden. A second press within ten seconds is refused with "Purged a few seconds ago. Wait a moment." The message after a press is honest about what happened: LiteSpeed is reported as asked, because it cannot confirm, and when Cloudflare has to wait for LiteSpeed's instruction to go out with a page load, the message says it is queued and that Cloudflare follows within about a minute. The page reloads after a complete success only, so you can read a queued or failed message. The card prints the last result under the button. Without JavaScript the toolbar item opens this card.

On the public site, a **Purge this page** item sits just right of Purge All in the toolbar for the same people. It purges the page you are looking at and, while the Related-page purge setting is on, the pages that list it (the home page, archives, feed and sitemaps), in the same order (builder styles when the page has any, then LiteSpeed, then Cloudflare). It works only on a page of your own site, and a second press within five seconds waits. If so many pages are affected that the whole site is purged instead, the message says so. LiteSpeed's own Purge this page - LSCache item hides for a person who sees it, under the same Hide LiteSpeed purge buttons setting; Purge this page - UCSS stays because it regenerates the page's unique CSS.

Other automatic clears follow the same order, LiteSpeed first and Cloudflare after it: the Banners module's **Automatically clear LiteSpeed Cache** setting (when a scheduled banner goes live or ends, when banner settings are saved and when they are imported), the **Purge LiteSpeed Cache** action in the Issued Connections menu on a licensing server, and resetting all settings. On a licensing server the **Cloudflare only, not ordered** action is the one exception: it clears the whole Cloudflare zone straight away and does not wait for LiteSpeed.

Two buttons were renamed so their names match what they do. **Refresh LiteSpeed Cloudflare Zone** in the Quick Links menu (formerly Refresh LS CDN) saves LiteSpeed's CDN form and refreshes its Cloudflare zone, and does not purge anything. **Clear Update Cache** on the Plugin Updates card (formerly Clear Caches) clears only the update-check and plugin update caches, not page caches or the object cache.

The **Page builder** row records which builder the site is built with: Automatic, Elementor, Avada, Divi, Headless (offered only on a Headless site) or None. Automatic follows the builder SyteOps detects, shown beside the row as Detected, with a note when more than one builder is active. When you save a page, SyteOps clears the page's builder styles before it clears the page caches, for Avada (the page is marked for a recompile) and for Divi (its static styles for that page are removed); an Elementor page keeps the clearing it always had, and Headless or None clears no builder styles. The Page builder choice also decides which clearing runs, and a blank choice detects the builder. Clearing Avada's compiled files or Divi's static files from the Quick Links clears the whole site's page caches at once. The Quick Links menu no longer has a Clear LiteSpeed Cache item, because Purge All does that job in the right order, and the item that clears the plugin's own cache is now named Clear SyteOps Cache so the two are not confused. When Avada or Divi does a full clearing itself, SyteOps clears the page caches in that same request, unless a whole-site clearing ran less than five minutes ago; then it follows within about five minutes. One request clears the styles of at most 25 saved pages; for a bigger batch, such as an import, the rest follow in one whole-site clearing a little later. The **Blocksy CSS refresh** box below it is available only when Elementor is the page builder and Blocksy is the active theme, and is off by default.

When plugins, themes or WordPress itself are updated, SyteOps clears the page caches once for the whole batch of updates, so a visitor is not served a page that still points at the old styles or scripts. Translation updates are skipped. If an Elementor stylesheet rebuild is running at that moment, the clearing waits for the rebuild to finish, and a page you save in the meantime is still cleared within about 30 seconds. The site also reacts when SyteHero clears its page caches: once SyteHero announces a flush, SyteOps clears the Cloudflare CDN and the page cache as well.

The visitor check looks at your site the way an anonymous visitor does. Every 30 minutes it fetches the home page and the three newest published posts, and checks that every stylesheet and script they link loads and, when Elementor is active, that the Elementor styles are present. A page that links a LiteSpeed combined or unused-CSS file is not checked for the Elementor styles by name, since they are inside that file; the file itself is still checked. The Visitor check panel on the Page Cache card shows the result of the last check, with the pages, their cache headers and the failures by address and reason. Files served from ExactDN (Easy IO) are checked too. When a site has more files than one check can request, the builder's files are always checked first and the others take turns from one check to the next. A file the check cannot request is counted under the summary with the reason, and if no file was requested at all the panel says the pass only shows that the pages load. The same failure has to be seen on two checks in a row before it counts. Then SyteOps posts it to Slack, if a Slack incoming webhook is set up, and a Purge caches button appears on the card. The check never purges by itself; that button is the only thing that clears the cache from it, and it does what the Purge All button does: it clears the page builder's styles, runs LiteSpeed's complete Purge All, then purges Cloudflare, and it shares Purge All's ten second wait between presses. A Cloudflare challenge page, or a site that cannot reach itself, shows that the check could not run and sends no alert.

When LiteSpeed Cache is active, the card also shows a read-only line, LiteSpeed Cache lifetime, with how long LiteSpeed keeps public pages, the front page and feeds in its cache, for example "Public pages 7 days, front page 7 days, feeds 7 days". It is read from LiteSpeed Cache as it is set now, and a value that cannot be read shows as unknown. A lifetime of zero shows as not cached. When public pages are kept for more than 24 hours, a warning sits under the line: a page can stay cached that long after a change that no purge reached. SyteOps clears the cache when pages are saved and when updates finish, but a shorter lifetime limits the damage when something slips through. To change it, open LiteSpeed Cache, then Cache, then the TTL tab, and set Default Public Cache TTL. SyteOps never changes that setting.

A read-only Cache state panel sits above the Last purge table. It shows which cache layers are present (LiteSpeed Cache, Cloudflare and its purge setting, Elementor), whether WP-Cron is switched off on the site, and a short record of the address that delivers LiteSpeed's purge: how many purges are waiting for a page load to carry them, and when that address last answered a nudge or a visitor's page load. The address needs no login, so anyone can call it. A recent nudge shows that something called, not that your scheduled job did. An answer that found nothing waiting is recorded at most once every 30 seconds, so the counts are recorded answers, not requests.

The same panel also shows the page builder in effect, the builders detected on the site (with a warning when more than one is active), and how each active product stores its generated CSS: Elementor's CSS print method, whether Blocksy's dynamic CSS comes from a generated file, and Avada's CSS compiling method. SyteOps does not clear Avada critical CSS, so regenerate it in Avada after a change that affects styles. When LiteSpeed Cache is active it also shows whether LiteSpeed's Clear Cloudflare cache when Purge All is run is on, with a warning when it is off while SyteOps purges Cloudflare. These lines are information only and change nothing. The visitor check looks at the files Elementor, Avada, Blocksy and Divi generate first, and a linked one that is missing is reported as a failure.

A delayed purge is sent when the background run happens. On a site where background tasks start from visits, that is when the next visit loads, and LiteSpeed Cache also keeps the request for the following visit. On a site where the host runs background tasks from the command line, LiteSpeed Cache stores the purge in its own queue and sends it a moment later by a request back to the site. This hand-off has not been checked on a live site yet, so if a delayed page stays stale on LiteSpeed Cache, use Purge All once.

## Backup Tab

Full backup and restore surface. See [Backup and Restore](../features/backup-and-restore).

## Variables Tab

Every variable set in one place: the **Tabs and Variable Sets** list, the **Custom System Variables** set, the **CRM Variables** set, and a button for each of your own tabs. Each change saves on its own, so the screen has no Save button. See [Variable Sets](../features/variable-sets).

## REST API Settings

Logging, access control, and allowlist configuration. See [REST API Restriction](../features/rest-api-restriction).

## FlowMattic Sync

All configuration changes made in SyteOps are automatically synced to FlowMattic variables for use in automated workflows. This happens transparently — no manual sync is required.

**Resync Now** (**Admin** tab, **Resync (Options ↔ FlowMattic)**) is there for manual synchronization if needed.
