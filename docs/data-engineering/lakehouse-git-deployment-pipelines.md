---
title: Lakehouse git integration and deployment pipelines
description: Learn what lakehouse metadata is tracked in git-connected workspaces and deployment pipelines in Microsoft Fabric.
ms.reviewer: dacoelho
ms.topic: concept-article
ms.date: 12/08/2026
ms.search.form: lakehouse git deployment pipelines alm ci cd
ai-usage: ai-assisted
---

# Lakehouse git integration and deployment pipelines

The [Lakehouse](lakehouse-overview.md) integrates with [lifecycle management](../cicd/cicd-overview.md) in Microsoft Fabric. You can connect a lakehouse to a git repository for version control, and deploy it across development, test, and production workspaces by using deployment pipelines. Only metadata is tracked — git and deployment operations never overwrite data in tables or files.

## What is tracked?

The following table summarizes which lakehouse items and subitems are tracked in git-connected workspaces and deployment pipelines.

| Item / subitem | Git | Deployment pipelines | Release status | Notes |
|---|---|---|---|---|
| Lakehouse metadata (display name, description, logical GUID) | ✅ Tracked | ✅ Tracked | GA | Cross-workspace identifier for source control |
| Shortcuts in OneLake metadata | ✅ Tracked | ✅ Tracked | GA | Stored in `shortcuts.metadata.json` |
| External shortcuts: ADLS Gen2, S3, Dataverse, Google Cloud Storage, SharePoint, Azure Blob Storage, OneDrive | ✅ Tracked | ✅ Synced across stages | GA | Definition only. Same targets across all stages unless remapped with variable library |
| Internal OneLake shortcuts | ✅ Tracked | ✅ Automatically remapped across stages | GA | Definition only. Requires valid targets in workspace |
| OneLake security data access roles (DAR) metadata | ✅ Tracked | ✅ Tracked | Preview | Stored in `data-access-roles.json` |
| Tables (Delta and non-Delta) | ❌ Not tracked | ❌ Not overwritten | Not supported | Data always preserved during operations |
| Spark views | ❌ Not tracked | ❌ Not overwritten | Not supported | Data always preserved during operations |
| Folders in Files section | ❌ Not tracked | ❌ Not overwritten | Not supported | Data always preserved during operations |

> [!NOTE]  
>
> Shortcuts transformations definitions aren't tracked in git and aren't supported in deployment pipelines.


## Choose which object types to track

You can choose which object types are tracked in git and deployment pipelines. This gives your team two benefits:

- **Flexibility** — Choose which object types to track based on your workflows. Some teams orchestrate certain object types through external tools or scripts. Some object types might not be relevant for every deployment stage.
- **Gradual adoption** — New object types can be introduced for tracking incrementally, so you can adapt existing workflows and automations before opting in.

Open **Lakehouse settings** and enable or disable the object types you want to track.

:::image type="content" source="./media/lakehouse-git-deployment-pipelines/lakehouse-settings-opt-in.png" alt-text="Screenshot of lakehouse settings opt-in experience." lightbox="./media/lakehouse-git-deployment-pipelines/lakehouse-settings-opt-in.png":::

Select or clear the checkbox for each object type to control whether it's tracked:

- **Select** — When you select an object type and sync to git, its current metadata is serialized and stored in git. Future changes are tracked and synchronized across deployment pipeline stages.
- **Clear** — When you clear an object type, its metadata is removed from git. Future changes are no longer tracked or synchronized.

Defaults for new and existing lakehouses:

- New lakehouses have all general availability (GA) object types selected by default. Preview object types aren't selected by default.
- Existing lakehouses keep their current tracking state unless you change it.

The tracking configuration is stored in `alm.settings.json` under the lakehouse folder in git. You can edit this file directly in the git repository and apply changes back to the workspace.

## Git integration

When you connect a workspace to git, the lakehouse metadata is serialized to a JSON representation. The following metadata is tracked:

- Display name
- Description
- Logical GUID (an automatically generated cross-workspace identifier for source control)
- SQL analytics endpoint metadata
- OneLake shortcuts metadata (see [OneLake shortcuts](#onelake-shortcuts))

Several workspace objects can reference a lakehouse, including [dataflows](../data-factory/create-first-dataflow-gen2.md), [pipelines](../data-factory/create-first-pipeline-with-sample-data.md), [Spark job definitions](spark-job-definition.md), [notebooks](how-to-use-notebook.md), and semantic models. These references are maintained across git operations. Renaming a lakehouse in git also renames the corresponding SQL analytics endpoint.

> [!IMPORTANT]
> Tables (Delta and non-Delta) and folders in the Files section aren't tracked or versioned in git. Data in these items is always preserved during git operations.

## Deployment pipelines

The lakehouse is supported in Fabric [deployment pipelines](../cicd/best-practices-cicd.md), which enable environment segmentation across development, test, and production workspaces.

Deployment pipeline capabilities:

- **Default behavior** — If no dependency mapping is configured, a new empty lakehouse with the same name is created in the target workspace. Notebooks and Spark Job Definitions are remapped to reference the new lakehouse.
- **Custom mapping** — If the lakehouse dependency is mapped to a different lakehouse (for example, the upstream lakehouse), a new empty lakehouse with the same name is still created, but notebook and Spark Job Definition references point to the mapped lakehouse instead.
- SQL analytics endpoints and semantic models are provisioned as part of the lakehouse deployment.
- Lakehouse name changes are synchronized across workspaces.

## OneLake shortcuts

OneLake shortcut definitions in both the Tables and Files sections are stored in `shortcuts.metadata.json` under the lakehouse folder in git. Addition, deletion, and updates of shortcuts are tracked automatically. You can make changes in the Fabric portal or edit the `shortcuts.metadata.json` file directly.

### Shortcuts in git integration

Shortcuts with internal targets (OneLake shortcuts) are automatically updated during git sync. For the shortcut to be valid, the target must exist in the workspace. If a target is invalid for a shortcut in the lakehouse tables section, the shortcut is moved to the **Unidentified** section until the reference is resolved.

> [!IMPORTANT]
> Use caution when editing shortcut properties directly in `shortcuts.metadata.json`. Incorrect changes to properties, especially GUIDs, can make the shortcut invalid when updates are applied back to the workspace. A git update overrides the state of shortcuts in the workspace — all shortcuts are created, updated, or deleted based on the incoming state from git.

### Shortcuts in deployment pipelines

Shortcut definitions are synced across deployment pipeline stages:

- Shortcuts with external targets (ADLS Gen2, S3, and others) keep the same targets across all stages after deployment.
- Shortcuts with internal targets (OneLake shortcuts) in the same workspace are automatically remapped across stages. The target tables, folders, and files aren't created automatically — you must create them in the target workspace after deployment.
- If a shortcut needs to point to different locations in different stages (for example, an Amazon S3 folder in development and an ADLS Gen2 folder in production), use variables in the shortcut definition. For more information, see [What is a variable library? (preview)](../cicd/variable-library/variable-library-overview.md). Alternatively, update the shortcut definition manually after deployment, either in the Fabric portal or by using OneLake APIs.

> [!IMPORTANT]
> A deployment overrides the state of shortcuts in the target workspace. All shortcuts in the lakehouse in the target workspace are updated or deleted based on the source lakehouse, and new shortcuts are created. Always select **Review changes** to understand the changes before deploying.

## OneLake security data access roles (DAR)

Data Access Roles (DAR) definitions are stored in `data-access-roles.json` under the lakehouse folder in git. Addition, deletion, and updates of DAR are tracked automatically. You can also edit this file directly in the repository and apply changes back to the workspace.

> [!IMPORTANT]
> Only users with the Admin or Member workspace role can synchronize data access roles definitions to git or deployment pipelines.

When the source workspace has Data Access Roles tracking and opt-in enabled, the sync behavior depends on the target workspace:

| Target workspace | Git integration | Deployment pipeline |
|---|---|---|
| New (no lakehouse) | ✅ DAR tracking enabled automatically | ✅ DAR tracking enabled automatically |
| DAR tracking disabled | ✅ Both DAR tracking and opt-in enabled | ✅ Both DAR tracking and opt-in enabled |
| DAR enabled, opt-in disabled | ⚠️ Prompts to enable opt-in (override or cancel) | ❌ Error |
| DAR + opt-in enabled | ✅ Normal sync | ✅ Normal sync |

> [!NOTE]
> If a deployment pipeline or `updateDefinition` API call returns the error code `LakehouseImportUserActionNeededForObjectOverwrite`, the lakehouse in the target workspace has DAR enabled but isn't opted in for ALM tracking. This safeguard prevents CI/CD from overwriting existing OneLake security roles when DAR tracking changes from disabled to enabled. To fix the error, manually enable DAR tracking and opt-in on the lakehouse in the target workspace, reconcile the roles, and retry the deployment. For automated provisioning, enable DAR tracking and opt-in when you create the lakehouse.

> [!IMPORTANT]
> Microsoft Entra member IDs aren't tracked in git for security reasons. During git and deployment pipeline operations, members are preserved between workspaces only if role names match exactly. Use caution when renaming roles that have members assigned to them.

## OneLake shortcuts with delegated access

Delegated OneLake Shortcuts add a second authentication option to the existing shortcut experience you already know. Instead of accessing the target data as each signed-in user, a delegated shortcut accesses the target through a configured connection identity. That identity can be an organizational account or a service principal. This identity is attached to the shortcut, so all access to the shortcut reaches the target as the delegated identity.

Lakehouse Git integration and deployment pipelines now include the connectionId of OneLake shortcuts that use a connection (delegated shortcuts). Previously this property no present in the lakehouse definition.

Lakehouse will show ```Uncommitted``` changes after OneLake delegated shortcut support enablement.

### What you will see

- Git: in a Git-connected workspace, lakehouses with delegated OneLake shortcuts appear once under Source control as having uncommitted changes, even if nothing was edited. The change is the connectionId added to those shortcuts in ```shortcuts.metadata.json```.
- Deployment pipelines: the stage comparison may show these lakehouses as different until they are deployed again.
 
This is **expected**. It's a one-time change to how the definition is represented. Your shortcuts, data and connections are not modified, and shortcuts without a connection are unaffected.
 
### What to do
 
- Commit: commit the change to Git, or deploy again through the pipeline, so source control and the workspace match.
- Connections in target workspaces: when you deploy or sync to another workspace, make sure the referenced connection exists and the user has access to it there. To use a different connection per stage, set connectionId from a variable library.
- Invalid connection: if a connectionId in the definition isn't valid, the import fails with an error naming the shortcut. Update the value and try again.

## Related content

* [What is lifecycle management in Fabric?](../cicd/cicd-overview.md)
* [Tutorial: Lifecycle management in Fabric](../cicd/cicd-tutorial.md)
* [Introduction to Git integration](../cicd/git-integration/intro-to-git-integration.md)
* [Introduction to deployment pipelines](../cicd/deployment-pipelines/intro-to-deployment-pipelines.md)
