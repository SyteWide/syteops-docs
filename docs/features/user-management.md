---
sidebar_position: 2
title: User Management
description: Managing users, system roles, custom roles, and FlowMattic automation variables in SyteOps.
---

# User Management

SyteOps provides structured user profile management and role-based FlowMattic automation. Every user you configure and every role you define becomes part of your automation infrastructure — without you ever updating a workflow.

## Where People Are Managed

Everything about people is on **SyteOps → Roles & Users**: contacts, roles, each person's card and shared mailboxes. It is open to SyteOps Admins, and to other administrators while **Show Roles & Users to administrators** is on. The old **Users** settings tab is gone; its address forwards to Roles & Users.

Some controls only a SyteOps Admin may use: **Lock/Unlock**, **Delete**, **Export**, **Import**, **Swap Users**, **Max users**, a person's **User IDs** and a role's aggregator settings. Other administrators see them grayed. A locked person is read-only to them.

## User Profiles

Each user slot has 31+ fields organized into categories:
- **Identity** — Name, email, phone
- **Contact Information** — Address, additional contacts
- **CRM IDs** — Identifiers across 15 supported CRM systems
- **Profile Pictures** — Upload or link to user avatars. When Associate WP User is set and the slot has a photo, that photo is used as the WordPress avatar (admin bar, Users list, comments, and author boxes) instead of Gravatar. The same picture can also start as a [Model photo](#model-photos).
- **Model Photos** — Extra reference pictures of that person for Review Portal remixes. See [Model photos](#model-photos).
- **Module Data** — Additional per-user data from active modules

SyteOps supports up to 20 user slots. All user data syncs to FlowMattic as named variables — `syteops_user_001_name`, `syteops_user_001_email`, etc. — making user data available to every workflow without manual maintenance.

## Adding a User

When you click **Add User** on **Roles & Users**, a short fill-in box appears so you can pre-populate the basics up front:

- First name and last name
- Work email
- Company name
- Phone number

Every field is optional: enter what you have and complete the rest on the user's card afterward. The user is created when you confirm, and the details you entered are saved right away.

## Model photos

Each user card can keep several photos of that person for **Modify with AI** in the [Review Portal](review-and-publish-your-post.md#using-a-model). This is not the profile picture used as an avatar — it is a reference set so a remix can match that person's likeness.

The gallery is on each person's card on **SyteOps → Roles & Users**.

### Model consent

A person is offered as a Model only when **Model consent granted** is checked on their card. It starts off.

- Leave it unchecked while you upload and organize photos. They stay on the card and stay out of the Review Portal picker.
- Check it when that person may be used as a Model.
- Unchecking it hides them from new remixes. Existing photos and older tagged files stay on the card.

### Curated photos and tagged files

The card shows two groups:

- **Curated Model photos** — pictures you added, plus any later promote. The profile picture starts in this set. You can exclude it from the curated set without deleting the profile picture — an excluded profile picture shows as **Excluded** on its own tile, with a **Restore** button to bring it back into the curated set.
- **Tagged files** — remixes the Review Portal already made while this person was selected as the Model. They are tagged with the person's current display name. They do **not** automatically become the next remix's references. Only those remixes count: tagging a picture with the person's name by hand in the media library does not make it one of their Model photos.

The card shows the newest 48 tagged files. Click **Show Older** under them to load the next 48.

**Select from Media** accepts several photos at once — pick up to 12 in one visit to your media library, rather than adding them one at a time.

### When the profile picture changes

Changing a person's profile picture keeps their Model photos in order:

- The new picture starts in the curated set, even if you had excluded the old one.
- The old picture stays in the curated set as an ordinary curated photo — unless you had excluded it, in which case it leaves the set.
- A profile picture you remove with **Delete Image** is not added to the curated set, and a picture you delete from the media library is gone from the gallery too.

The gallery updates as soon as you select, clear, replace, or delete a profile picture. **Select from Media** and **Clear** are saved only when you save the card, so until then the gallery shows what that save will do.

### Delete image on a profile picture

**Delete Image** always clears the profile picture. What happens to the file depends on whether anything else uses it:

- **Still used elsewhere** (in a post or page, as another person's picture or Model photo, as a logo, or marked to always keep): the file stays in your media library, and the notice says so.
- **Possibly used, or the check could not finish:** the file stays too, and the notice says why.
- **Not used anywhere:** the file is removed from your media library but **kept for the number of days set in Keep removed pictures** (default 30), and the notice offers **Undo**, which brings the picture back and sets it again as the profile picture. Leave the page and Undo is gone for now; the picture can still be restored to your media library from Content Pipelines, [Removed pictures](removed-pictures.md), though it is not set again there. With **Do not keep (delete immediately)** the file is deleted at once.

**Delete Image** on a theme logo works the same way. A picture is removed only if it is the one currently set for that person or logo.

### Promote a tagged file

When a remix nailed the likeness, promote it into the curated set from their card on Roles & Users — not from the Review Portal. Promoted files stay available for later generates.

### Swapping users

Swapping two people on **Roles & Users** moves their Model consent and their Model photos with them, so each person keeps their own photos and consent state on their new slot.

Deleting a user frees their slot for reuse, and clears that slot's Model consent and Model photos in the same step — a new person added to a reused slot afterward starts with Model consent off and no Model photos, the same as any brand-new user.

### Remote Users editor

On a management connection, the remote Users editor shows the gallery as a preview, locked as soon as the editor loads. Add, exclude, promote, and **Show Older** stay on that site's own Roles & Users card, because media library ids belong to that site.

**Swap Users** in the remote editor moves each person's details — names, email, phone, links, profile picture, CRM IDs, and roles — to the other person's slot. Internal user IDs stay with their slot. Nothing reaches the other site until you click **Save**.

Swapping there is different from swapping locally in one way: Model photos stay with the slot instead of following the person across a management connection. So a remote swap clears **Model consent** for both people instead of carrying it across, and tells you to review the photos on that site's own Roles & Users card before granting consent again.

## System Roles

System roles are single-assignment — exactly one user can hold each role at a time.

| Role | Purpose |
|---|---|
| Site Owner | Primary site owner/administrator |
| Technical Contact | Primary technical contact for the site |
| Marketing Contact | Primary marketing contact |

System roles generate stable alias variable families in FlowMattic:
- `syteops_user_owner_*` — The current Site Owner's full profile
- `syteops_user_contact_tech_*` — The current Technical Contact's full profile
- `syteops_user_contact_marketing_*` — The current Marketing Contact's full profile

Reassign a system role and these variables update automatically on the next save.

## Custom Roles

Create your own roles beyond the built-in system roles. Custom roles are the foundation for team-aware automation. See [Roles & Automation Variables](roles-and-automation) for the full story.

### Creating a Custom Role

1. Go to **SyteOps → Roles & Users**
2. In the **Roles** card, click **Add New Role**
3. Fill in: Name, Description, Icon, Color
4. Choose a constraint:
   - **Unique** — Only one user can have this role
   - **Max Count** — Up to N users can have this role
   - **Unlimited** — No limit on assignments
5. Save

### Assigning Custom Roles

Custom roles appear as checkboxes on each user card. Check the role to assign it, uncheck to remove it. FlowMattic aggregator variables update on save.

### FlowMattic Variables Generated Per Custom Role

| Variable | Contains |
|---|---|
| `syteops_std_systm_contact_{slug}_all_emails` | All emails for users in this role |
| `syteops_std_systm_contact_{slug}_all_names` | All display names for users in this role |
| `syteops_std_systm_contact_{slug}_slack` | Slack aggregator for this role group |
| `syteops_user_NNN_is_{slug}` | Per-user boolean: does user 001–020 hold this role |

These variables are generated and synced automatically. Reference them in FlowMattic to build team-aware workflows that never need editing when your team changes.

## SyteOps Admin Role

The **SyteOps Admin** is a special WordPress role with elevated permissions:
- Full access to all SyteOps features
- Required for destructive operations (wipes, debug tool)
- Only existing SyteOps Admins can assign this role to others
- Only a SyteOps Admin can edit, change the role of, or delete a SyteOps Admin user; other administrators cannot
- The role auto-recovers if capabilities are lost

The first user to complete Initial Setup becomes a SyteOps Admin.

### Who can change the plugin's settings

The plugin's settings page is for a SyteOps Admin, and so is saving it. Once a SyteOps Admin exists, only a SyteOps Admin can save the plugin's settings, including a save sent to WordPress's settings handler directly. The SyteOps Admin capability in the role definitions, this plugin's own entry in the active-plugins list and the plugin's setup state are protected from change by anyone else (other plugins and other roles can still be changed), and a plain administrator cannot give the SyteOps Admin role to anyone or delete a site that has a SyteOps Admin. Until a SyteOps Admin exists, any administrator can complete first-time setup. This does not change who can read or use a stored key. Screens that other administrators are meant to use, such as **Roles & Users** when it is shown to them (its actions are available to administrators only while that setting is on), still save normally.

### All Settings screen

WordPress has a hidden **All Settings** screen that lets any administrator change any stored setting on the site by name. Once a SyteOps Admin exists, only a SyteOps Admin can open or save it, because it can change settings the plugin protects. This is on by default, including after an upgrade. A SyteOps Admin can change it on the **Admin** tab under **Access > Screen Access > Restrict the All Settings screen**. Turning it off opens the screen to every administrator again, which lets an administrator change the plugin's stored state. Ordinary WordPress settings pages such as General and Reading are not affected. Until a SyteOps Admin exists, any administrator can use the screen.

## Export and Import

- **Single user export** — Export one user card with all fields, roles, notes, and estimates
- **Import** — Import remaps to the chosen target user slot; profile pictures are link-only
- **Master export** includes all user data
- Role assignments are preserved across export/import
- **Model Photos** — The profile-picture exclude choice travels with a user export; Model consent and
  the Model photo selections do not. Consent is recorded per site, so an imported person is never
  offered as a Model until you check **Model consent granted** on the site that imported them. The
  photo selections stay behind because those ids only point at something real on the site that holds
  the pictures. Importing into a slot also clears that slot's existing Model photos
  and its profile-picture media link, so the imported person never inherits the previous occupant's
  pictures. Re-add photos on the target site's Users card after import.

## Roles & Users Admin Page

For a dedicated role management interface, navigate to **SyteOps > Roles & Users** in the WordPress admin sidebar. This standalone page shows all system and custom roles, their current user assignments, assignment counts, and aggregator variable status.

The Open Your Card link on your My Portal page takes you straight to your own card on this page and expands it. The link only appears if you are allowed to open Roles & Users.

### What only a SyteOps Admin can change

When Roles & Users is shown to other administrators, some controls stay with a SyteOps Admin, and the site refuses them from anyone else even if the request is sent by hand:

- Locking and unlocking a person, deleting a person, and exporting, importing or swapping people.
- **Max users** (1 to 20). Lowering it keeps the people you already have; it only stops **Add User** at the limit.
- A person's **User IDs** (WordPress author, CRM and communications ids). A WordPress author id that is not a real user on the site is cleared.
- A custom role's aggregators. A role another administrator creates starts with every aggregator off, and their edits keep the aggregators as they were.
- Everything about a locked person, including their roles. Another administrator cannot delete a custom role a locked person holds, because that would take the role away from them.

A remote Users editor on a management connection is not affected by these limits.

## Changing an Email Address with a Management Tool

Setting, changing or removing any of a person's email addresses (their email, alternate email, personal email or **RingTonic member email**) through a connected management tool must be confirmed, because those addresses decide where their emails and calls go. Without the confirmation nothing in that change is saved. Editing it on the screen works as before.

## Shared Mailboxes

A shared mailbox is an address that is not a person, such as a team inbox or a second business. The **Shared Mailboxes** card at the bottom of **Roles & Users** lists them with their label, address, menu name and what uses each one. You can keep up to 20.

| Field | What it is |
|---|---|
| **Label** | What screens and emails show instead of the address, for example "Brightbox". |
| **Email address** | One address. |
| **Menu name** | Optional. The name a phone menu step uses for this mailbox, written `to-` and then the name, for example `to-brightbox`. |

- A shared mailbox can be picked wherever [call emails](./callbacks#call-emails) ask who is told, including the test callers' safe inbox. It appears as "Brightbox (shared mailbox)".
- A mailbox that a call setting still names cannot be deleted, even while Leads is off; the card says which settings to change first. If two people change the list at the same moment, the second is asked to try again. A phone menu step may still name a deleted mailbox: those calls go to the line's own list.
- Shared mailboxes travel with a Users export and a full export. Importing a file from another website never changes this site's mailboxes.

## Sending a Welcome Email

Every person's card on **Roles & Users** carries a **Send Welcome Email** button (SyteOps Admins only). It sends that person one email with a link to their personal SyteOps page, their WordPress username, and a link to the "Lost Your Password?" page where they can set or reset a password.

Two things must be true before the button will send:

- The slot has a saved **work email**.
- The slot is **linked to a WordPress account** (set via Associate WP User).

If either is missing, the button is disabled and the note beside it explains which one to fix.

If you just changed the work email but have not saved the card yet, the button asks you to save first — it always mails the address currently on file, never an unsaved edit.

Clicking the button asks you to confirm the address and the WordPress account before sending. Once a welcome email has gone out, the button relabels to **Resend** and a note shows when it was last sent and to which address. If that person's page link has since been regenerated, the note warns that the previously sent link no longer works and offers a resend so they get the current one.

To prevent accidental double-sends, a resend to the same address is blocked for five minutes after the last send.

The welcome email footer is **white** and carries the same brand-colored line the header uses. Your company logo is shown again centered under the email, not inside the footer; a footer wordmark set under Site → Branding → Advanced email look takes its place. Review emails still use the dark footer.
