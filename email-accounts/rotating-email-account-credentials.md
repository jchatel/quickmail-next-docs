# Rotating Email Account Credentials

**In this article:**

- Why rotate credentials?

- What happens when permissions are revoked?

- How to rotate credentials from the agency?

- How to rotate credentials from a workspace?

- How to re-authenticate email accounts?

- How to rotate custom SMTP/IMAP accounts?

## Why Rotate Credentials?

Rotating credentials refreshes the access QuickMail has to Gmail and Outlook email accounts. It takes two steps: revoke the permissions, then re-authenticate each email account.

## What Happens When Permissions Are Revoked?

- Sending, receiving, and warm-up stop for the selected email accounts until authorization is re-granted.

- The email accounts and their campaign settings are kept.

- Custom SMTP/IMAP accounts are skipped. Only Gmail and Outlook accounts are affected. Custom accounts must be rotated manually (see below).

- Google permissions are also revoked, which may disconnect other QuickMail connections using the same Google account.

**IMPORTANT NOTES:**

- Re-authentication for Gmail and Outlook must be done individually. There is no option to re-authenticate multiple accounts in bulk.

## How to Rotate Credentials from the Agency?

### Revoke multiple email accounts

**Step 1.** Go to **Workspaces** → open a workspace → **Emails**.

**Step 2.** Tick the checkbox of each email account to rotate (1), or the checkbox at the top of the list and select all.

**Step 3.** Click the three-dot menu (2) in the toolbar → **Revoke permissions** (3).

![screenshot](../images/revoke-agency-1-bulk-menu.png)

### Revoke a single email account

**Step 1.** Go to **Workspaces** → open a workspace → **Emails** → click on the email account.

**Step 2.** Click the three-dot menu (1) at the top of the panel → **Revoke permissions** (2).

![screenshot](../images/revoke-agency-2-single-menu.png)

### Confirm

**Step 3.** Click **Revoke permissions** (1) in the confirmation window.

![screenshot](../images/revoke-agency-3-confirm.png)

Once revoked, a warning icon (1) appears on the sending and receiving tabs of the email account. The panel shows **Continue with Google** (2) and **Generate shareable link** (3) under **Re-grant authorization**.

![screenshot](../images/revoke-agency-4-after-revoke.png)

## How to Rotate Credentials from a Workspace?

### Revoke multiple email accounts

**Step 1.** Inside the workspace, go to **Emails**.

**Step 2.** Tick the checkbox of each email account to rotate (1), or the checkbox at the top of the list and select all.

**Step 3.** Click the three-dot menu (2) in the toolbar → **Revoke permissions** (3).

![screenshot](../images/revoke-workspace-1-bulk-menu.png)

### Revoke a single email account

**Step 1.** Go to **Emails** → click on the email account.

**Step 2.** Click the three-dot menu at the top of the panel → **Revoke permissions**.

### Confirm

**Step 3.** Click **Revoke permissions** (1) in the confirmation window.

![screenshot](../images/revoke-workspace-2-confirm.png)

Once revoked, a warning icon (1) appears on the sending and receiving tabs. The panel shows **Continue with Google** (2) and **Generate shareable link** (3) under **Re-grant authorization**.

![screenshot](../images/revoke-workspace-3-after-revoke.png)

## How to Re-authenticate Email Accounts?

**Step 1.** Go to **Emails** → click on the email account.

**Step 2.** Under **Re-grant authorization**, choose one option:

- **Option 1:** If you have access to the email account, click **Continue with Google** (or **Continue with Microsoft** for Outlook accounts) and sign in.

- **Option 2:** If someone else has access to the email account, click **Generate shareable link** and send them the link. They sign in to the email account to complete the authorization.

**Step 3.** Repeat for each email account.

**Note:** Sending, receiving, and warm-up resume once authorization is granted again. For more detail, see [Re-authenticating Email Accounts](https://help.quickmail.com/email-accounts/re-authenticating-email-accounts/).

## How to Rotate Custom SMTP/IMAP Accounts?

Custom SMTP/IMAP accounts are skipped when permissions are revoked, so they must be rotated manually.

**Step 1.** Change the password (or other credentials) for the email account with the email provider.

**Step 2.** In QuickMail, go to **Emails** → click on the email account and update the SMTP/IMAP credentials with the new ones.

**Step 3.** Repeat for each custom email account.

**Note:** For more detail on custom email accounts, see [Re-authenticating Email Accounts](https://help.quickmail.com/email-accounts/re-authenticating-email-accounts/).
