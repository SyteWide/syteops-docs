---
sidebar_position: 31
title: Kitchen Integration
description: Keep one running Kitchen card of everything open (or a card for each lead and callback), and close a callback from Kitchen with a label. Set up the workspace, API token, webhook secret and board on the Leads Settings screen, and test the connection.
---

# Kitchen Integration

**Tier: Extended** — Stores a Kitchen API token and webhook secret (encrypted) and adds a **Kitchen Sync** card to the **Leads** settings screen, where you see what is still needed, set the workspace, the board and its ids, test the connection and switch the sync on. The **Integrations** tab keeps the Kitchen switch and a link to the card.

[Kitchen](https://kitchen.co?fpr=cbagency) is a client portal and project board. This integration keeps your Kitchen board up to date from the Leads module, so your team can see who is waiting. By default it keeps **one running card** that lists every open callback and lead; you can instead keep **a card for each caller or lead**. It needs the **Leads** module.

:::info Two switches, both off by default
**Sync with Kitchen** sends cards to Kitchen. **Receive label changes** lets a **Done** or **Not a Lead** label added to a callback's card in Kitchen close that callback on your site. Nothing else done in Kitchen changes your site.
:::

## The running card (the default)

With **Cards** set to **One running card**, the sync keeps a single card titled **Open callbacks and leads · your-site-host** in the **Ready for you** list. The host name keeps two sites on one board apart: the sync takes back only a card of that title that links to your own Leads screen, so a card you made by hand with the same title is never overwritten. It is made once, remembered by its id, and never made twice.

- The description has an **Updated** line (your site's time), then **Callbacks (N)** and **Leads (N)** with one line for each open item, oldest first, such as `Jane Roe · (616) 555-0143 · Wants quote · 2026-12-04 · CB-61`. The reference (`CB-61`, `WEB-QLW7D`) is last on its line so you can still search for it. An empty section reads **None open**.
- **Closing a callback or a lead on your site takes its line off the card, and reopening it puts the line back.** Kitchen cannot tick items for the sync or tell it anything about them, so the card is a read-out: nothing you do on it closes anything.
- **The sync owns the description and rewrites it** whenever something changes. Add your own notes as **comments** on the card; text typed into the description is replaced.
- Callbacks are the open, returned and follow-up ones, and a closed one that has a newer enquiry since (it is open again on your site as a new enquiry). Leads are the New, Contacted and Qualified ones that have no callback (with callbacks off, every one), leaving out test, held and spam records. Both sections list the oldest first.
- At most 100 lines are listed in all; a section that has more ends with `+N more`. Each section reads its oldest 150 records, so a lead spam-marked beyond them can still be counted in `+N more`. The description stays under about 20,000 characters, counted after it is escaped. Kitchen does not document its limit, so this is a safe assumption.
- Changes reach Kitchen a few seconds later, in the background. Many changes close together are one update, and no call is made for each item. The scheduled task also checks the card about every 10 minutes (a list that has not changed sends nothing), which catches changes that raise no signal, such as a callback removed, a name blanked, or a record changed by an import or a restore. A card the sync gave up on (Kitchen kept refusing it) is not tried again every time. The check tries it again only when what the card should say has changed since it stopped, such as a deleted callback or a blanked name, and then makes one bounded round of tries for that change. A change made on your site also tries again. Each check reads the open items, which costs the database roughly six queries for each, up to 150 of each kind.
- If you delete or complete the card in Kitchen, the sync makes a new one once; the status line on the card says when it did, for a week. (Kitchen's documented answer carries a completed flag; whether it also marks an archived card is not documented, so an archived card is treated like a completed one only if the answer says so.) The card is built in your site's language, so the text does not change with who triggers an update.
- **Send callback cards** and **Send lead cards** choose which sections the card carries.
- **The card is assigned and due today.** While **Assign the running card** is on (the default), the card is assigned to the person chosen under **Record actions as** and given a due date of today in your site's time, so it shows in that person's **My Tasks** in Kitchen. The due date moves forward by itself: the first check after midnight sends one update, and a day with no change sends nothing. Set the person's Kitchen member id on the **Users** screen (**Leads** tab, **Kitchen member id**, an id that starts with `u_`; it is shown only while the Kitchen integration is on). With no member id the card gets a due date only, and the status line on the card says so. The assignee is sent when the card is made, when you change that id or the switch, and when the date moves on: a card you re-assigned in Kitchen is not taken back on every update. If Kitchen refuses the assignee or the date, the card is still updated without them and the status line says so until Kitchen accepts them. Turning **Assign the running card** off sends neither and clears nothing in Kitchen. The first live card should confirm that Kitchen accepts the date format and that **assignee** takes a member id. A card for each item is never assigned.
- Names and phone numbers are on the card **only while contact details are stored in Full**. Under Masked or Off, each line carries only the date and the reference.

:::warning Privacy: names and phone numbers go to Kitchen
With contact details stored in Full, a caller's name and phone number are sent to your Kitchen workspace and appear on the running card. Kitchen is a separate service, so your privacy page may need to say so. To keep them off Kitchen, store contact details as Masked or Off (the lines then show only dates and references) or use **A card for each item**, whose cards never carry them.
:::

Names and numbers leave Kitchen at these speeds. Deleting a lead, or changing contact details from Full to Masked or Off, rebuilds the card within seconds. Deleting a callback, erasing a person's callback record or blanking a name raises no signal of its own, so the card is corrected by the scheduled check, which runs about every 10 minutes. If you leave the running card (switching to **A card for each item**, or turning both sections off), the card gets one last description that says it is no longer updated and holds no lines. That last description is sent even when only the **Ready for you** list is set; cards for each item still wait for all five lists. If you completed or archived the card in Kitchen, the sync writes the same clean text onto it before it makes a new one, so no card keeps a name. Kitchen keeps its own history of a card's earlier versions; the sync cannot clear that. Turning the sync or the integration off sends nothing, so the card then stays as it was. Changing the board or the workspace retires the card on the old one the same way (see below). Cards made earlier by **A card for each item** hold only a reference and a status, never a name or number; the sync does not delete or edit them.

### Changing the board or the workspace

When you change the **Board id** or the **Workspace** and save, the sync first gives the running card on the old board its last description (the text that says the list is **no longer updated**, with no names, no numbers and no lines), then makes a new running card on the new board in the normal way. The old card is not deleted or moved: it stays where it is, clean, and you can delete it in Kitchen. This also happens when the change comes from a tool or a command (`wp syteops kitchen set`, the Manage settings call) or from an import or a restore: the check that runs about every 10 minutes finds the old card and retires it.

- **One retire, once.** Saving twice, or a retry after a failed send, does not send it again. A board you did not change, and a first setup, retire nothing.
- **A different workspace.** The old card lives in the old workspace, so it is reached there: the saved token goes, for this clean-up only, to the old workspace's Kitchen address (an address you set up earlier), and the old card's id is not sent through the new workspace's own address. With a **Kitchen address** of your own (a white-labeled portal), the old and new workspace share that one address, so the id goes to it; Kitchen answering "not found" then proves nothing, because the token may simply not see the card. If the token belongs to another account, or Kitchen cannot find the card on another workspace, the sync gives up on it after the one answer, the status line on the card says "The old running card could not be cleaned" for 30 days, and you open the card in Kitchen and remove the names yourself. The site keeps nothing else about the old workspace.
- **Only this site's card is written.** The sync rewrites the old card only if its description links to this site's Leads screen. A copy of the site (a staging clone) pointed at another board never blanks the live site's card; it leaves it alone and says nothing. The card must also carry the running card's title. A card someone edited to remove that link, one that was retitled, or one from a site whose domain has changed since is left alone too and keeps its names; clean it by hand in Kitchen.
- **A card Kitchen cannot find** (you deleted it) is simply forgotten on the same workspace. A "not found" answer from another workspace shows the warning, because it may only mean the token cannot see the card. A fault on the old card alone is tried three times with waits in between (changes on your site do not restart the count), then given up so the new board is never held behind it. A rate limit, an unreachable Kitchen, or a token Kitchen refuses on the same workspace waits and tries again, as every other send does.
- **Known limit: the Kitchen address.** The old card is found by the workspace and the board id. Changing only the **Kitchen address** keeps both, so it is not treated as a board change: nothing is retired, and the sync turns off until you switch it on again, as it always has.
- **While the sync or the integration is off,** nothing is sent, so the old card keeps what it had. When the sync is switched on again, the old card is retired first.
- **A card for each item** is not affected: those cards hold only a reference and a status, and stay where they are. The last running card of an earlier mode, if one is left on the old board, is retired in the same way.

### Changing from a card for each item

**Running is the default for every site**, so a site that already sends cards switches to the running card when it is updated; set **Cards** to **A card for each item** to keep the earlier behavior. Switching to the running card makes it and leaves your older cards exactly as they are: nothing is deleted or moved, and a **Done** or **Not a Lead** label on one still closes its callback (the label is taken off, but the older card is not moved and gets no "not applied" note, since the sync no longer keeps it). You can delete the older cards in Kitchen when you no longer want them. Switching back to **A card for each item** brings that mode up to date and leaves the running card where it is.

## Cards for each item

In this mode the sync keeps one card for each caller or lead. The rest of this section and the next two describe it.

### What a card carries

A card carries a reference number, the status, the channel, the date and a link back to the lead in WordPress. **It never carries a name, phone number, email address, note or call summary.** Nothing typed in Kitchen is stored on your site.

The title names the reference (for example `CB-12 callback` or `WEB-QLW7D lead`). The description has a line such as `SyteOps status: Open (CB-12)`, with your white-label name in place of SyteOps if you use one.

### Which cards are made

- **One card per caller.** A caller with a callback has one card however often they contact you. A lead with no callback has its own card, and the caller's callback takes that card over if one is made later. A lead with two phone numbers is two callers.
- **Never** for a test lead, a held submission or a caller known only through them. A spam or already closed record gets no new card; an existing card moves to **Done**.
- A change shows in Kitchen within a few seconds, sent in the background: your visitor or team member never waits for it. Several changes close together are sent as one. On a server that cannot finish a page early (or a LiteSpeed server that may stop the page's work once it is finished), the change goes with the next scheduled task instead, which on a quiet site can take longer.

| Status on your site | List | Milestone |
|---|---|---|
| Lead: New | Ready for you | Leads |
| Lead: Contacted | Waiting on others | Leads |
| Lead: Qualified | Doing | Leads |
| Lead: Unqualified, Customer or Spam | Done | Leads |
| Callback: Open or Returned | Ready for you | Follow-up |
| Callback: Follow up | Scheduled, due on the follow-up date | Follow-up |
| Callback: Done, Not a lead or Expired | Done | Follow-up |

A caller with a callback follows the callback status. If a new enquiry arrives from a caller whose callback is already closed, their card returns to **Ready for you**.

Moving a lead card to **Done** or back does not tick or untick Kitchen's own completion box.

#### When you switch the sync on

Old records are not copied to the board. When the sync starts, it sends:

- callbacks still waiting (open, returned or follow-up), at most 50;
- leads still New from the last 14 days, at most 25;
- changes to cards it already made that are not in Done.

Everything else gets a card the next time its status changes.

#### Cards you already have

Before it makes a card, the sync searches the board for one whose title has the reference (`CB-12` or `WEB-QLW7D`). If there is one, it takes that card over: it replaces only the status line, sets the milestone and the list, and leaves your title, text and checklist as they are. A card that links to another site's Leads screen is left alone. This happens only while the sync is on. If something else already writes these cards for you, stop it when you switch the sync on.

If several sites share one board, give each its own board where you can: callback numbers repeat between sites.

#### What you do in Kitchen

When a lead is permanently deleted (by the spam cleanup, a manual purge, the privacy eraser or the Manage API), SyteOps also removes that lead's own card in the background. It tries to delete the card, and if Kitchen does not allow that, it marks the card complete instead. If Kitchen cannot be reached, SyteOps tries again a few times, so removal can be delayed. The shared running card and callback cards are never touched.

You can edit a card freely. A list move you make stays until the record's own list changes on your site. If you delete a card, a new one is made the next time the record changes.

## Before you start

- A Kitchen workspace. Its name is the first part of your Kitchen address: for `acme.kitchen.co` it is `acme`.
- If your Kitchen portal has its own address (a white-labeled portal such as `portal.example.com`), that address too. You still enter the workspace name.
- An API token from Kitchen (**Settings → API**). The token acts as the Kitchen member who created it, with that member's access.
- A board for leads, with these lists: **Ready for you**, **Waiting on others**, **Doing**, **Scheduled** and **Done**; two milestones, **Leads** and **Follow-up**; and the labels **Done**, **Not a Lead**, **Contacted**, **Qualified** and **Unqualified**.

We recommend creating the token as a separate Kitchen member who is a member of the lead board only. Kitchen does not document whether a token can be limited to one board, so give that member no other boards.

## Setup

1. In SyteOps, open the **Integrations** tab, switch **Kitchen** on and save the page.
2. Open **Leads**, then **Settings**, and find the **Kitchen Sync** card (or choose **Settings** on the Kitchen tile). The card is drawn only for a SyteOps Admin, while Kitchen is on and the Leads module is active.
3. Enter the **Workspace** and paste the **API token**. Only for a white-labeled portal, enter its host name under **Kitchen address (white-labeled portals only)**, for example `portal.example.com` (no `https://`, path or port). The card then shows the address the token is sent to.
4. Enter the **Board id** and the ids of the lists, milestones and labels. Each id is a short code such as `lbl_5b521cf4562a5ba739fc72a8`.
5. Choose the person under **Record actions as**. A change made with a label in Kitchen will be recorded on your site as this person.
6. Choose **Save Settings** at the bottom of the Leads screen, then **Test Connection**. The test checks that the token works for the workspace (the members check) and that it can see the board (the board check), and shows the board's name. The test uses the saved values: with unsaved changes on the card it asks you to save first. If a check fails, the message says which one and what kind of answer came back, for example `Members check (GET /members) failed, HTTP 4xx`. A `4xx` on the members check with a white-labeled portal usually means the **Kitchen address** is missing or wrong.

## What is still needed

At the top of the card, a checklist has one line for each thing sending and receiving need, ticked when it is in place. Sending: the integration and the Leads module on, **Sync with Kitchen** on, the API token, the workspace, a valid Kitchen address (or none), the board id and the list ids. Receiving (optional): **Receive label changes** on, the webhook secret, the **Done** and **Not a Lead** label ids, the person under **Record actions as**, that person's Callbacks access on the Users screen, callbacks on with contact details stored in Full, and the receiver's table. Each line that is not met links to where it is fixed: a field on the card, the contact details setting on the Leads screen, the RingTonic switch on the Integrations tab, or the Users screen. The lines about the acting person and the receiver's table stay open until the person is chosen and receiving is on. If the person has no people entry yet, **Save Settings** makes it even when nothing else on the card changed. The checklist updates after every save. A connected management tool and WP-CLI (`wp syteops kitchen get`) return the same lines under `checklist`, with the same wording. They also read how the sending is doing: how many changes are waiting, how many are being retried, how many stopped after eight tries, how long the oldest one has been due, when Kitchen last answered, and whether a pause is in force. These are numbers and times only; they never name a person or a card.

## The Kitchen address

Leave **Kitchen address** empty for a workspace on kitchen.co: the token is then sent to `https://<workspace>.kitchen.co/api`, as always. Fill it in only when your Kitchen portal answers on its own address; the token is then sent only to `https://<that address>/api`, over https, and nowhere else. The line under the field always shows where the token goes.

- Only a SyteOps Admin can set it, on this card. A connected management tool and WP-CLI can read it but not change it, because whoever sets the address decides where the token is sent.
- Changing it turns **Sync with Kitchen** and **Receive label changes** off. Check the address shown, then turn them on again and save.
- It is never taken from a configuration file, backup or restore point, this site's own included: the site keeps its own address, as it keeps its own token.
- An IP address, a port, a path, `localhost` or a local name, capital letters, a trailing dot or this site's own address are refused.
- A name that points to a private or reserved network address (IPv4 or IPv6) is refused: a new one is not saved, and nothing is sent to a saved one while it does. The same goes for a name your server cannot find; try again when it can.

The **Webhook secret** comes from the Kitchen webhook: Kitchen makes the secret itself and shows it when the webhook is created. Sending cards does not need it; receiving label changes does (see below).

There is one Save: the **Save Settings** button at the bottom of the Leads screen saves this card together with the rest of the page. The card has no Save button of its own. The same checks run whether you changed only the card or more:

- If a value on the card is refused (for example a token with a space in it), nothing on the page is saved yet. The card shows the reason, and everything you typed, on the card and elsewhere on the page, stays where it is. Fix the value and choose **Save Settings** again.
- If the save changed the **Kitchen address**, the card is saved but the page stops there so you can read that **Sync with Kitchen** and **Receive label changes** were turned off. Choose **Save Settings** again to save the rest of the page.
- While the Kitchen integration is off, the card is not drawn and its saved values stay as they were; switching it back on shows them again.
- A token or secret is saved only when you type or paste it into the field. A value a browser extension fills in by itself is ignored, and the saved one is kept.

## The token and the secret

- Both are stored **encrypted** and are **never shown again**, not even partly. The card says only whether each one is saved.
- Leave a field empty to keep the saved value. Use **Remove** to delete one; removing works even while the integration is off.
- Neither is included in configuration exports, backups or restore points, and neither is sent to FlowMattic.
- Importing another site's configuration file or backup keeps this site's Kitchen settings, and the result says so. On the Backup tab you confirm with **Also apply this file's lead contact and Kitchen sync settings**. If you confirm that import, the file's Kitchen settings are taken but the sync and receiving switches are turned off until you check the card and turn them on again.
- If a site is cloned or its security keys change, the card says the saved value **cannot be read on this site**. Paste it again.

## The switches

**Assign the running card** is on by default and turns the assignee and the due date on or off together (it never clears them in Kitchen). **Send callback cards** and **Send lead cards** are both on by default. Turning one off stops new and changed cards of that kind (in the running card, that section) and leaves every card that exists as it is: nothing is deleted or moved. Turning it on again brings the board up to date. A callback's **Done** or **Not a Lead** label in Kitchen is still acted on while callback cards are off, and the label is still taken off. A lead that fed a callback follows the callbacks switch.

A connected management tool and WP-CLI (`wp syteops kitchen get`, `wp syteops kitchen on inbound`) can read these settings and turn either switch on or off. Neither can read or set the token or the webhook secret, and neither can change the Kitchen address.

**Sync with Kitchen** is off by default. Cards are sent only while it is on **and** the Kitchen integration is on, the Leads module is active, and the workspace, token, board and list ids are set (with the running card only the **Ready for you** list is needed; a card for each item needs all five). The status line on the card names whatever is missing. While something is missing and the switch is still on, changes are kept and sent once it is complete.

Switching the sync or the integration off drops what was waiting to be sent. The cards stay on the board, and the site remembers which card belongs to whom, so switching on again makes no second card. Deactivating the plugin does the same; uninstalling deletes that record.

## Receiving label changes from Kitchen

With **Receive label changes** on, adding the **Done** label to a callback's card in Kitchen marks that callback done on your site, and adding **Not a Lead** marks it not a lead, exactly as the **Done** and **Not a Lead** buttons do. The change is recorded as the person chosen under **Record actions as**, and the history says it came from Kitchen. The card then moves to **Done** as usual.

Nothing else done in Kitchen changes your site: not other labels, not ticking a card complete, not moving, editing or deleting a card, and not a lead's own card. A callback that is already closed stays as it is, whichever label arrives. Each Kitchen delivery is acted on at most once, even if the same delivery arrives again months later.

The site adds no labels to cards. Once it has handled a **Done** or **Not a Lead** label (it closed the callback, or the callback was already closed), it takes that one label off the card again, a few seconds later and in the background, so the card is ready for the next round. Other labels are never touched, and taking a label off never does anything on your site.

If the callback is reopened after its card got **Done** and some other label is added to that card later, the callback is not closed again: when Kitchen's message does not say which label was just added, the site acts only if the card has that one label. If a label change was left alone for that reason, the status line on the card says so: remove the other labels, then add **Done** or **Not a Lead** again.

### When your site says no

Your site wins a disagreement. If a label arrives but the site does not apply it (the callback was already closed by someone else or the chosen person may not act on it), the card is put back in the list that matches the callback's real status and gets a short line such as `SyteOps note: not applied (CB-12, reason: already_closed)`, with your white-label name in place of SyteOps if you use one. The note names only the reference and a reason code, never a name, number or email address, and it goes away the next time the card is updated. A label that was not handled stays on the card. If the callback was already closed, its label is taken off like a handled one.

It needs, besides everything sending needs: the webhook secret, the **Done** and **Not a Lead** label ids, and the person under **Record actions as**, who must have a slot on Roles & Users and Callbacks access that allows acting. Saving the card gets that person ready to record actions. Callbacks must be on, with contact details stored in Full. The status line names whatever is missing.

### Setting it up

1. In Kitchen, create a webhook for the event `task.label_added`. Its address is shown on the card under **Receive label changes** (it ends in `/wp-json/syteops/v1/kitchen/events`). Kitchen sends every board's events to it; your site ignores every board but yours.
2. Paste the secret Kitchen shows into **Webhook secret** and choose **Save Settings**.
3. **Before turning receiving on**, add a label to one of your cards in Kitchen and reload the card. **Last signed delivery** should show the time and `task.label_added`. If nothing arrives, a firewall or Cloudflare may be challenging Kitchen's request: allow that address there, then try again. If the card shows **Last refused delivery** instead, Kitchen did reach your site and was turned away: "signature did not match" means the secret pasted here differs from the one in Kitchen, and "no webhook secret saved here" means the field is empty.
4. Turn **Receive label changes** on, save, and try the **Done** label on a test callback.

If you rotate the secret in Kitchen, paste the new one into the card. A delivery with a wrong or missing signature changes nothing.

### If your firewall challenges Kitchen

Kitchen's signed delivery is a POST from Kitchen's servers. A firewall (Cloudflare or another) that challenges unknown countries or bots can answer it with a challenge page (HTTP 403), so Kitchen reports that the delivery failed and tries three times. The fix is a rule that skips the check for POST requests to the webhook address only (the signature still protects it), or one that allows Kitchen's addresses. The running card needs no webhook: only sites that use the **Done** and **Not a Lead** labels need this.

## Limits

Kitchen allows each member 60 requests a minute. SyteOps uses at most 30 a minute, and when Kitchen asks it to wait it sends nothing until the wait is over. Cards are sent by WordPress scheduled tasks.

- When Kitchen cannot be reached, refuses the token or cannot find the board, everything waits and is tried again, after longer and longer waits of up to an hour. Nothing is dropped. After you fix the cause, sending can take up to an hour to resume.
- When Kitchen refuses one particular card, that card is tried eight times; after that it waits for its record to change again.

### "Held, not confirmed"

If Kitchen's answer is lost while a card is being made, the sync looks for the card before making another. On a very large board (more than 2,500 cards), or when Kitchen does not say how many pages the board has, it cannot be sure, so it makes no second card and names the reference on the status line. Look on the board: make sure one card has exactly that reference as its title (make one if there is none). The sync takes it over the next time the record changes.

## Troubleshooting

| The card says | What to do |
|---|---|
| Kitchen did not accept the API token. | The token was deleted or mistyped. Create a new one and paste it. |
| The token works, but it cannot see that board. | Check the board id, and that the token's member belongs to the board. |
| Kitchen answered with a redirect, which is never followed. | Check the workspace name. |
| Members check (GET /members) failed, HTTP 4xx: Kitchen refused the request as invalid. | The token went to an address that is not your Kitchen's API. For a white-labeled portal, set the **Kitchen address**. |
| The saved Kitchen address is not a public host name. | Enter just the host name, such as `portal.example.com`, and save. If it already is one, it points to a private or reserved network address: correct its DNS records. |
| The Kitchen address was not saved. | The name could not be found, or it points to a private or reserved network address. Enter your public portal's host name, or leave the field empty for kitchen.co. |
| Kitchen asked this site to wait before calling again. | Wait a minute and test again. |
| This site could not reach Kitchen. | A network problem between your server and Kitchen. Try again in a minute. |
