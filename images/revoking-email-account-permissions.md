---
title: Revoking Email Account Permissions
description: How to revoke QuickMail's access to Gmail and Outlook email accounts from the agency or workspace, and how to re-grant it.
---

# Revoking Email Account Permissions

Revoking permissions disconnects Gmail and Outlook email accounts from QuickMail. Sending, receiving, and warm-up stop until authorization is granted again. The email accounts and their campaign settings are kept.

This is useful when credentials need to be refreshed: revoke the permissions, then re-authenticate each account.

**In this article**

- What happens when permissions are revoked
- Revoke permissions from the agency
- Revoke permissions from a workspace
- Re-grant authorization

## What Happens When Permissions Are Revoked

- Sending, receiving, and warm-up stop for the selected email accounts until authorization is re-granted.
- The email accounts and their campaign settings are kept.
- Custom SMTP/IMAP accounts are skipped. Only Gmail and Outlook accounts are affected.
- Google permissions are also revoked, which may disconnect other QuickMail connections using the same Google account.

**Note:** Once a disconnected email account is re-authenticated, all pending emails will be sent immediately.

## Revoke Permissions from the Agency

Go to **Workspaces** → open a workspace → **Emails**.

### Revoke multiple email accounts

1. Tick the checkbox of each email account to revoke, or the checkbox at the top of the list to select all.
2. Click the three-dot menu (⋮) in the toolbar.
3. Click **Revoke permissions**.

![Selecting email accounts and opening Revoke permissions from the three-dot menu](images/email-accounts/revoke-agency-1-bulk-menu.png)

### Revoke a single email account

Click the email account to open its panel.

1. Click the three-dot menu (⋮) at the top of the panel.
2. Click **Revoke permissions**.

![Opening Revoke permissions from the three-dot menu of an email account](images/email-accounts/revoke-agency-2-single-menu.png)

### Confirm

A confirmation window lists what will happen. Click **Revoke permissions** to confirm.

![Confirming Revoke permissions](images/email-accounts/revoke-agency-3-confirm.png)

Once revoked, a warning icon (1) appears on the sending and receiving tabs of the email account. The panel shows the **Re-grant authorization** section with **Continue with Google** (2) and **Generate shareable link** (3).

![Email account panel after permissions were revoked](images/email-accounts/revoke-agency-4-after-revoke.png)

## Revoke Permissions from a Workspace

Inside a workspace, go to **Emails**.

### Revoke multiple email accounts

1. Tick the checkbox of each email account to revoke, or the checkbox at the top of the list to select all.
2. Click the three-dot menu (⋮) in the toolbar.
3. Click **Revoke permissions**.

![Selecting email accounts and opening Revoke permissions from the three-dot menu in a workspace](images/email-accounts/revoke-workspace-1-bulk-menu.png)

### Revoke a single email account

Click the email account to open its panel, click the three-dot menu (⋮) at the top, then click **Revoke permissions**.

### Confirm

Click **Revoke permissions** in the confirmation window.

![Confirming Revoke permissions in a workspace](images/email-accounts/revoke-workspace-2-confirm.png)

Once revoked, a warning icon (1) appears on the sending and receiving tabs. The panel shows **Continue with Google** (2) and **Generate shareable link** (3) under **Re-grant authorization**.

![Email account panel after permissions were revoked in a workspace](images/email-accounts/revoke-workspace-3-after-revoke.png)

## Re-grant Authorization

Re-authentication for Gmail and Outlook must be done individually. There is no option to re-authenticate multiple accounts in bulk.

Click the email account to open its panel, then choose one option under **Re-grant authorization**:

**Option 1:** If there is access to the email account, click **Continue with Google** (or **Continue with Microsoft** for Outlook accounts) and sign in.

**Option 2:** If someone else has access to the email account, click **Generate shareable link** and send them the link. They sign in to the email account to complete the authorization.

**Note:** Sending, receiving, and warm-up resume once authorization is granted again.

For more detail, see [Re-authenticating Email Accounts](https://help.quickmail.com/email-accounts/re-authenticating-email-accounts/).
