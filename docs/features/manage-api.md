---
sidebar_position: 18
title: Manage API
description: Control SyteOps entities programmatically over a secure REST API with a rotatable API key.
---

# Manage API

The Manage API lets trusted external tools and automations read and update the things SyteOps manages on your site — over a single, secure REST endpoint. It is **off by default**: nothing can reach it until you generate an API key.

## What it can control

- **Team members** — your SyteOps people records (create, update, remove).
- **Roles** — system and custom roles, and who is assigned to them.
- **Modules** — turn SyteOps modules on or off and read their settings.
- **Integrations** — enable or disable integrations.
- **AI settings** — the provider, model, and limits for each AI-powered area.
- **CRM systems** — your connected CRM records.
- **Automation variables** — the values SyteOps shares with your workflow automations.
- **Lead status changes from RingTonic** — a read-only list of the status moves RingTonic made or held on your leads: the lead reference, the status before and after, whether it was applied, and when. It carries no names, phone numbers or emails. To put a status back so RingTonic follows, use the status menu on the Leads screen and pick the "before" status from the list; the lead status action changes your site only and does not tell RingTonic. The list is paged by time; on a site with more than 2000 changed leads a pager can skip older changes, and more rows than the page size recorded in one second cannot be paged past, so raise the page size.
- **Status** — a read-only summary of your plugin version, active modules, and integration counts.

Your product license and management connection are **read-only** here and can never be changed through this API.

## Generating your API key

1. Go to **SyteOps → Admin → Other Options**.
2. Find the **Manage API Key** card.
3. In the **Full key** row, click **Generate / Rotate Key**.
4. Copy the key shown — **it is displayed only once.** Store it somewhere safe, such as a password manager.

To replace a key, click **Generate / Rotate Key** again — this immediately invalidates the previous one. To switch the API off entirely, click **Revoke Key**.

### Read-only key

The card has a second row, **Read-only key**, with the same buttons. A read-only key can read the site status, the lead list (no contact details), lead counts and tracked-link metrics, and nothing else, so it suits reports and dashboards. The full key and the read-only key are separate: rotating or revoking one leaves the other working. See [Authentication](../api/authentication) for what it may call.

## Using the key

Give the key to the external tool or automation you want to connect, along with your site's web address. The tool presents the key with each request to prove it is authorized, and can then discover exactly which operations it is allowed to perform.

Logged-in SyteOps administrators working inside WordPress do not need a key — their existing permissions apply automatically.

## Security

- **Off until you opt in.** With no key generated, the API rejects every external request.
- **Key stored encrypted.** Your key is encrypted at rest and shown in full only once, at creation.
- **Rotatable and revocable.** Generating a new key or revoking cuts off the old one instantly.
- **Destructive actions are guarded.** Deleting anything requires an explicit confirmation, so nothing is removed by accident.
- **Secrets are never returned.** Stored credentials (such as AI or CRM keys) can be set through the API but are never sent back in a response.

:::tip
Treat your Manage API key like a password. Anyone holding it can manage the listed entities on your site. Rotate it immediately if you suspect it has been exposed.
:::
