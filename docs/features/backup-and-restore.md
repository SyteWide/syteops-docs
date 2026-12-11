---
sidebar_position: 6
title: Backup & Restore
description: Creating backups, restoring data, and configuring automatic backups in SyteOps.
---

# Backup and Restore

The Backup tab is the canonical surface for all backup, restore, and data protection operations.

## Creating a Backup

### Manual Backup

1. Navigate to the **Backup** tab
2. Click **Create backup now**
3. A full manifest-based ZIP restore point is created
4. The backup appears in the Saved Backups list

### Automatic Backups

Configure scheduled backups in the Automatic Backups section:

| Setting | Description |
|---|---|
| Enable/Disable | Toggle automatic backups on or off |
| Frequency | How often to run backups |
| Time of Day | When to run (UTC) |
| Retention | How many recent backups to keep |

Storage targets:
- **Local storage** — Backups are always saved in the default backup folder on your site. Each package has an unguessable file name, and the folder carries files that block direct web access on Apache and LiteSpeed servers; on servers that ignore them, such as nginx, the unguessable name is the protection. On a network, every site (the main site too) has its own folder, so a site's administrators only ever see that site's packages. Backups made before this change cannot be matched to a site, so they are kept in the network's main backup folder and only a network administrator sees them, in an Earlier network backups section where they can be downloaded or deleted; they are never pruned automatically. To give one to a site, download it and restore it on that site with Restore from file. Other site administrators see only a note that earlier backups exist. If you had chosen a different folder in an earlier version, the packages already there are left alone, the Backups screen names the folder once, and you should move or delete them by hand because they contain saved settings including keys
- **pCloud** — Cloud storage (coming soon)

Click **Run automatic backup now** to trigger the pipeline immediately using current settings.

## Restoring from a Backup

### From a File

1. Click **Restore from file**
2. Select a local ZIP backup file
3. Review the **Preview** — shows what the backup contains with counts and scope summary
4. Check the confirmation checkbox
5. (Optional) Enable **URL rewrite** if restoring to a different site
6. Click **Apply** to restore

### From Saved Backups

1. Scroll to the **Saved Backups** list
2. Find the backup you want (shows file size and date)
3. Click **Restore** next to the backup

### Downloading a Saved Backup

Each saved backup has a **Download** button. It saves the ZIP to your computer under a name such as `example.com-backup-full-20261004-120000.zip`; the secret file name the package has on the server is never shown or sent. Only a SyteOps Admin can download, and the request is a protected form post, never a link. Keep downloaded files somewhere private: they contain saved settings.

### Restore Points

Tick **Create a restore point first** before a restore and a restore point of your current settings is saved before anything is changed, so the restore can be undone. A restore point holds all your stored settings (keys, tokens and passwords excluded) and any variable set tab files the restore would overwrite. Each site keeps its newest 10 restore points; older ones are removed automatically, and manual and automatic backups are never removed this way. If your server has no PHP zip extension, a restore point cannot be made: a configuration file import does not run, and restoring from a file is not possible. If the restore point cannot be saved, the restore does not run and the error says so. If the restore fails after the restore point was saved, the message names it. To undo, restore the restore point from the Saved Backups list: your settings return to what they were, including keys the restore added or removed. A restore never clears a stored secret (API key, token): secrets are not in backups, so they stay as they are. On a network, variable set tab files are shared by every site, so a restore that writes them says so.

A configuration file import saves a restore point the same way before it changes anything, and does not run when the restore point cannot be saved. The Admin tab has no button for this import. The import replaces each section of settings the file includes and keeps your current settings for any section the file does not include.

The Debug Tool's **Test Import** button only checks a file. It imports and saves nothing: no setting, restore point, variable set tab or FlowMattic variable changes. For a file that cannot be imported, it says why. Otherwise it lists, by group, the settings an import would add, change or remove, and the integration switches it would turn on or off. With a file from another site, an import keeps this site's own lead contact settings (such as the lead webhook addresses, email recipients, call numbers and the team members who receive lead emails and calls) unless it is confirmed. For such a file the report names, under **Held back**, what an import would keep, and does not list or count those settings as changes. The Debug Tool has no import control. To apply the file's values, the configuration JSON import request must carry `confirm_other_site=1`, and that confirms that one request only. It shows setting names only, never their values; a name that could itself be data, such as an email address, shows as "(unnamed entry)". It also says what it does not compare: variable set tab files, FlowMattic variables, settings stored on their own, connection records, and the other things an import does (the restore point, the license screen lock, banner schedules and caches). The report is shown once and is not saved.

## Scoped Backups

In addition to full backups, you can export and import specific sections:

| Scope | What's included | Typical use |
|---|---|---|
| **Master export** | All settings, all tabs, all modules, all user data, all roles | Full-site transfer or full-fidelity snapshot |
| **Scoped export** | A single tab's data (General, Users, Integrations, System / API, etc.) | Migrate just the CRM setup, or just the integration toggles |
| **Per-module export** | One module's data only | Move Notes or Estimates data between sites without dragging the rest |
| **Single user export** | One user card with all fields, role assignments, per-user notes and estimates | Onboard a single user onto another site; clone a template user |

Scoped imports remap data to the target site automatically and only touch the scope you imported. Other tabs, modules, and users on the destination site are untouched.

### Export the settings of one area

The **Backup Actions** card has **Export the settings of one area** while a module that offers it is on. Today that is **Leads settings**: choose it and click **Export settings**. The file is saved under **Saved Backups** like any backup, and restoring it replaces only that area's settings while every other setting stays as it is; a setting the file does not hold keeps the site's value. API keys and secrets are never in the file, so the site you restore on keeps its own; webhook addresses are included, so keep the file private. A Leads settings file can only be restored while the Leads module is on. **Leads → Settings** links straight here with Leads already chosen.

## Related

- [Licensing](licensing.md) — the Product License that post-restore re-check validates
- [Modules](modules/index.md) — module data is included in full backups; per-module export is available for portability

## Cross-Site Restore

When restoring a backup from a different site:

1. Enable the **URL rewrite** option during restore
2. SyteOps maps URLs from the source site to the current site — values that contained the source site URL (webhook endpoints, dashboard links, documentation URLs) are updated to match the destination
3. Profile pictures remain as links (not transferred as files) — if they're hosted externally they still work; if they were uploaded to the source site's media library they need to be re-uploaded on the destination
4. Secrets (API keys, tokens, passwords, signing keys, the Manage API key) are **not** included in a backup or a restore point, and a restore keeps the destination site's own — on a fresh site, open each integration card and enter the credentials
5. **Lead contact and Kitchen sync settings stay this site's unless you say otherwise.** A backup holds your lead webhook addresses, lead email recipients and phone numbers (the caller ID and callback numbers and your other business numbers), and the team members who get lead emails and calls, plus the [Kitchen sync](../integrations/kitchen.md) settings. When the file comes from another site, the restore keeps this site's own values for those, applies everything else, and tells you which ones it kept. A Users slot that holds a different person in the file (another email, RingTonic member, WordPress account, Callbacks access, New leads access or removed state), or that this site or the file does not have, keeps this site's whole card: name, phone, photos, notes and every other field. A slot that holds the same person takes the file's other fields. To take them from the file, turn on **Also apply this file's lead contact and Kitchen sync settings** and restore again; your other business numbers, your test callers and your [call email](./callbacks#call-emails) settings stay this site's even then (call emails are switched off if a user slot they name would hold somebody else). Applying a file's different Kitchen sync settings turns the sync off until you turn it on again. The switch applies only to the package it was turned on for: the file you chose under Restore, or the saved backup you last pressed **Preview** or **Restore** on. Restoring a different saved backup or file does not apply them, and the switch is off again after every restore and whenever you choose or preview another package. To turn it on for a file after previewing something else, choose that file under Restore again (the same file works). While a restore is running, the Restore buttons are off. The Preview tells you beforehand what would be kept. A file counts as this site's when the address it records matches this site's address (http or https, `www.` and letter case do not matter; a different port or folder does). A restore point you saved on this site is always this site's, so undoing a restore is never held back. After you move a site to a new domain, a file from the old address counts as another site's.

### Before a cross-site restore

- Confirm the destination site has a valid SyteOps license (cross-site restore does not move the license — see "Post-Restore License Re-Check" below).
- If your automations fire on user or CRM changes, consider pausing the relevant FlowMattic workflows during restore so the mass of change events doesn't trigger downstream side effects.
- Take a safety backup of the destination site first (Backup → Create backup now) so you have a known rollback point.

## Post-Restore License Re-Check

After any full restore, SyteOps locks certain operations until the Product License is re-validated. This prevents a restored backup from bringing in stale license state that no longer matches your current site.

1. A banner appears on the Admin tab prompting you to re-check the license.
2. Open **Admin → Product License → Recheck**.
3. On success, the lock releases and encrypted-package operations (module updates, workflow-template imports) resume.

This is expected behavior — the re-check completes in a few seconds and only needs to happen once per restore.

## Backup Contents

Full backups include:
- All plugin settings and module data
- Licensing records (issued connections + blacklist)
- Variable set tab configurations
- User data and role assignments

Backups and restore points contain **no** keys, tokens or passwords. Restoring onto a site keeps that site's current ones, and restoring onto a fresh site means entering them again. Backups made by an earlier version may still hold some encrypted keys (the Manage API key, the GitHub token and the AI provider keys); a restore ignores them, so an older backup can never bring back a key you have rotated.

## Audit Log

The Backup Audit Log records all backup and restore operations:
- View recent exports and restores
- Filter by type (exports, restores, automatic)
- Tracks up to 50 entries

## Security

- All backup operations require SyteOps Admin capability
- Operations use a unified config nonce for CSRF protection
- The browser never sends a file path or file name: saved backups are referred to by an opaque id the server computes for you, and a request for anything else is refused
- Post-restore lock requires license re-check
- File validation ensures backup integrity (manifest schema, checksums, path traversal prevention)
