---
title: OneLake file explorer release notes
description: Information about major updates in each release of the OneLake file explorer client app for Windows.
ms.reviewer: harmeetgill # Product team ms alias(es)
# author: Do not use - assigned by folder in docfx file
# ms.author: Do not use - assigned by folder in docfx file
ms.topic: how-to
ms.date: 03/13/2026
ai-usage: ai-assisted
#customer intent: As a OneLake file explorer user, I want to stay informed about app updates and easily access release notes so that I can take advantage of new features and improvements.
---

# What's new in the latest OneLake file explorer?

Continue reading for information on major updates to OneLake file explorer.

## December 2026 update (v 1.2.0.0)

This release includes the following updates.

### Bleu cloud support with cloud selection

OneLake file explorer now supports multiple clouds from a single installation package. When you start the app, a **Select cloud** dialog appears before sign-in. Select **Public** for most tenants, including US Government tenants, which are detected automatically. Select **Bleu** if your organization's tenant is in the Bleu cloud.

### .NET 10 migration

OneLake file explorer now runs on .NET 10, which improves security and keeps the app on a long-term supported framework.

### Date and time fix for non-English regional settings

Resolved an issue where OneLake timestamps weren't read correctly on PCs with non-English regional settings. File dates and times now display correctly in any Windows region format.

## September 2026 update (v 1.1.1.0)

### Expanded cloud availability

Expanded OneLake File Explorer availability to GCC High.

## March 2026 update (v 1.1.0.0)

### OneLake file explorer general availability

With the v 1.1 release, OneLake file explorer reaches general availability as a stable, fully supported client for browsing and syncing OneLake data directly from Windows.

## December 2025 update (v 1.0.15.0)

### Improved stability on Windows 11

Improved stability in certain Windows 11 environments for a more consistent user experience.

### Enhanced file sync and cleanup

Resolved issues where local changes to Excel (.xlsx) files were not automatically syncing to the cloud and temporary .tmp files created during save operations were not being removed or deleted. This update ensures accurate synchronization and proper cleanup for seamless file management.

## September 2025 update (v 1.0.14.0)

### .NET 8 migration

OneLake file explorer now runs on .NET 8, ensuring the application remains aligned with Microsoft’s latest supported frameworks. This upgrade enhances security and ensures continued eligibility for long-term support.

### Smarter sync on temporary files

Temporary files (.tmp) created during file edits—often created during edits in applications like Microsoft Excel—will no longer get stuck in the sync pending state. This issue typically occurred when there were network connectivity problems, preventing .tmp files from uploading and causing conflicts with the server. These files are cleaned up automatically once the network connection is restored, eliminating persistent sync indicators on temporary files.

### Stability improvements

We’ve resolved a memory access violation that previously caused crashes when syncing files that had not been opened before. This fix improves reliability and prevents unexpected shutdowns during background sync operations.

## April 2024 update

### v 1.0.13.0 - Update notifications

Starting with this version, the OneLake file explorer app notifies you when a new update is available. You receive a Windows notification when a new version is available and the OneLake icon in the Windows notification area will change. Right-click the icon to see if an update is available.

### v 1.0.12.0 - Internal update

This release includes minor internal fixes to enhance functionality.

## December 2023 update (v 1.0.11.0)

### Ability to update files using Excel

With this release users can make edits and updates to OneLake files by using Excel, similar to the experience with OneDrive. Start by opening a .csv or .xlsx file using Excel, make updates, and close the file. Closing the file initiates the sync to OneLake. You can then view the updated file online in the Fabric web portal. This enhancement aims to streamline your workflow and provide a more intuitive approach to managing and editing your files with Excel.  

### Menu option to view release notes

With this menu option, you can find details about what's new in the latest OneLake file explorer version. Right-click on the OneLake icon in the Windows notification area, located at the far right of the taskbar, and select **About** > **Release Notes**. This action opens the OneLake file explorer release notes page in your browser window.

### TLS 1.3 support

OneLake file explorer defaults to the latest TLS version supported by Windows, currently TLS 1.3. Support for TLS 1.3 is recommended for maintaining the security and privacy of data exchanged over the internet.

## September 2023 update (v 1.0.10.0)

### Option to open workspaces and items on the web portal

You can seamlessly transition between using OneLake file explorer and the Fabric web portal. Browse your OneLake data using OneLake file explorer, right-click on a workspace, and select **OneLake** > **View Workspace Online**. This action opens the workspace browser on the Fabric web portal.

In addition, you can right-click on an item, subfolder, or file and select **OneLake** > **View Item Online**. This action opens the item browser on the Fabric web portal. If you select a subfolder or file, the Fabric web portal always opens the root folder of the item.

### Menu option to open logs directory

This menu option makes it easier to find your client-side logs, which can help you troubleshoot issues. Right-click on the OneLake icon in the Windows notification area, located at the far right of the taskbar, and select Select **Diagnostic Operations** > **Open logs directory**. This action opens your logs directory in a new Windows file explorer window.

## July 2023 update (v 1.0.9.0)

### Option to sign in to different accounts

When you install OneLake file explorer, you can choose which account to sign-in with. To switch accounts, right-click the OneLake icon in the Windows notification area, select **Account**, and then select **Sign Out**. Signing out exits OneLake file explorer and pauses the sync. To sign in with another account, start OneLake file explorer again by searching for "OneLake" using Windows search (Windows + S) and select the OneLake application. Previously, when you started OneLake file explorer, it automatically used the Microsoft Entra ID currently logged into Windows to sync Fabric workspaces and items.

When you sign in with another account, you see the list of workspaces and items refresh in OneLake file explorer. If you continue to workspaces associated with the previous account, you can manually refresh the view by selecting **Sync from OneLake**. Those workspaces are inaccessible while you're signed into a different account.

### Fix known issue during folder moves from outside of OneLake to OneLake

When you move a folder (cut and paste or drag and drop) from a location outside of OneLake to OneLake, the contents sync to OneLake successfully. Previously, you had to trigger a sync by either opening the files and saving them or moving them back out of OneLake and then copying and pasting (versus moving).

## Support lifecycle

Only the most recent version of OneLake file explorer is supported. If you contact support for OneLake file explorer, they ask you to upgrade to the most recent version. Download the latest [OneLake file explorer](https://www.microsoft.com/en-us/download/details.aspx?id=105222).

## Related content

- [Use OneLake file explorer to access Fabric data](onelake-file-explorer.md)
