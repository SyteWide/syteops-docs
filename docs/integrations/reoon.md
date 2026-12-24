---
sidebar_position: 18
title: Reoon Email Verifier Integration
description: Store your Reoon Email Verifier API key so features you switch on can check an email address before using it, starting with newsletter sign-ups to Sendy.
---

# Reoon Email Verifier Integration

**Tier: Basic** — Toggle plus one stored API key. Lets a feature check an email address with Reoon before using it. Each feature that can use Reoon has its own on/off switch, so you can turn one off while Reoon stays on for others.

Today one feature uses it: the [Sendy newsletter sign-up](sendy.md#email-check-before-sendy), which can check each sign-up's address before it goes to Sendy.

## What the toggle does

- Marks Reoon as available to the features that can use it.
- Shows the **Reoon API Key** field on **Systems/API**.
- Sends nothing by itself. An address is checked only by a feature whose own email check switch is on.

## Setup

1. Navigate to **SyteOps → Integrations**.
2. Find **Reoon Email Verifier** in the **Email & Messaging** category.
3. Toggle it **ON** and click **Save Integrations settings**.
4. Open the **Systems/API** tab and paste your **Reoon API Key** (from the API section of your Reoon account). Save. The key is encrypted at rest. It is not shared with FlowMattic, it is never shown back, and it cannot be set or read through the API or MCP.
5. Check the key with the connection test (MCP `reoon.test_connection`). It reads your account balance only, shows your remaining daily and instant credits, and checks no address. It answers `inactive` when Reoon says the account is not active. One test a minute.
6. Turn on the email check in the feature that should use it (for newsletter sign-ups: **Email check on sign-ups (Reoon)** in the **Sendy** card on **Systems/API**). The Reoon API key itself stays in the **Systems/API Variables** card, because other features can use it.

Reoon is a SaaS service — there's no WordPress plugin to detect, so turning the toggle on is enough.

## Before you turn on a feature's email check

When a feature's email check is on, the visitor's email address is sent to Reoon, a third-party service, at the moment they submit. Turn it on only after:

- your privacy policy names the verification service (Reoon), what it is used for (checking that an address can receive mail) and how long Reoon keeps it, and
- a data processing agreement (DPA) with Reoon exists.

While every email check switch is off, nothing is sent to Reoon.

Also confirm with Reoon, before relying on it:

- how many credits one quick check uses, and whether it uses daily or instant credits;
- whether a check that times out still uses a credit, and whether the balance check is free;
- whether the API key can be sent in a header or a POST body instead of the address line (today Reoon documents it only in the address line);
- whether privacy relay addresses (such as Apple Hide My Email) are reported as disposable.

## How checks work

- Only Reoon's **quick** check is used (about half a second). It catches bad syntax, domains that do not exist or cannot receive mail (typos such as `@gmail.con`), throwaway (disposable) domains and known spam traps. It does not check the individual mailbox, so a typo before the `@` still passes.
- Each check waits at most 4 seconds. If Reoon is slow, unreachable, out of credits or answers anything unexpected, the feature carries on as if no check ran.
- The key and the address are never written to a log, a setting or a reply.

## Resources

- [Reoon Email Verifier](https://emailverifier.reoon.com/) — vendor site.

## Related

- [Sendy Integration](sendy.md) — newsletter sign-ups and their email check
- [Integrations Overview](overview.md) — all supported integrations
