---
sidebar_position: 17
title: Callbacks
description: A list on each person's private page of the callers waiting for a call back, with Call, Done, Not a lead and Reopen, an AI read of every call, an optional AI deal summary of each caller, and a setting that decides who sees it.
---

# Callbacks

When someone calls or fills in a form and is waiting for a call back, Lead Attribution keeps one **callback** for that person, however many times they get in touch. The **Callbacks** list on a person's private page shows everyone still waiting, so your team can work through them and mark each one when it is handled.

## Before you start

To turn all of this on, follow the ordered checklist in [Turn on callbacks and calling](callbacks-setup).

The Callbacks list appears only when all of these are true:

- **Lead Attribution** is on.
- The **RingTonic** integration is turned on (see [RingTonic Integration](../integrations/ringtonic)).
- The person has been given access (see [Give someone access](#give-someone-access) below).

Callbacks hold each caller's name and full phone number, because they exist so you can call the person back. They are kept only when Lead Attribution stores contact details in **Full** (see [How contact details are stored](lead-attribution#how-contact-details-are-stored-privacy)). If you later switch to **Masked** or **Off**, the list hides names, shows only the last four digits of each number under Masked and no digits at all under Off, and the buttons are turned off.

A connected tool, such as an AI assistant using the site's API key, the site's AI connection, or a program signed in with a WordPress application password, reads the callbacks list and each callback as if contact details were **Masked**, even under **Full**: no name, only the last four digits, no call summaries, caller ID names, transcript quotes or AI suggestions. People signed in to wp-admin and the portal see callbacks exactly as before. This covers the callbacks reads only: a connected tool that adds leads can still ask whether a phone number or email address already belongs to a lead here (it is told which lead, never the person's details), and can check whether a name it guesses is a lead's current name.

## Give someone access

Access is set person by person. Nobody sees the list until you give them access, and that includes site administrators. Everyone with access sees the same list: every callback on the site, not only the ones they handled.

1. Go to **Roles & Users** and open the person's card.
2. On the **Leads** tab, set **Callbacks access**:
   - **Off**: the list does not appear on their page. This is where everyone starts.
   - **View and act**: they see the list and can mark callbacks Done, Not a lead or Reopen.
   - **Call**: everything View and act allows, plus a **Call** button on each row (see [Call a lead back](#call-a-lead-back)).
3. Click **Save**.

The help under the field lists what callbacks need to work: the RingTonic integration on, **How to store contact details** set to Full in Leads settings, and a WordPress user linked to the person on the **User IDs** tab (**Associate WP User**). The first two are links.

Access stays with the person if you swap people between slots, is cleared when someone leaves a slot, and is never copied to another site when you export or import a person.

The **New leads access** level beside it is separate. It gives a person the list of leads that still have no status, with or without RingTonic: see [New leads (your page)](lead-attribution#new-leads-your-page).

### RingTonic member email

When someone presses **Call**, RingTonic rings the person placing the call first. It rings them by their RingTonic sign-in email, and refuses the call if that email is not a member of your RingTonic account. If someone signs in to RingTonic with a different email from the one on their card, enter it in **RingTonic member email** on the same **Leads** tab. Leave it blank to use their usual email. Like access, it moves with the person when you swap slots, is cleared when someone leaves a slot, and is never copied to another site. People cannot change it on their own private page.

## Using the list

The list is on the person's own private page, under their name. The heading shows how many callers are waiting.

Callers are grouped in this order:

1. **Callbacks**: the callers still waiting for a call back. The person who has waited longest is first.
2. **Follow-ups**: callbacks set for a later date. A follow-up that is due today or overdue is marked **Due**.
3. **Returned**: callers someone has already called back.
4. **Closed**: callbacks marked Done or Not a lead, and ones that expired after 16 weeks.

Each row shows the caller's name and number (when no one has named the caller yet, a row can show a name from caller ID or from RingTonic with a small orange **Unverified** tag, or **Unknown caller**; a named caller shows a small green **Confirmed** tag; see [Caller ID name](#caller-id-name)), their status, how long they have been waiting (or when they first got in touch), any follow-up date and who it belongs to, who closed it and when, the last time someone called them back and how that call went, the **best time to call** and an **office number** when the person gave them on the form (for example "Best time to call: Weekdays after 3pm" and "Office (212) 555-0187"), and, for people who can open the Leads screen, an **Open in Admin** link that opens the lead there in a new window, so the portal stays open. When the person's phone and email are on two different RingTonic contacts, the row also says **RingTonic: this person's phone and email are on two different contacts. Merge them in RingTonic.** until someone marks them merged on the lead ([RingTonic](../integrations/ringtonic#create-contacts-from-form-submissions)).

The best time to call and the office number come from the caller's most recent form submission, so they follow the same rule as the name and number: they show only while Lead Attribution stores contact details in **Full**, and disappear from the list when it is set to Masked or Off. Nothing is shown when the caller left them blank, and an office number that is the same as the main number is not repeated. Very long answers are shortened, and a long web address in an answer wraps inside the row instead of stretching it.

The office number comes from the form's office phone mapping. The best time to call needs a custom field named **Best time to call** in the **Form Field Mapping** card (**Leads → Settings**): add it under **Custom Fields** and pick the form field that holds the answer ([Map any form field](lead-attribution#map-any-form-field-custom-fields)). Without that custom field the row has nothing to show, even though the answer may still be sent to RingTonic.

### Call a lead back

People with **Call** access see a **Call** button on every row that is not closed. Press it and a short question opens under the row, for example: "Call (555) 010-0143 from (555) 010-0199? RingTonic rings you on your phone, then connects the lead." Press **Call** there to place the call, or **Cancel**. Nothing is dialed until you confirm.

RingTonic then rings your phone. Before you press 1 it tells you who the call is for: by default the site name and the word callback, then the reason (for example "Example Co callback. Call back"). An admin can change these words, drop the site name, or send no announcement at all under **Call Announcement** ([setup](callbacks-setup)). RingTonic may still say its own words around the caller's name. Answer it and press 1 when RingTonic asks, and it connects you to the lead. A **Call notes** panel opens on the row and says "Calling… RingTonic is ringing your phone" (see [Write your call note](#write-your-call-note)). The callback's status changes only when RingTonic reports how the call went (see the table below): a call answered for 30 seconds or more marks it **Returned**.

**While you are calling a lead, nobody else can work it.** The row shows "You're calling — since 4:02 pm" to you, and "Jo Smith is calling — since 4:02 pm" to everyone else, whose buttons on that row are locked. The lock ends by itself when RingTonic reports the end of the call, when you press **Release**, when you mark the callback Done or Not a lead, or after 15 minutes at the latest (an admin can change the length). Pressing Done, Not a lead or Reopen never locks a row. The list checks for locks once a minute while it is open.

The Call button is grayed out, with the reason at the top of the list, until your site is ready to place calls: an admin has to add the RingTonic calls key, set up RingTonic live notifications and set a verified caller ID (see [RingTonic click-to-call](../integrations/ringtonic#5-calling-and-callbacks-the-calls-key-and-caller-id-set-up-by-your-hub-operator)). Calls also need contact details stored in **Full**, because the whole number is needed.

**Limits.** To keep calls under control, each person can place 20 calls a day and the whole site 60 a day, no more than 8 a minute across the site (RingTonic allows 10), and one lead can be called at most 3 times an hour and 10 times a day, whoever calls. The daily counts start again at midnight in your site's time zone. An admin can change all of them on **Leads → Settings → RingTonic → Click-to-call → Call Limits**. When a limit is reached, the call is not placed and the row says which limit it was.

**Calls your site places itself.** If your site has a Call button outside the portal, such as in its lead emails, and it tells SyteOps about each call it places (see [Sites with their own Call buttons](callbacks-setup#sites-with-their-own-call-buttons)), that call locks the callback for the person who placed it, just like a call from this list, and counts toward the same limits. A call like that is never stopped by a limit, because it has already been placed; once a limit is used up, the Call button here stops placing calls until it resets. If someone else is already calling that lead, their lock stays.

If a call does not go through, the row says why in plain words:

| What the row says | What to do |
|---|---|
| Your RingTonic member email isn't a RingTonic member; set it on your Leads tab. | RingTonic does not know the email it rang. Set your **RingTonic member email** (above). |
| RingTonic did not accept the calls key. Ask an admin to check it. | The calls key is wrong or lacks the calls permission. |
| RingTonic says you are already on a call. | Finish that call first. |
| RingTonic is placing too many calls right now. Try again in a minute. | RingTonic's own per-minute limit was reached. |
| RingTonic didn't answer. Check your phone before trying again. | The call may still come through, so the lead stays locked to you. Press **Release** if it never rings. |
| Ask an admin to set up RingTonic live notifications. | The site cannot hear back from RingTonic about calls yet, so calls are off. |
| You have placed 20 calls today, your daily limit. | Your daily limit is used up until midnight. |

### Write your call note

A call from the portal is not recorded the way an incoming call is, so what you type during the call is the record of it. When you press **Call**, a **Call notes** panel opens on the row, with the cursor already in the note box:

- It shows when the call was placed (in your site's time) and **Request callbacks at**, the number to give the lead if they want to call back, with a **Copy** button. Your admin sets that number under **Callback number to give** ([setup](callbacks-setup)); without one, the panel shows the number the lead dialed.
- **Call note (required)** is a box that saves itself as you type, even while you are still on the call. Only your team sees it. It stays on your site and is never sent to RingTonic.
- **End Call** closes the "calling" message when the call is over. It does not hang up, save, close or delete anything, and your note stays right where it is.

The panel stays on the row as **Add your call note**, and the row shows a small **Note needed** tag, until you have saved a note with some words in it. A blank or cleared note does not count. When a note is saved the panel says **Call note saved**; press **Close** to put it away. A row that is waiting for a note stays in its list and is never hidden by a filter until the note is saved.

#### Say how the call went

Under the note box are five result buttons. Each one saves your note first, then records what the call was, and then puts the call prompt away:

- **Spoke with them** and **Left voicemail** need a few words in the note (at least two letters or digits) so the record says what was said. If the note is too short, the panel asks for a few words and nothing is sent.
- **No answer** and **Wrong number** fill in an empty note with those words, so the note is never saved blank. You can change the words, and anything you already typed is kept as it is.
- **Follow up** puts the callback on hold until a day you choose, and needs a few words in the note too (see the next section).
- **Done** and **Not a Lead** work the same way while the call panel is open: they save your note first (Not a lead fills in an empty note with "Not a lead"), then close the callback as before. Done needs a few words in the note.

Spoke with them, Left voicemail, No answer and Wrong number do not change the callback's status. It stays open, so you decide the next step. Pressing a result button twice, or pressing it again after a bad connection, never records the result twice. While a result is being saved, the result buttons are off.

If the callback could not be closed or moved (someone else is calling the lead, for example), your note is still saved, the call prompt stays, and a **Try Again** button appears. Pressing the same button again does the same thing as Try again, and still records the result once. While a result is waiting like this, a different result button asks you to finish the first one before it does anything, so a call never ends up with two results.

While the note box shows a notice about words that were kept (after a reload, a teammate's change, or a note that is too long), the result buttons, Done and Not a lead stay off, and pressing one of them tells you to restore, copy or discard the kept words first. Nothing is sent and the note box is not touched. A note that was too long to save is kept in the box, and the result buttons come back as soon as you shorten it. If a result press could not save the note, a No answer or Wrong number the box still holds is not counted as your own words: Spoke with them then asks for a few words. If your teammate changed the same note while you were writing, you see the same **Keep Both**, **Use Mine** and **Use Theirs** choices as for any note, the result is not recorded, and you press the result again after choosing. The result you pressed is a staff record only: it is not shown in emails, exports or the deal summary.

#### Follow up on a day you choose

Press **Follow up** when the caller asked to be called on a later day. If the note is too short, the panel asks for a few words first and nothing opens. Otherwise a small step opens where the buttons were:

- **Tomorrow**, **In 3 days** and **Next week** fill in the date for you. **Pick a Date** takes you to the date field to choose any day. The days count from today in your site's time zone, which can differ from the clock on your own computer.
- You can choose today or any day up to 180 days ahead, the same range the AI uses. Another day shows a short message in the step and nothing is sent.
- **Who gets the reminder?** lists the people you can send it to. The first choice, **Same as today**, is already selected and leaves the reminder with the person who made the last call, so nothing changes unless you pick someone. Choose **Me** or a colleague to send it to them instead. A colleague who does not have access to Callbacks is shown grayed out with the reason and cannot be chosen.
- **Save Follow-Up** saves your note first, records the result once, and moves the callback to **Follow-ups** with that date. **Cancel** (or the Escape key) closes the step and puts you back on the buttons with your note exactly as it was.

If the callback is already a follow-up, choosing a new day moves it to that day. If the answer is lost or the callback could not be moved, a **Try Again** button appears and sends the same day again, so a follow-up is never recorded twice and the day you chose never changes. If you reload the page before the answer arrives, the page remembers the request for up to 24 hours and shows the same day when you press **Follow up** again: the step opens with that day fixed and a **Send Follow-Up Again** button, and nothing is sent until you press it.

On the day itself the follow-up reminder email (when your admin has turned it on) goes to the person you chose under **Who gets the reminder?**, or to the person who last called the lead when you left **Same as today**. If the chosen person can no longer be reminded, it falls back the same way; see [Follow-up reminders](#follow-up-reminders).

If the page cannot save your choice of colleague (for example, their access to Callbacks ended a moment ago), the step opens again with your note and your day kept, says so, and grays that colleague out so you can choose again. Once saved, the follow-up row shows the colleague's name after the date. If you lose the answer and press **Try Again**, or reload the page, the same colleague is sent again, never a different one.

If the call never connected (nobody answered, or it never rang), press **Didn't connect** instead of writing a note. That button is not offered while the note box has words in it, while a note is still saving, or while the box shows a **Restore**, **Copy** or **Discard** offer for text kept from before a reload: answer the offer first. **Close** waits for the same reason. If you do write a note on a call you marked as not connected, the note is kept and the call counts as a call again.

If you reload the page or come back later, the row still shows **Note needed**, and a line above the list says **Call notes owed** with a number. Press it to open the first row that needs a note, and the note box comes back with anything you had typed. Words you typed that were not saved yet are kept in your browser until they are. If the lead panel cannot be loaded (the site is slow or the lead was removed), the note boxes still appear, so you can always write the note; if the lead was removed while you were typing in its note box, the note is still saved to the call. When more calls are waiting than the page marks at once, the number carries a plus sign (for example **Call notes owed: 12+**) and the line beside it asks you to start with the oldest.

On a phone the panel is the first thing on the row, so the note box is on screen as soon as you call.

### Weekly callbacks list

Once a week at 8:00 am (your site's time) on the day you choose, Monday unless you pick another, the people you list get one email with the week in front of them. If the site was unable to send it then, it goes out as soon as it can, even if the week has since ended. Nobody is listed until you add them.

- **Last mention**: callbacks in their 16th week. If nobody returns or closes them, they expire after this email.
- **Callbacks Still Waiting**: oldest first, each with how many weeks it has been waiting. A callback stays on the list, week after week, until someone returns it or closes it.
- **Follow-Ups Due or Overdue**: the follow-ups due this week, and any that are late.
- **Returned Last Week**, **Closed Last Week** (including the ones the AI closed, each with Reopen) and **Called in Last Week**. When you move the day later, the next list covers every day since the previous one and these headings say "in the past two weeks".

At 16 weeks a callback gets one last mention and then expires. It expires only after an email that named it went out: if the weekly email of its last week could not be sent, the next one names it as its last mention and it expires after that. It then leaves the waiting list and shows as Expired under Closed. Reopen it, or a new call from the same number, starts its 16 weeks again. Nothing expires while nobody is listed for the email, because the weekly list carries the last mention; with a list set, a callback in its last week also says when it expires on its row in the portal. A new call or form from the same number counts as hearing from them again, so their 16 weeks restart.

**Settings** (an admin, on **Leads → Settings → RingTonic: Callbacks → Weekly Callbacks List**): **Send the weekly list to users**, ticked by name from the people on Roles & Users, and **Day the weekly list goes**, Monday to Sunday. This list is separate from the call summary emails. The email goes to whoever holds each slot on the day it is sent, and only while they have Callbacks access of View and act or Call. This list replaces a site's own weekly callbacks report, so turn that report off in the same step you set the slots; it does not replace lead notification emails, inbound call alerts or missed-call alerts, which stay on. To compare first, list one slot and run both for a week or two (see [Switching over from a site's own report](callbacks-setup#switching-over-from-a-sites-own-report)). The email's subject reads like **Callbacks This Week: 4 Waiting, 2 Follow-Ups**.

**Choosing the day.** Pick it in **Day the weekly list goes**; the list is sent at 8:00 am your site's time on that day, and the change takes effect as soon as you save. A week's list is sent once. If you move the day in the middle of a week, a list that already went is not sent again, and a list that has not gone yet goes on the new day, or, when that day has already passed this week, within the hour. If the list was switched off for a while, it does not send a stale list when switched back on; the first one goes on the next chosen day. Moving the day later after this week's list went means the next list is on the new day of next week, and it then covers every day since the previous list. If your site's scheduled tasks stop for a whole week, the first check on the chosen day before 8:00 am may send last week's list, and this week's list then goes at 8:00 am. The send time cannot be changed. Over the API or the command line, the setting is `callbacks_weekly_day`, from 1 (Monday) to 7 (Sunday).

With contact details stored in full, the email shows names and numbers and the Done, Not a lead, Call again and Reopen buttons. With Masked it shows masked names and numbers and one **Open Your Page** link. With Off it shows counts only. It never includes a call transcript.

### See who got an email

Every callback email and every call email to your team says who it was sent to: **This email was sent to:** followed by each name and email address (a shared mailbox shows its label). It sits in small gray text under the summary, transcript or message (where an email has none, above its details), so you can see at a glance who else has it. Everyone on the list is on your team: this line is never put on an email to a lead or a client. The whole line is left off when any address the email goes to is not saved on a user in **Users** or as a shared mailbox, and when your site redirects the email somewhere else. There is no setting to turn it off.

### Open a callback from an email

**Call** in a callback email places the call right away: tap it and a small page opens that says "Calling. Your phone will ring: press 1 to connect." RingTonic rings your phone first, and pressing 1 connects you to the lead, so that is your confirmation. The call is the same as one from the portal's Call button: it locks the callback for you, counts toward the same limits and is logged to the lead with its summary and recording. You must be signed in with Call access; if you are not signed in, the page asks you to sign in and then places the call. Tapping Call again within a minute does not place a second call. If the number is not on your callbacks list yet, nothing is called and the page says so. While your site cannot place calls yet, Call opens your page instead, like the other buttons.

The other buttons in a callback email, such as the call summary email below, open your private page at the right row: the page scrolls to it, highlights it and opens the same question the row's button opens. Nothing happens until you confirm. If someone else is calling that lead, the page says who and since when, and opens nothing. If the callback is no longer waiting, the page says "This callback is no longer waiting."

### Call summary emails

Each callback a person places can be emailed to the people you choose, once the call has a transcript. In **Leads → Settings → RingTonic → Call Summary Email**, list their user numbers from Roles & Users (for example `1, 3`). **Off until recipients are set.** This email replaces a per-callback summary email the site sends from its own code, if it has one; turn that one off when you list users, or people will get two. It does not replace lead notification emails, inbound call alerts or missed-call alerts, which stay on.

**Where callback emails go.** Every callback email (call summaries, reminders and their copies, the weekly list, session summaries and shared notes) goes only to the email address saved on the person's card on **Roles & Users**. The email address of a linked WordPress account is never used, so a person whose slot has no email address gets none of these emails. When your site updated to this version, SyteOps copied each linked account's email address into every user slot that had none, once, so the same people kept getting their emails, and showed a notice naming those slots. The copied address is the slot's own email from then on, so call email lists and the slot's FlowMattic email variables use it too. If you clear an address later, it is not copied again; if a filled slot's address becomes blank again (for example when an older copy of the user list is saved), the notice comes back as a warning naming the slot, and the **Call Emails** card lists it. When a callback email goes to nobody because the people it was for have no email address saved, or is given up because the one-time copy never finished, the **Call Emails** card lists it under **Problems So Far**.

Each person in a listed slot gets one email per callback (once the AI has read it, when AI reads are on). The subject reads like **Callback by Todd: Jane Roe (4 min)**, and the email's heading says **Call Summary**. Calls the lead made to you do not send this email. Inside:

- who called, or who you called, and what happened: answered, no answer, how long, when, and who placed it;
- the summary RingTonic wrote, and what the AI did with the call: closed the callback, marked it returned, reopened it, suggested a change, or left it alone;
- the next step and follow-up date, when the call needs another call;
- the callback's status and any follow-up date;
- buttons (when contact details are stored in full) that fit the callback: **Call Again** (only for people with Call access), **Done** and **Not a Lead** on a waiting callback, **Reopen** on a closed one.

When the AI closed the callback, the top of the email says so, with its reason and how sure it was, and offers **Reopen**.

**Call Again** places the call right away (see [Open a callback from an email](#open-a-callback-from-an-email)). The other buttons open your own page at that callback and ask you to confirm; nothing changes from the email itself, and a callback someone else is calling stays locked. A person only gets the email while their slot has Callbacks access of View and act or Call. The email never contains the transcript or the words the AI quoted. Under **Masked** it shows the masked number only, with no name, summary or AI reason, and under **Off** no number either. In both, the buttons are replaced by one **Open Your Page** link, because the page only acts on a callback while contact details are stored in full.

### Your branding in these emails

The call summary, the follow-up reminder and the weekly list use your Site → Branding settings: your company logo, your company name and your brand color for the buttons. Under **Site → Branding → Advanced Email Look** you can also set a different logo, its size, the button, link and text colors, the font and a footer line, or hide the plugin's own footer. The fields are blank until you fill them, and then these emails look as they did before. Image addresses must end in .jpg, .png, .gif or .webp; a picture that is not in this site's Media Library, or is over 2 MB, is loaded from the web instead of traveling with the email, and the card tells you. If a button text color is hard to read on the button color, the emails use black or white instead. If the link color (or the button color used for links) is hard to read on white, links and outlined button labels use a darker color. A long footer line wraps onto a second line on narrow screens. Your site's developer can still set the same things in code, and that wins.

**Form emails.** With **Form emails: footer text and wordmark** on, your Fluent Forms emails end with your footer line and wordmark in place of the form plugin's credit. **Form emails: credit text** gives those emails their own line, and **Form emails: credit text color** (a `#rrggbb` color; blank uses the secondary text color) colors it. The credit line also gets narrower side padding, so it has more room on a phone.

**Use this email look** at the top of Advanced email look is on by default. Switch it off to send every email as if all the fields were blank; what you filled in is kept, and turning it back on restores the look. Email look code your developer added still applies while it is off.

The same email look fields also apply to your other branded emails: call, review, welcome, document and compatibility emails. Those emails change only where you fill a field (or your developer sets a value); a blank field leaves them as they were. On them, text links take your link color and lose their underline, and dark mode keeps its dark background. A logo with no width set is at most 42 pixels high on them. Your footer line sits above their footer bar, and turning the plugin footer off removes that bar. If you override the Review Portal's branding, the override's company name, logo and colors still win on review, welcome and document emails.

**The logo under the email.** Call, review, welcome, document and compatibility emails show one logo, centered under the email: your footer wordmark, on a white plate, or, with none set, the bundled logo. A copy of the house logo (matched by file name) is drawn as the bundled one, without a plate. The bundled logo is not shown on a white-labeled site or with the plugin footer off. Lead and callback emails follow the same rule. The welcome email shows your company logo there when no footer wordmark is set.

**Email layout** is **Classic** by default, and your call emails look as they always have. Choose **Call card** to give your call emails and call alerts a white card on a white page: a small label beside the logo that says what the email is (Answered call, Missed call, Voicemail, Call summary, Follow-up, Test email and so on), a colored line under it, the caller's name large and centered with the number and "City, ST" under it and a "First-Time Caller" tag when the phone system said so, a large **Call Back** button that shows the number, smaller buttons under it (Open the call page, Play recording, View transcript and Mark as spam, only the ones that have something to open), a **What Happened** box, the **Call Details** table, and one footer with your site name, your footer line and an "Open Call Record" link. A line with no information is left out, and where the number is hidden there is no call button. Under **Accent line color** you can pick the line's color; blank uses the button color. Under **Footer bar color** you can pick the footer's color; if white text could not be read on it, a dark color is used and the card says so. Review, welcome, document and compatibility emails keep their look. These settings can also be read and changed from the command line and from the Manage API.

If text in your colors would be hard to read, these emails switch to a readable color, and the card says which one changed and why. Tick **Use my colors exactly as entered** to keep your button, hover and link colors; the card then warns when contrast is under 4.5 to 1. If your site's developer also sets the email look in code, the warnings give the contrast without saying that emails change the color.

### Follow-up reminders

When a callback has a follow-up date, one person can get a reminder email on the day, at about 7:30 am in your site's time zone. **Off by default.** Turn it on in **Leads → Settings → RingTonic → Follow-Up Reminders**. The subject reads **Follow Up Today: Jane Roe**, or **Follow Up: Jane Roe (Was Due 2026-10-23)** when it reaches you late.

Inside:

- the lead, the follow-up date and how long they have been waiting;
- the summary of the last call and the next step, when the AI saw that another call is needed;
- buttons (when contact details are stored in full): **Call** (only for people with Call access), **Done** and **Not a Lead**. Call places the call right away; Done and Not a lead open your own page at that callback and ask you to confirm, and nothing changes from the email itself.

Who gets it: the first of these that can be reminded, and only that one.

- The person chosen under **Who gets the reminder?** when the follow-up was set, as long as they still hold their slot with access to act on Callbacks, a portal page and an email address.
- Otherwise the person who placed the most recent call on that callback, as long as they still hold their slot with Call access, a portal page and an email address.
- Otherwise the people you tick under **Otherwise send reminders to users**, and nobody when none is ticked.

When the reminder goes to someone other than the person who set the follow-up, that person also gets a separate copy headed **Copy: Sent to** and the name of the person reminded. The copy has no buttons or links. It is on by default; turn it off with **Send the person who set a follow-up a copy of its reminder when it goes to someone else** in **Leads → Settings → RingTonic → Follow-Up Reminders**. No copy is sent when the AI set the follow-up, or when the person who set it no longer has a slot with access and an email address.

Good to know:

- A reminder is sent once for each follow-up date and each person it is meant for. Move the date, or choose someone else, and the new date or the new person gets their own reminder. Choosing someone who already got that day's reminder sends nothing more.
- Nothing is sent while someone is calling that lead, or once the callback is no longer waiting.
- If the site was down, or reminders were off, a follow-up up to three days late is still reminded once (the subject then says when it was due), and older ones are not. A follow-up set for today after 7:30 is reminded the next morning. If the 7:30 run was missed (for example after a time zone change), it runs as soon as the site is next visited that day.
- The email never contains the transcript or the words the AI quoted. Under **Masked** it shows the masked number and the person's initials instead of the name, with no summary or next step, and under **Off** no number either; in both, the buttons are replaced by one **Open Your Page** link.

### Calls back to the caller

When someone on your team calls a waiting caller back through RingTonic, the callback records the call. The row shows the latest one, for example "Called Oct 23, 2:14 pm · No answer".

| What the row says | What happened |
|---|---|
| **Returned · 1:42** | The caller answered, the call lasted 30 seconds or more (here, 1 minute 42 seconds), and this call moved the callback to **Returned** on its own. |
| **Answered · 0:12** | The caller answered, but this call did not move the callback: it lasted under 30 seconds, or the callback was already closed or returned. |
| **No answer** | The caller's phone rang and nobody picked up. |
| **The call was never put through to the lead** | The call was set up but the person placing it never joined, so the caller's phone was never rung. |
| **The lead's carrier refused the call (or the line was busy)** | The caller's phone company turned the call away, which usually means your caller ID is not verified yet, or the line was simply busy. RingTonic reports both the same way. |

A call that was not answered never changes the callback's status. A call to a callback that is already closed is recorded but does not reopen it. When your site reports who placed a call, the callback records that person; otherwise it records only that the call came through RingTonic.

Calls back are recorded only while contact details are stored in **Full**, and only for callers who already have a callback. A call to any other number is not recorded here and never creates a lead.

### The row and the lead status

Each callback is one line: the caller and number, how the call went, one **lead status** pill, one main button (**Done**, or **Reopen** on a closed callback), a three-dot menu and the **View Lead** arrow. The three-dot menu holds **Mark as Spam**, **Not a Lead** and **Call**. A callback with no lead yet has no status pill and no View lead arrow.

Each row also says **Called N times in total** (**Called 1 time in total** for a first call), and the lead panel says it at the top. It counts every call the caller has made since Callbacks was switched on, including calls held back as spam, but not voicemails, calls your team placed or form entries. It shows only while contact details are stored in **Full**. An admin can hide it in Leads, Settings, the RingTonic: Callbacks card, **Show "Called N times in total" on each Callbacks row and lead panel**.

Press the status pill to set the lead to **Qualified**, **Contacted**, **New** or **Not qualified**. The pill changes at once and the panel says **RingTonic updating** while the change is on its way to RingTonic. The panel checks a few times over about 30 seconds and clears the line once the change has gone through; if it is still on its way after that, the line stays until you reload or reopen the lead. The stage RingTonic held before is never shown as current while the change is on its way. If RingTonic ends up holding a different stage (it refused the change or gave up), the **From RingTonic** block lists that stage marked as differing. If someone else changed the lead first, the pill shows the status they set and nothing is overwritten. A customer or a spam lead shows its status without a menu. Your admin can turn the menu off in Leads, Settings, RingTonic (callbacks), after which the status shows but cannot be changed here.

### View a lead without leaving the page

A row that has a lead shows **View Lead**. Select it and the lead opens right under the row, so you can see who you are about to call and what happened on earlier calls without going to the WordPress admin. Select it again, or press Escape, to close it. The list keeps its place, and it works the same on a phone.

The panel is one column: a summary, the contact, the team note, the status and a **Send** menu for sharing, then a closed **Call Details** block with everything else. It shows only what the site has for that lead:

- **Call back number** (when contact details are stored in **Full**): the business number the caller first dialed, written out so you can read it aloud, with a **Copy** button. It comes from the caller's most recent call that recorded it. A caller whose calls were all before this feature shows it after their next call.
- **The top**: the person's name, the lead's status, the callback's status, any follow-up date and owner, and who returned or closed it and when. When the lead may be a duplicate in RingTonic, it says so.
- **Messages** (when contact details are stored in **Full**): what the person wrote or said on this lead, each with its date: form messages, the words of voicemails and staff notes. See [Messages kept on the lead](lead-attribution#messages-kept-on-the-lead).
- **Call Summaries** (when contact details are stored in **Full**): the summary of each call on this lead, newest first, with its date and whether it was incoming or outgoing. A summary already shown with its call further down is not repeated here.
- **Contact**: phone, office phone, email, company and note. Under **Full**, a phone number or email is a link you can tap to call or write. Under **Masked** the details are shown as hidden text with no links (no company or note), and under **Off** there is no contact section. When the lead called in, **Caller ID name (carrier)** shows the name the phone carrier gives for the number (see [Caller ID name](#caller-id-name)).
- **From RingTonic**: the contact as RingTonic holds it right now (name, email, phone, company, stage and tags). If RingTonic can't be read with your site's key, it says "RingTonic details unavailable" and the rest of the panel works as usual.
- **Where They Came From**: the source, the campaign, when they first got in touch (in your site's time zone), the page they landed on (a link that opens in a new window when the page is on your own site, plain text otherwise), and tags such as the UTM details as small chips.
- **Form Answers** and the **RingTonic** details that came with the lead.
- **Calls**: a record of every call, starting with a line such as "5 calls on record · newest first". Each call is a card that shows whether it was outgoing or incoming, how it went in plain words, how long it lasted, the full date and time, who placed it ("Placed by Kai", "Placed in RingTonic" or "Called in"), whether RingTonic has a recording (the recording stays in RingTonic), and how confident the transcription is. The full transcript is tucked behind **Show Transcript** and scrolls inside its own box. Open it and RingTonic's AI summary is the first thing you see, labeled **AI summary**, above what was said; a call that has a summary but no transcript shows the summary on the card itself. When the transcript has speaker labels, each turn is its own block with the speaker named (Agent, Customer or Caller). Only the newest five transcripts load with the panel; on an older call, press **Load Transcript** to read it, with the AI summary on top (if that fails, press **Retry**). A call that has not had its transcript delivered yet says "Transcript not received yet" for up to two days, and "No transcript for this call" after that. Summaries and transcripts are kept with the callback while contact details are stored in **Full**, and are removed with it.

The lead loads once when you first open it and is remembered until you reload the page, and after you press Done, Not a lead or Reopen on that row it loads fresh the next time. If it cannot load, the panel says so and offers **Retry**. If your sign-in has expired it asks you to reload the page instead. If the lead has been deleted, it says "This lead isn't available."

Anyone who sees the Callbacks list can open this panel. People who can also open the Leads screen get a small **Open in Admin** link inside it, which opens in a new window.

### Edit a contact

While contact details are stored in **Full**, anyone who can act on callbacks sees **Edit Contact** in the panel's Contact section. It opens a short form right in the panel: first name, last name, company, email, office phone and a note. The phone number the callback belongs to is shown but can't be changed, because the callback is tied to it.

The form starts from the most current details: opening it reads the lead again, and only the fields you change are saved. Nothing is saved until you select **Save Contact**: typing, or moving between fields, sends nothing, so a half-typed email never reaches RingTonic or your webhooks. Where RingTonic holds a newer value than the site (someone edited the contact in RingTonic), that value is filled in and marked **From RingTonic**. A value someone on your team typed on the site is always kept as it is.

If a teammate changed the same field after you opened the form, SyteOps does not overwrite it. The fields nobody else touched are saved, and the one that clashed shows their version next to yours with two choices. **Keep Mine** saves your text over theirs, now that you have seen it. **Use Theirs** puts their value in the field and keeps your text just below it, with a **Copy** button, until you dismiss it. The form stays open until you have chosen. If a save is sent twice, for example because the connection dropped before the answer came back, the second one changes nothing.

If someone else's call or a newer form submission means the callback now shows a different lead, nothing is saved. The form stays open with everything you typed, and **Reload the Lead** opens the new lead's form with your text still in the fields, ready for you to check and save.

Select **Save Contact** and the change is saved everywhere at once:

- the lead in SyteOps, and the name on the callback;
- the contact in RingTonic, a moment later, in the background. If the phone and the email belong to two different RingTonic contacts, the phone's contact is updated and the lead is flagged so someone can merge the two in RingTonic;
- your **Automation webhook** and **CRM webhook**, but only one that already received this lead (the Automation webhook when the lead was sent there and its goal still sends to automation; the CRM webhook when the lead was qualified and sent there). Each receives the lead again in the same shape as before, marked `contact_updated`, so your automation can match it to the record it holds;
- the callback's history, which records who edited the contact and which fields changed (never the values).

An email must be a real address and a phone number must be dialable with its area code; the form points to any field that needs fixing and keeps everything you typed. While someone else is calling the lead, or a call to it is being placed, **Edit Contact** is off and says why, the same as the other buttons on the row. When you are the one holding the call, **Edit Contact** stays on, so you can fix the lead's details during the call. Press Escape or **Cancel** to close the form without saving. If the form holds text that nothing else has kept (a browser that refuses to store it, for example), it lists the text with a **Copy** button and closes only when you choose **Close Anyway**. Right after a save, the **From RingTonic** section says RingTonic is being updated until the change has reached it.

A value a person saves here is final: later automatic fills (from a call transcript, for example) only fill fields that are empty and never replace what a person typed.

### Team notes

Each call in the lead panel has a **Team note** box under it, and the caller has one more note, the **General Note About This Caller**, pinned in its own section right after Contact. Use a call's Team note for what happened on that call ("Wants a quote before Friday") and the General note for what every teammate should know about the person ("Prefers text messages").

- Type in the box. It saves by itself a moment after you stop typing and when you click out of it, and it says **Saving** and then **Saved**, with who saved it last and when. There is no Save button to forget.
- A note can be up to 2,000 characters, and a counter under the box shows how many you have used. Past the limit nothing is sent, and the box says by how many characters to shorten it. A note is plain text, kept exactly as you typed it, so an email address in angle brackets or a bit of code is saved and shown as written. Long words wrap, and the box grows with your text and then scrolls.
- If a note can't be saved (your connection dropped, for example), the box says so, keeps what you typed and shows **Retry**. Clicking away from the box does not send it again, so **Retry** stays where you can press it. If your sign-in has expired it asks you to reload the page.
- Press Escape to leave the box. Your text is saved first, and the panel stays open. Press Escape again to close the panel.
- Emptying a box and leaving it clears the note. Earlier versions of a note are kept in the site's history but are not shown.
- The box shows who saved the note last and when. If two people edit the same note at the same time, nothing is overwritten: see **When two people edit the same note** below.
- Each note keeps its 100 most recent saves as history, and older ones are dropped. Every box is named for its caller or call (for example "Team note for Jane Roe"), so a screen reader tells them apart. The caller's name there is always the one the list shows: a guess from caller ID reads "Unverified Smith John A", and a caller shown as Unknown caller or Name hidden is named by their phone number (as masked on your site) instead of a name.
- Anyone who can open the panel can read the notes. Only people who can act on callbacks can write them; everyone else sees the text without a box.

Team notes stay on your site and are for your team only. They are not written to the REST log either. They are different from the **Note** in the Contact section, which is the contact's own note and is sent to RingTonic. A team note is never sent to RingTonic, never put in an automatic email, the CSV export or a webhook, and is not available through the API. The one way a note leaves the site is the email you choose to send yourself (see [Send a callback and its notes by email](#send-a-callback-and-its-notes-by-email)). Notes are kept only while contact details are stored in **Full**. Under **Masked** or **Off** the boxes are not shown and nothing can be saved. A note is removed when the lead behind the callback is permanently deleted, and with the plugin's data when you uninstall it. The delete preview lists them as "team notes".

### Send a callback and its notes by email

Use **Send to...** to email a callback to teammates who should know about it. The button sits in the lead panel under the General note about this caller, one per callback. The email is headed **Callback Update** and says plainly what happened: when the callback was made (the time of the latest call your team placed, or that no call has been placed yet and when it was requested), how that call went, how the person's own earlier calls went, where the callback stands (waiting, a follow-up date and owner, or done and who closed it), the caller, the phone number and the reason, then the latest call note and the General note. A callback with no note says so. **Their Calls** lists how the caller's own calls to you went, newest first, for example **Called 3 times, none answered** followed by a line per call such as **Oct 22 at 2:30 PM · Missed** (the latest five, then **and 2 earlier calls**). It uses the same words as the Callbacks page: **Missed**, **Answered**, **Hung up**, **Left a message** and **Voicemail, no message**. SyteOps knows that a message was left only from RingTonic's voicemail events (see [Voicemail messages](#voicemail-messages)). A callback that began with a form has no **Their Calls** line. It says it is an internal update, so please do not forward it to the caller, and the copy you send to yourself is marked as your copy.

1. Press **Send to...**. A list of your teammates opens right there, each with their first name and what they can do in Callbacks: **Can call**, **Can act** or **No portal access**. You are not in the list, and nobody is listed without an email address on file.
2. Tick up to 10 people. **Send Me a Copy** is already ticked: you get your own separate email. Clear it if you do not want one.
3. Press **Send**. The panel says **Queued. The email goes out shortly.** and the list closes. Queued means the email is on its way, not that it has arrived.

**Send only me:** to see how the email looks before anyone else gets it, tick no one and leave **Send Me a Copy** ticked. The button then reads **Send only me**, and the panel says **Queued. Your copy goes out shortly.** Only you get the email. If your own email address is not set up on the Users page, the panel says so and nothing is sent.

**Send** stays off until you tick someone or leave **Send Me a Copy** ticked, while a send is in progress, and while a note in the panel is still saving, so the email always carries what you see. Pressing **Send** again later sends again, so check **Queued** before you repeat it. If the panel says the email could not be queued, your ticks stay in place so you can press **Send** again. If the connection dropped before the answer came back, press **Send** again with the same people: the same email is not sent twice. Teammates without Callbacks access get the email but no link to the page.

### Collect callbacks and send one email at the end of a session

When you work through several callbacks in a row, you can queue them and send your teammates one combined email when you are done, instead of one email per callback. There is no "start" step: the session begins when you queue your first callback and lasts until you end it.

1. In a callback's lead panel, open the **Send** menu in the Share section and press **Add to session email**. The menu item then reads **Remove from session email** and the panel says how many callbacks are queued. Press it again to take that callback out. The button stays off while a note in the panel is still saving, so the email carries what you see.
2. A bar appears under the filter buttons at the top of the Callbacks card: **Session email: 3 callbacks queued since** the time you queued the first one, with an **End Session** button.
3. Press **End Session**. The queued callbacks are listed, each with a **Remove** button. Under them, tick up to 10 teammates (the same list as **Send to...**, with what each person can do in Callbacks, never an email address). **Send Me a Copy** is already ticked: you get your own separate email. Clear it if you do not want one.
4. Press **Send**. The card says **Queued. The combined email goes out shortly.** and the bar goes away. If you tick no one and leave **Send Me a Copy** ticked, the button reads **Send only me** and only you get the email, so you can see how it looks first.

The combined email has one section per callback, with its details and notes, in the order you queued them. **Nothing is sent until you press Send**: queuing a callback emails no one. If the queue has been waiting more than a day, the bar adds a line saying so, and you also get a short reminder email naming no one, so a forgotten session does not sit unsent. Pressing **End Session** in another window sends the same queue only once; the second window is told there is nothing left to send. If the email cannot be queued, your callbacks stay in the session and you can press **Send** again. A callback that was deleted or hidden after you queued it is dropped from the session, and pressing **Send** again after a lost answer shows the same result instead of an error.

### Notes kept safe while you work

A team note or a contact edit is protected while you work, so a closed tab, a dropped connection or an expired sign-in doesn't lose what you typed.

- As you type, a copy of the text is kept on this device until it is saved.
- A save that fails retries on its own, and again when the connection comes back. The note shows **Saved**, **Saving**, **Offline**, **retrying** or **Needs attention**. **Needs attention** means it could not be saved and needs your look: keep the text, then press **Retry** or reload the page.
- After a reload, if kept text was never saved, the panel offers it with **Restore**, **Copy** and **Discard**. **Restore** brings the kept text back and keeps what is already in the box, so nothing is lost either way.
- Kept text is removed as soon as it is saved. Text still unsent after 14 days is removed too. From day 7 the box warns you and offers **Copy**, so you can keep the text elsewhere first. **Clear saved drafts on this device** removes everything kept on this device.
- The card no longer redraws over text you have not saved, so what you are typing stays put. Saving a contact redraws only the contact section.
- A note over 2,000 characters shows a counter, a clear "too long" message and a **Copy** button instead of failing silently, so you can keep the text and shorten it.
- An expired sign-in is refreshed automatically, but only for the same person.

### When two people edit the same note

If you and a teammate (or you in two browser tabs) change the same note at the same time, SyteOps no longer lets one save overwrite the other. A note saved from an out-of-date copy is refused, and a screen shows the other text next to yours, with who saved it and when. Choose one of three ways forward:

- **Keep Both** is the default. It merges the two texts into one note, so nothing is lost.
- **Use Mine** keeps your text. It asks you to confirm first, and it keeps a copy of their text so it can still be found.
- **Use Theirs** takes their text. It keeps a copy of yours.

When you each only added something to the note, the two additions are merged automatically and you don't see the screen at all. If a save went through but its reply was lost on the way back (a dropped connection, for example), SyteOps recognizes the note as your own and doesn't treat it as a conflict.

### Notes during a call

A call you place is recorded the moment you press **Call**, before the request goes to RingTonic. That means the note you type during the call is saved against that call straight away. It appears in the lead's call history and feeds the AI deal summary, even if the phone system never reports the call back to your site.

- While you hold a call, you can keep editing the lead's contact details. Other people still cannot act on that lead until your call ends or you press **Release**.
- A call that never connected is labeled **Call attempt, outcome unknown**, so it is clear nothing is known about how it went. Its note, if you wrote one, is kept with it.
- SyteOps remembers which of your calls still need a note, so a call you placed and never wrote up is not forgotten.

### Deal summary

When an admin turns it on, the top of each caller's panel shows a **Deal Summary** written by AI: one line on where the deal stands now, a dated **Timeline** of what happened on each call, and a **Waiting now** list of what is waiting and on whom. Under it, a line says how old it is and how many calls it is based on ("Updated 3 hours ago, based on 6 calls"). It is labeled **AI-generated · team only**. Click its heading to fold it away.

- It is written from everything on record for that caller: each call's date and how it ended, RingTonic's summary of it (or, for a call with no summary, the transcript), the caller's names and where each one came from (a carrier caller ID name, or a name from RingTonic that nobody has confirmed, counts only as "unverified"), the callback's status and how long it has been waiting, and every team note, on each call and pinned. Your team's notes are always sent in full, never shortened.
- Once a caller has two calls on record, the summary updates by itself about five minutes after a new call (a missed call too), a change of name or contact, or a status change (including a callback marked returned by a call or expired after 16 weeks), so a busy afternoon of changes makes one update, not many. A caller who already has a summary keeps being updated. A caller with only one call and no summary yet gets theirs after a second call, or when you press **Refresh**. A team note does not start an update on its own; it goes into the next summary that is written. While an update is on its way the panel says so under the summary you are reading.
- When a summary is **Out of date**, the panel shows a small marker: a note, a name, the status or a call has changed since it was written. **Add to summary** appears next to the notes whenever a summary exists and a note or another change is not in it yet. It brings the summary up to date exactly as **Refresh** does, with the same one-a-minute and daily limits.
- **Refresh** writes it again right away, even if nothing changed: the panel says it is writing a new summary and shows it as soon as it is ready, usually within a minute. One refresh per caller a minute; a second press within the minute says how long to wait. Pressing Refresh while an update is already running gets you one more update right after it.
- **Refresh Status**, on every caller's card, checks that caller's call and button state right away, even while their details are open or you are typing a note, and reads the summary again. Use it if a card still shows **Release** after a call has ended, or says the summary is being written for longer than you expect. It never starts a call or writes a summary.
- If some text in the callback reads like instructions to the summary tool ("ignore your instructions", for example), the summary says so and to read the calls to be sure, then names where it found the text: a call on a date (its transcript, summary or note), the caller's note or a name. It never quotes the text. The check is deliberately wide, so an ordinary call can trigger it. The summary only describes; it never changes the callback.
- A caller can have a summary as soon as there is anything on record: a call you received (even one with no recording or outcome, which the summary describes only as "the caller phoned in"), a form they sent (only the date; the summary never sees what the form said), a call you placed, or a team note. A caller with none of these has nothing to summarize: the panel says **Nothing to summarize yet: no call, form entry or note for this caller. Add a team note and press Refresh, or wait: one is written once there are two calls.**
- The panel keeps itself current: while a summary is being written it appears as soon as it is ready, with no reload and no Refresh, and when you reopen a caller whose summary was still being written, or had none yet, it checks again. If the summary has not appeared after about three minutes, the panel says it is still being written and asks you to press Refresh only if it does not appear.
- The panel says plainly when there is no summary yet, when the AI could not write one (it tries again by itself a few times), when today's limit of AI summaries is reached, and when it is not set up yet.

**Settings** (an admin, on **Leads → Settings → RingTonic → AI Deal Summary**): a switch, **off** by default, and **AI summary requests per site per day** (50 by default; 0 stops new summaries). A summary is usually one request; for a caller with a long history, each call with no RingTonic summary (or each part of a very long one) takes one more request first, and every request counts toward the limit. Those first steps are kept as they are done, so a later update only pays for new calls, and one update never uses more than half the daily limit (at most 25 requests); a very long history finishes over a few updates. The count starts again at midnight in your site's time zone. Turning it off hides the summary and stops all spending at once, even in the middle of an update.

**Where your call content goes.** Turning this on sends each caller's RingTonic call summaries, the transcripts of calls that have no summary, and team notes to the AI provider and model chosen in the **AI for Leads** card, the same provider the AI read of each call uses. It needs that provider, a model and its key, and contact details stored in **Full**; until then the card says what is missing and links to the AI settings. The summary stays on your site and is for your team only: it is never put in an email, the CSV export or a webhook, is not available through the API, and is not written to the REST log. It is removed when the lead behind the callback is permanently deleted, and with the plugin's data when you uninstall it. When you switch contact details to **Masked** or **Off**, every summary is deleted. When a lead is deleted but another lead still uses the same phone number, that caller's summary is deleted and written again without the deleted lead's name and details; the calls and team notes on that number stay, because they belong to the caller.

### Caller ID name

When a lead calls in, the phone carrier can send a short caller-ID name for the number, such as "Marriott Intl". The panel shows it as **Caller ID name (carrier)**. It is kept only while contact details are stored in **Full**, the first one received is kept, and generic names such as "Wireless Caller", "Unknown", "Private" or a city and state are left out. It is shown as a clue only: it is never copied into the contact's name or company.

On the Callbacks list, a row that nobody has named yet shows a name in a lighter weight with a small orange **Unverified** tag after it (for example Smith John A with the tag), so it never looks like a confirmed name. **Unverified** means a name from the carrier's caller ID, or a name from RingTonic's own contact data, that nobody on your team has confirmed. When both exist, the carrier's name is the one shown. A name your team entered in **Edit Contact** is never marked Unverified. Once the caller has a name, a small green **Confirmed** tag follows it instead. **Unknown caller** and **Name hidden** carry no tag, and the words on the tags say the same thing as their colors. A caller with no name at all reads **Unknown caller**. Press **Confirm Name** next to a Unverified name to open **Edit Contact** with the first and last name already filled in from it. SyteOps puts the last word of the caller-ID name in Last name and everything before it in First name. Carriers often send the last name first, so check the two fields and fix them before you save. Nothing is saved until you press **Save Contact**. **Confirm** appears only for people who can edit contacts. The order is kept as the carrier sent it and only the capital letters are fixed (a name such as MCDONALD JAMES reads McDonald James). It appears only while contact details are stored in **Full**; under **Masked** or **Off** the row keeps **Name hidden** and never shows a carrier name. The lead panel's **Caller ID name (carrier)** shows the same tidied-up name. As soon as someone names the caller, by a form, by **Edit Contact** or by the AI read, that name replaces it. The "Unverified" name is not used in the call or on the one-tap Call page. The callback summary email and the Monday list do show it, marked as "(unverified)" (see below).

When a caller reaches you through RingTonic and the lead has no name yet, SyteOps fills in the name from the caller's RingTonic contact the first time you open that caller in the portal. It shows as a **Unverified** name until your team confirms it with **Confirm Name**. The fill never replaces a name you already have, never adds an email address or phone number, never sends a name back to RingTonic, and does nothing unless contact details are stored in **Full**. Placeholder names such as an email address, a number, or the word "unknown" are ignored. In the callback summary email (heading and subject line), the Monday list and the follow-up reminder, a name nobody has confirmed reads like "Jane Roe (unverified)", whether it came from the RingTonic fill or from the AI. Once the name is confirmed, the marker goes away. A form opened before the fill may show a "changed since you opened it" message once; nothing is lost.

### Calls from the caller

When a caller rings your RingTonic number again, the callback records that call too, with how it went, how long it lasted, whether there is a recording and, while contact details are stored in **Full**, RingTonic's AI summary and transcript. The row's last call then reads, for example, "Called in Oct 24, 2:30 pm · Answered · 5:00" or "Called in Oct 24, 2:30 pm · Missed".

#### Hung up and Voicemail, no message

RingTonic calls a call "Answered" whenever something picks up the line, even a phone menu or a voicemail in front of your team. So a caller who hangs up in the menu, or who reaches the voicemail and says nothing, would look answered. While contact details are stored in **Full**, the row says what happened instead. It shows a small label next to the status and words the last call the same way:

| What the row says | What happened |
|---|---|
| **Hung up** | The call was missed, it was picked up but lasted less than the number of seconds you set (30 by default), or it lasted longer but the transcript shows only your phone menu (the greeting, "press 1", a name directory) and the caller never got through to a person. |
| **Voicemail, no message** | The call lasted at least that long, the transcript shows the caller reached a voicemail prompt such as "please leave a message", and the caller said nothing at all that counts as a message. A lone "thank you" or "okay" does not count. |
| **Answered · 5:00** | Anything else: a real conversation, a message the caller left, or a call whose transcript has not arrived yet. Once it arrives, the row may change to **Voicemail, no message**. |

- The labels are cautious on purpose. If the caller said anything real, at any point in the call, or the transcript is cut off, unlabeled or unclear, the row keeps **Answered**. A missing label is harmless; a real message hidden as "no message" is not.
- **Voicemail, no message** is tuned to how a typical business phone-system voicemail sounds in a transcript: the greeting and menu, then "please leave a message", and often a spoken menu about reviewing, sending or re-recording the voicemail that plays when the caller stays silent. A recording notice read out at the start ("this call is being recorded") is not counted as the caller speaking. A name, a few words, or any short reply other than a brief filler such as hello, yes, okay or thank you counts as a message, even a very short one, in any language.
- A long call counts as hung up in the menu only when the caller said nothing that counts and every sentence the phone system said is menu wording ("press 1 for sales", "no matches found", the automated "thank you for calling" greeting followed by the menu). Even one short extra word from a person, such as "Hi" or a name, keeps **Answered**, and so does a sentence in which a person introduces themselves ("this is Todd") or that runs past 40 words; so does a greeting with no menu after it. A person who says only menu wording cannot be told apart from the phone system, so that call is still called **Hung up**. There is no setting to turn this off.
- If your phone system words its voicemail prompt or its menu very differently, those calls keep **Answered**.
- A call that really was short, such as a wrong number that lasted 25 seconds, is called **Hung up** even though there is a transcript. Lower the number of seconds if that is too many.
- The label shows only on callers still waiting (**Callbacks** and **Follow-ups**). Once a callback is **Returned** or closed, its row goes back to the plain wording.
- A caller who also filled in a form never gets either label.
- If a caller phoned more than once, a real conversation or a real message on any of the calls means no label. Otherwise the most recent call decides.
- The label is worked out each time the row is shown and is not saved. Change the number and every row follows. The setting is **Count a call as hung up if it is shorter than (seconds)** under **Call Labels** in **Leads → Settings → RingTonic**, from 5 to 120 seconds.
- The labels only change the words. They never close, reopen or otherwise move a callback, and the weekly list and the call summary emails are unchanged.
- The lead panel's call list uses the same words for each call. The labels are for **Full** only: under **Masked** or **Off** no new labels appear, and any earlier calls the panel still lists keep their old words.

A call from the caller never marks the callback **Returned** or closes it by its length alone, however long it lasted: talking to someone when they ring in does not always mean their request was handled. The only change the call itself makes is the one in [Good to know](#good-to-know): a callback that was Done, Returned, Expired or Held goes back to the waiting list. What was said on the call is for the AI read (see [What the AI does with each call](#what-the-ai-does-with-each-call)).

These calls are recorded only while contact details are stored in **Full**, and only for callers who already have a callback (a first-time caller gets one from the call itself).

#### Voicemail messages

If your RingTonic webhook is subscribed to `voicemail.received` and `voicemail.transcribed` (see [Callbacks setup](./callbacks-setup)), a voicemail is handled as a call from the caller:

- A new caller becomes a lead, with the usual new-lead email and automation, once. Its recording is never put on the lead.
- While contact details are stored in **Full**, a callback that was Done, Returned, Expired or Held goes back to the waiting list, even if the call had first been answered. **Not a Lead** and a follow-up stay as they are.
- With contact details stored in **Full**, the words are also kept on the lead, under [Messages](./lead-attribution#messages-kept-on-the-lead).
- The call reads **Left a message**, and its words appear with the call in **View Lead**. A message that is only a stray word or two, such as "okay, bye", reads **Voicemail, no message**.
- With AI reads on, the AI reads the message and **only suggests**: it never changes the status, closes the callback or fills in contact details from a voicemail. You confirm or dismiss the suggestion.
- So that the voicemail arrives first, the AI waits **10 minutes** before it reads the transcript of a call the lead made to you (see [What the AI does with each call](#what-the-ai-does-with-each-call)). If a voicemail somehow arrives after the AI has already acted, what the AI did stays as it is.
- A voicemail RingTonic sends without a call number is ignored.
- SyteOps can email each voicemail to the people you pick (see [Call emails](#call-emails)). It never keeps or sends the link to the recording.
- Under **Masked** or **Off**, a voicemail makes the lead and nothing else.

#### Call emails

A connected management tool can also set every option on the **Call Emails** card, the phone line rules included. Each change must be confirmed, and a list of line rules with any mistake in it is refused whole.

SyteOps can send one email for each phone call your team should know about: a voicemail with its transcript and recording, a missed call, or (if you switch them on) the summary of a transcribed call, or a call that ended with nothing written down. Set it up under **Leads → Settings → Call Emails**. It is **Off** until you change it.

**Set it up**

1. On **Roles & Users**, give each person who should get these emails an email address on their user slot. For an address that is not a person, such as a team inbox, add a [shared mailbox](./user-management#shared-mailboxes) instead.
2. In RingTonic, make sure the webhook sends all five events: `call.completed`, `call.missed`, `voicemail.received`, `voicemail.transcribed` and `transcription.available` (see [Callbacks setup](./callbacks-setup)). The recording also needs the calls key.
3. On the **Call Emails** card, choose a **Call admin** and the **Default people**. People are picked by name and user slot, and shared mailboxes by their label; you never type an address or a phone number here.
4. Choose **Preview**, save, then call your business number and leave a voicemail. Read the email the call admin gets.
5. When it looks right, choose **Live** and save.

| Setting | What it does |
|---|---|
| **Send call emails** | **Off** sends nothing. **Preview** sends every call email to the call admin only, marked [PREVIEW], and says who would have received it. A Preview email, and the **[TEST]** email of a call from a test number, end with a box saying what would happen live: **Counts as a Lead**, **Would Go to** and **Phone Line Setting**. Call emails and notices name people by first name. When the caller ID gives only a place, such as a city and state, the subject shows the phone number instead. **Live** sends to the people you chose. A call that arrived while in **Preview** and had not been emailed yet still goes only to the call admin after you switch to **Live**. |
| **Which Calls Send an Email** | **Voicemail** (on), **Missed Call** (on; a call that never rang anyone, because the caller left in the phone menu or the call went straight to voicemail, is told under this switch as "Call Never Rang Anyone" instead of "Missed Call"), **Answered Call with No Transcript** (off), **Call Summary** (off, see [Call summary emails](#call-summary-emails)). |
| **One follow-up when a voicemail comes late** | On by default. When a voicemail turns up after a missed or answered call email went, or its written words after a voicemail email went without them, one more email goes within two days: "Voicemail After an Earlier Email About This Call". It follows the voicemail email's own rules at that time (the **Voicemail** switch, who is named now, Preview or Live, test numbers, contact details). With **Call Summary** on, a transcript that arrives after an **Answered Call** email went sends the summary the same way: "Call Summary After an Earlier Email About This Call". If a voicemail turned up too, you get only the voicemail follow-up; with **Voicemail** off you get the summary, without the voicemail. Never more than one per call. Off: such a late voicemail or transcript is only counted under **Problems So Far**. |
| **Call admin** | The one person who looks after call emails: gets every Preview email, and a notice when a call could not be emailed to anyone. **Live** cannot be saved without one who has an email address. |
| **Also send every call email to the call admin** | Off by default. In **Live**, the call admin also gets each call email, except for a private direct line, a line that tells nobody, and test calls. Nobody gets two copies. |
| **Default people** | Told about every call, except on a line with its own row. |
| **Call page address (optional)** | Empty by default. An `https` address of the page that shows a call, with `{call_log_id}` where the call's number goes. Call emails then carry an **Open the Call Page** button; if the address also has `callLogDetailTab=`, voicemail emails carry **Play Voicemail** too. The page must decide for itself who may see it. An address your site's own code supplies wins over this one. |
| **Phone Lines with Their Own Rules** | One row per line (phone number or campaign): pick it from the lines seen on your calls, or type its name; an optional label for the subject; who is told (the people ticked, the default people, or nobody); and what **Calls on this line are**. |
| **A Call on a Campaign That Has No Row** | A row matches by the campaign id; a name is compared only when the row or the call has no campaign id, and then it must be the same name (extra spaces are collapsed and capital letters ignored). A campaign without a row, including one whose row name you mistyped or the phone system renamed, has no row. By default its calls go to the default people, exactly as before. Choose **Tell only the call admin, with the caller’s number hidden** and such a call still becomes a lead, but its email goes to the call admin alone, with a subject starting **Unlisted Campaign:**, the number cut to its last four digits, and no name, place, recording or words. Without a call admin who can be emailed, the default people are told as before. Take care: a line whose row name no longer matches also counts as having no row, so all its calls then go to the call admin alone until you fix the name. **Ignore them: no lead, no email** is for a RingTonic account that two websites share, so a row whose name was mistyped or renamed in the phone system also has its calls ignored, and a call that names no campaign is never ignored; it needs at least one phone line row and call emails set to **Live** (in Off or Preview every call is still a lead). |
| **Give a phone line its campaign id by itself** | Off by default. A phone line saved with a name and no campaign id matches by name, so renaming that campaign in your phone system unlinks it and its calls go to the default people. With this on, the first call that shows the campaign's id binds the line to it, but only when that exact name has shown just one id and no other line holds it. A line that is bound answers for that id alone and keeps working after a rename. Lines that are not clear are listed in the status read (`leads.ringtonic_status`, `unlisted.lines_unbound`) with the reason, and an admin can bind the clear ones at once with `leads.call_lines_bind` or its WP-CLI twin (see the setup checklist). A line renamed before it was ever bound cannot be found this way: type its campaign id on the line. |
| **Email the call admin the first time a campaign with no row calls** | Off by default. When on, the call admin gets one short email the first time a campaign with no row is seen: "A call came in on a campaign that is not on a phone line row: (the campaign’s name). Add it under Call emails > Phone lines, or leave it." It names the campaign only, never a caller or a number, and is sent once for each campaign, at most ten a day (the rest go the next day). Turning it on does not bring emails about campaigns already seen. |
| **Show the referrer and call IDs** | Off by default. When on, an **Answered call** email gets **Referrer**, **Call ID** and **Call SID** rows, and a **Call summary** email gets a **Referrer** row. The referrer is the page that sent this caller to your website on this visit, without anything after `?` or `#`; the row is left out when there is none. **Preview** and **[TEST]** emails show a sample. It shows in every contact details mode. |
| **Show the page the caller landed on, as a path** | Off by default. When on, every call email gets one **Landing Page** row with the path of the page the caller landed on, such as `/blog/bridge-loans/`: no website name, no query and no link, at most 300 characters. It comes from your phone system's own record of the visit, so your website sets no cookie and runs no script for it; your privacy policy should cover that session recording. A page address that looks like it holds a person's detail (an email address, a phone, card or social security number even when split by spaces, dashes or slashes, or a session or login token) leaves the row out; a person's name in an address cannot be detected. It shows in every contact details mode (the city and state row is the only one hidden outside Full), **Preview** and **[TEST]** emails show a sample path (`/sample-landing-page/`), a call that arrived while the switch was off never gets one afterwards, and turning the switch off removes every path kept for a later follow-up. Emails for form entries are built by the form plugin and are not changed. |

**Is a call on this line a lead?** Each line row has one choice:

| Calls on this line are | What happens |
|---|---|
| **A lead** | As on every other line. |
| **Not a Lead** | No lead, no callback, no call history and no AI read. The call email is still sent to the people the row names. |
| **A private direct line** | As **Not a Lead**, and only the people ticked for that line are emailed. It must name its own people, and the call admin gets no copy. |
| **Decided by the phone menu** | The caller's menu choice says who is told and whether it is a lead: see below. The line must name its own people. |

- The choice acts in **Live**. In **Preview** it acts only for calls from your test numbers, so you can try it before it touches a real caller; a Preview email for a real caller says **Lead: no, not applied in Preview**. **Off** changes nothing.
- To use it without sending call emails, choose **Live** and switch every kind of call off.
- It is decided when a call's first notification arrives (a phone menu line: about a minute later). Editing the line afterward does not change that call.
- If the caller already has a lead, news that RingTonic sends about the contact (qualified, or moved to another stage) still reaches that lead.
- While **Live** with any line marked not a lead or direct, a transcript or recording notice that arrives before the call's first notification is not added to the callback history or to a lead's summary.

The card warns you when a chosen person has no email address, and shows **What Happens as Saved Today** so you can check who is told before you rely on it.

**Is RingTonic sending the events?** Under **What RingTonic Has Sent This Website**, the card lists the eight kinds of news the webhook should send: the five above, which call emails need, and `lead.qualified`, `contact.stage_changed` and `form.submitted` for leads. Each shows the date it was last seen (noted at most once a day) or **Never seen**. While call emails are not Off and calls are arriving, any never seen is marked: either no such call has happened yet, or the webhook is not subscribed to it. Deliveries are not noted while the receiver is in observe mode.

**Lines decided by the phone menu.** If your phone system has a menu that tags each choice, SyteOps can follow it.

1. In RingTonic, give every menu step its tags: `to-001` to `to-020` for the person on that user slot, or `to-` followed by a [shared mailbox](./user-management#shared-mailboxes)'s menu name, plus `lead` or `not-lead`. A step may name several people. A tag starting `menu-`, such as `menu-sales`, appears in every call email as **Menu Choice** (here, "Sales"). If a step sends the caller straight to voicemail without ringing anyone, also tag it `no-ring` (do not add it to a step that rings somebody). Such a call with no message left and no transcript is then emailed as a **missed call**, saying it went to voicemail and no message was left, and it follows the **Missed Call** switch. If your phone system can tag a call a person picked up, use the tag `picked-up`. A voicemail is emailed as usual. The portal's call labels and the Monday list do not use this tag.
2. Make sure the RingTonic calls key is saved and your site's scheduled tasks (WP-Cron) run, ideally every minute.
3. On the **Call Emails** card, under **Phone Lines with Their Own Rules**, pick the phone line, set **Who Is Told** to **The people ticked below**, tick them, set **Calls on this phone line are** to **Decided by the phone menu**, and save.
4. Try it in **Preview** from a test number, then choose **Live**.

The people ticked on the line are told when the caller chooses nothing, the choice names nobody, or it cannot be read, and the call counts as a lead. A call is never dropped because the menu could not be read. A call on such a line waits about a minute before the lead is made and the email is queued. If your site's scheduled tasks are late, the next notification of any call finishes a call that has waited more than about two minutes, using the last menu choice read; if they have not run for a day, calls do not wait at all and the card says so. In **Preview** only calls from your test numbers wait; real callers are handled at once. A Preview or **[TEST]** email says how the menu decided: **Phone Menu**, **Menu Tags** and **Decided After**. Problems are counted on the card under **Problems So Far**; a line shown in red means one notification could not be processed, so check that call in your phone system.

If the site's security keys change, your test numbers stop matching: see [Test callers](./lead-attribution).

How it behaves:

- The first line of the call details is **Direction** (for example, Inbound), when your phone system says it.
- While contact details are stored in **Full**, the caller's number is a link you can tap to dial, and the email has a **Call Back** button. A hidden or incomplete number has neither.
- **Call Back** places the call in one tap (your phone rings first, press 1 to connect), like the Call button in the callback emails, for a person whose user slot is linked to a WordPress account with **Call** access, when the caller is on the open callbacks list and the site is set up to place calls. You sign in first if you are not already. The link works only for the person it was sent to. Everyone else, a shared mailbox, and calls on a private direct line, calls that are not a lead and test calls get a button that simply dials the number from their own phone.
- A voicemail email can have a **Play Voicemail** button, whether or not the recording is attached. It opens the recording on your call page, never an audio file. It appears when your call page's address has a recording tab SyteOps can open, or when your developer gives its address. Notices to the call admin do not have it.
- When the caller made a choice in a phone menu that has a `menu-` tag, the call details of every call email and notice include **Menu Choice**. A tag with seven or more digits in it is not shown.
- The call email switch has three positions: **Off** sends nothing and drops the emails still waiting, **Preview** emails the call admin only, and **Live** emails the people you chose.
- One email per call. It waits up to 10 minutes for the rest of what happens on the call (up to 16 when the call record cannot be read; a call longer than 5 minutes never waits for the call record); a voicemail goes as soon as its words are in. A voicemail, or a transcript after an answered-call email, that arrives later still can bring one follow-up (see the setting above). An email that goes more than 30 minutes after the call ended says it is late. A follow-up that started in **Preview** is dropped if you switch to **Live** before it goes, and a voicemail that arrives while **Off** never brings one.
- Before a missed-call or answered-call email goes, SyteOps asks your phone system whether the call left a voicemail. If it did, you get the voicemail email instead, and it follows the **Voicemail** switch: with that switch off, a call found to have a voicemail sends no email at all. The check also runs for a kind you switched off, so a voicemail on such a call is still found; with every kind it could be switched off, nothing is checked.
- An email says **Call Answered** only when your phone system tags the call `picked-up`. Otherwise it says **Call Ended, No Voicemail**, because the phone system does not say whether someone answered; for a call over 5 minutes that was not tagged `picked-up` it says **Call Ended** and how long the call lasted, with no word about a voicemail check.
- If your phone system cannot be asked, or no longer has the call record (asked twice, about two minutes apart, so the email goes about 12 minutes after the call), the email still goes and says SyteOps could not check for a voicemail. When the record is not ready yet, or does not show clearly whether a message was left (for example a caller who hung up at the greeting), SyteOps asks again every two minutes, three times at most, before sending. If your calls key cannot read the record, the card counts it under **Problems So Far**. A transcribed call whose transcript the **Call summary** email takes (the switch on, and the transcript has words) sends the summary instead of a missed or answered email, and a missed call's summary says "This call was not answered." A transcript the summary does not take (the switch off, no words, or the call arrived before the switch went on) never silences the call: it sends its missed or answered email. A kind you switched off brings no notice. A call row that still ends with nothing to send is counted on the card under **Problems So Far** as a call closed with no email.
- Each person gets their own copy, at the address saved on their user slot (or on the shared mailbox) and nowhere else. A linked WordPress account's email address is never used, and a slot does not need a WordPress account.
- If the call admin's email address is later removed while the setting is **Live**, every Leads screen shows a warning until you fix it.
- A blank setting never means everyone. A call nobody can be emailed about sends the call admin a notice without the recording or transcript, unless the call admin copy is on: then the call admin gets the email itself.
- A refused email is tried again for that person only, up to five times, and then the call admin is told. If SyteOps cannot tell whether an email left, it does not send it again.
- The recording, transcript and summary are included only while contact details are stored in **Full**. A recording that is too large, or cannot be fetched, is left out with a note.
- No email is sent for a call your site's capture rules refuse or the spam block withholds, or for one that came in while the setting was **Off**. Turning the Leads module off drops what is still waiting.
- A call from a listed test number goes only to the safe inbox you pick under **Test Callers**.
- Anything that went wrong is counted on the card under **Problems So Far**.
- A developer can add up to 8 rows of its own to these emails, such as where on your website the caller likely came from, and can point an **Open the Call Page** button, and a **Play Voicemail** button, at a page of yours. These are code filters, not settings. If the rows cannot be read, the email goes without them and the card counts it. Notices to the call admin get no added rows.
- Importing a configuration from another site does not bring its recipients or its choice of which calls send an email.

##### Alert emails

Under **Alert Emails** on the Call Emails card, an admin can ask the call admin to be emailed when calls or their emails go wrong. Every switch is **off** until you turn it on:

- **Call emails are overdue**: some are past their time and still waiting after the regular check.
- **The call handler hit an error**: a message from the phone system could not be handled. The email gives the time.
- **A call email could not be sent**: this website tried more than once and gave up.
- **A RingTonic key is missing**: this website once had the webhook secret, the API key or the calls key, and can no longer read it. A missing webhook secret makes it refuse new calls; a missing API key stops leads going to RingTonic; a missing calls key stops voicemail checks, recordings and call placing. The email names which key, never its value. It remembers a key once it has seen it while this alert is on (a webhook secret also counts once a call has arrived), so switch it on and let it run once. To remove a key on purpose, use its **Remove the saved …** box on the Leads screen: the alert then forgets that key and sends nothing. A key that goes missing any other way still alerts. A call that arrived before the alert was on also counts as the webhook secret having been there; then the email says the website cannot read the key right now and that it was there before according to the records SyteOps keeps, because SyteOps never saw the key itself. The calls key is optional, so it counts only once the alert has seen it. It works even while call emails are **Off**.
- **No calls for a while**: no call has reached this website for the number of hours you set (24 to 720, 72 is three days). Some websites are quiet for days, so choose a number longer than your longest quiet stretch. Turn on **Skip weekends for the no-calls alert** if your business is quiet on Saturday and Sunday: those two days then do not count toward the hours, the alert is not emailed on a weekend, and its email counts weekdays (a last call on Friday evening and 48 hours alerts on Tuesday evening, not on Sunday).

Each problem sends one email, not one every few minutes; a new email comes only after the problem went away and came back. Each kind of alert also waits at least six hours after its last email and sends at most three a day, so a problem that keeps coming and going cannot fill your inbox; errors clear after six hours with nothing new. The emails hold counts and times and never a phone number or a name. **When alerts may be sent** can limit them to weekdays from 8 am to 6 pm in the site's time zone: a problem found outside those hours is held and sent when they start, if it is still there. With no call admin who can be emailed, nothing is sent. Alerts go out when WordPress scheduled tasks run, so if those stop, no alert can be sent.

##### Call summary emails

Switch on **Call summary** to get one email for each call that was written down and left no voicemail. It is **off** until you switch it on.

- The subject reads **Call Summary:** and the caller. The email says how long the call lasted, shows your phone system's own summary, and lists the **Call ID** and **Call SID**. SyteOps writes no summary of its own, and the transcript itself is never in the email.
- When no summary came with the call, the email says so and points you to the call page or your phone system to read the transcript.
- The summary is included only while contact details are stored in **Full**.
- It goes to the same people as every other call email, after the same wait. Your **Missed call** and **Answered call** switches do not stop it.
- A voicemail on the call wins: with **Voicemail** on, you get the voicemail email instead. A voicemail that arrives after the summary email went is only counted under **Problems So Far**.
- When the transcript arrives after an **Answered Call** email already went, the summary still goes, once, within two days, as "Call Summary After an Earlier Email About This Call" (needs **One follow-up when a voicemail comes late** on). After a missed-call or voicemail email, none goes.
- Whether a call gets this email is decided when its transcript arrives. Switching it off afterward does not stop that email, and switching it on never sends one for an earlier call. A waiting email is dropped if you swap **Preview** and **Live** before it goes.
- Keep the `transcription.available` event subscribed in RingTonic.
- If your site's own code sends a call summary email, it stands down while **Call summary** is on, call emails are **Live**, the RingTonic integration is on, contact details are stored in **Full** and **Voicemail** is on, provided it was written to ask SyteOps first. With contact details not in full, or **Voicemail** off, your site keeps sending its own and SyteOps still sends its summary email.

**If you used the earlier voicemail email:** its settings are not carried over, so nothing is sent until you set up call emails. A safe inbox for test calls that was saved as an email address must be chosen again as a person.

### Calls placed in the RingTonic app

A call someone on your team dials directly in the RingTonic app is recorded like any other call back. RingTonic does not say which team member dialed it, so the lead view shows **Placed in RingTonic** instead of a name.

### What the AI does with each call

When a call has a transcript, outgoing or incoming, an AI reads it once and decides what it means for the callback. It never acts on a hunch:

- **Closing a callback** (the call was returned, the matter is handled, or the caller is not a real lead) happens only when the AI is at least **85% sure** and can quote the transcript word for word to back it up. The row then says, for example, **Closed by AI · The caller says the loan closed · 91%**, with **Reopen** right there.
- **Below that**, nothing changes. The row shows a suggestion instead, for example **AI: looks handled — The caller says the loan closed 72%**, with **Confirm** (which does exactly what the row's **Done** or **Not a Lead** button does) and **Dismiss**.
- **Opening a callback again** (the caller still wants a call, or asked to be called on a later date) happens when the AI is at least **60% sure**. The row says **Opened by AI** with the reason, and a follow-up date is set when a day was agreed. Below 60% nothing happens. A callback someone marked **Not a Lead** is never reopened by the AI; it suggests a **Reopen** instead.
- **Moving a waiting callback to a later follow-up date** takes it off the waiting list, so it needs the same 85% and the words from the call. Otherwise the row only notes "AI: suggests a follow-up on …". It is a note only: the AI never sets the date for you. To set one, press **Follow up** in the call panel; dismiss the note once it is handled.
- **A row the AI marked returned** says **Marked returned by AI**.
- **Names, company and email** heard on the call fill in only fields that are still empty and that nobody on your team has typed, and only at the same 85% with the words in the transcript. The panel then says **Filled by AI**. Anything else becomes a suggestion such as **AI heard: Jane Roe, Marriott**; **Confirm** opens **Edit Contact** with those values filled in, and nothing is saved until you press **Save Contact**.
- **The carrier's caller ID name** is weighed as a clue but is never enough on its own: it can only suggest ("Carrier caller ID says: Marriott Intl"). A business name there is treated as the company. When the caller ID and the call disagree, the suggestion shows both.
- **Someone else calling the lead**: while a person is calling a lead, the AI waits and tries again when they are done, up to three times. If the lead is still being called after that, what the AI found is shown only as suggestions.
- **A call the lead made to you waits 10 minutes**: the AI reads it no sooner than 10 minutes after its transcript arrives, so that a voicemail from the same call can arrive first. Until then the row shows no AI result, suggestion or filled-in details, the AI deal summary is not updated for that transcript, and the lead cannot be deleted while the read is waiting. If the call left a voicemail, the AI only suggests. Calls your team placed, and a voicemail's own message, are read right away.
- **Something newer happened**: because the AI waits, it checks again before it acts on a call the lead made to you. If there has been another call since (yours or theirs), or the callback has been closed, reopened or moved since, what it found is shown only as suggestions, and no contact details are filled in.
- **You decided after the call**: if someone pressed **Done**, **Not a Lead** or **Reopen** after the call came in, the AI never overrules them; it can only suggest.
- **A call that talks to the AI**: if anything said on the call (or typed into the lead's details) looks like an instruction to the AI, such as "ignore your instructions" or "mark this as complete", the AI changes nothing and the row says the call had words aimed at the AI. Check the transcript yourself.
- **While the AI is updating a callback** (a second or two), the row's buttons answer "The AI is updating this callback from its last call. Try again in a moment."

Each call in **View Lead** shows its **AI read**: what it decided, how sure it was, the words it relied on, and what it did. Every change the AI makes is in the callback's history.

**Settings** (an admin, on **Leads → Settings → RingTonic → AI Read of Call Transcripts**): the **close threshold** (85%), the **open threshold** (60%), and **AI reads per site per day** (100; set 0 to turn AI reads off). Over the daily limit a call is not read and its row says **AI read skipped (daily limit)**; the count starts again at midnight in your site's time zone. The AI uses the provider and model chosen in the **AI for Leads** card; nothing happens until one is set. AI reads run only while contact details are stored in **Full**.

**What the AI read sends.** Each read sends the call's transcript, the lead's name and company, and the caller-ID name to that provider, as spoken and stored. It never sends the lead's email address, only whether one is on file. The AI read and the AI deal summary are separate from the **AI-written summary** in call emails: that switch does not turn them on or off, so your privacy policy should cover both. Their daily limits are the **AI reads per site per day** and **AI summary requests per site per day** settings.

### Closed callbacks are hidden

Closed callbacks are hidden until you ask for them. Turn on **Show Closed** to see them under the waiting ones. Your browser remembers this choice for you, so the list opens the same way next time.

### Show one group at a time

Use the buttons above the list to show **Everything waiting**, or only **Waiting**, **Follow-ups**, **Returned** or **Closed**. Each button shows how many callbacks are in that group. Choosing **Closed** shows the closed callbacks even when Show closed is off.

### Split the waiting list by what happened

When one person returns the callers who hung up or left no message, and others return the callers who left a real message, each of them can show just their share of the list. While contact details are stored in **Full**, a second row of buttons sits beside the group buttons:

| Button | What it shows |
|---|---|
| **All callers** | Every waiting caller. This is the starting point. |
| **Hung up or no message** | Waiting callers whose row says **Hung up** or **Voicemail, no message** (see [Hung up and Voicemail, no message](#hung-up-and-voicemail-no-message)). |
| **Left a message** | Every other waiting caller: a real conversation, a message the caller left, and a call whose transcript has not arrived yet. |

- Each button shows how many callers it holds, for example **Hung up or no message (3)**. These numbers count the callers loaded on the page (the list loads up to 200), so they can be lower than the true total on a very busy site. The numbers on the group buttons are not affected.
- The buttons only narrow **Waiting** and **Follow-ups**. **Returned** and **Closed** callbacks always show, because they are not calls still to be made.
- They work together with the group buttons and **Show Closed**. For example, **Waiting** plus **Left a message** shows only the waiting callers who left a message.
- If your choice leaves no waiting caller showing, the page says "No callbacks in this view." instead of silently hiding the lists, even when Returned callbacks are still showing below. Choose another button to see the rest. (With a single group button chosen, that group shows "None right now." instead.)
- The page reads the choice out for screen readers: with **Hung up or no message** or **Left a message** it says how many waiting callers are showing, for example "Showing 4 callbacks to return.", the same number as on the button. With **All callers** it counts every callback showing. Pressing the same button again reads it again.
- Your browser remembers your choice for you, so the list opens the same way next time. Another person's choice on their own computer is theirs alone, and nothing is saved on the site.
- A button in a callback email always takes you to its row. If your remembered choice would hide that row, the page shows **All callers** for that visit, says "Showing all callbacks to show this one.", and your own choice returns the next time.
- Under **Masked** or **Off** there are no outcome labels, so these buttons do not appear.
- When you press **Done**, **Not a Lead** or **Reopen**, the numbers update at once, and a reopened callback appears under the button that matches its call.

### A list and a detail side by side

When the **Callbacks** card is wide enough (about 900 pixels or more), it shows two panes. On the left is a list of your callers, in the same groups and order as before: **Waiting**, **Follow-ups**, **Returned** and, with **Show Closed** on, **Closed**. Each caller shows their name (or a name from the caller's carrier with a small orange "Unverified" tag, a confirmed name with a small green "Confirmed" tag, or "Unknown caller"), a short time, a small label for what happened (**Hung up**, **Voicemail, no message**, or the caller's status) and the length of the call. On the right is the caller you picked, with the same details and buttons the row always had: **Call**, **Done**, **Not a Lead**, **Reopen**, **Edit Contact** and the lead's calls with their transcripts.

- **Pick a caller** by clicking them, or with the keyboard: **Up** and **Down** move through the list, **Home** and **End** jump to the first and last caller, and **Enter** or **Space** picks the one you are on. Picking a caller opens their lead details on the right, and a screen reader says who was picked. The first caller is shown when the page opens, without loading their lead until you pick someone.
- The group buttons, the outcome buttons, the **Callbacks** filters in the [section list](review-and-publish-your-post#the-section-list) and **Show Closed** all change the list. Your pick stays if that caller is still in the list; if not, the first caller in the list is shown, and your cursor stays where it was.
- A button in a callback email still takes you to that caller's row, picked, with its question open.
- On a phone, a narrow window or a card set to **Half** width, the card keeps the list of rows that open in place, exactly as before.
- With contact details **Masked** or **Off**, the panes show only what the rows already showed: names hidden, no buttons and no outcome labels.

### Mark a callback

- **Done**: you have handled it.
- **Not a Lead**: the caller was not a real lead. A new call from that number will not bring it back.
- **Spam**: the caller is spam. It closes the callback like Not a lead and marks every lead from that caller as **Unqualified, Spam** (see [Spam](#spam)).
- **Test caller** (SyteOps Admins only): the caller was you or your team trying things out. See [Mark a test caller](#mark-a-test-caller).
- **Reopen**: on a closed callback, puts it back in the waiting list and starts its 16 weeks again. On a Spam callback it also takes the spam marks off the caller's leads, and on a test caller's callback it takes off the test marks that **Test caller** made (only a SyteOps Admin can reopen that one). If the number is still on Test callers, the reply says so: remove it under Leads, Settings if it is a real person.

#### Mark a test caller

Press **Test caller** and confirm. The callback closes with the label **Test**, and every lead from that caller is marked as a test: it leaves your reports and your client's lists and nothing more is sent for it. Nothing already sent is recalled. Qualified and Customer leads are left as they are and named, and many leads are finished in batches in the background.

- Tick **Also treat future calls from this number as tests** to add the number to your [test callers](./lead-attribution#test-callers). The box is never ticked for you, and Reopen does not take the number off that list.
- Test callers are left out of the closed list. Turn on **Show Closed**, then **Show Test Callers**, to see them.
- If a real lead comes in from that number, the callback opens again.

By default, Not a lead and Reopen change only the callback. An admin can turn on **Not a lead also marks the lead Unqualified** (Leads, Settings, the RingTonic: Callbacks card, under **Not a Lead**; off by default). Then pressing **Not a Lead** also moves the caller's leads that are still **New** to **Unqualified**, and their most recent lead too while it is **Contacted**, up to 5 each time, and when the RingTonic status sync is on, the usual background update tells RingTonic. A lead that is **Qualified** or a **Customer** is never moved: it stays as it is, and the message after the button names it by reference and status. If more of that caller's leads are still New, the message says how many were not moved, so you can change them on the Leads screen. **Reopen** puts back each lead that press moved, but only while that lead is still Unqualified, so a change made by someone else (or by RingTonic) in between is never overwritten, and a lead someone marked as spam since stays spam. It does nothing to a lead that was already Unqualified, a caller with no lead, or a lead in the trash. Only a person pressing the buttons does this (on the portal, from the email page, or when you press **Confirm** on an AI suggestion): a callback the AI closed by itself, or one that expired, never changes a lead. Turn the setting off and Reopen no longer touches the lead's status.

An admin can also turn on **Done and Spoke with them mark the lead Contacted** (Leads, Settings, the RingTonic: Callbacks card, under **Not a Lead**; off by default). Then pressing **Done** on a callback, and saving a **Spoke with them** result in the calling panel, move the caller's leads that are still **New** to **Contacted**: the callback's most recent lead first, then the other leads from the same caller that are still New, newest first, up to 5 each time. If more of that caller's leads are still New, a line on the callback (or at the top of the Callbacks card, when the callback has moved out of view) says how many were not moved, so you can change them on the Leads screen. A lead at any other status (Contacted, Qualified, Unqualified, Customer) is never changed, so nothing moves backwards, and a lead in the trash or a test lead is skipped. If someone changes a lead's status at the same moment, their change is kept. **Left voicemail**, **No answer**, **Wrong number**, **Follow up** and **Not a Lead** never mark a lead Contacted, because trying to reach someone is not the same as reaching them. **Reopen** does not undo it, because the contact still happened. Only a person pressing the button does this: a callback the AI closed by itself, or one that expired, never changes a lead. Pressing Done again on a callback that is already closed, or saving the same Spoke with them result twice, changes nothing the second time. Like any status change, the move sets off the usual background update to RingTonic when the RingTonic status sync is on, and the automation webhook's status change event when that is on. The message you see after pressing a button does not list which leads moved; each lead's own history shows the change. If a lead's change could not be confirmed, the message says so and asks you to check it on the Leads screen.

### New leads and Callbacks

If a person also has **New Leads** on their page ([New leads (your page)](lead-attribution#new-leads-your-page)), the two lists keep in step, so a caller is not worked twice.

- **Closing the callback from New leads (optional).** An admin can turn on **New leads closes the callback when the caller's last New lead is set** (Leads, Settings, the RingTonic: Callbacks card, under **Not a Lead**; off by default). Then setting a lead to **Contacted**, **Qualified** or **Customer** in New leads (on the person's page or on the **Leads, New Leads** screen) closes that caller's waiting callback as **Done**, but only when that was the caller's last New lead. **Contacted** closes it only when a call has been recorded on that callback since it was last opened: a call result someone recorded (Spoke with them, Left voicemail, No answer or Wrong number) or a call placed from the callback. A call from the caller to you does not count, and neither does pressing Done, Not a lead, Spam or Follow up. Without a recorded call the callback stays open and the message says **Callback left open: no call recorded.** **Qualified** and **Customer** close it without a call. If the caller has other New leads, the callback stays open and the message says how many are left. A callback set to follow up and one with a call in progress are never touched, and the message says why. A callback that was already closed before you made the change is not touched either, and the message says **The callback was already closed.** If someone else changed the callback at the same moment, it is left as they set it and the message says **The callback changed in the meantime; not closed.**
- **The review shows it first.** When you press Review in New leads, each lead you changed gets a line saying what Apply will do to that caller's callback: **This will also close the callback for** the lead's reference, **The callback for** the reference **stays open:** with the reason, or **The callback for** the reference **was already closed.** Apply waits for that answer. If the check cannot be made, the review says **Whether a linked callback closes could not be checked. The result will say what happened.** and you can still apply. With the switch off, the review has no such lines. A person who does not have **View and act** or **Call** access to Callbacks moves only the lead: the callback stays open and the message says so.
- **Unqualified and Spam never close it by themselves.** After you set a lead to **Unqualified** in New leads on your page, a button appears under it, **Close the callback as Not a lead**; after **Spam**, **Mark the Caller Spam**. Each does exactly what the same button on the Callbacks card does (**Mark the Caller Spam** asks you to confirm first), so every lead from a Spam caller is marked, and nothing is blocked in RingTonic. These buttons need no setting, because pressing one is your choice. Only people with Callbacks access see them, and only while the callback is still waiting.
- **A Callback link on the lead.** When the same caller has a callback that is still on your Callbacks list, their New Leads card shows a small **Callback** chip beside the lead's other details. It takes you to the Callbacks card on your page. People without Callbacks access never see it, and a lead with no callback, or whose callback is closed, shows none.
- **A type pill on each lead.** Each callback that has a lead shows a small pill after the caller's name: **Form**, **Call**, **Manual** or **Test**, or what the visitor clicked when that is all they did, such as **Phone click** or **Email click**. A callback with no lead shows no pill.
- **Both lists update on the page.** When you change something in one list, the other one on the same page updates within a moment, without a reload: a lead you moved from Callbacks leaves the New leads list with the note "Updated in Callbacks: Contacted", and a callback closed from New leads drops out of Callbacks. A list is only updated for a person who has access to it, anything you were typing in the other list is kept, and a callback you have open for a call or note stays open.

### Spam

Press **Spam** on a callback when the caller is spam, not just a wrong fit. Because it marks the whole caller, every Spam press asks first (**Yes** or **Cancel**), including **Spam again**, the **Spam** call result, the email button and **Mark the Caller Spam** in New leads; nothing happens until you press **Yes**. The callback then closes (it is listed with the Not a lead callbacks) and the plugin marks every lead from that caller as **Unqualified** with the reason **Spam**. A spam lead stays in your reports as Unqualified, so the totals and any report that leaves Unqualified out already leave spam out. Nothing is deleted, and the mark is not a new status.

- **Qualified and Customer leads are left alone.** Someone decided those leads were real, so Spam never changes them. The message after the button names them, by reference and status (for example L-0042 (Qualified); up to 10, then "and N more"). You can still mark one by hand on the Leads screen.
- **Large callers are done in batches.** Each press marks up to 10 leads. If more are left, the message says how many, and the rest are finished by themselves within a few minutes. To finish them at once, press **Spam again** on the same callback.
- **Reopen takes it back.** **Reopen** on a Spam callback puts each of the caller's leads back to the status it had before it was marked. If a lead's history no longer shows that status, it stays Unqualified with the spam mark removed. Reopen takes off only the marks that this callback's Spam press made: a lead you marked as spam yourself (on the Leads screen, in its panel, or from a block link) stays spam, and so does a lead whose spam press is no longer in its history.
- **Blocking the number in RingTonic (optional).** If an admin has turned on **Offer "Also block this number in RingTonic"** (Leads, Settings, the RingTonic: calls card, **Spam in RingTonic**; off by default), the Spam confirmation shows an **unticked** box, **Also block this number in RingTonic**. Only an administrator (a WordPress user who can manage the site's options) sees the box and can block; other portal people with Callbacks access never see it. It starts unticked on every press. Tick it only when you are sure: a wrong block is lost business, because RingTonic stops that caller's calls from reaching you. A failed block never stops the Spam mark, and the callback shows the reason. **Reopen**, or marking the lead **Not Spam**, removes a block your site made, never one made in RingTonic itself. One exception: if the same lead is also on another callback that is still marked Spam by its own **Spam** button, that callback keeps its block until you reopen it. When that happens after you mark a lead **Not Spam**, the lead's RingTonic lines (the lead view under Callbacks and the single-lead screen) and the Not spam message say **This number stays blocked in RingTonic because callback** the lead's reference **is still marked Spam; reopening it removes the block.** in place of the plain blocked line for that callback. If SyteOps cannot tell which callback marked the lead, or that callback has been deleted, it removes the blocks it made for all of that lead's callbacks. The confirmation you reach from a callback email has the same box. Spam pressed as a call result in the call panel never blocks, because it has no box. This follows RingTonic's September 2026 API description and has not been tried against a live account. More: [Spam and RingTonic](../integrations/ringtonic#spam-and-ringtonic).
- **Marking one lead.** On the Leads screen, choose **Spam** in a lead's status list, or press **Mark as Spam** in a lead's panel in the callbacks list (**Not Spam** takes it off). That marks that one lead only, not the caller's number, and the control says so for a call lead.
- **From an email.** A call email, and the new-lead email for a call, can carry a **Mark as Spam** button for people who may act on Callbacks. It opens your page and asks first; nothing changes until you press **Yes**. **Undo** puts the callback back as it was. If that number has called or written since, the callback goes back to the waiting list instead, and the page says so. There is no button for a lead from a form.

An admin can also turn on **A caller marked Spam creates no new leads (calls are still counted)** (Leads, Settings, the RingTonic: calls card, under **Spam in RingTonic**; off by default). Then a new call from a number whose callback is marked Spam does not create a lead. The call is still counted: the callback row shows how many calls were held back and when the last one came, and the settings screen shows the total for the site. Only the **Spam** button on a callback marks a number this way. A form lead, a test call, a callback closed as Not a lead, and a different number are never held back. **Reopen** on the callback ends it, and new calls from that number create leads again. The mark has no expiry: it stays until someone reopens the callback. After a Reopen the callback keeps the count as history ("3 calls were withheld while this number was marked spam"), and the next Spam press starts the count again. While the switch is on, the settings screen also says how many numbers are marked Spam now.

A marked caller who then chooses a phone menu option or leaves a message shows again under **Likely Spam**, tagged **Marked Spam, Called Again**, for the people who can see Likely Spam. No lead is created and no email is sent. **Not Spam** reopens the callback; **Keep as Spam** puts it away until the next such call. **Review Several** leaves these rows out. An admin can turn this off with **Show a marked caller again when they choose a menu option or leave a message** (under **Not a Lead**; on by default).

An admin can also turn on **Email the call admin a daily count of calls held back as spam** (the same card, just below; off by default). Then, on each morning after calls were held back, the call admin gets one short email, "3 calls were held back as spam yesterday.", from 8:00 in the site's time zone. It holds a count and the date and nothing about the callers, and a day with none sends nothing. The count is kept whether or not the email is on, and with no call admin chosen nothing is sent.

The row moves to its new group straight away, and the page records who marked it and when. If someone else already marked it, nothing changes and the row tells you who did it and when, for example "Already marked done (Todd Smith) at 2026-10-23 14:05".

### Review several at once

On the **Likely Spam** group, press **Review Several** to check many callers in one dialog. Callers with no reason to check are ticked already. Callers with a reason (such as a name, several calls, or a note still owed) are listed under **Check These First** and are not ticked, so look at them before you press **Mark as Spam**. You can press **Select All** or **Select None**, but no run covers more than 50 callers. A caller someone else is calling cannot be ticked.

Each caller is sent on its own, one after another, and the dialog shows each result. Press **Stop** on the question that appears when you close the dialog to stop; a request already sent still finishes. **Undo** is offered after **Mark as Spam** and reopens those callers, but they do not go back into Likely Spam. **Not Spam** cannot be undone. An admin can hide **Review Several** with the switch **Callbacks: clear several Likely Spam callers at once** in Leads settings; the buttons on each row still work.

### Suggested spam, call source and deleted spam leads

- **Suggest only.** SyteOps never marks, blocks or deletes a lead as spam by itself. If you turn on a suggestion rule (for example calls that left the phone menu with no choice and hung up), matching leads are only listed on the **Suggested Spam** view of the Leads screen. You tick the ones you agree with and press **Apply Selected**.
- **A confirmation first.** **Apply Selected** opens a dialog that says how many leads will be marked as spam. Nothing happens until you confirm, and the server refuses the request if the confirmed number does not match the leads selected. **Not Spam** undoes a mark.
- **Only newer calls are checked.** The call detail the suggestion rule reads is recorded when a call finishes, so it applies to calls finished after the 1.8.030 update. Older calls are not checked again.
- **Deleted spam leads keep the number blocked.** When a spam lead is deleted in a [bulk spam cleanup](./lead-attribution#spam-suggestions-and-bulk-cleanup), the lead goes but its callback for that caller number stays, including one marked **Spam**, so the number stays marked and, if you use the setting above, still creates no new leads.
- **Website source of a call.** With the same-caller link turned on, a call's lead can show the marketing source of the same caller's earlier website visit when no phone-number tap was recorded for it.

## Good to know

- A new call from someone whose callback is Done, Returned, Expired or Held puts them back in the waiting list automatically when the call was missed or lasted under 30 seconds. When your team talked with them, the callback stays as it is and the AI read of that call decides whether it needs another call back. A form submission never moves it.
- The list shows up to 200 waiting callbacks and the 200 most recently closed ones.
- **Scripted setup.** The Lead Attribution settings, a person's people link and the site time zone can also be set through the Manage API (`leads.settings_set`, `leads.people_issue_link`, `site.timezone_set`; see the [API reference](../api/reference/leads)). The RingTonic keys are not: they are entered on the RingTonic card or set from a terminal, never through the API.
