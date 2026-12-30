---
sidebar_position: 1
title: Installation
description: System requirements, installation methods, and first-run setup for SyteOps.
---

# Installation Guide

## Requirements

| Requirement | Minimum |
|---|---|
| WordPress | 6.4+ |
| PHP | 8.1+ |
| MySQL | 5.7+ (or MariaDB 10.3+) |
| FlowMattic | Recommended — required for workflow automation, CRM, Notes, and Estimates features |

## Install

1. Upload the `syteops` folder to `/wp-content/plugins/syteops/` (or install via the WordPress plugin uploader with the release ZIP)
2. Activate the plugin in **Plugins > Installed Plugins**
3. You will be redirected to the **Initial Setup** screen

## Initial Setup

The first administrator to complete setup becomes the **SyteOps Admin**.

### Step 1: Licensing Setup

The "Licensing Setup" card handles both FlowMattic and SyteOps licensing.

**Server mode:**
- Fill in: FM Auth User, FM Auth Token, FlowMattic License, FlowMattic Email, and SyteOps License
- Click **Save & Activate**

**Endpoint mode:**
- Enter your FM Auth Token under the Licensing Server URL
- Click **Activate**

If FlowMattic is not installed, the setup card will automatically install and activate it. If FlowMattic is already licensed, setup skips FM licensing and authorizes SyteOps directly.

### Step 2: Connect FlowMattic

Follow the on-screen prompts to connect FlowMattic. A valid license is required. Manual licensing fallbacks are available if webhook activation fails.

### Step 3: Configure

- Configure modules in the Admin tab
- Import ACF, Fluent Forms, or FlowMattic data if migrating from another site

## Installing Modules

SyteOps modules are distributed as ZIP packages and must be uploaded before they can be enabled.

1. Navigate to **SyteOps > Admin > Modules**
2. Click **Upload Module Package (.zip)**
3. Select the module ZIP file
4. The module will appear in the modules list once uploaded
5. Toggle the module ON to activate it

## Plugin Updates

SyteOps updates from the official release channel. WordPress checks for updates automatically; there is nothing to
configure.

To let WordPress install them by itself, switch on automatic updates for SyteOps on the **Plugins** screen. It then also happens on a
site where nobody opens the admin. Two things are left alone, and the Plugins screen says so:

- **A refused update** is tried again after a pause of a few hours to three days, not at every check.
- **A version you went back from** is not installed again by itself. The next newer version is. You can install any version by hand.
  This works when you go back to 2.2.000 or later. Before going back further, switch automatic updates off for SyteOps.

Before WordPress unpacks a SyteOps update or an uploaded SyteOps ZIP, the site checks that it was signed by its maker and
was not changed on the way. If not, the update is refused: nothing is changed, the installed version stays active, and the
message says why.

| Message | What to do |
|---|---|
| "this copy of SyteOps is not the one its maker signed" | Do not install that file. Clear the update cache and try again. If it happens again, contact support. |
| "no valid signature was found" | The file has no signature, or it could not be checked. Releases before 2.1.000 have none. |
| "the signature could not be fetched" | The release server could not be reached. Try again in a few minutes. |

On the server, the plugin's `update-check` WP-CLI command downloads the current release and checks it without installing it.
With `--last` it shows the last recorded result instead. Both show the mode the site is in.

### Uploading an older version

A ZIP of 2.1.000 or later can be uploaded to go back to that version. An older release, a beta or a test build is refused. To
install one anyway, allow that exact file by its SHA-256 fingerprint in `wp-config.php`, above the line that says to stop
editing, and remove the line afterwards:

```php
define('SYTEOPS_UPDATE_ALLOW_SHA256', 'the 64-character fingerprint of the ZIP');
```

`update-check --last` shows the fingerprint of the file that was refused. Compare it with the one of the file you trust.

### Recording only

This line makes a site record the result and install either way:

```php
define('SYTEOPS_UPDATE_SIGNATURE_MODE', 'report');
```

Only exactly `report` does that. The site then installs unsigned updates, so use it for a short time only. The `update-check`
command warns as long as the line is there. No setting and no remote call can change the mode.

## Next Steps

- [Configuration Reference](configuration) — all settings and their defaults
- [Plugin Overview](../features/overview) — what SyteOps can do
- [Troubleshooting](../troubleshooting) — common issues and solutions
