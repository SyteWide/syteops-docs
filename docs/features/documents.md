---
sidebar_position: 12.95
title: Documents
description: Share an HTML page or a PDF with chosen people, let them read it in your portal and comment on it, and send new versions as it changes.
---

# Documents

Documents lets your team share an HTML page or a PDF, such as a design mockup, a proposal or a report, with chosen people. They read it signed in, in your portal, and leave comments that are pinned to the part of the page they mean. You write the document, check it in a protected preview, choose who can read it, and send it when it is ready.

Documents is **off by default**. Nothing appears on your site until a SyteOps Admin turns it on.

## Turn it on

1. Sign in as a SyteOps Admin and open the Admin settings.
2. In the SyteOps Admin Management section, find the **Portal Documents** card.
3. Switch on **Documents** and save.

Email notifications are a second, separate switch in the same card; see Email notifications below.

Only a SyteOps Admin sees this switch and only a SyteOps Admin can change it. Turn it off again at any time to hide every Documents page and card. Your documents are kept while it is off.

## Where staff find it

Staff (SyteOps Admins) have four ways in while Documents is on:

- A **Documents** card on their personal page, showing the five documents updated most recently, each marked Draft or Sent, with a **Manage documents** link. The personal page needs a portal page of your own, so a SyteOps Admin without one will not see the card.
- An **Open Documents** link under the switch in the **Portal Documents** card of the SyteOps Admin Management section.
- A **Documents** item in the plugin's menu in the WordPress admin sidebar. Only SyteOps Admins see it, and only while Documents is on.
- A **Documents** entry in the WordPress toolbar, wherever the toolbar shows for you. Only SyteOps Admins see it, and only while Documents is on.

All four open the **Documents** page, which lists every document and has a **New document** button.

Other people never see these. Someone who is not staff and opens a Documents staff link sees the same "not found" page as for a document that does not exist.

## Create a document

This section and the next two describe a web page (HTML) document. For a PDF file, see [PDF documents](#pdf-documents).

1. Press **New document**. **Web page (HTML)** is already chosen under **Kind of document**.
2. Give it a title (up to 255 characters).
3. Paste or type the HTML, or press **Load an HTML file** to load an `.html` file from your computer. The document can be up to 2 MB; a counter under the box shows how close you are.

Your work is saved for you as you type: within two seconds of a change, even while you keep typing. If the server says it is busy, the next automatic save waits a little longer each time (up to 30 seconds) until a save goes through. Sharing and sending become available after the first save. The status line under the box says **Saving…** while your changes are being saved and **Saved** only once everything you typed is saved. If you try to leave the page with unsaved changes, your browser asks you first.

### Visual and HTML views

Above the box, **Edit as** offers two views of the same text:

- **Visual** shows the page as formatted text you can edit directly, with the same formatting toolbar as the content portal: bold, italic, underline, strikethrough, Heading 2, Heading 3, bulleted and numbered lists, insert link, remove link and clear formatting. Pasted text is cleaned of styling, scripts and anything the toolbar cannot keep.
- **HTML** is the box itself, for editing the code.

Both views edit the one copy of your text. Saving, Save automatically, the saved history, Send, Update, Load an HTML file and the warning before you leave all work the same in either view. Switching views changes nothing on its own: only what you edit changes, and the rest of the page stays exactly as it was written.

The visual view is for plain pages: paragraphs, headings, lists, links, images, quotes and simple emphasis. A page with its own styling (a style block or style attributes), classes, tables, scripts, forms, embedded media, comments or settings in its head stays in the HTML view, with a line that says why, so its layout is never rewritten. Each person's choice of view is remembered in their browser. A PDF document has no editor. The visual view needs the site to be served over https; on an http site only the HTML view is shown.

Keyboard: from the text, Alt+F10 moves to the toolbar; the arrow keys move between its buttons, and Escape goes back to the text. Ctrl+S or Cmd+S saves from either view.

### Save automatically

The **Save automatically** switch under the box is on by default. Turn it off to save only when you choose: a **Save** button appears next to the switch (Ctrl+S or Cmd+S does the same), and nothing is saved until you press it. While it is off:

- The status line says **Not saved yet** until you save, with an **Automatic saving off** tag beside it, and your browser still asks before you leave a page with unsaved changes.
- **Send**, **Update** and restoring a saved copy never use text you have not saved. They stop and ask you to press Save first.

The switch remembers your choice for you in this browser; other staff members keep their own. Turning it back on saves your changes at once.

### Saved history

The **Saved history** card beside the editor keeps the last 30 saved copies of a web page draft, newest first, with when each was saved and by whom. The copy that matches the draft is marked **Current draft**.

- **Preview** shows that copy in the draft preview, in the same protected frame. A bar above it says which copy you are looking at; press **Show the draft** to go back.
- **Restore** puts that copy, its text and its title, back as the draft after you confirm. The draft you had is kept in the history first, so you can undo a restore by restoring the copy just below it. Your latest typing is saved before a restore (or, with Save automatically off, you are asked to save first).

When a copy is kept: a copy is never changed once it is kept. Just before a save replaces the draft, the draft is kept as a new copy if it is not already the newest one and any of these is true: the newest copy is ten minutes old or more, someone else is now saving, the change is large (the text gets a quarter shorter or more, is emptied, or is mostly replaced), or you loaded a file into the box. Steady typing therefore keeps about one copy every ten minutes, and a bad paste or the wrong file never takes your earlier text with it. Large changes keep at most five copies in ten minutes, so a broken paste repeated over and over cannot push your good copies out quickly. A save that changes nothing keeps nothing. Copies are kept up to 30 per document and 10 MB in all, oldest removed first; the newest copy saved at least an hour ago and the newest saved at least a day ago are always kept as well. Restoring and the history are for staff only; readers never see them. They are deleted with the document. PDF documents keep no saved history.

If someone else changes the same document while you are editing, you are told to reload, so one person never silently overwrites another.

## Preview

The preview under the editor shows your saved draft the way a reader will see it. It runs inside a protected frame, so a document cannot read your site's information or sign in as you, and a form in it will not submit. It follows your changes once you pause typing; press **Refresh preview** to reload it at any time.

## Share it

Use the **Who can see this** panel on the editor page (beside the editor on a wide screen, below it on a narrow one):

1. Search for a person by name or username and add them. People who are already on the list are not offered again.
2. Remove anyone with the remove button next to their name.

The document's owner can always read it and cannot be removed. With nobody else on the list, the document is staff only.

:::warning
Everyone you add sees every comment on the document, replies included, and can open every version you send. Add only people who should see the whole conversation.
:::

## Send a version

Sending saves the current draft as a numbered, frozen version that the people on the list can read. Press **Send this version**, check the confirmation (it says how many people can read it, or that it is staff only, and whether they will be emailed) and confirm. The button reads **No changes to send** when the draft is the same as the last version you sent.

Readers always open the newest sent version, and can switch to an earlier one. They never see your draft. Whether readers are emailed depends on the email notifications switch (see below).

## Update the version people see

After a first send, the Send card also has an **Update** button, named after the newest version (for example **Update v3**). Update puts your saved draft, its text and its title, into that newest version in place: everyone with the link sees it at once, the version keeps its number and its send date, and **nobody is emailed**, whatever the email notifications switch says. Use it for a typo or a small fix that does not need a new version. Use **Send this version** when people should know about the change.

Press **Update**, read the confirmation (it says everyone with the link sees your saved draft now, that no new version is made and that nobody is emailed) and press **Update it**. Your latest typing is saved first, so readers never see half-typed work. The button reads **No changes to update** when the newest version already matches your saved draft and title.

- Earlier versions never change. Comments stay on the version. A pinned comment finds its spot again in the new text; if that part is gone, the comment says "Not found in this version" and stays in the list.
- Staff and readers see a quiet **Updated** date beside a version that was updated.
- A reader who has the version open while you update it sees a line asking them to reload to see the new text. They never see part old and part new. A comment they post from that old page is not saved; their typed text stays in the box so they can copy it, reload and post it again on the new text.
- A rename alone does not reach readers: they see a new title only after you send or update.

## PDF documents

A document can be a PDF file of up to 25 MB instead of a web page. Sharing, sending, updating, comments, email notifications and deleting work as they do for a web page. The kind is chosen when the document is created and cannot be changed afterwards. Uploading needs your site to be served over HTTPS.

### Create a PDF document

1. Open **Documents** and press **New document**.
2. Under **Kind of document**, choose **PDF file**. The choice sits above the Title field.
3. Type a title, press **Choose a PDF** and pick the file.

The first upload also creates the document, so a PDF document exists from the moment its file starts to upload. The title field is locked from then on while you are on the new document screen; you can rename the document after opening it. The file is checked first, so a file the screen refuses creates nothing. While a web page save is still running, the kind cannot be changed. On this screen a title alone does not create a web page document.

While the file uploads, a progress bar and a percent line show how far it has come. The line is announced politely to screen reader users. Press **Cancel upload** to stop; starting a new upload replaces one that is still running. While the screen says it is finishing the upload, neither is offered, because the server may already be storing the file.

Your browser sends the file in small pieces and checks the whole file with a fingerprint at the end. If a piece is too large for your host, the browser sends smaller ones. If the connection drops, it carries on from where the server says it got to. If the server answers with an error page, the browser waits a moment before trying again. If something cannot be repaired, such as the server being out of space or the file changing while it was sent, the screen shows a short line and you start the upload again. The browser never retries without end. A file must start like a PDF and be no larger than 25 MB.

A PDF document with no file cannot be previewed or sent. The editor says "No PDF has been uploaded yet." until a file is in place.

### Replace the file

A PDF document shows its file name and size. Press **Replace file** to upload a new one. The old file stays until the new one is complete and checked, so a failed upload never leaves the document without its file. A new file reaches readers only when you send it or press **Update**.

### Send and update a PDF

The preview on the editor page shows your uploaded draft as a reader will see it. Press **Send this version** to freeze the current file as a numbered version, exactly as for a web page. Readers open the newest version and can switch to an earlier one.

After a first send, **Update vN** (the newest version's number) puts the current file and title into that newest version in place: everyone with the link sees it at once, the version keeps its number and nobody is emailed. Press **Update**, read the confirmation and press **Update it**. Save a new title first; Update waits for it, as Send does. The button reads **No changes to update** when the file and the title already match the newest version. A reader who has the PDF open while you update it is asked to reload; a download in progress stops rather than mixing the two files. Comments stay on the version, and a comment pinned to a page the new file does not have keeps its text and says so.

### Rename a PDF document

Open the document, change the text in **Title** and press **Save title**, or press Enter. A PDF title is not saved on its own: a line says when it is saved, and the screen warns you before you leave with a title that is not saved. Sending waits too, until you save the new title or put the old one back.

You cannot save a title while a file is uploading, a setting is changing or a version is being sent. If someone else changed the document since you opened it, the title is not saved and the screen asks you to reload; copy your text first.

The people on the list keep seeing the title the version was sent with. They see the new title, and a file they download is named after it, only after you send a new version or press **Update**. Nobody is emailed about a rename. A title can have up to 255 characters and cannot be empty.

### Allow download

**Allow download** is a switch on each PDF document. It is on by default. While it is on, readers have a **Download** button.

Turning it off only discourages saving the file: the reader's browser still receives the file in order to show it, so do not treat it as protection. Screen readers cannot read PDF pages here yet, so the editor says: "Screen readers cannot read PDFs here yet. Leave Allow download on so those readers can open the file another way."

### Reading and commenting

Readers see the pages in a viewer in the portal, with page back and forward, a page number to type, and zoom. They can write a general comment, reply, and pin a comment to a spot on a page: press **Pin a spot** and click the page. From the keyboard, press **Pin this page**, move the pin with the arrow keys (Shift moves it further) and press Enter to place it; Escape cancels. **Show on page** on a pinned comment goes to its spot. As with a web page, only a SyteOps Admin can mark a comment resolved or reopen it.

### Limits

- The pages are shown as pictures. Text cannot be selected or copied, and links inside the PDF do not work in this version. Forms in the PDF cannot be filled in.
- Screen readers cannot read PDF pages here. Keep **Allow download** on for those readers.
- A browser too old for the viewer, or a site that is not served over HTTPS, shows no pages. The reader gets **Download** only, or nothing at all when Allow download is off.
- A password-protected PDF cannot be shown. A PDF of more than 3,000 pages cannot be shown.
- Colors may differ slightly from other PDF readers.
- Some images or text may not show. A notice above the pages says so.
- Very large or unusual files may not open on phones. The viewer gives up after a while instead of loading forever.
- When the viewer cannot show a file, a reader with Allow download on can usually still download it. **Download** is taken away when the document is no longer theirs, when the version was just updated (reload the page), or when the file failed its fingerprint check.
- Documents, web page and PDF alike, are in no SyteOps backup, export or restore point. Keep your own copy of every file.

## Email notifications

Email notifications are **off by default**. To turn them on, switch on **Email notifications** in the same **Portal Documents** card, under **Documents**, and save. Only a SyteOps Admin can change it, and it only works while Documents is on. Nothing from before you turned it on is emailed, so switching it on never sends a backlog.

While it is on, people on a document's list are emailed:

- When a version is sent to them. Someone added to the list after a version was sent gets one email about the newest version.
- When someone replies in a comment thread they took part in.
- When someone writes a new comment, if they are staff: the document's owner and the SyteOps Admins on the list.

An email about a sent version announces the **newest** version only. If you send another version before the email about the first has gone out, people get one email, about the newer version. **Update** emails nobody.

The person who did the thing is never emailed about it, and everyone is emailed at most once for each thing. Comments and replies are gathered for about five minutes, so a burst of comments is one email per person for the document, listing up to ten of them (and how many more), not one email for each comment. Every email has a single link that opens the document in your portal, and the person signs in as usual. Nobody is emailed about a comment being resolved or reopened, and other readers are not emailed about someone else's new general comment.

When you press **Send this version**, the confirmation says whether people will be emailed: it names how many while email notifications are on, and says that nobody is emailed while they are off. An email can fail to send, for example when your mail provider is down; it is tried a few times a few minutes apart and then given up, and the version is still there for the person to open.

## If new work is paused

Documents checks whether your web server hands out its files to anyone on the web. When it does, creating, saving and sending are paused and the Documents page shows a notice. Reading and deleting keep working, and your typed text stays in the editor.

To fix it, ask your administrator or host to block the private storage folder (the store should sit outside the web root, or the web server should refuse requests to it), then press **Check again**. The answer is remembered for 12 hours, so Check again is the way to see a fix at once.

nginx does not read the protective files SyteOps writes. When the store is the private storage folder inside `wp-content`, add this rule to the site's server block and reload nginx:

```nginx
location ^~ /wp-content/syteops-private-storage/ { deny all; }
```

If your site serves `wp-content` under another path, use that path.

When the check cannot run (for example, the site cannot reach itself, or the files are served from a CDN on another address), work is allowed and a warning is shown. The check can find an exposed folder but cannot prove one is safe: a firewall may treat the site's own request differently from a visitor's, and on an OpenLiteSpeed server a folder the server cached earlier without its rules can keep being served even though the check's own new test folder is refused. If you use OpenLiteSpeed, restart it after changing its configuration. Files that were already sent stay at their address until the background rename reaches them, and anything already downloaded cannot be recalled.

## Delete

Press **Delete this document**, then **Delete for good**. The confirmation names the document; **Keep it** cancels. Deleting is permanent and cannot be undone: the document, its versions, its comments and its list of readers are all removed. If the page says it could not be fully deleted, press **Retry**.

## What readers can do

A reader who is one of the people set up under Users, with their WordPress account linked, finds a **Documents shared with you** card on their personal page. It lists the documents they are on the list for that have been sent, newest send first, each with its title and when it was last sent, and pages through longer lists. The card is not there when nothing has been shared with them, drafts never show, and a person taken off a list stops seeing the document. Only the signed-in person sees their own card. A reader who is not set up under Users has no card and opens a document from its link.

People on a document's list read it at its own page in the portal. They can:

- Read the newest sent version and switch between versions.
- Write a general comment, pin a comment to an element of a web page or to a spot on a PDF page, and reply to a comment.

Only a SyteOps Admin can mark a comment resolved or reopen it. Anyone who is not on the list, and anyone who is signed out, does not get the document.
