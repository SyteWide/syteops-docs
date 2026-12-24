---
sidebar_position: 8
title: RingTonic Integration
description: Create RingTonic contacts from your form submissions, push a lead's pipeline status to RingTonic, and receive calls, qualified leads and stage changes back — automatically, in both directions.
---

# RingTonic Integration

**Tier: Extended** — Stores your RingTonic credentials and adds a settings card to the Leads screen. Once it's on, changing a lead's status in SyteOps updates the matching contact in RingTonic, and RingTonic can notify SyteOps back — calls, qualified leads and stage changes all land in your Leads list automatically.

[RingTonic](https://ringtonic.app) is an AI call-tracking and attribution tool with a lightweight built-in CRM, built on SignalWire. The connection works in two directions:

- **SyteOps → RingTonic:** move a lead from **Contacted** to **Qualified** in your SyteOps Leads list and RingTonic hears about it shortly after (via a background task).
- **Form submissions → RingTonic contacts:** switch it on per form and every submission becomes a RingTonic contact with a "form submitted" conversion — see [Create contacts from form submissions](#create-contacts-from-form-submissions).
- **RingTonic → SyteOps ("Live Notifications"):** once your hub operator sets up RingTonic's webhook for you, a completed or missed call, a qualified lead, or a stage change made *inside* RingTonic shows up in your Leads list within moments — no more relying only on the outbound push above.

A closed deal's **value** travels the same way, in both directions — see [Deal value](#deal-value) below.

## Requirements

- SyteOps installed and activated, with **Lead Attribution** turned on (see [Lead Attribution](../features/lead-attribution)).
- A RingTonic account on the **Agency plan** — API access is an Agency-plan feature, so this integration will not connect on lower plans.
- Your RingTonic **Site key**: the RingTonic API key made for this site (from your RingTonic account), for the outbound status push.
- For live notifications: your hub operator sets up the RingTonic webhook and gives you nothing to do — SyteOps just starts receiving deliveries once its own signing secret is in place (see below).

## Setup

### 1. Turn it on

Go to the **Integrations** tab in SyteOps, toggle **RingTonic** ON, and save. Once it's on, the RingTonic tile shows how many callbacks setup steps are left and a **Settings** button that jumps straight to the RingTonic: connection card on **Leads → Settings**, where the keys in the next step go. RingTonic has three cards there: connection (the Site key), calls (the signing secret and spam) and callbacks (the calling key and caller ID). While the Leads module is off, the tile says it needs the Leads module instead.

### 2. Add your Site key

Open **Leads → Settings** and find the **RingTonic** card (it only appears once the integration is turned on). Paste your RingTonic **Site key** into it and save. The key is stored securely (encrypted) and is never shown back to you in full.

**What a key looks like.** A RingTonic API key starts with a number, a bar and `rt_`, followed by about 48 letters and digits, for example `12|rt_` and then the rest: about 50 characters in all. Copy the whole key, including the number and bar at the start. If you paste something else (a password your browser filled in, a shortened key, the dots of the "saved" placeholder), the card refuses it with the message "That does not look like a RingTonic API key", and your saved key stays exactly as it was. The key fields also ask browsers and password managers not to fill them in. Leaving the field blank keeps the saved key.

**Key status.** Right after you save a new key, SyteOps asks RingTonic once whether it accepts the key, and a **Key status** line appears under the field:

- **accepted by RingTonic (checked *date*)**: the key works.
- **RingTonic rejected this key (HTTP 401) on *date*.** Contact pushes are not reaching RingTonic until you save a working key. Copy the key again from RingTonic (or create a new one there) and paste it.
- **RingTonic accepted this key but it does not have permission to read contacts (HTTP 403)**: the key works, but it was created without the contacts permission this check reads with. Pushes may still work; if contacts are not being created, ask your hub operator for a key with contact access.
- **could not reach RingTonic to check**: RingTonic did not answer at that moment. Your key was saved anyway; the line updates by itself as soon as RingTonic answers a contact push.
- **not checked yet**: the key has not been used or checked since it was set.

The line keeps itself up to date: whenever RingTonic refuses the key itself (HTTP 401) while sending a contact or a status change, it changes to "rejected", and a red notice appears at the top of the Leads screens saying contact pushes are failing, with a link back to this card. Once you save a key RingTonic accepts (or RingTonic accepts the key again), the notice goes away. The **Click-to-call** key below has its own Key status line that works the same way.

:::note For advanced users
Instead of pasting the key into the settings card, you can define it in your site's `wp-config.php` as the constant `SYTEOPS_LEADS_RINGTONIC_API_KEY`. When that constant is present it takes precedence, which is handy for keeping the key out of the database on managed or version-controlled environments.
:::

### 3. See the outbound push work

In your **Leads** list, change any lead's pipeline status. SyteOps queues the update and pushes it to the matching contact's stage in RingTonic via a background task (WP-cron) shortly after — usually within a minute or two, not instantly.

### 4. Live notifications (set up by your hub operator)

This half is normally set up for you, not by you — your hub operator creates the RingTonic endpoint and pushes its signing secret into the same **RingTonic** card in Leads → Settings, under **Live Notifications**. Once it's configured, that line shows a fingerprint of the secret (never the value itself) plus the most recent event received, so you can confirm it's live at a glance. If you ever need to paste the secret yourself, the field works the same way as the API key above: paste, save, and it's stored encrypted; a wp-config constant (`SYTEOPS_LEADS_RINGTONIC_WEBHOOK_SECRET`) can override it the same way `SYTEOPS_LEADS_RINGTONIC_API_KEY` does.

### 5. Calling and callbacks: the calls key and caller ID (set up by your hub operator)

Calling a lead back from SyteOps uses a **second, separate RingTonic key**, minted with the **calls:place**, **call-logs:read** and **tracking-numbers read** permissions. Your Site key above keeps doing the CRM sync; the two are never swapped, so the permission that places calls never sits on the key every form submission uses. Your hub operator normally adds it for you. To add it yourself, open the **Click-to-call** part of the RingTonic: Callbacks card, paste the whole key (including the number and bar before `rt_`), and save. A wp-config constant (`SYTEOPS_LEADS_RINGTONIC_CALLS_API_KEY`) can override it the same way.

Once a key is set, the card shows its RingTonic key number and a fingerprint (never the key itself), and SyteOps checks with RingTonic, within a few minutes, what the key can do: whether it can read call logs and tracking numbers. Use **Check Now** to check again at any time. Placing calls can only be confirmed by a real call, so the card never tests it.

Then set the **Caller ID number**: the RingTonic tracking number that both your team member and the lead see when a call is placed. The card warns you if the number is not one of your RingTonic tracking numbers, or if RingTonic has calls turned off for it.

:::warning Verify the caller ID before calls go live
Phone carriers refuse calls from a number whose caller ID is not verified, and RingTonic then reports the call as busy. RingTonic's phone carrier layer is SignalWire, so ask RingTonic to confirm that the number carries attestation A, and which caller-ID name registration it has, before calls go live. SyteOps cannot check these for you, so the card shows this reminder while a caller ID is set.
:::

For the whole checklist in order, including the people, the limits and the emails, see [Turn on callbacks and calling](../features/callbacks-setup).

With the key, live notifications (step 4) and a verified caller ID in place, people with **Call** access get a **Call** button on the Callbacks list (see [Call a lead back](../features/callbacks#call-a-lead-back)). Each person's calls ring the RingTonic member set on their card (see [RingTonic member email](../features/callbacks#ringtonic-member-email)).

**Call limits.** Under **Call Limits** in the same card: **Calls per person per day** (default 20), **Calls per site per day** (default 60), **Calls per minute (whole site)** (default 8, at most 10, RingTonic's own limit), **Calls per lead per hour** (default 3) and **Calls per lead per day** (default 10), which count every caller, and **Minutes a call locks its callback** (default 15: while someone is calling a lead, everyone else's buttons on it are locked until the call ends, the caller releases it, or this many minutes pass). A call over a limit is refused and nothing is sent. The daily limits reset at midnight in your site's time zone.

**AI read of call transcripts.** Under **AI Read of Call Transcripts** in the same card: **AI reads per site per day** (default 100; 0 turns AI reads off), **Close threshold (%)** (default 85) and **Open threshold (%)** (default 60). Each call with a transcript is read once by the AI provider and model chosen in the **AI mapping** card, which decides whether the callback is handled or still needs a call (see [What the AI does with each call](../features/callbacks#what-the-ai-does-with-each-call)). Until an AI provider, a model and its key are set there, nothing is read.

## What syncs, and in which direction

### From SyteOps to RingTonic (via WP-cron, shortly after the change)

When you change a lead's status in SyteOps — **New**, **Contacted**, **Qualified**, **Unqualified**, or **Customer** — the matching RingTonic contact's stage is updated in the background a short time later. Repeated changes to the same lead in quick succession are collapsed into a single push of the final status.

A lead marked **Spam** in the plugin is **Unqualified** with the reason Spam, so RingTonic receives the ordinary **Unqualified** stage and nothing more; the spam mark stays on your site when RingTonic reports the same stage back. Moving the lead to any other status takes the mark off.

A lead's status changes from your site in three ways, and all three are sent the same way: someone changes it in the Leads list; a person presses **Not a Lead** on a callback while **Not a lead also marks the lead Unqualified** is on (Settings, the RingTonic: Callbacks card; off by default), which marks the caller's leads that are still New (and their most recent lead while it is Contacted) **Unqualified**, never a Qualified or Customer lead; and **Reopen** on that callback, which puts each earlier status back only if that lead is still Unqualified. A callback the AI closes or that expires never changes a lead. See [Mark a callback](../features/callbacks#mark-a-callback).

There's one nuance when you move a lead **backward** — for example from **Customer** back to **Contacted**, or when you re-engage a lead that RingTonic currently shows as **Unqualified** or **Lost** by moving it to any other status. RingTonic only accepts a move like this if your API key is allowed to force stage changes; SyteOps asks for exactly that only when the move is a genuine regression from what it last knew RingTonic to hold. If your key isn't permitted to force stage changes, your change still saves in SyteOps as normal, but RingTonic keeps its earlier stage. A forward move (moving a lead further along, including out of Unqualified/Lost) is sent as a plain update and never needs forcing — but like any request, RingTonic can still decline it for an unrelated reason (a plan or permission issue); SyteOps never retries a declined request as a forced move, so a genuinely-declined forward change stays exactly where RingTonic left it rather than being pushed through by force.

SyteOps also recognizes when RingTonic has simply gotten **ahead** of it — for example, another tool recorded a RingTonic-side milestone that puts the contact further along than SyteOps' own last-known stage, or moved it since SyteOps' last successful sync. When that happens, SyteOps does not fight it: it logs the reason and leaves RingTonic's stage alone rather than forcing a regression.

When someone edits a lead's contact in the portal's Callbacks panel (name, company, email, office phone or note; see [Edit a contact](../features/callbacks#edit-a-contact)), the RingTonic contact is updated the same way, in the background a moment later. The update is matched on the lead's phone number, which never changes. Only fields someone on your team has edited on the site are sent (never details the site merely captured), and a field someone cleared is never blanked in RingTonic. If the email someone typed belongs to a different RingTonic contact, that contact is never changed: the phone's contact is updated without the email and the lead is flagged for a merge. If the phone and the email are on two different RingTonic contacts, the phone's contact is updated and the lead is flagged for a merge. RingTonic contacts have no office phone or note fields: to send those, enter the names of custom fields you created in RingTonic under **RingTonic custom field names** (**Office phone (from a contact edit)** and **Contact note (from a contact edit)**); they are off by default.

When the Callbacks panel opens a lead, SyteOps also reads that contact from RingTonic with your site's key, so the panel can show **From RingTonic** and the edit form starts from RingTonic's current values. The read is kept for five minutes. Right after a save, the panel says RingTonic is being updated until the change has been sent. If the key isn't allowed to read contacts, the panel says "RingTonic details unavailable" and everything else still works.

A forced backward move is also verified, not assumed: if your API key isn't permitted to force stage changes, RingTonic may answer with an explicit permission error, or it may accept the request without actually applying it. SyteOps treats either outcome as a no-op and logs it, rather than recording the change as synced when it never actually happened.

:::note Log lines require Debug Mode
Every "logs it" mentioned on this page means a structured log entry in the [Debug Tool](../features/debug-tool) — visible only once **Debug Mode** is turned on in the Admin tab. With Debug Mode off, RingTonic sync still works exactly the same; you simply won't see the log lines described here.
:::

### From RingTonic to SyteOps (live notifications)

Once your hub operator has set up the connection (see [Live notifications](#4-live-notifications-set-up-by-your-hub-operator) above), RingTonic notifies SyteOps the moment one of these happens:

| In RingTonic | In your SyteOps Leads list |
|---|---|
| An **inbound** call completes or is missed | A new lead appears (or an existing one is updated), carrying the caller's number, when the call started, whether it was a first-time caller, and — when RingTonic has it — the visit that led to the call (landing page, referrer, click ids, medium). An **outbound** call (someone on your team calling a lead back) never creates a lead: it is recorded on that caller's callback instead (see [Callbacks](../features/callbacks#calls-back-to-the-caller)). RingTonic's own "send test" delivery is acknowledged and changes nothing. |
| RingTonic marks a call qualified | The **specific lead that call belongs to** moves to **Qualified** — but only moving *forward* (from New or Contacted). A lead already Qualified, Customer, or Unqualified never moves backward because of this, unless you turn on [the switch for changes made in RingTonic](#changes-made-in-ringtonic). A call can be judged more than once: each new verdict counts, the same one sent again does not move the lead a second time, and an older one arriving late is ignored. |
| A contact's stage changes | Every lead bound to that contact has its status moved along too, where RingTonic's stage has a SyteOps equivalent (see [When a stage change moves a lead](#when-a-stage-change-moves-a-lead)). A stage RingTonic tracks that SyteOps doesn't have a status for (there are more RingTonic stages than SyteOps ones) is still recorded on the lead for reference and as the baseline the outbound sync compares against — it just doesn't change the status shown in your list. |
| RingTonic marks a call **junk** | Nothing, unless you turn on the junk switch in [Spam and RingTonic](#spam-and-ringtonic). With it on, the lead of that call is marked spam, except a Qualified lead or a Customer, which is kept as it is (a lead with several calls: see [Repeat calls](#repeat-calls)). Setting the call to anything else later takes that mark off again, unless someone has pressed Spam on the lead since: then the mark is theirs and stays. |
| A form is submitted | If SyteOps already has a lead for that same RingTonic contact, RingTonic's form record is linked to it. **RingTonic form submissions never create a new lead** — your own site's forms already do that, and this would just duplicate it. |

### When a stage change moves a lead

A stage change from RingTonic carries the time it happened. When it does, SyteOps applies it to every lead bound to that contact, whichever direction the move goes (for example Customer back to New), and ignores a change older than the last one it applied to that lead.

In the rare case a stage change arrives with no usable time, SyteOps cannot tell whether it is newer than a change you made yourself, so it only moves a lead **forward**:

| The lead is | A change with no time can move it to |
|---|---|
| New | Contacted, Qualified, Customer or Unqualified |
| Contacted | Qualified, Customer or Unqualified |
| Qualified | Customer |
| Unqualified or Customer | Nothing; it stays where it is |

A change that is held this way does not change the lead's status. RingTonic's stage is still stored on the lead for reference, and the held change is written to a short record on the lead (the newest 20 per lead): the status before, the status RingTonic asked for, whether it was applied, RingTonic's event id and the times. The record holds no names, phone numbers or emails. A change that leaves the status as it is, or a stage SyteOps has no status for, is not recorded.

Your hub operator can read the record through the [Manage API](../features/manage-api). To put a status back so RingTonic follows, use the status menu on the Leads screen and pick the "before" status shown in the record: a change a person makes there is pushed to RingTonic. A change made through the Manage API's lead status action changes your site only. A change that came from RingTonic is never pushed back.

A held change leaves your lead at its old status while RingTonic shows the new stage. Choosing the old status again in the status menu does nothing, because the lead is already there. A stage change with no time should be rare, because RingTonic sends the time with every change. The record covers stage changes from RingTonic and the move to Qualified when RingTonic qualifies a call; a change made on the Leads screen or through the lead status action is not recorded here.

Each of these also records the call detail RingTonic already has — duration, how the call ended, the tracking number's name, the caller's city and state and the tags — and, if you switch it on, RingTonic's AI summary of the conversation. See [What lands on the lead](#what-lands-on-the-lead) for the full list and how each field is written.

A delivery whose type SyteOps doesn't yet recognize is simply acknowledged and ignored, never treated as an error — RingTonic adds new capabilities over time, and an unrecognized one should never look like something is broken. A **transcription** notification for an inbound call is the one exception SyteOps acts on selectively: with the call summary switched on it puts only the AI summary on the lead and leaves the transcript off it; with the summary off it adds nothing to the lead. (A call with someone waiting on a [callback](../features/callbacks) is the one place its transcript is kept: with that callback, not on the lead.)

:::note Matching an inbound call to an existing lead
A completed or missed call is matched by the call's OWN identity in RingTonic (its call id), not by the contact — a lead qualified for that call is looked up the same way, so qualifying one call for a repeat caller only ever affects that one call's lead, never an earlier one from the same person. A stage change or a form submission, by contrast, IS a contact-level fact — see [How inbound deliveries are matched](#how-inbound-deliveries-are-matched) below.
:::

## Create contacts from form submissions

Each Fluent Forms form you choose can create (or update) a contact in RingTonic when it is submitted, and record a **form submitted** conversion for it, so the lead counts in RingTonic's funnel.

### Turn it on

In **Leads → Settings**, open the **RingTonic** card and find **Create Contacts in RingTonic**. Its four sections (**Forms**, **Field Names**, **Submission ID and Internal Traffic**, **Delivery and Alerts**) are closed until you open them. Each title line says what is inside, and **Needs a Look** marks one that holds a warning.

1. Under **Forms**, tick **Create contacts in RingTonic when "…" is submitted** for each form you want.
2. Check the fields SyteOps reads from that form: **Name**, **Email**, **Phone**, a **Second phone** (the office number, also used as the phone when the first is empty), **Message**, an optional **Best time to call** answer, optional **Financing type** and **Loan amount** answers, and the optional **How they heard about you** answer with its **"Other" detail**. A form you already set up keeps its choices, so pick the form field for **Best time to call**, **Financing type** and **Loan amount** yourself. A form you have not set up before shows its likely fields already selected. A form you already set up sends nothing for **Financing type** and **Loan amount** until you pick its form fields here and type their names in step 3.
3. Check **Field Names**, grouped as Person, Form answers, Pages, Campaign tags, Click IDs and Google Analytics: the name of the custom field in your RingTonic workspace that receives each value (first and last name, message, how they heard, best time to call, office phone, the contact source, the form page, and the campaign details: campaign landing page, first landing page, originating post, UTM tags, click ids and referrer). Leave a name empty to not send that value. A name your workspace has not registered is dropped by RingTonic and the rest of the contact is still saved, so register a custom field in RingTonic for each value you want to keep.
   **Financing type** and **Loan amount** are off until you type a name for them: create a custom field for each in your RingTonic workspace first (RingTonic only lets you do that in its own dashboard), then enter its name here. Until a name is set, nothing about them is sent. If you name a field your workspace does not have, RingTonic refuses it, SyteOps drops just that field and tries again (up to twice), and the contact is still created without it.
4. Save.

The contact is sent right after your visitor's page has been answered, so they never wait for RingTonic, and a RingTonic outage never affects your form. A background task makes sure it still goes out if that first attempt is interrupted. If RingTonic is busy or briefly down, the send is tried again after 5, 30 and 120 minutes before it is recorded as failed.

A send that is recorded as failed is not lost: open the lead and, in the **From RingTonic** card, press **Send to RingTonic Again**. It sends the lead's details again with a fresh set of attempts, and RingTonic still treats it as the same contact, so no duplicate is made. A connected tool or the command line can do the same, after confirming.

If a field you mapped is later removed or renamed in the form, the saved choice no longer matches anything, and that value would silently stop being sent. SyteOps now says so: the form's row on the card shows one line naming the field (and warns when no **Name** field is mapped, since the contact is then created without a name), and the same warning appears in the setup status for connected tools.

**Delivery and Alerts** shows how those first attempts fared: **In-request sends: N finished, M cut off (last 30 days)**. A cut-off attempt is one the web server stopped after answering the visitor; its contact still arrives a few minutes later from the background task. On a **LiteSpeed** server that section also offers **Let the contact push finish after the visitor's page responds (adds a LiteSpeed rule to .htaccess)**: it adds a short rule to your site's `.htaccess`, for form submissions only, that lets the first attempt finish. Turning it off removes the rule, and so does switching the Leads module off or deleting the plugin. If your `.htaccess` cannot be written, the setting stays off and the card shows the exact lines to paste at the top of the file yourself. On OpenLiteSpeed the server must be restarted once after the rule is added or removed.

### What RingTonic receives

- **The contact:** the name ("First Last" when the form has a first and last name), the email, and the phone in international format (`+1` for US numbers; a number that cannot be read confidently is left out). A submission with neither an email nor a phone is not sent. Empty values are never sent, so a contact RingTonic already has never loses a good value.
- **Custom fields:** first and last name, the message, how they heard ("Other: …" when the visitor typed their own answer), the best time to call, the office phone, and the lead's campaign details. By default:
  - `best_time_to_call` is what the visitor typed as the best time to call, shortened to 200 characters.
  - `office_phone` is the form's second phone in international format. It is sent even when that number also became the contact's phone because the first phone could not be read. A number that cannot be read confidently is left out. If you saved these settings before this field existed, type `office_phone` into the **Office Phone** name yourself.
  - Financing type and loan amount are the answers to those two questions on your form, each shortened to 200 characters and sent only when the visitor answered and you have named the field.
  - Register both as plain text custom fields in RingTonic with exactly these names. A field RingTonic does not have is dropped without any message, and the rest of the contact is still saved.
  - The ad click ids from the lead's first visit (`gclid`, `fbclid`, `msclkid`, `ttclid` for TikTok and `li_fat_id` for LinkedIn) are each sent under a field of the same name. They follow the same rule as the rest of the campaign details: they are left out when the visitor has Global Privacy Control on, has refused cookies, or is internal traffic that you chose to send. If you saved these settings before `msclkid` was named, type `msclkid` into its name yourself. Register a plain text custom field in RingTonic for each one you want to keep; a missing field is dropped without any message.
  - **Google Analytics client and session ids** (off until you name them): create a plain text custom field for each in RingTonic first, then type the names under **Field Names → Google Analytics** (for example `ga_client_id` and `ga_session_id`). SyteOps reads them from the visitor's Google Analytics cookies when the form is submitted, under the same consent rules as the campaign details, and lists them in a privacy export. A contact that already has a value keeps it.
  - `landing_page_url` is the **form page**: the page the form was submitted from, without anything after `?` in its address, the same page Fluent Forms' notification emails show for a form with a landing page field. It is sent even when the lead has no campaign details. (The **Landing Page** row in SyteOps's own lead emails and lead details is the campaign landing page.)
  - `campaign_landing_page_url` is the **campaign landing page**: the page the lead first arrived on, with its campaign tags.
  - `first_landing_page_url` is the first page the visitor ever landed on, as before.
  - `contact_source` is `form` on every contact SyteOps creates. RingTonic does not let a website set a contact's own source, so this field carries it. A contact RingTonic already had gets it only when the field is empty and RingTonic has not given the contact another source: a contact a phone call created is never marked as a form contact. RingTonic does not report the source of a contact it already had, so SyteOps cannot tell, and leaves those contacts unmarked; the card says how many submissions that was in the last 30 days. Contacts RingTonic's own page script created already show the source form.
  - Contacts created before this version keep the campaign landing page in `landing_page_url`; existing values are never overwritten.
- **A "form submitted" conversion** for the contact.

If RingTonic already has the contact (for example from its own website tracker, or a returning visitor), SyteOps adds to that contact instead of creating a second one, but **only fills the custom fields the contact does not have yet**. RingTonic recognizes a contact by the phone or email typed into the form, so a visitor typing someone else's number must never be able to rewrite that person's name, message or campaign details. Existing values are kept; the submission still appears as a new "form submitted" conversion, and the full message is always on the lead in SyteOps. If RingTonic does not let SyteOps read the contact's current values, none of them are changed.

**When the phone and the email belong to two different RingTonic contacts**, RingTonic will not put them on one contact by itself. SyteOps then updates the contact that has the **phone** (filling only the custom fields it does not have yet, as above), records the conversion on that contact, and flags the lead: **RingTonic: this person's phone and email are on two different contacts. Merge them in RingTonic.** The flag shows on the lead's **From RingTonic** card, with the two RingTonic contact numbers, and on the person's row in the portal **Callbacks** card. Once you have merged the two contacts in RingTonic, open the lead and click **Merged** to clear it.

A form set to **delete entries after submission** cannot be used here (SyteOps has nothing to send from); its row on the card says so, and a site that sends contacts another way keeps sending that form's.

A form that holds its entries until something else happens creates the contact when that happens, not at submission: with **double opt-in** when the visitor confirms, with **admin approval** when an admin approves, and with a **payment** that completes on the payment provider's page when the payment comes back. The contact carries the campaign details the visitor had **when they submitted**, so the person who approves is never mistaken for the visitor, and a submission your own team made stays internal traffic. An entry submitted before this version is sent without campaign details.

### Privacy

- Campaign details are sent only when the lead itself has them, exactly as recorded on the lead — the same consent rules as everywhere in Lead Attribution apply.
- Under **Global Privacy Control**, or when the visitor refused consent in your cookie banner, the contact is still created (the visitor asked to be contacted), but **without any campaign details and without the form page**. The contact source is still sent.
- **Internal Traffic** (your staff, test tools and automation, as your Internal traffic settings recognize them) creates no RingTonic contact by default. In **Submission ID and Internal Traffic**, choose **Create the contact without campaign details** under **RingTonic contacts for internal traffic** to send them anyway (without the form page too). When internal submissions record no lead at all, no contact is created either way.

### One submission, one contact

Each submission carries a **Submission id** (by default `{site}-ff{form}-{entry}`: your site's address, the form id and the entry id). RingTonic uses it to recognize a repeat of the same submission, so a retry never creates a second contact or a second conversion. If your site already sends contacts to RingTonic some other way, set that same pattern here **in the same save that switches the form on**, then turn the other one off for the forms SyteOps now handles (a site developer can have it check whether SyteOps already handles a form). While both run, only the same pattern lets RingTonic count each submission once; with different patterns the conversion is recorded twice.

When such a site push checks with SyteOps before it sends, **Forms** shows it on each form that is switched on: **A site push on this site checked in 5 minutes ago and stood down** (SyteOps sends that form's contacts) or **… and kept sending**. While a site push has checked in and the Submission id is still the default pattern, the card warns: **Set the Submission id to the pattern your site push uses, or each lead may count twice.** If no site push has ever checked in, a short note says so; that is fine when your site has none.

### Get an email when a lead fails for good

Under **Create Contacts in RingTonic**, open **Delivery and Alerts** and turn on **Email the call admin when a lead fails to reach RingTonic for good**. It is off by default.

When SyteOps has tried again and again and given up on a lead, the call admin gets one short email for that lead, and never a second one for the same form entry. The email gives the form entry number, a short reason (for example, the email and the phone number belong to two different RingTonic contacts), the time of the first try, how many tries there were, and a link to the lead. It holds no names, phone numbers or messages.

- **It only tells you.** It does not send the lead again and it does not fix it: someone has to open the lead and look. If your site has its own way of sending leads on to RingTonic, it may have sent the lead since, so check before acting.
- **The call admin is the person chosen in the Call Emails card.** With none, nothing is sent and the settings screen says so; once one is chosen, an alert that was waiting goes.
- **No flood.** No more than three of these emails go in a day; any others wait for their turn.
- **Turning it off stops it, and drops what was waiting**: nothing is recorded and nothing is sent, and an alert that was still waiting for its turn is given up, so turning it on again does not send old ones. Failures that happened while it was off are never emailed later.
- **A busy list of failures.** The website remembers the last 200 alerts. If a failure comes while all 200 are still too new to forget, it is not alerted, and the RingTonic status read counts it as dropped.

### Send the contact when no lead could be saved

Under **Create Contacts in RingTonic**, open **Delivery and Alerts** and tick **Also send the contact when no lead could be saved**. It is off by default.

Now and then a form entry is stored by your form plugin but SyteOps cannot save a lead for it. With this on, SyteOps still creates or updates the RingTonic contact from the stored entry and records the "form submitted" conversion, using the same Submission id as an ordinary lead, so the entry is never sent twice. It tries again on the same schedule as an ordinary lead, for about two and a half hours.

- **What is sent.** Only the form fields you chose for that form. There is no campaign, click id or landing page, because no lead exists to hold them.
- **What is never sent.** A held entry, a spam entry, a form test, or an entry from internal traffic. If SyteOps cannot tell whether an entry was spam or internal, it does not send it and the call admin gets the failure email instead.
- **One email at most.** If the contact still cannot be sent after the last try, the call admin gets the same "failed for good" email, once for the entry; it says no lead was saved.
- **A limit per hour.** **Most contacts sent this way per hour** (20 until you change it, from 1 to 200) keeps a broken form from flooding RingTonic. Past it the entry is not sent, and the call admin gets one note that hour.
- **Turning it off stops it at once.** Entries still waiting are dropped without a send or an email, and your site's own push may still take them.

### Where to see the result

Open the lead: the **From RingTonic** card shows **Contact created from the form**, one line per submission, with the outcome — queued (and, while retrying, the last failure), sent, sent without campaign details, not sent (and why), or failed with RingTonic's answer — and whether the conversion was recorded. Only a busy or unreachable RingTonic is retried; any other refusal is shown once so you can fix it (for example an API key without the contacts permission). Entries the form plugin marks as spam record no lead and are not sent; entries moved to the trash are not sent.

## Deal value

A closed deal carries a **value**, and it travels both ways. Amounts are always whole cents on the wire (RingTonic's own convention), but the Leads screen always shows and accepts ordinary currency units — for example you type `1234.56` and SyteOps stores and sends `123456`.

**Setting a value in SyteOps sends it to RingTonic.** Type a value into the **Deal Value** column on any row in your Leads list and it saves instantly, the same way the status drop-down does. The next time that lead's status is pushed to RingTonic — whether you just changed it, or it already synced earlier — the value rides along on the same request, **as long as the lead's currency matches your Default deal currency setting below** — RingTonic has no currency field of its own on this value, so it always stores the amount in your workspace's own currency, and a mismatched amount is skipped (never sent) rather than silently misrepresenting it. If a lead has no value recorded, SyteOps never sends the field at all, so it can never blank out a value you (or someone else) already set directly in RingTonic.

**Clearing the field removes the value in SyteOps only.** Empty the **Deal Value** input and save (tab or click away) to clear it — this deletes the value here but is never sent to RingTonic; the value it already has stays exactly as it is.

**A deal closed in RingTonic fills in the value here.** When RingTonic reports a contact's stage change and that delivery carries a monetary value, SyteOps records it on the matching lead(s) — but only if that lead doesn't already have a value of its own, and a reported value of exactly zero is treated the same as no value at all (RingTonic's own "nothing recorded yet" signal, not a genuine $0.00 deal). A value you've already set in SyteOps is never overwritten by an inbound echo.

Your Leads settings have a **Default deal currency** (three-letter code, e.g. `USD`, `EUR`, `GBP` — defaults to `USD`) used whenever a value is recorded without one of its own, such as one you type into the Leads list. For a handful of currencies that don't use decimal subdivisions — Japanese Yen (`JPY`), South Korean Won (`KRW`), Vietnamese Dong (`VND`), Chilean Peso (`CLP`), and Icelandic Króna (`ISK`) — the Deal value field shows and accepts a whole number with no decimal point, since there's no smaller unit to divide into.

The value and its currency appear on the lead's detail screen, in the CSV export (`deal_value_cents`, `deal_currency`), and in the automation webhook payload (see [Send leads to your tools](../features/lead-attribution#send-leads-to-your-tools-webhooks)).

:::note A separate field: the raw number RingTonic reports when qualifying a call
The **Deal Value** row under [What lands on the lead](#what-lands-on-the-lead) below is a DIFFERENT thing — a plain number RingTonic may attach when it marks a call qualified, recorded once for reference and never sent anywhere. The bidirectional value described here — the one shown as your lead's own **Deal Value**, sent to RingTonic with the status, and filled in from a RingTonic stage change — is tracked separately.
:::

## What lands on the lead

A live notification does more than create or match the lead: it records what RingTonic already knows about the call, so a call lead is reviewable in SyteOps without opening RingTonic. Everything below shows up on the lead's detail screen under **From RingTonic** (with contact details in **Full**, call summaries have their own card, **Call Summaries**), in the lead notification email, in the CSV export, and in the `ringtonic` object on the outgoing [automation webhook](../features/lead-attribution#automation-webhook-every-new-lead).

| On the lead | Arrives with | Written |
|---|---|---|
| **Call duration** — how long the call lasted, in seconds | A completed or missed call | Once |
| **Call status** — RingTonic's own word for how the call ended (`completed`, `missed`, `busy`, `no-answer`, `failed`, or anything else RingTonic adds later), recorded exactly as sent | A completed or missed call | Once |
| **Tracking number name** — the label on the RingTonic number that answered | A completed or missed call | Once |
| **Caller city** and **Caller state** — where RingTonic placed the caller | A completed or missed call | Once |
| **Call tags** — the tags RingTonic put on the call | A completed or missed call, or a qualified lead | Once |
| **Call summary** — RingTonic's AI summary of the conversation. **Only when you turn it on** — see [Turning the call summary on](#turning-the-call-summary-on) | A qualified lead, or a transcription notification | Replaced by a newer summary — see below |
| **Summarized at** — when RingTonic produced that summary. **Only when the summary is turned on** | A qualified lead, or a transcription notification | Alongside the summary |
| **Call outcome** — RingTonic's verdict on the call (`qualified`, `not_qualified`, `pending`, `junk`, or whatever RingTonic sends) | A qualified lead | Once |
| **Qualification reason** — why RingTonic reached that verdict. **Only when the call summary is turned on** — it is free text from the same conversation | A qualified lead | Once |
| **Qualification confidence** — how sure RingTonic is, as a number | A qualified lead | Once |
| **Deal Value** — the value RingTonic attached to the opportunity | A qualified lead | Once |
| **Qualified at** — when RingTonic qualified the call | A qualified lead | Once |

**Voicemail words** are not in the table. With contact details stored in **Full**, the words of each voicemail are kept on the lead, dated, under [Messages](../features/lead-attribution#messages-kept-on-the-lead).

### "Written once" means the first delivery wins

Every field above except the call summary is **fill-only**: the first notification that carries it sets it, and a later notification never rewrites it. Your SyteOps lead is the record of what was true when the call came in; RingTonic remains the live, last-write CRM. If the two ever disagree, that is by design, not a fault.

### Turning the call summary on

The AI call summary and the qualification reason are **off by default**. They are the only fields here that record what was actually *said* on the call, so storing them is a choice you make rather than something a plugin update starts doing for you.

To turn them on, tick **Store RingTonic's AI call summary on the lead** on the **RingTonic** card in **Leads → Settings**. Everything else in the table above — duration, call status, tracking number name, caller city and state, tags, the outcome, confidence, deal value and the dates — is recorded regardless of this setting.

With it off, a transcription notification for an inbound call is acknowledged and changes nothing.

### The call summary is the one field that can be replaced

RingTonic re-summarizes a call — you commonly get one summary with the qualified-lead notification and a better one a little later, once the transcription finishes. So the summary follows a **newer-wins** rule instead:

- Nothing stored yet → the summary is stored.
- A newer **Summarized at** than the one on the lead → the summary is replaced.
- The same **Summarized at**, or an older one → the stored summary is kept. A repeated delivery can never undo a better summary.
- A summary that arrives with **no Summarized at** at all → stored only if the lead has none yet. Without a timestamp there is no way to tell whether it is newer, so it is never allowed to overwrite.

### Every call's summary is on the lead

With contact details stored in **Full**, the lead's page has a **Call Summaries** card: one summary for each call, newest first, with the date and whether it was incoming or outgoing. Incoming calls from before this was added show too, when SyteOps still has their summary. The rules above apply to each call on its own.

A call your team places is tied to a phone number, not to a lead. It is listed when the caller has just one lead at the time its summary arrives. With more than one lead, SyteOps cannot tell which one the call was about, so it is left off all of them. Calls your team placed before this was added are not listed either. You still see all of them in the callback's call history.

### The summary follows your lead privacy setting

Once you have turned the summary on, the call summary and the qualification reason are free text a person actually said, so they also follow the **How to store contact details** setting on the Leads screen:

- **Full** — stored as RingTonic wrote it.
- **Masked** (the default) — phone numbers and email addresses in the text are replaced with `[phone]` and `[email]`, and the rest of the wording is kept. Masking the whole summary would leave nothing worth reading, and the contact details are the part the setting is really protecting. **A name spoken during the call can still appear** in the summary — there is no reliable way to detect one in ordinary prose. If that is not acceptable for your site, choose **Off**, or simply leave the summary switched off.
- **Off** — the summary and the qualification reason are not stored at all. The numbers, dates, statuses, city and state above are not free text and are still stored.

### Caller ID name

An inbound call can carry the phone carrier's caller-ID name for the number. SyteOps keeps it, tidied up and only while contact details are stored in Full, on that call in the callback's history and, once, on the lead, where the Callbacks panel shows it as **Caller ID name (carrier)**. Generic names such as "Wireless Caller", "Unknown", "Private", "Toll Free", a number or a city and state are left out. It is never copied into the contact's name or company, and it is not part of the lead email, the CSV export or the automation webhook. On a call your team places, the caller-ID name describes your own number, so it is not kept.

### What is never stored

- **Recordings, and full call transcripts on the lead.** RingTonic can send the full transcript of a call; SyteOps never puts it on the lead and keeps only the AI summary there. A voicemail's words are different: with contact details stored in **Full**, they are kept on the lead under [Messages](../features/lead-attribution#messages-kept-on-the-lead). The one place a full transcript is kept is a call with someone waiting on a [callback](../features/callbacks): its summary and transcript are saved in that callback's call history, only while contact details are stored in Full, and are removed with the callback. While AI reads are on, that transcript, the call's date and length, the callback's status, the carrier's caller ID name and the lead's name, company and email are sent once to the AI provider chosen in the **AI mapping** card, so it can read the call; set **AI reads per site per day** to 0 to send nothing. A recording is never stored. The credentials your hub operator installs deliberately cannot read call logs either, so there is no second route to it.
- **The caller's ZIP code.** City and state answer "where is this caller?" without a pinpoint identifier.
- **Call sentiment.** RingTonic scores sentiment in its own call-log screens, but it does not include it in any of the notifications it sends, so SyteOps has nothing to record. This is a limit of the notification payload, not a SyteOps choice.

Everything here is ordinary lead data: it is deleted with the lead, included in a Leads data export, and removed when the plugin is uninstalled, after a copy has been saved (if no copy could be saved, uninstalling keeps the lead records and says so; see Private storage).

## Repeat calls

By default, every call makes its own lead, so a person who calls twice appears twice. To keep one lead per caller, go to **Leads → Settings → RingTonic → Repeat Calls** and set a number of days; 90 is a sensible value. Leave it blank (or enter 0) to turn it off, which is the default. The status beside the field reads **Off**, or for example **On: 90 days**.

While it is on, a repeat call is added to the caller's existing lead when that lead is **New**, **Contacted** or **Qualified** and their last call on it was within that many days. Otherwise a new lead is made, as before. An **Unqualified**, **Spam** or **Customer** lead, a held lead and a test lead never take a repeat call.

- Every call still shows in the lead's history, in the Callbacks panel and in the call counts.
- The lead is counted once in reports, in the month it was created.
- A repeat call sends no second new-lead email or webhook. A missed repeat call still reopens the caller's callback. With contact details stored as **Masked** or **Off**, or with Callbacks off, there is no callback to reopen, so **a missed repeat call that joins a lead raises no new alert**.
- One number is one caller. People who share a phone number (an office line, a household) become one lead.
- The lead's own call details (length, tags, where the visit came from) stay those of the first call. Each call's summary is listed under **Call Summaries**.
- The same caller means the same phone number. With contact details stored as **Masked** or **Off**, it means the same RingTonic contact, so a call RingTonic links to no contact makes its own lead, and only leads made by a call after you turned this on can take one. A withheld number never joins a lead, and neither does a call from one of your own business lines (the number called, your tracking numbers, the caller ID number, the callback number or your [other business numbers](#other-business-numbers) in these settings).
- If the junk switch is on and RingTonic marks a call of a lead with several calls as junk, the lead is marked spam while it is **New** and no person has changed its status or amount, or when every call on it is junk. Otherwise it is kept and a note on it says so. The mark comes off again only when none of its calls is junk any more.
- When you mark a lead with several calls as spam yourself, or take the mark off, each of its calls with a RingTonic call id is marked or restored in RingTonic.
- Leads you already have are not merged, and website forms are not affected.

## Other business numbers

If a number your business owns can show up as the caller, for example an old main number that now forwards its calls to a RingTonic number, list it under **Leads → Settings → RingTonic → My other business numbers**: one per line, up to 20. The box is empty by default, and while it is empty nothing changes. Numbers are shown in full, because they are your own. A line that is not a whole phone number is not added, and the save tells you how many were refused.

One such number stands for many different people, so for a call that shows it:

- Every call makes its own lead, even with **Repeat Calls** on.
- It is never withheld as spam, and it cannot be a test caller.
- **Spam**, **Not a Lead**, **Done** and **Spoke with them** on its callback close the callback and change no lead. Mark a single lead on the Leads screen.
- A new missed or short call reopens its callback, even one closed as Not a lead or Spam. One exception: a Spam callback stays Spam while a RingTonic block this site made may still be on the number, so that **Reopen** can remove the block.
- The AI read of its calls can reopen its callback or set a follow-up on a closed one. It never closes it or moves a waiting callback to a follow-up by itself (it suggests that instead), and it fills no contact field.
- The number is never blocked in RingTonic, its calls are never marked junk there, and a junk verdict from RingTonic flags the lead without marking it.
- Its leads are not linked to a RingTonic contact: no stage, value, edit or delete is sent for that contact, nothing is read from it, and a change to that contact moves none of these leads.

Things to know:

- All its calls still share one callback, so that row's name, history and summary mix several callers.
- Calling back from that row dials your own number.
- If a callback for the number was already marked Spam, the settings card says so. Press **Reopen** on it: that also removes a RingTonic block this site made. If a callback is no longer marked Spam but such a block may still be on the number, the card says that too: remove the number from the blocked numbers list in RingTonic.
- With contact details stored as **Masked** or **Off**, the rules about a lead apply to calls received after you listed the number.
- Your caller ID, callback and tracking numbers keep their own treatment. List one here too if calls from it can forward back to you.
- A file restored or imported from another site never changes this list.

## Spam and RingTonic

Marking a lead as spam always works inside SyteOps. Three optional switches let it reach RingTonic too, and one lets RingTonic's own verdict reach you. You find them under **Leads, Settings, the RingTonic: calls card, Spam in RingTonic**. **All of them are off by default**, and while they are off nothing about spam leaves your site. What this section describes follows RingTonic's published API description of September 2026 and has **not been tried against a live RingTonic account**, so test with one lead before you rely on it.

These switches follow RingTonic's September 2026 API documentation. They have not yet been checked against a live RingTonic account, so try each one on a test call first.

| Switch | What it does when it is on |
|---|---|
| **Mark the call junk in RingTonic when a lead is marked spam** | The lead's call is set to junk in RingTonic and gets a tag (the tag is called **Spam** unless you rename it in **Tag name**). The call's other tags are kept. Marking the lead **Not Spam** puts back only what SyteOps changed: a tag or a status someone set in RingTonic since then is left alone. It applies to a lead that came from a RingTonic call, never to a test lead. |
| **Offer "Also block this number in RingTonic" when a callback is marked Spam** | The Spam confirmation in the callbacks list shows an **unticked** box, **Also block this number in RingTonic**. Only an administrator (a WordPress user who can manage the site's options) sees the box and can block; other portal people with Callbacks access never see it. The box starts unticked every time and is never remembered. Only when someone ticks it does the caller's number go to RingTonic's blocked list, with the reason spam and a note naming your site and the lead reference (no names). **A block that turns out to be wrong is lost business:** RingTonic stops that caller's calls from reaching you. Reopening the Spam callback, or marking its lead **Not Spam**, removes a block your site made; it never removes one made in RingTonic itself. One exception: if the same lead is also on another callback that is still marked Spam by its own **Spam** button, that callback keeps its block until you reopen it. When that happens after you mark a lead **Not Spam**, the lead's RingTonic lines (the lead view under Callbacks and the single-lead screen) and the Not spam message say **This number stays blocked in RingTonic because callback** the lead's reference **is still marked Spam; reopening it removes the block.** in place of the plain blocked line for that callback. If SyteOps cannot tell which callback marked the lead, or that callback has been deleted, it removes the blocks it made for all of that lead's callbacks. |
| **A call RingTonic marks junk marks its lead spam** | When RingTonic reports a call as junk, the lead of that call is marked spam. A lead that is **Qualified** or a **Customer** is never moved: it is kept, the lead shows that RingTonic called it junk, and the settings screen counts how many were kept. If RingTonic later changes its mind (pending, qualified or not qualified), only a spam mark RingTonic made is taken off; a mark a person made stays. A junk mark that your own site just sent to RingTonic is ignored, so the two never bounce back and forth. This one sends nothing to RingTonic and needs no extra permission. |

**What is sent to RingTonic.** With the first switch on: the call's RingTonic id, the word junk, the tag name, and the call's existing tags (so none is lost). With blocking on: also the caller's number, which RingTonic already has, the reason spam, and the note. Nothing else.

**Permissions.** A RingTonic key's permissions are fixed when it is made, so a key from before these switches may need replacing with a new one. Marking the call needs **call-logs:write** and **tags:write** on your Site key, and **call-logs:read** on the key that reads the call: your separate calls key when you have one, otherwise the Site key. Blocking needs **blocked-numbers:write** on the Site key. When RingTonic refuses for a missing permission, the lead and the settings screen name it, the spam mark inside SyteOps still stands, and the line goes away after the next success. A temporary failure is tried again up to four times, five minutes apart.

Marking is always your decision: SyteOps suggests spam but never marks or deletes a lead on its own, and a bulk spam cleanup of old leads does not send anything to RingTonic. Deleting a spam lead keeps its callback for that caller number, so a number marked Spam stays marked. A spam lead is left out of lead counts and reports, and a deal value or retained profit entered in a different currency than the lead already holds is refused with a notice. See [Lead Attribution](../features/lead-attribution#spam-suggestions-and-bulk-cleanup).

### Tagging test calls

Under **Test Calls in RingTonic**, one more switch (off by default) tags test calls in RingTonic. It needs the same permissions as marking spam calls (**call-logs:write** and **tags:write** on your Site key, **call-logs:read** on the key that reads the call). With it on, a new test call and the calls of a lead marked as a test get the tag you name; only the call's id and its tags are sent. Calls recorded before you turn it on are not tagged. Taking the test mark off a lead removes only a tag this site added.

### Call status in RingTonic

Under **Call Status in RingTonic** (in the RingTonic: calls card), the switch **Keep the call's status in RingTonic in step with the lead** is off by default. While it is on, every call of a lead follows the lead when you change its status: the first call, repeat calls that joined it, and your own callback calls.

| Lead | Call status in RingTonic | Call tag |
|---|---|---|
| Qualified | qualified | Lead: Qualified |
| Customer | qualified | Lead: Customer |
| Unqualified | not qualified | Lead: Unqualified |
| Contacted | left as it is | Lead: Contacted |
| New | left as it is | the Lead tag is removed |

A call carries at most one of these tags. Only a tag the site added itself is ever changed or removed; your own tags stay.

The call status is never changed for:

- a call marked junk;
- a status someone set in RingTonic (only an empty or pending status, or one this site set itself, is changed);
- a lead whose status Reconcile set.

Nothing is sent when two leads share a call and do not agree (a spam lead sharing a call with any lead that is not spam, New included, never agrees), for calls on one of your own business lines, or for test leads. On a call that has just ended, the tag is added about 15 minutes later. A change that came from RingTonic is never sent back. Only the call's RingTonic id, the status word and the tags are sent. It needs **call-logs:write** on your Site key, **call-logs:read** on the key that reads the call, and **tags:write** to create a tag RingTonic does not have yet.

Calls from before you turn it on are not changed: use **Send What Didn't Reach RingTonic** for those.

This follows RingTonic's September 2026 API description and has not been checked against a live account. RingTonic's documentation does not say whether it changes a call's status when a contact's stage changes.

#### Changes made in RingTonic

A second switch under the same heading, **Let the call's status in RingTonic change the lead**, is also off by default. It uses the [live notifications](#4-live-notifications-set-up-by-your-hub-operator) and sends nothing to RingTonic. With it on, a **qualified** or **not qualified** set on a lead's first call moves the lead to **Qualified** or **Unqualified**, when it is at least five minutes newer than the last change made on your site and than the last status your site sent for that call.

The lead is left as it is, and shows a line saying why, when:

- the change in RingTonic is not clearly newer (see above), or does not say when it was set (it can still move a New or Contacted lead to Qualified);
- another call of the lead has a newer verdict;
- the lead is a **Customer** or marked spam;
- the call is marked **junk** (with the junk switch under [Spam and RingTonic](#spam-and-ringtonic) on, that switch's rule applies instead);
- the call is a repeat call that joined the lead, or was matched to it only by its contact (either can still move a New or Contacted lead to Qualified);
- two leads share the call and do not agree.

A call set back to **pending** never moves a lead. When a lead has several calls, the newest verdict counts, and only the first call can move a lead out of Qualified or Unqualified. A verdict on one of your own callback calls applies to the leads on that callback. A change made this way is never sent back to RingTonic.

RingTonic's documentation says it sends this notification when a lead is qualified in its dashboard. It does not say whether it also sends it for every status, or for one set by RingTonic's own AI, and it does not say who set it. This has not been checked against a live account, so try it on a test call first.

## Website script

SyteOps can load RingTonic's website script on your site: it swaps in your tracking numbers and records which visit a form came from. You no longer need a separate snippet or plugin for it.

1. In RingTonic, set up a website campaign for this site and copy its campaign ID. What the script does (number swapping, form attribution, form submissions, allowed domains) is set on that campaign in RingTonic.
2. In **Leads → Settings**, open **RingTonic: Connection** and find **Website Script**.
3. Enter the **Website campaign ID**, turn on **Load RingTonic's website script** and save. Nothing loads without a valid ID.

**Consent rules.** RingTonic's script does nothing until SyteOps starts it:

- It never starts when the visitor's browser sends Global Privacy Control, for internal traffic, or in automated browsers.
- Visitors in the EU, EEA and UK, and visitors whose region cannot be told, must accept analytics consent in your consent tool first. A default setting, or a banner that only informs or is hidden, does not count.
- Elsewhere it follows your Lead Attribution consent mode and your consent tool.

Logged-in editors and the login and admin screens never get it.

**If your site already loads the script** from its own file or snippet, SyteOps adds nothing on a page where your copy prints it, so it is never loaded twice. Where your copy prints nothing (for example on a visit it treats as internal), SyteOps adds the script. So before you turn this on, check that the Lead Attribution internal traffic settings cover the same visitors. If your own copy started the script from a custom consent event, connect your consent tool to SyteOps first.

A connected tool can turn this on or off too; turning it on or changing the campaign ID needs a confirmation.

## Send what didn't reach RingTonic

When a Site key lacked a permission, was rejected, or a switch was off, some work never reached RingTonic. In the **RingTonic: Connection** card, under **Send What Didn't Reach RingTonic**, save your settings first, then press **Preview**.

Preview sends nothing. For each kind of work, it shows how many items are waiting, by lead reference only (never names or numbers):

- **spam calls to mark junk**, while the spam switch is on;
- **call statuses**: each lead's first call that lacks its status or tag, as above, whatever the switch;
- **repeat and callback calls** that lack them, counted per call, however old;
- **contact stages** that differ from the lead's status;
- **failed contact pushes**;
- **test-call tags**, while that switch is on.

Status changes and tag-only changes are counted apart. Calls with no RingTonic call id on the site are counted as **no call id**: they cannot be sent, and the site never searches RingTonic by phone number. It also shows how many items are left alone as conflicts, and any leads skipped because Reconcile set their status. A call is a conflict when RingTonic shows it set differently, or when two leads share the call and do not agree (for example one is spam and the other Qualified, or one Qualified and the other Customer); nothing is sent for it. Leads that share a call and agree are sent once.

**Send to RingTonic** asks you to confirm. It then sends 10 items, and 10 more each minute, until all are done. It uses the same steps as the normal sending, so nothing is sent twice. A second press finds nothing already done.

It stops with a plain message if RingTonic rejects your key or refuses a permission. Fix the key, save, and press Send again.

For a spam call RingTonic shows as not qualified, the mark changes it to junk, and the report counts these changes on their own. A spam call RingTonic shows as qualified is left alone. Your own outbound calls are never marked junk: on a spam lead they are marked not qualified. Every send is recorded under one run code, with the value RingTonic had before, so it can be traced and put back. The same is available to connected tools as the Manage operation `leads.rt_catchup`: a preview unless called with `dry_run` false and `confirm` true.

## Deleting a lead

Deleting a lead on the **Leads** dashboard only moves it to the **Deleted** list. It does not change anything in RingTonic, and neither does restoring it from there. A lead left in **Deleted** is removed for good after 30 days; that automatic removal also leaves the RingTonic contact as it is.

To remove a lead for good, open the **Deleted** list and choose **Delete Permanently** (see [The dashboard](../features/lead-attribution#deleted-leads-and-delete-permanently)). If the lead has a RingTonic contact, you choose what happens to it, and nothing is chosen for you:

- **Also delete the contact in RingTonic** asks RingTonic to delete it first, then deletes the lead. If RingTonic does not confirm, the lead is left untouched.
- **Leave the RingTonic contact** deletes the lead and sends nothing to RingTonic.

RingTonic's delete is **soft**: RingTonic keeps a copy it can restore, it can still be found by phone number, and a later update for the same person brings the contact back. To erase it from RingTonic for good, ask RingTonic. A lead whose contact SyteOps knows only by an old number cannot have it deleted in RingTonic from here, so that choice is grayed out.

## How outbound status pushes are matched

To line up a SyteOps lead with the right RingTonic contact for the **outbound** push (moving a lead's status in SyteOps → RingTonic, described above), SyteOps tries, in order:

1. The contact's **phone number**.
2. The contact's **email address**.

The first match wins. Keeping a phone number or email on your leads gives the match the best chance of landing on the right RingTonic contact.

## How inbound deliveries are matched

Live notifications ([above](#from-ringtonic-to-syteops-live-notifications)) use a **different** matching order than the outbound push — RingTonic's own delivery already names the exact call or contact, so SyteOps never needs phone/email guesswork for these:

- **A completed/missed call, or a qualified-call notification:** matched by that call's own identity in RingTonic (never by contact) — see the note above.
- **A stage change, or a form submission:** matched by, in order, the RingTonic contact id RingTonic names in the delivery, a CRM identifier your site (or another integration) may already have written onto the lead, then — as a last resort for a lead that only ever had a phone call — the call identity that first created it.

If nothing matches, the delivery is acknowledged and changes nothing — it never creates a phantom lead.

## Troubleshooting

### Status changes aren't reaching RingTonic

1. Confirm the **RingTonic** integration is toggled ON in the Integrations tab.
2. Confirm your **Site key** is saved on the **Leads → Settings** RingTonic: connection card (or defined via the `wp-config.php` constant), and read the **Key status** line under it. If it says RingTonic rejected the key, or that the key in use does not look like a RingTonic API key, paste the key again (see [Add your Site key](#2-add-your-site-key)).
3. Confirm your RingTonic account is on the **Agency plan** — API access isn't available on lower plans. RingTonic reports this distinctly (as a "plan required" refusal) rather than a generic error, so SyteOps' logs (Debug Mode required — see the note above) will call it out by name if this is the cause.
4. Make sure the lead actually matches a RingTonic contact by **phone or email** (see [How outbound status pushes are matched](#how-outbound-status-pushes-are-matched)). A lead created purely from a phone call, with a masked phone number on the lead, can't be matched this way yet — SyteOps logs that case rather than sending an unusable value to RingTonic.
5. Give it a minute — the push runs via a background task shortly after the change, not instantly.

### A "backward" status change didn't stick in RingTonic

Moving a lead to an earlier stage (for example **Customer → Contacted**), or re-engaging a lead RingTonic currently shows as **Unqualified** or **Lost**, only propagates if your API key is permitted to force stage moves. If it isn't, SyteOps saves your change locally but RingTonic holds its stage — and SyteOps logs the attempt as a no-op rather than pretending it succeeded. Ask RingTonic to enable forced stage moves for your key if you need moves like this to sync.

Note that SyteOps only attempts a forced move when the change is genuinely backward (or a re-engage out of Unqualified/Lost) from what it last knew RingTonic to hold. If RingTonic has already moved a contact further ahead through some other path — or moved it since SyteOps' last successful sync — SyteOps recognizes that and leaves it alone instead of forcing a regression.

### A change I made in RingTonic hasn't appeared in SyteOps yet

1. Confirm your hub operator has set up **Live Notifications** for your site — check the **Live Notifications** line on the **Leads → Settings** RingTonic: calls card. If it says "Not configured yet," this side of the connection hasn't been set up, and changes made in RingTonic have no way to reach SyteOps.
2. If it says **Configured**, check the "last event" and time shown on that same line — it updates every time RingTonic delivers anything, even one SyteOps doesn't act on. If that time never moves, deliveries aren't reaching your site at all (a firewall or security plugin may be blocking them) — ask your hub operator to check.
3. If deliveries are arriving but a specific change doesn't show up, confirm your lead is actually matched — see [How inbound deliveries are matched](#how-inbound-deliveries-are-matched) (a DIFFERENT matching order from the outbound push above — inbound deliveries match by call or contact identity, never by phone/email). A change to a call or contact SyteOps has never linked to one of your leads has nothing to update.

### A lead I deleted is still in RingTonic

Deleting a lead on the dashboard never touches RingTonic, and a permanent delete only deletes the contact there if you choose that. Even then RingTonic keeps a copy it can restore. See [Deleting a lead](#deleting-a-lead).

### A form submission didn't create a RingTonic contact

1. Open the lead and read **Contact created from the form** on the **From RingTonic** card — it names the reason.
2. **Not sent (internal traffic):** the submission came from someone your Internal traffic settings recognize, which is skipped by default.
3. **Not sent (no email or phone in the submission):** check the form's **Email** and **Phone** field choices under **Create Contacts in RingTonic**.
4. **Failed:** RingTonic's answer is shown. A permission error usually means the API key cannot create contacts; ask your hub operator for a key with contact and conversion access.
5. No line at all: confirm the form is ticked, the RingTonic integration is on with an API key, and your **Form submission** goal is enabled — without it SyteOps records no lead for the submission.

### A deal value I set didn't reach RingTonic

Give it a minute — like a status change, the value rides along on the next background push, not instantly. Setting a value schedules that push on its own, so you don't need to change the status first. If it still doesn't arrive, confirm the lead actually matches a RingTonic contact by **phone or email** (see [How outbound status pushes are matched](#how-outbound-status-pushes-are-matched)) — a value on an unmatched lead has nothing to send it to yet. Also confirm the lead's currency matches your **Default deal currency** setting (see [Deal value](#deal-value) above) — a mismatched currency is skipped on purpose, never sent.
