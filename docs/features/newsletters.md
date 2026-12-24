---
description: Write a newsletter in the Review Portal, have a reviewer approve it, email yourself a test and create it as a draft in your mailing service. Nothing is ever sent to your list from the site.
---

# Newsletters

Write a newsletter in the [Review Portal](review-and-publish-your-post.md), on the same screen as a blog post, and hand it to your mailing service as a **draft**. The site never sends or schedules a newsletter to a list: you open the draft in the mailing service, check it, and send it there. [Sendy](../integrations/sendy.md) is the supported service.

Newsletters are off until you switch them on, and they appear only while the mailing service's integration is on as well. Admins see them, and so does anyone you add as a reviewer of one.

## Before you start

- Set up the connection, the sender and the allowed lists: [Sendy, Newsletters](../integrations/sendy.md#newsletters-drafts-only).
- Fill in your company's street, city, and state or postal code in the company settings. Every newsletter carries this postal address, and no draft can be created without it.

## Write and preview

1. Open My Portal. **Newsletters** is a column in your reviews, beside Posts and Pages. Choose **New Newsletter** there. The newsletter opens in the Review Portal.
2. Write the title and the body as you would a blog post. Add a featured image if you like. Select some words, then use the toolbar above the body for bold, headings, links and lists. Pasted text keeps simple formatting; other styling is removed.
3. In the **Email** card, enter the subject and the preview text (shown after the subject in most inboxes), and tick the lists it is meant for.
4. **Email preview** at the top shows the finished email, at email width or the other preview widths.
5. Choose **Save Draft**. Reviewers can leave notes and reply, as on a post.

The email is laid out like a blog post, with your logo (or company name) at the top, unless an admin saved your own email design: see [Newsletter email design](../integrations/sendy.md#newsletter-email-design). The site adds your company name, postal address and an unsubscribe link under your text. Text in square brackets and shortcodes are removed, because Sendy reads square brackets as its own tags. Scripts and other unsafe code are removed too.

## Send a test

**Send test to me**, in the Email card, saves the newsletter and sends it to the email address on your own account, and nowhere else. It does not test Sendy's tags: a name tag shows "there" and the unsubscribe and web version links do not work in the test. You can send five tests to yourself in ten minutes.

**Send test to...**, beside it, sends the same test to other people on your site. Open it, tick one or more names (up to 10 at a time) and choose **Send test**. The list is the same people **Send to a Colleague** offers; you cannot type an address. The newsletter is saved first, each person gets their own email, and the result is shown for each name. You see this button only if you may send this newsletter to a colleague. One person can send tests to 30 recipients in ten minutes.

## Approve

A newsletter must be approved before a draft can be created.

1. A reviewer (or an admin) chooses **Approve**, where a post's publish button would be. The newsletter is saved first, then approved.
2. The status at the top changes to **Approved**.

Who may approve a newsletter is the same as who may approve a post. Anyone who can only comment cannot approve.

**Any change cancels the approval.** If someone edits the title, subject, preview text, body, lists, picture or author afterwards, or the sender settings change, the status says **Edited since approval** and the newsletter needs approving again.

## Create the draft

Only an admin can create the draft. Other reviewers see **Approved** once it is approved.

1. Choose **Create draft in Sendy**. If anything is missing, a list shows what to finish first: a subject, the postal address, the unsubscribe link, a list, Sendy set up, and the approval.
2. Check the brand, the lists and their subscriber counts, the sender and the subject.
3. Choose **Create draft**.

The status changes to **Draft created in Sendy**. Then open Sendy to send or schedule it.

The same newsletter is not created twice. If you change it after a draft, the page keeps saying **A draft already exists in Sendy**. Approve it again to create a new draft: the confirm step tells you it will be a second draft, and the earlier one stays in Sendy.

If someone else changes the newsletter while you are looking at it, your **Approve** is refused. Reload to see their changes, then approve.

While the draft is being created, the status says **Creating draft...**.

## "Check Sendy"

If Sendy does not answer clearly, the draft may or may not exist, and the status says **Check Sendy**. The site does not try again. Look in Sendy first. If there is no draft, an admin chooses **No draft in Sendy: clear**, then creates it again. Who cleared it, and when, is recorded.

## Uninstall

When the plugin is removed, your newsletters are copied to a backup file in the plugin's private storage and then deleted, with their approvals.
