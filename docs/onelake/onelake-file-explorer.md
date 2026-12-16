---
title: Access Fabric data locally with OneLake file explorer
description: OneLake file explorer seamlessly integrates OneLake with Windows File Explorer. Learn how to install and use this application.
ms.reviewer: harmeetgill # Product team ms alias(es)
# author: Do not use - assigned by folder in docfx file
# ms.author: Do not use - assigned by folder in docfx file
ms.topic: how-to
ms.date: 08/17/2026
ai-usage: ai-assisted
#customer intent: As a OneLake user, I want to learn how to install and use the OneLake file explorer client app for Windows so that I can seamlessly access and sync my OneLake data with Windows File Explorer.
---

# Use OneLake file explorer to access Fabric data

The OneLake file explorer application seamlessly integrates OneLake with Windows File Explorer. You can upload local files—such as CSV, Excel, and Parquet—directly into OneLake by dragging and dropping them, without using portals or scripts. Files placed in OneLake are immediately available to Fabric Data Factory pipelines, Fabric notebooks, and semantic models.

This application automatically syncs all OneLake items that you have access to in Windows File Explorer. "Sync" refers to pulling up-to-date metadata on files and folders, and sending changes made locally to the OneLake service. Syncing doesn't download the data, it creates placeholders. You must double-click on a file to download the data locally.

:::image type="content" source="media\onelake-file-explorer\onelake-file-explorer-screen.png" alt-text="Screenshot of OneLake files integrated in the Windows File Explorer screen." lightbox="media\onelake-file-explorer\onelake-file-explorer-screen.png":::

When you create, update, or delete a file via Windows File Explorer, it automatically syncs the changes to OneLake service. Updates to your item made outside of your File Explorer aren't automatically synced. To pull these updates, you need to right-click on the item or subfolder in Windows File Explorer and select **OneLake** > **Sync from OneLake**.

## Installation instructions

OneLake file explorer currently supports Windows and is validated on Windows 10 and 11.

To install:

1. Download the [OneLake file explorer](https://www.microsoft.com/en-us/download/details.aspx?id=105222).

1. Double-click the file to start installing.

   The storage location on your PC for the placeholders and any downloaded content is `%USERPROFILE%\OneLake - Microsoft\`.

1. When you start the application, a **Select cloud** dialog appears. Select **Public** for most tenants, including US Government tenants, which are detected automatically. Select **Bleu** if your organization's tenant is in the Bleu cloud.

   :::image type="content" source="media/onelake-file-explorer/select-cloud.png" alt-text="Screenshot of the Select cloud dialog in OneLake file explorer, with the cloud list expanded to show the Public and Bleu options.":::

Once the application is running, you can see your OneLake data in Windows File Explorer. OneLake appears as a unified node within Windows File Explorer, showing your accessible workspaces and items in a consolidated view.

Starting in version 1.0.13, the OneLake file explorer app notifies you when a new update is available. When a new version becomes available, you receive a Windows notification and the OneLake icon changes. Right-click on the OneLake icon in the Windows notification area. Select **Update Available** and follow steps to update.

## Limitations and considerations

- Workspace names with the "/" character, encoded escape characters such as `%23`, and names that look like GUIDs fail to sync.

- Files or folders containing Windows reserved characters fail to sync. For more information, see [Naming files, paths, and namespaces](/windows/win32/fileio/naming-a-file).

- If Windows search is disabled, OneLake file explorer fails to start.

- Windows File Explorer is case insensitive, while OneLake is case sensitive. You can create files with the same name but different cases in the OneLake service by using other tools, but Windows File Explorer only shows the oldest of these files.

- If a file fails to sync due to a network issue, you have to trigger the sync to OneLake. To prompt the sync process, open the file and save it. Alternatively, you can trigger a modify event [using PowerShell](onelake-powershell.md) by executing this command: `(Get-Item -Path "<file_path>").LastWriteTimeUtc = Get-Date`
- OneLake file explorer doesn't support environments that require network proxy configurations. Attempts to launch or authenticate the application behind a proxy might result in connection failures or sign-in problems.
  
- OneLake file explorer doesn't support syncing files marked as read-only. This limitation applies specifically to files that the user marks as read-only on their local machine. This behavior is by design to prevent conflicts with local file system permissions and to avoid unintended edits to protected content.

## Scenarios

The following scenarios provide details for working with the OneLake file explorer.

### Start and exit OneLake file explorer

OneLake file explorer starts automatically at startup of Windows. You can disable the application from starting automatically by selecting **Startup apps** in Windows Task Manager and then right-clicking **OneLake**, and selecting **Disable**.

- To manually start the application, search for OneLake by using Windows search (Windows+S) and select the OneLake application. The views for any folders that were previously synced refresh automatically.

- To exit, right-click on the OneLake icon in the Windows notification area, located at the far right of the taskbar, and select **Exit**. The sync pauses, and you can't access placeholder files and folders. You continue to see the blue cloud icon for placeholders that were previously synced but not downloaded.

### Sync updates from OneLake

To optimize performance during the initial sync, OneLake file explorer syncs the placeholder files for the top-level workspaces and item names. When you open an item, OneLake file explorer syncs the files directly in that folder. Then, opening a folder within the item syncs the files directly in that folder. This functionality allows you to navigate your OneLake content seamlessly, without having to wait for all files to sync before starting to work.

When you create, update, or delete a file via OneLake file explorer, it automatically syncs the changes to OneLake service. Updates to your item made outside of your OneLake file explorer aren't automatically synced. To pull these updates, right-click on the workspace name, item name, folder name, or file in OneLake file explorer and select **OneLake** > **Sync from OneLake**. This action refreshes the view for any folders that were previously synced. To pull updates for all workspaces, right-click on the OneLake root folder and select **OneLake** > **Sync from OneLake**.

### Sign in to different accounts

Starting in version 1.0.9.0, when you install OneLake file explorer, you can choose which account to sign in with. To switch accounts, right-click the OneLake icon in the Windows notification area, select **Account**, and then **Sign Out**. Signing out exits OneLake file explorer and pauses the sync. To sign in with another account, start OneLake file explorer again and choose the desired account.

When you sign in with another account, you see the list of workspaces and items refresh in OneLake file explorer. If you navigate to workspaces associated with the previous account, you can manually refresh the view by right-clicking the workspace, then selecting **OneLake** > **Sync from OneLake**. Those workspaces are inaccessible while you're signed in to a different account.

### Option to open workspaces and items on the web portal

Starting in version 1.0.10.0, you can transition between using OneLake file explorer and the Fabric web portal. From OneLake file explorer, right-click on a workspace and select **OneLake** > **View workspace online**. This action opens the workspace browser on the Fabric web portal.  

You can right-click on an item, subfolder, or file and select **OneLake** > **View item online**. This action opens the item browser on the Fabric web portal. If you select a subfolder or file, the Fabric web portal always opens the root folder of the item.

### Offline support

The OneLake file explorer only syncs updates when you're online and the application is running. When the application starts, the views for any folders that were previously synced refresh automatically. Any files that you added or updated while offline show as sync pending until you save them again. Any files that you deleted while offline are recreated during the refresh if they still exist on the service.

### Create files or folders in OneLake file explorer

1. Go to the **OneLake** section in Windows File Explorer.

1. Go to the folder you want in your item.

1. Right-click and select **New folder** or **New file type**.

> [!NOTE]
> OneLake sync fails if you write data to locations where you don't have write permission, such as the root of the item or workspace. Clean up files or folders that fail to sync by moving them to the correct location or deleting them.

### Delete files or folders in OneLake file explorer

1. Go to the **OneLake** section in Windows File Explorer.

1. Go to the **Files** or **Tables** folder in your item.

1. Select a file or folder and delete.

### Edit files

Open files by using your favorite apps and make edits. Select **Save** to sync the file to OneLake. Starting in version 1.0.11, you can also make updates to your files by using Excel. **Close** the file after the update in Excel and it initiates the sync to OneLake.

If you edit a file locally and select **Save**, the OneLake file explorer app detects if that file was updated elsewhere (by someone else) since you last selected **Sync from OneLake**. A **Confirm the action** dialog box appears:

:::image type="content" source="media\onelake-file-explorer\confirm-file-change.png" alt-text="Screenshot of the Confirm file change dialog box.":::

If you select **Yes**, your local changes overwrite any other changes made to the file since the last time you selected **Sync from OneLake**.

If you select **No**, the local changes aren't sent to the OneLake service. You can then select **Sync from OneLake** to revert your local changes and pull the file from the service. Or you can copy the file with a new name to avoid conflicts.

### Copy or move files

Copy files to, from, and within your items by using standard keyboard shortcuts like Ctrl+C and Ctrl+V. Move files by dragging and dropping them. You can drag files from any local folder into a OneLake workspace or item folder to upload them to OneLake. Commonly used file formats such as CSV, Excel (.xlsx), and Parquet are supported, and the original file structure and formats are preserved in OneLake.

### Use with Fabric experiences

Once files are in OneLake, they can be immediately referenced by other Fabric experiences without separate ingestion steps. For example:

- **Data Factory pipelines** can use OneLake files as a data source for orchestration and transformation.
- **Fabric notebooks** can open and process files directly from the item folder path in OneLake shown in File Explorer.
- **Semantic models** (including Direct Lake) can include OneLake files for reporting and analytics.

Use the workspace and item folder structure visible in OneLake file explorer to place files in the correct location for downstream processing.

### Support for large files and a large number of files

When you upload or download files by using the OneLake file explorer, the performance is similar to using OneLake APIs. In general, the time it takes to sync changes from OneLake is proportional to the number of files.

### OneLake shortcut support

All folders in your items including [OneLake shortcuts](onelake-shortcuts.md) are visible. You can view, update, and delete the files and folders in those shortcuts.

### Client-side logs

Starting in version 1.0.10, you can find your client-side logs by right-clicking on the OneLake icon in the Windows notification area, located at the far right of the taskbar. Select **Diagnostic operations** > **Open logs folder**. This action opens your logs directory in a new Windows file explorer window.  

The local machine stores client-side logs under `%temp%\OneLake\Diagnostics\`.

You can enable more client-side logging by selecting **Diagnostic operations** > **Enable tracing**.

### Release Notes

Starting in version 1.0.11, you can find information about each release of the OneLake file explorer by right-clicking on the OneLake icon in the Windows notification area, located at the far right of the taskbar. Select **About** > **Release Notes**. This action opens the OneLake file explorer release notes page in your browser window.

### Uninstall instructions

To uninstall the app, search for OneLake in Windows. Select **Uninstall** in the list of options under **OneLake**.

### Tenant setting enables access to OneLake file explorer

Tenant admins can restrict access to OneLake file explorer for their organization in **OneLake catalog** > **Govern** > **Configurations** > **Tenant settings** by using the **Users can sync data in OneLake with the OneLake File Explorer app** setting. When the setting is disabled, no one in your organization can start the OneLake file explorer app. If the application is already running and the tenant admin disables the setting, the application exits. Placeholders and any downloaded content remain on local machines, but users can't sync data to or from OneLake. If disabled previously, you also need to enable the **Users can access data stored in OneLake with apps external to Fabric** tenant setting.

## OneLake file explorer icons

These OneLake file explorer icons appear in Windows File Explorer to indicate the sync state of the file or folder.

| Icon | Icon description | Meaning |
| --- | --- | ---|
| :::image type="icon" source="media\onelake-file-explorer\blue-cloud.png"::: | Blue cloud icon | The file is only available online. Online-only files don’t take up space on your computer. |
| :::image type="icon" source="media\onelake-file-explorer\green-checkmark.png"::: | Green tick | The file is downloaded to your local computer. |
| :::image type="icon" source="media\onelake-file-explorer\sync-pending.png"::: | Sync pending arrows | Sync is in progress. This icon might appear when you're uploading files. If the sync pending arrows are persistent, then your file or folder might have an error syncing. You can find more information in the client-side logs on your local machine under `%temp%\OneLake\Diagnostics\`.|

## Related content

- [What's new in the latest OneLake file explorer?](onelake-file-explorer-release-notes.md)

