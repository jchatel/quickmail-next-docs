# Managing Google Drives

QuickMail allows you to link one or more Google Drive accounts to import leads or set up Auto-Import using Google Sheets.

**In this article:**

**For Workspaces**

- Connecting a Google Drive to a workspace

- Disconnecting a Google Drive account from a workspace

- Re-authenticating a Google Drive account in a workspace

**For Agencies**

- Connecting a Google Drive to an agency

- Disconnecting a Google Drive account from an agency

- Revoking permissions for a Google Drive account in an agency

- Re-authenticating a Google Drive account in an agency

**Troubleshooting**
- Error: App is blocked
- Import options greyed out, can't select a column

## Connecting a Google Drive Account to a Workspace

Go to **Settings** → **Google Drives** → **+ Drive** → **Continue with Google Drive**.

![screenshot](../images/000_file-Bj3KOiMrMW.png)

Once the drive is added, it will appear on that page.

![screenshot](../images/001_file-zLrMnppTYB.png)

After that, Google Sheets will be available as an import option on the Leads page.

## Disconnecting a Google Drive Account from a Workspace

Go to the workspace → **Settings** → **Google Drives** → click on the Google Drive → click the menu icon (three vertical dots) → **Delete**.

![screenshot](../images/002_file-QmJf0ulSSa.png)

**Warning:** Deleting a Google Drive account will also delete all auto-imports associated with it.

## Re-authenticating a Google Drive Account in a Workspace

When QuickMail's permission to your Google Drive is revoked, the connected drive will be disconnected. When this happens, a red warning icon will appear in Settings and next to the affected Google Drive account.

To reconnect, go to **Settings** → **Google Drives** → click on the Google Drive → **Continue with Google**.

![screenshot](../images/003_file-V5UNDmQkGV.png)

## Connecting a Google Drive Account to an Agency

If you have multiple workspaces in an agency, you can link a Google Drive account at the organization level. This saves time by making the drive available across all workspaces without having to add it individually to each one.

1. From the Agency Dashboard, click the **Settings** icon (1) at the bottom of the left sidebar. The **General** tab opens.
2. Scroll to the **Google Drives** section and click **+ Drive** → **Continue with Google Drive**.

![Settings icon in the sidebar and the Google Drives list in the agency settings](../images/drive-agency-01-settings-drives.png)

Once added, the drive appears in the **Google Drives** list (2), and all workspaces in the organization will be able to import sheets from it.

## Disconnecting a Google Drive Account from an Agency

Go to the Agency Dashboard → **Settings** → **Google Drives** → click on the Google Drive → click the menu icon (three vertical dots) → **Delete**.

**Warning:** Deleting a Google Drive account will also delete all auto-imports associated with it.

If you only want to stop QuickMail's access to the drive and keep its auto-import settings, [revoke permissions](#revoking-permissions-for-a-google-drive-account-in-an-agency) instead.

## Revoking Permissions for a Google Drive Account in an Agency

Revoking permissions disconnects the drive from QuickMail without deleting it.

1. Go to the Agency Dashboard → **Settings** → **Google Drives** and click on the Google Drive.
2. Click the menu icon (three vertical dots) at the top right of the panel and choose **Revoke permissions** (1).

![Google Drive panel with the menu open and Revoke permissions option](../images/drive-agency-02-menu.png)

3. In the confirmation window, click **Revoke permissions** (1).

![Revoke permissions confirmation window](../images/drive-agency-03-revoke-dialog.png)

After revoking:

- Imports from the drive stop until you re-authenticate.
- The drive and its auto-import settings are kept.
- Google permissions are also revoked, which may disconnect other QuickMail connections that use the same Google account.

The drive now shows a red warning icon. To reconnect it, see below.

## Re-authenticating a Google Drive Account in an Agency

When QuickMail's permission to your Google Drive is revoked, the connected drive will be disconnected. When this happens, a red warning icon (1) will appear next to the affected Google Drive account in the agency **Settings**.

![Google Drives list with a red warning icon next to the disconnected drive](../images/drive-agency-04-warning.png)

To re-authenticate, go to the Agency Dashboard → **Settings** → **Google Drives** → click on the Google Drive → **Continue with Google** under **Re-grant authorization** → follow the prompts from Google.

Once reconnected, the warning icon disappears and imports from the drive resume.

![Google Drives list after the drive is reconnected, without the warning icon](../images/drive-agency-05-reconnected.png)

## Troubleshooting: Error App is Blocked

The error 'App is Blocked' can occur when your client's Google Workspace administrator has restricted third-party apps, or if Advanced Protection is enabled on your Google account.

To resolve this, your email provider or Google Workspace administrator will need to remove the third-party app restrictions in the Google admin settings.

Google provides instructions here:
https://support.google.com/a/answer/13288950?hl=en

Unfortunately, this isn't something we can control, as it's a security restriction configured within your client's Google Workspace account.

It might be worth reaching out to your email provider or Google Admin to have them remove third-party app restrictions.

## Troubleshooting: Import options greyed out, can't select a column

The issue with greyed out import option can happen if the Google Sheet has too many columns, or the Google Sheet is in a Shared Drive. 

Move or make a copy of the Google Sheet to your Main/Personal Google Drive to fix this.
