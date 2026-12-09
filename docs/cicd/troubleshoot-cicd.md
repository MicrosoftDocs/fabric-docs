---
title: Troubleshoot the Fabric lifecycle management tools.
description: Troubleshoot problems with deployment pipelines, the Fabric Application lifecycle management (ALM) tools.
ms.reviewer: NimrodShalit
ms.topic: troubleshooting
ms.custom: sfi-image-nochange
ms.date: 11/30/2026
ms.search.form: Deployment pipelines troubleshooting, View deployment pipeline, Deployment pipelines operations, Deployment rules, Deployment plan
---

# Troubleshoot lifecycle management issues

Use this article to troubleshoot issues in the lifecycle management process.  

To understand the considerations and limitations of various lifecycle management issues, review the links in the following table:

| Topic | Git integration  | Deployment pipelines | Deployment plans |
|--------|------------------|---------------------|------------------|
| **General limitations** | [general Git limitations](./git-integration/git-integration-process.md#considerations-and-limitations) | [deployment pipelines limitations](deployment-pipelines/understand-the-deployment-process.md#considerations-and-limitations) | [deployment plan limitations](deployment-plan/deployment-plan-overview.md#considerations-and-limitations) |
| **Permissions needed** | [permissions](./git-integration/git-integration-process.md#permissions) | [permissions](deployment-pipelines/understand-the-deployment-process.md#permissions) | [permissions](deployment-plan/deployment-plan-permissions.md) |
| **Workspace limitations** | [workspaces](./git-integration/git-integration-process.md#workspace-limitations) | [workspaces](deployment-pipelines/assign-pipeline.md#considerations-and-limitations) | |
| **Supported Fabric items** | [supported items](./git-integration/intro-to-git-integration.md#supported-items) | [supported items](deployment-pipelines/intro-to-deployment-pipelines.md#supported-items) | [supported action types](deployment-plan/deployment-plan-actions.md) |
| **Semantic model** |   | [Semantic model limitations](deployment-pipelines/understand-the-deployment-process.md#semantic-model-limitations) | |

* [Git integration](#git-integration)  

  * [Access](#access-issues)
  * [Connect](#connect-issues)
  * [Commit](#commit-issues)
  * [Update](#update-issues)
  * [Undo](#undo-issues)
  * [Resolve errors](#resolve-error-issues)
* [Deployment pipelines](#deployment-pipelines)  
  * [Paginated reports](#paginated-reports)  
  * [Dataflows](#dataflows)  
  * [Permissions](#permissions)  
  * [Rules](#rules)
* [Deployment plans](#deployment-plans)

## Git integration

### Access issues

#### I can't access my Azure DevOps repository

**Description of problem**: When I go to the Git integration tab, I get an error message and can't access Azure DevOps.

<!--
:::image type="content" source="./media/troubleshoot-cicd/no-access.png" alt-text="Screenshot of error message when the user doesn't have access to Azure DevOps.":::
-->

**Cause**: If the authentication method in Power BI is weaker than the authentication method in Azure DevOps, the functionalities between them doesn't work.  
**Workaround**: The admin needs to align the authentication method in Power BI and Azure DevOps. The authentication policies for Microsoft Entra ID (formerly known as Azure Active Directory) are defined in [Manage authentication methods](/entra/identity/authentication/concept-authentication-methods-manage#authentication-methods-policy).

#### I exceeded the Git rate limit

**Description of problem**: When I try to update or commit to Git, I get an error message that says that I exceeded the Git rate limit.

:::image type="content" source="./media/troubleshoot-cicd/git-rate-limit.png" alt-text="Screenshot of error message saying Git rate limit exceeded.":::

**Cause**: Your git provider limits the number of Git actions you can perform in a given amount of time. The rate limit can be reached either by performing a large number of Git operations, or by executing operations that involve a large number of items. For information about GitHub rate limits, see [About primary rate limits](https://docs.github.com/rest/using-the-rest-api/rate-limits-for-the-rest-api#about-primary-rate-limits). For Azure DevOps limits, see [Rate and usage limits](/azure/devops/integrate/concepts/rate-limits).

**Solution**: Wait the amount of time specified in the error message, and then try again. If you continue to see this error, contact your Git provider for more information.

#### Git API error: GitCredentialsNotConfigured

**Description of problem**: When I call a Git API, such as Get Status or Commit to Git, the call fails with the `GitCredentialsNotConfigured` error.

**Cause**: Git credentials are configured per user (or per service principal) for each workspace. The caller has no Git credentials for this workspace. A user who didn't connect the workspace starts with no Git credentials, even when the workspace uses Azure DevOps single sign-on.

**Solution**: Call the [Update My Git Credentials](/rest/api/fabric/core/git/update-my-git-credentials) API once for the workspace. For Azure DevOps with a user identity, set `source` to `Automatic`. For GitHub, service principals, or a stored connection, set `source` to `ConfiguredConnection` and pass a `connectionId`. For more information, see [Check your Git credentials](./git-integration/git-automation.md#check-your-git-credentials).

#### Git API error: ProviderAuthenticationFailed

**Description of problem**: When I call a Git API, such as Commit to Git or Update From Git, the call fails with the `ProviderAuthenticationFailed` error.

**Cause**: Fabric couldn't authenticate to your Git provider with the caller's Git credentials. Usually, the credentials stored in the connection expired or were revoked, for example an expired personal access token or service principal secret.

**Solution**: Update the credentials in the connection, or call the [Update My Git Credentials](/rest/api/fabric/core/git/update-my-git-credentials) API with a connection that has valid credentials. For more information, see [Fix your Git credentials](./git-integration/git-automation.md#fix-your-git-credentials).

### Connect issues

#### Connect failure: Unable to connect to repository

**Description of problem**: When I try to connect to a Git repo I get a message that it can't connect because the workspace is in a different region.  
**Cause**: If the workspace and repo are located in different regions, the cross-region switch must be enabled.  
**Solution**: [Enable Git actions on workspaces residing in other geographical locations](../admin/git-integration-admin-settings.md#users-can-export-items-to-git-repositories-in-other-geographical-locations).

#### Connect failure: It says something went wrong when I try to connect

**Description of problem**: After selecting **Connect** in the Git integration tab, the **Something went wrong** error dialog pops up. In addition, when you select the source control button, the pane indicates that you need to sync with the Git branch.

:::image type="content" source="./media/troubleshoot-cicd/something-went-wrong.png" alt-text="Screenshot of error message when the workspace can't connect.":::

:::image type="content" source="./media/troubleshoot-cicd/sync-direction-continue.png" alt-text="Screenshot of error message when the workspace isn't connected to a Git branch.":::

**Cause**: If the folder you're trying to connect to has subdirectories but no Fabric items, the connection fails.

**Solution**: Open the Git repository in Azure DevOps and navigate to the Git folder defined in the connection. If the Git folder contains subdirectories, check that at least one of them represents an item directory. If the directory contains item.config.json and item.metadata.json files, it's an item directory. If the directory doesn't contain these files, it's a subdirectory. If the Git folder doesn't contain any item directories, you can't connect to it. Either remove the subdirectories or connect to a different folder that doesn't contain subdirectories.


#### The Source control icon doesn't have a number

**Description of problem**: The number on the Source control icon indicates the number of changes that were made to the workspace since the last commit. If the icon doesn't have a number, there might have been a problem connecting to the branch.  
**Solution**: Disconnect and reconnect.

:::image type="content" source="./media/troubleshoot-cicd/no-source.png" alt-text="Screenshot of source control icon without a number.":::

#### Connect failure: It says I need a Premium license to connect to git

**Description of problem**: My workspace was previously connected to a Git repo, but now it says that I need a premium license to connect.  
**Cause**: You can only connect to Git repos if you have a valid Premium license. If your license expired or you change your license to a license that doesn't include Git integration, you won't be able to connect to that repo anymore. This applies to trial licenses as well.  
**Solution**: Disconnect from Git and work without source control, or purchase a Premium license.

#### Branching out: I don't see the branch I want to connect to

**Description of problem**: I don't see the workspace I want to connect to in the branching out tab of the **Source control** panel.  
**Cause**: The branching out list only shows workspaces that you have permission to view.  
**Solution**: Check that the workspace you want exists and that you have permission to view it. If not, ask the owner of the workspace to give you permission. See [Branch limitations](./git-integration/branched-workspace.md#branching-out-limitations) for more information.

#### Branching out: My new workspace wasn’t synced with my Git repository

**Description of problem**: When branching out to a new workspace, I’m navigated to the new workspace but Git integration isn’t enabled there.
**Cause**: The [Git integration switch](../admin/git-integration-admin-settings.md) might be enabled for your source workspace, but not for the whole tenant as the tenant admin can delegate control of the switch to workspace admins. If this is the case, your new workspace won't have Git integration enabled and you'll need to manually enable it from the workspace settings before syncing the workspace with Git.
**Solution**: Enable Git integration from the workspace settings of your new workspace.

#### Switch branch or Checkout new branch is unavailable for a contributor or member

**Description of problem**: As a Contributor or Member (non-admin), I can't switch branches or check out a new branch from the **Source control** panel.  
**Cause**: By default, branch switching and new-branch creation are restricted to workspace admins. A Contributor can perform these actions only when the workspace-level **Allow users with at least Contributor role to change Git branch** setting is enabled, the workspace has an active Git connection, and the Contributor has write access to all items in the workspace.  
**Solution**: Ask a workspace admin to enable the **Allow users with at least Contributor role to change Git branch** setting in the workspace settings. For more information, see [Allow Contributors and Members to switch branches](./git-integration/git-get-started.md#allow-contributors-and-members-to-switch-branches)

### Connect folder issues

#### Connect failure: I am prompted to create a new folder when connecting to a Git branch.

**Description of problem**: After selecting **Connect** in the Git integration tab, a dialog pops up indicating an invalid folder path.

:::image type="content" source="./media/troubleshoot-cicd/create-new-folder.png" alt-text="Screenshot of error message when the workspace can't connect to a folder.":::

**Cause**: The folder you're trying to connect doesn't exist, was deleted, or differs in case sensitivity from existing folders in the repository. This message can appear if you're connecting to a new branch, or if the folder was deleted from the branch.

**Solution**:

* To create a new folder and connect it to the workspace, select **Create and sync**.  
* To connect the workspace to a different folder, select **Cancel** and choose another folder in the workspace settings of the Git integration tab.

#### My Git status says I have uncommitted changes, but I didn't make any changes to my workspace 

**Description of problem**: I want to update my workspace but it says that I have uncommitted changes. I didn't make any changes to my workspace.

**Cause**: If your workspace has folders and the connected Git folder doesn't yet have subfolders, they are considered to be different. If your workspace has folders but the Git branch doesn't, you see the *uncommitted changes* message. If you try to update the workspace before committing the changes, you get a conflict. Once the Git folder has the same folder structure as the workspace, you won't get this message anymore.

**Solution**: To resolve the issue, [commit](./git-integration/git-get-started.md#commit-changes-to-git) changes to Git. If you can't make changes directly to the connected branch, we recommend using the [checkout branch](./git-integration/git-integration-process.md#handling-folder-changes-safely) option. For more information, see [Handling folder changes safely](./git-integration/git-integration-process.md#handling-folder-changes-safely).

#### My workspace shows uncommitted changes on a report I didn't modify

**Description of problem**: I notice uncommitted changes for a report in my workspace, even though I didn't manually modify any items.

**Cause**: This behavior can happen when a report name includes special characters such as `:`, `#`, `[`, or `]`, and the report has a dependency-by-path on a semantic model. Special characters in item names cause the system to autocorrect the dependency paths. These automatic adjustments are expected behavior and ensure the report stays correctly linked to its semantic model in the Git branch.

**Solution**: Commit the changes so the Git branch stays aligned with the item's true state. If you want more certainty before committing, use the **Commit to new branch** option in the source control pane, and then compare the differences between:

* the item currently stored in your Git branch
* the newly generated item committed to the new branch

Review the diff to confirm that only dependency paths were adjusted and that no unintended logic or structural changes were introduced. This workflow gives you a safe validation step before you merge the changes into your working branch.

### Commit issues

#### The Commit button is disabled

**Description of problem**: If there were updates made to the Git branch, commits are disabled until you update your workspace.  
**Solution**: To enable commits, update your workspace.

#### Maximum commit size exceeded

**Description of problem**: When trying to commit items to Git, I get an error saying that I exceeded maximum commit size.

  :::image type="content" source="./media/troubleshoot-cicd/maximum-commit-size.png" alt-text="Screenshot or error message that says Maximum commit size exceeded.":::

**Cause**: The total size of files to commit is limited to 50 MB.  
**Solution**: If you're trying to commit several items at once, consider committing them in smaller batches. If your commit contains one item with many files, contact <a href="https://support.fabric.microsoft.com/" target="_blank">support</a>.

#### Commit API error: NoChangesToCommit

**Description of problem**: When I call the Commit to Git API, the call fails with the `NoChangesToCommit` error.

**Cause**: The workspace has no uncommitted changes, or none of the items you selected for a selective commit have changes.

**Solution**: Before you commit, call the [Get Status](/rest/api/fabric/core/git/get-status) API. Commit only if the `changes` list contains items whose `workspaceChange` isn't `None`. For a selective commit, include only those items. For more information, see [Commit all](./git-integration/git-automation.md#commit-all).

#### Commit API error: CommitFailedDueToIncomingChanges or WorkspaceHeadMismatch

**Description of problem**: When I call the Commit to Git API, the call fails with the `CommitFailedDueToIncomingChanges` or `WorkspaceHeadMismatch` error.

**Cause**: The two errors have different causes:

* `CommitFailedDueToIncomingChanges`: The Git branch has commits that the workspace doesn't have yet. You can't commit until the workspace is up to date with the branch.
* `WorkspaceHeadMismatch`: The `workspaceHead` value in your request doesn't match the commit that the workspace is currently synced to. For example, another caller committed or updated the workspace after your Get Status call. The workspace might still be fully synced with Git.

**Solution**: Call the [Get Status](/rest/api/fabric/core/git/get-status) API again.

* If `workspaceHead` differs from `remoteCommitHash`, call the [Update From Git](/rest/api/fabric/core/git/update-from-git) API first, and resolve any conflicts. Then commit.
* If `workspaceHead` matches `remoteCommitHash`, you don't need to update. Retry the commit with the new `workspaceHead` value.

For more information, see [Commit all](./git-integration/git-automation.md#commit-all).

#### Commit API error: DuplicateDisplayNameAndType

**Description of problem**: When I commit to Git, the commit fails with the `DuplicateDisplayNameAndType` error.

**Cause**: The commit would create two items with the same display name and item type in the connected Git folder.

**Solution**: Rename one of the items in the workspace so that each item has a unique display name for its type, and then commit again.

### Update issues

#### The Commit and Update buttons are both disabled

**Description of problem**: Changing the same item in the workspace and the Git branch can lead a possible conflict. If changes were made in the workspace and in the Git branch on the same item, updates are disabled until the conflict is resolved.  
**Solution**: [Resolve conflicts](./git-integration/conflict-resolution.md) and then try again.

#### Update failure: Fix duplicate logical IDs

**Description of problem**: When trying to update, a dialog pops up indicating failure because the Git directory contains items with duplicate logical IDs.

:::image type="content" source="./media/troubleshoot-cicd/duplicate-logical-id.png" alt-text="Screenshot of error message in the source control pane about duplicate logical IDs.":::

**Cause**: The [logical ID](./git-integration/source-code-format.md#automatically-generated-system-files) of each item in the workspace must be unique. When you copy an item in the workspace, the logical ID is automatically changed to a unique ID. When you copy an item's directory in Git, the logical ID isn't changed. If you copy an item file in Git, and then try to update to the workspace, the logical ID is duplicated, causing an error.

**Solution**: To resolve the issue, you need to change the logical ID of the duplicate item or items in Git before updating the workspace. You have two options:

:::image type="content" source="./media/troubleshoot-cicd/fix-logical-id.png" alt-text="Screenshot of error message offering two options for fixing logical IDs.":::

* If you have permission to make direct commits to the branch, select **Fix with direct commit**. This will modify the item's system file to create a unique logical ID in Git. The workspace data isn't modified until you update from Git.

* If you don't have permission to make direct commits to the branch, select **Create branch and go to Git**. This will open a new branch and change the logical ID. You then need to merge the changes in Git before they can be seen in Fabric. Then, when you update from Git, the workspace data is modified.

#### Update failure: Update doesn't complete because it would break dependency links

**Description of problem**: After selecting **Update all** or **Undo**, a dialog pops up indicating failure because the action would break a dependency links.

:::image type="content" source="./media/troubleshoot-cicd/break-dependencies.png" alt-text="Screenshot of error message when the updating would break dependencies.":::

**Solution**: Open the Lineage view to find the item or items that would be deleted from the workspace in the update and are linked to items that won't be deleted from the workspace.

:::image type="content" source="./media/troubleshoot-cicd/lineage-view.png" alt-text="Screenshot of the lineage view.":::

To resolve the issue, delete the problematic item(s):

* If the item isn't [supported by Git](./git-integration/intro-to-git-integration.md#supported-items) (for example, Dashboards), delete it manually from the workspace.
* If the item is [supported by Git](./git-integration/intro-to-git-integration.md#supported-items) (for example, reports), delete it either from Git (if it exists) or from the workspace.

Select **Update All**.  
For more information, see [Manually Update from Git](./git-integration/partial-update.md).

#### Post update failure: Dependencies aren't pointing to the correct items

**Description of problem**: After updating from Git, when looking at the lineage view, the dependencies of some items aren't as expected. For example, the proxy model no longer points to the correct model.

**Cause**: Git integration doesn't support DirectQuery and proxy models at this time.

**Solution**: To fix the dependencies, do one of the following actions:

* Edit the *bim* file of the proxy semantic model in the Git repository so that it points to the correct semantic model. Then, in the workspace, update from Git to receive the change.
* Use the [Update Datasource API](/rest/api/power-bi/datasets/update-datasources-in-group) to update the connection details of the proxy model in the workspace.

### Resolve error issues

#### Fix duplicate logical IDs

**Description of problem**: When you try to commit changes to Git, you get an error message that says that there are duplicate logical IDs in the workspace.

:::image type="content" source="./media/troubleshoot-cicd/fix-logical-id.png" alt-text="Screenshot of error message when there are two or more items in the workspace with the same logical ID.":::

**Cause**: The logical ID is a unique ID for each item in the workspace. When you copy an item in Git, the entire folder is duplicated exactly, including the logical ID. When you try to update the workspace, the system checks for duplicate logical IDs and prevents you from committing changes if it finds any.

**Solution**: To fix the issue, you need to change the logical ID of one of the items.

* If you have write permission to the repository, select **Fix with direct commit**. A new branch is automatically created. Change the logical ID of the copied item in the new branch, and then commit the changes.

* If you don't have write permission to the repository, **select Create branch and go to Git**. A new branch is automatically created. Change the logical ID of the copied item in the new branch, and then create a pull request to merge the changes.

### Undo issues

#### Undo failure: After selecting "Undo" a dialog pops up indicating failure because dependency can't be found

**Description of problem**: The following error appears after an undo action if there's an uncommitted dependency in the **Changes** tab that wasn't selected in the "Undo" action.

:::image type="content" source="./media/troubleshoot-cicd/dependency-not-found.png" alt-text="Screenshot of error message when undo fails because dependency isn't found.":::

**Solution**: Select the all the dependencies of the selected database and try again.

#### Dependency error: After selecting "Undo", "Update", or "Switch branch" a dialog pops up indicating failure because the action would break a dependency link

**Description of problem**: The following error appears after an undo, update, or switch branch action:

:::image type="content" source="./media/troubleshoot-cicd/break-dependencies.png" alt-text="Screenshot of error message when undo fails because the action would break a dependency link.":::

**Cause**: There's an unsupported item in the workspace that depends on an item that's no longer in the workspace causing a dependency problem.

**Solution**: Open the [Lineage view](../governance/lineage.md) to find the item or items that were selected to be "undone" and are linked to items that aren't selected.

:::image type="content" source="./media/troubleshoot-cicd/lineage-view.png" alt-text="Screenshot of the lineage view.":::

To resolve the issue, delete the problematic item(s):

* If the item that's not selected is supported by Git (for example, reports), select it to be deleted as well.
* If the item that's not selected isn't supported by Git (for example, Dashboards), [delete it manually](git-integration/partial-update.md) from the workspace.

To read more about dependencies, see [Understand dependencies](./git-integration/dependency-errors.md).

## Deployment pipelines

### I can't see the deployment pipelines button

The following conditions must be met in order to see the deployment pipelines button.

* You have a [Fabric license](../enterprise/licenses.md).

* You're an admin of a [workspace](../fundamentals/create-workspaces.md).

* You have [admin permissions](./deployment-pipelines/understand-the-deployment-process.md#permissions) for the deployment pipeline the workspace is assigned to.

### I can't see the pipeline stage tag in my workspace

Deployment pipelines display a pipeline stage tag in workspaces that are assigned to a pipeline. To see these tags, you need to be a [pipeline admin](deployment-pipelines/understand-the-deployment-process.md#permissions). Tags for the *Development* and *Test* stages are always visible. However, you only see the *Production* tag if you have [access to the pipeline](deployment-pipelines/understand-the-deployment-process.md#permissions).

:::image type="content" border="true" source="media/troubleshoot-cicd/production-tag.png" alt-text="A screenshot of the production tag in a production pipeline workspace.":::

### Lost connections after deployment

**Description of problem**: In a full pipeline, after you unassign a workspace from a stage and then deploy to it, deployment pipelines reestablishes the connections between items in the source stage you deployed from and the target stage. However, sometimes deployment pipelines can't reestablish the connections between items in the source and target stages. This can happen, for example, when you accidentally delete an item.

**Solution**: To reestablish these connections, unassign and reassign the same workspace in the target stage.

### I can't assign a workspace to a stage

**Cause**: When you assign a workspace to a deployment pipelines stage, deployment pipelines checks the items (such as reports and dashboards) in the workspace. If there are two items of the same type with the same name in an adjacent stage, deployment pipelines can't determine which one of them should match the one in the assigned workspace, and the **can't assign the workspace** error message appears. For example, if you're trying to assign a workspace to the *test stage*, and one of your reports is called "regional sales", if there's more than one report with the same name in either the *development* or *production* stages, the assignment fails. Assigning your workspace will also fail if the workspace you're assigning has two semantic models titled "regional sales semantic model", and there's a semantic model with the same name in either the *development* or *production* stages.  
**Solution**: To resolve this error, change the name of the item that doesn't match the item in the stage you're trying to assign. You can select the links in the error message to open the items in Fabric.

:::image type="content" source="media/troubleshoot-cicd/cannot-assign-error.png" alt-text="A screenshot of the *Can't assign the workspace* error message in deployment pipelines.":::

### I see the 'different' symbol after I assigned a workspace with semantic models that are similar to the semantic models in adjacent stages

**Cause**: Most semantic models use the [enhanced semantic model metadata](/power-bi/connect-data/desktop-enhanced-dataset-metadata) feature, also known as *model v3*. However, older reports might be using the old type of semantic model metadata, sometimes referred to as *model v1*. If you're assigning a workspace that uses the old semantic model metadata model (v1), deployment pipelines can't evaluate whether the semantic model is similar in adjacent stages. In such cases, the *different* UI symbol is displayed, even when the semantic models are identical.  
**Solution**: To resolve this issue, deploy the semantic models that are showing the *different* symbol.

### I can't see all my workspaces when I try to assign a workspace to a pipeline

**Cause**: There can be several reasons why you can't see a workspace in the list of workspaces you can assign to a pipeline.

**Solution**: To assign a workspace to a pipeline, the following conditions must be met:

* You're an admin of the workspace

* The workspace isn't assigned to any other pipeline

* The workspace resides on a [Fabric capacity](../enterprise/licenses.md#capacity)

Workspaces that don't meet these conditions, aren't displayed in the list of workspaces you can select from.

### My first deployment failed

**Cause**: Your first deployment might have failed for any of several reasons.  
**Solution**: Some possible reasons for failure with their solutions are listed in the following table.

|Error  |Action  |
|---------|---------|
|You don't have [capacity permissions](deployment-pipelines/understand-the-deployment-process.md#create-a-workspace).     |If you work in an organization that has a Fabric capacity, ask a capacity admin to add your workspace to a capacity, or ask for assignment permissions for the capacity. After the workspace is in a capacity, redeploy.</br></br> If you don't work in an organization with a Fabric capacity, consider purchasing [Premium Per User (PPU)](/power-bi/enterprise/service-premium-per-user-faq).        |
|You don't have workspace permissions.     |To deploy, you need to be a workspace member. Ask your workspace admin to grant you the appropriate permissions.         |
|Your Fabric admin disabled the creation of workspaces.     |Contact your Fabric admin for support.         |
|You're using [selective deployment](deployment-pipelines/deploy-content.md#selective-deployment) and aren't selecting all the linked items.     |Do one of the following: </br></br>Unselect the content that is linked to your semantic model or dataflow. Your unselected content (such as semantic models, reports, or dashboards) won't be copied to the next stage. </br></br>Select the semantic model or the dataflow that's linked to the selected items. Your selected items will be copied to the next stage.         |

### I have 'unsupported items' in my workspace when I'm trying to deploy

**Cause**: Deployment pipelines doesn't support all items.  
**Solution**: For a comprehensive list of supported items that in deployment pipelines, see the following sections:

* [Supported items](deployment-pipelines/intro-to-deployment-pipelines.md#supported-items)

* [Item properties that aren't copied](deployment-pipelines/understand-the-deployment-process.md#item-properties-that-are-not-copied)

Any item not listed in the supported items list isn't copied to the next stage.

### I want to change the data source in the pipeline stages

**Cause**: You can’t change the data source connection in Power BI service.

**Solution**: If you want to change the data source in the test or production stages, you can use [deployment rules](deployment-pipelines/create-rules.md) or [APIs](/rest/api/power-bi/datasets/updateparametersingroup). Deployment rules will only come into effect after the next deployment.

### I fixed a bug in production, but now the 'deploy to previous stage' button is disabled

**Cause**: You can only deploy backwards to an empty stage. If you have content in the test stage, you can't deploy backwards from production.

**Solution**: After creating the pipeline, use the development stage to develop your content, and the test stages to review and test it. You can fix bugs in these stages, and then deploy the fixed environment to the production stage.

>[!NOTE]
>Backwards deployment only supports [full deployment](deployment-pipelines/deploy-content.md#deploy-all-content). It doesn't support [selective deployment](deployment-pipelines/deploy-content.md#selective-deployment)

### Error message: 'continue the deployment'

**Cause**: Source stage schema breaking changes, such as replacing a column type from an integer to a string, cause data loss in the target semantic model after deployment.

During deployment, the metadata in the source semantic model is checked against the target metadata. Schema breaking changes cause the deployment to stop. When this happens, you receive the *continue the deployment* message.

:::image type="content" source="media/troubleshoot-cicd/deployment-was-stopped-error.png" alt-text="A screenshot of the continue the deployment message in deployment pipelines.":::

**Solution**: If you continue with the deployment, you lose the data in the target stage. You can use this option if the changes you made to the semantic model were intentional. After the deployment completes, you'll need to refresh the target semantic model.

If the changes weren't intentional, close the message window, upload a fixed *.pbix* file to the source workspace and redeploy.

After a deployment fails due to schema changes, the target stage displays the *Deployment failed* message, followed by the *Show details* link. The link opens the same *continue the deployment* message that was displayed during the failed deployment.

### Error message: 'can't start the deployment'

**Cause**: When you're using [incremental refresh](deployment-pipelines/understand-the-deployment-process.md#incremental-refresh), only certain [changes to the semantic model](deployment-pipelines/understand-the-deployment-process.md#considerations-and-limitations) you're deploying are allowed. If you made semantic model changes that aren't allowed, your deployment fails and you receive this message:

:::image type="content" source="media/troubleshoot-cicd/cannot-start-deployment-error.png" alt-text="A screenshot of the can't start the deployment error message in deployment pipelines.":::
  
**Solution**: If you made changes to your semantic model intentionally, use one of the following workarounds:

* **Using** *.pbix* - Publish your changes directly to the target semantic model. All partitions and data are lost, so you need to refresh the semantic model.

* **Using XMLA tools** - Make your changes directly on the semantic model in the target stage.

### My visual broke after deploying a semantic model or a dataflow

**Cause**: Semantic model and dataflows are Fabric items that store data and contain both data and metadata. During deployment, only the metadata is copied while the data isn't. As a result, after deployment the semantic model or dataflow might not have any data and a report visual that's relying on this data, will appear broken.  
**Solution**: To solve this problem, refresh the dataflow and then refresh the semantic model in the target stage.

### How can I delete a pipeline that doesn't have an owner (an orphaned pipeline)?

**Cause**: When working with deployment pipelines, you might end up with a pipeline that doesn't have an owner. For example, a pipeline can be left without an owner when a user that owned it leaves the company without transferring ownership. When a pipeline doesn't have an owner, other users can't access it. As a workspace can only be assigned to one pipeline, if it's assigned to a pipeline without an owner, nobody is able to unassign it, and you can't use the workspace in another pipeline.  

**Solution**: When a pipeline is left without an owner, a Fabric administrator can add a new owner to the pipeline, or delete it. To add an owner to the pipeline, use the [Admin - Pipelines UpdateUserAsAdmin](/rest/api/power-bi/admin/pipelines-update-user-as-admin) API.

You can also review our PowerShell script, [AddUserToWorkspacePipeline](https://github.com/microsoft/PowerBI-Developer-Samples/blob/master/PowerShell%20Scripts/Admin-DeploymentPipelines-AddUserToWorkspacePipeline) (available from the [PowerBI-Developer-Samples](https://github.com/microsoft/PowerBI-Developer-Samples) GitHub repository), which lets you do the following:

* *Manage pipeline access* - Add any user to a workspace in a pipeline.

* *Reclaim workspace ownership* - Add any user to a workspace in a pipeline that doesn't have an owner, allowing you to unblock it.

To use this script, you need to provide a *workspace name* and a *user principal name (UPN)*. The script finds the pipeline that the workspace is assigned to, and add admin permissions to the user you specified.

### Mismatch error: Source and target semantic model format version mismatch error

**Description of problem**: The *Can’t start deployment* error that states that *the source and target semantic models have different data modeling formats*, occurs when the semantic models in the target stage have a higher model version than the semantic models in the source stage. In such cases, deployment pipelines aren’t able to deploy from the source stage to the target stage. To avoid this error, use a semantic model that has the same (or higher) model version in the source stage.

**Solution**: Upgrade the semantic model in the source stage using an [XMLA read-write endpoint](/power-bi/enterprise/service-premium-connect-tools#enable-xmla-read-write) or Power BI Desktop. After upgrading the semantic model, republish it to the source stage.

### Mismatch error: Data source connectivity mode mismatch error

**Description of problem**: During deployment, if deployment pipelines discovers that the connectivity mode of a data source in the target stage isn't the same as the data source in the source stage, it attempts to convert the connectivity mode of the data source in the target stage. If you're using a data source with the [live connection](/power-bi/connect-data/desktop-report-lifecycle-datasets) or [real time](/power-bi/connect-data/service-real-time-streaming) connectivity modes, deployment pipelines can't convert the target's data source connectivity mode.  
**Solution**: Either use an [XMLA read-write endpoint](/power-bi/enterprise/service-premium-connect-tools#enable-xmla-read-write) or Power BI Desktop to change the connection mode of the data source in the source stage, or delete the data source in the target stage so that the deployment overwrites it.

### My semantic model deployment failed

**Cause**: There could be a few possible reasons for your semantic model deployment to fail. The following are possible reasons for failure:

* A large semantic model isn't configured with the [large semantic model format](/power-bi/enterprise/service-premium-large-models).
* The semantic model contains a circular or self dependency (for example, item A references item B and item B references item A). In this case you'll see the following error message: *One or more items failed to deploy because it will result in a two way dependency between items*.

**Solution**:

* If your semantic model is larger than 4 GB and isn't using the large semantic model format, it might fail to be deployed. Try setting your semantic model to use the large semantic model format, and redeploy.
* If your semantic model contains a circular or self dependency, remove the dependency and redeploy.

### I have a semantic model with DirectQuery or Composite connectivity mode that uses variation or auto date/time tables

**Cause**: Semantic models that use DirectQuery or Composite connectivity mode and have variation or [auto date/time](/power-bi/transform-model/desktop-auto-date-time) tables aren't supported in deployment pipelines.  
**Solution**: If your deployment fails and you think it's because you have a semantic model with a variation table, you can look for the [variations](/dotnet/api/microsoft.analysisservices.tabular.column.variations) property in your table's columns. You can use one of the following methods to edit your semantic model so that it works in deployment pipelines.

* Use [import](/power-bi/connect-data/service-dataset-modes-understand#import-mode) mode instead of *DirectQuery* or *Composite* mode in your semantic model.

* Remove the [auto date/time](/power-bi/transform-model/desktop-auto-date-time) tables from your semantic model. If necessary, delete any remaining variations from all the columns in your tables. Deleting a variation might invalidate user authored measures, calculated columns, and calculated tables. Use this method only if you understand how your semantic model model works as it could result in data corruption in your visuals.

### Paginated reports

#### I can't deploy a paginated report

**Solution**: To deploy a paginated report, you need to be a workspace member in the workspace you're deploying from (the source stage workspace). If you're not a workspace member in the source stage, you can't deploy the paginated report.

#### Data source mismatch: Target stage paginated report displays data from a Fabric semantic model in the source stage

**Description of problem**: Currently, semantic models are treated as an external Analysis Services data source, and connections to semantic models aren't switched automatically after deployment.

When you deploy a paginated report that's connected to a Fabric semantic model, it continues to point to the semantic model it was originally connected to. Use [deployment rules](deployment-pipelines/create-rules.md) to point your paginated report to any semantic model you want, including, for example,  the target stage semantic model.

**Solution**: If you're using a paginated report with a Fabric semantic model, see [How do I create a deployment rule for a paginated report with a Fabric semantic model?](./faq.yml#how-do-i-create-a-deployment-rule-for-a-paginated-report-with-a-fabric-semantic-model)

#### Deployment failure: Large number of paginated reports fails

**Description of problem**: A deployment of a large number of paginated reports with rules might fail due to an overload on the capacity.  
**Solution**: Either purchase a higher [SKU](../enterprise/licenses.md#capacity), or use selective deployment.

### Dataflows

#### Lineage view: I deleted a data source that belonged to a dataflow, but I can still see it in the lineage view

**Cause**: In dataflows, old data sources aren't removed from the dataflow data source page. To support the dataflows lineage view, connected items aren't deleted.

**Solution**: This behavior doesn't affect deployment pipelines. You can still refresh, edit, and deploy dataflows in a pipeline.

#### I see two data sources connected to my dataflow after using dataflow rules

**Description of problem**: After changing a dataflow's data source using a rule, the dataflow's lineage view displays a connection between the dataflow's source data source, and the data source configured in the rule.

**Solution**: This behavior doesn't affect deployment pipelines.


### Permissions

#### Who can deploy content between stages?

Content can be deployed to an empty stage or to a stage that contains content. The content must reside on a [Fabric capacity](../enterprise/licenses.md#capacity).

* **Deploying to an empty stage** - Any [licensed Fabric](../enterprise/licenses.md#per-user-licenses) user who's a member or admin in the source workspace.

* **Deploying to a stage with content** - Any [licensed Fabric](../enterprise/licenses.md#capacity) user who's a member or admin of both workspaces in the source and target deployment stages.

* **Overwriting a semantic model** - Deployment overwrites each semantic model that is included in the target stage, even if the semantic model wasn't changed. Any user who's a member or admin of both workspaces, but the tenant admin can restrict this to target semantic model owners only.

#### I can't see a workspace in the pipeline

**Cause**: Pipeline and workspace permissions are managed separately. You might have pipeline permissions, but not workspace permissions.  
**Solution**: For more information, review the [permissions](deployment-pipelines/understand-the-deployment-process.md#permissions) section.

#### Error message: 'workspace member permissions needed'

**Solution**: To assign a workspace, you need at least [workspace member](deployment-pipelines/understand-the-deployment-process.md#permissions-table) permissions for the workspaces in its adjacent stages. Workspace member (or higher) permissions in the adjacent stages are required to enable deployment pipelines to establish connections between items in neighboring pipeline stages.

:::image type="content" source="media/troubleshoot-cicd/workspace-permission-needed.png" alt-text="A screenshot of the workspace member permission needed message in the test stage of a deployment pipeline.":::

### Rules

#### Deployment failure due to broken rules

**Solution**: If you have problems configuring deployment rules, visit [deployment rules](deployment-pipelines/create-rules.md), and make sure you follow the [deployment rules limitations](deployment-pipelines/create-rules.md#considerations-and-limitations).

If your deployment was previously successful, and is suddenly failing with broken rules, it could be due to a semantic model being republished. The following changes to the source semantic model result in a failed deployment:

##### **Parameter rules**

* A removed parameter

* A changed parameter name

##### **Data source rules**

Your deployment rules are missing values. This might have happened if your semantic model changed.

:::image type="content" border="true" source="media/troubleshoot-cicd/broken-rule.png" alt-text="A screenshot of the invalid rules error displayed when a deployment fails due to broken links.":::

When a previously successful deployment fails due to broken links, a warning is displayed. You can select **Configure rules** to navigate to the deployment rules pane, where the failed semantic model is marked. When you select the semantic model, the broken rules are marked.

To deploy successfully, fix or remove the broken rules, and redeploy.

#### Deployment problem: I configured rules, but it didn't deploy

**Cause**: Deployment rules aren't applied immediately after they're configured.

**Solution**: To apply deployment rules, you have to deploy the semantic models from the source stage to the target stage which includes the created deployment rules. After configuring deployment rules, and before you deploy, the *different* indicator is shown next to the semantic model with the configured rules. This indicates that you need to deploy that semantic model from the source stage to the target stage. Once you deploy, if no other changes were made, the *different* indicator disappears signifying that the rules were applied successfully.

#### Deployment rules are grayed out

**Solution**: To create a [deployment rule](deployment-pipelines/create-rules.md), you must be the owner of the item you're creating a deployment rule for. If you're not the owner of the item, deployment rules are grayed out.

If one of the rule options is grayed out, it could be because of the following reasons:

* **Data source rules** - There are no data sources that a rule can be configured on.

* **Parameters rules** - There are no parameters a rule can be configured for.

#### My data source rule for a semantic model failed

**Solution**: Saving data source rules might fail due to one of these reasons:

* Your semantic model contains a function connected to a data source. In such cases, data source rules aren't supported.

* Your data source is using parameters. You can't create a data source rule for a semantic model that uses parameters. Create a parameter rule instead.

#### I can't connect to a semantic model when creating a new semantic model rule

**Cause**: When constructing a semantic model using Power BI Desktop, the connection string can be configured. Later, the semantic model can be published and used by deployment pipelines in Power BI service. When creating the connection in Power BI Desktop, you can specify additional parameters. When specifying the parameters, the semantic model source must be the first parameter listed. If you list any other parameters before the semantic model source, you run into errors in Power BI service. In such cases, when configuring a new semantic model rule, if you point to a semantic model that wasn't configured properly in Power BI Desktop, deployment pipelines can't create the rule.

**Solution**: Format the semantic model connection in Power BI Desktop so that the semantic model source appears in the first row. Then, republish the semantic model.



### Retirement of semantic model support for deployment pipelines
To improve reliability and consistency across pipeline stages, Fabric deployment pipelines is retiring support for semantic models that aren't upgraded to enhanced metadata (Git supports only the Enhanced Metadata format). This change supports strategic improvements in semantic model management, including XMLA read/write and Analysis Services migration, and ensures consistency across environments (see Using enhanced semantic model metadata).

#### What change is Microsoft making to semantic model support in deployment pipelines?
**Solution**: Beginning February 12, 2026, Fabric deployment pipelines retire support for semantic models that aren't upgraded to Enhanced Metadata. Deployment pipelines and Git integration require Enhanced Metadata for improved reliability, consistency, and alignment with ongoing platform investments such as XMLA read/write and Analysis Services migration.

#### Why is this change happening?
**Solution**: Enhanced Metadata provides a consistent, modernized model structure that enables:

- More reliable deployments across environments
- Compatibility with Git (which supports only Enhanced Metadata)
- Improved XMLA read/write experiences
- Future migration paths aligned with Analysis Services
- Greater consistency across the unified Fabric platform


#### Who is impacted?
**Solution**:  Any organization using Fabric deployment pipelines with semantic models still using legacy (non‑enhanced) metadata. This change also applies to Power BI semantic models within Fabric.

#### What happens if we try to deploy models that haven’t been upgraded?
**Solution**: 

- Deployment of legacy metadata models will fail.
- .pbix files opened in the latest Power BI Desktop are automatically upgraded.
- If a report has unapplied query changes or upgrade errors, users will see a warning and must upgrade manually.
- Some legacy queries (especially for SQL Server, Oracle, Teradata, SAP HANA) may not convert cleanly and could generate errors like:
- "Unable to convert an M query in table 'Dimension City' into a native source query."


#### Are there any exceptions?
**Solution**:  Yes. ASLC (Analysis Services Live Connection) semantic models—which use external AS servers—cannot be upgraded because they rely on non‑enhanced metadata. Deployment pipelines will continue to support ASLC models.

#### How can I check whether a semantic model still uses legacy metadata?
**Solution**: 

- **Deployment failure:** If a deployment error says the semantic model wasn't upgraded, it still uses legacy metadata.
- **Workspace check:** In the workspace, hover over Open Semantic Model in the item's menu. If it's grayed out with an "upgrade required" tooltip, the model is likely not using Enhanced Metadata.
 :::image type="content" source="media/troubleshoot-cicd/retire-1.png" alt-text="Screenshot of workspace check." lightbox="media/troubleshoot-cicd/retire-1.png":::

#### What should my organization do to prepare?
**Solution**: 

- Upgrade all source‑stage semantic models to Enhanced Metadata before February 2026.
- Inform helpdesk and internal support teams about the coming change.
- Update internal documentation and workflows to reflect the new requirement.
- Review limitations and troubleshooting steps in the Using enhanced semantic model metadata guidance.


#### How do I convert a legacy semantic model to Enhanced Metadata?
**Recommended method:** Republish via Power BI Desktop

1. Download the model from the ALM source stage.
2. Open it using the latest Power BI Desktop.
3. Save the file—this triggers conversion to Enhanced Metadata.
Republish to Power BI.

**Alternative method:** Convert using XMLA read/write (SSMS)

Using XMLA, update the model:

1. Set `compatibilityLevel` to 1520
2. Add `"defaultPowerBIDataSourceVersion": "powerBI_V3"` inside the "model" object


See [Semantic model connectivity and management with the XMLA endpoint in Power BI](../enterprise/powerbi/service-premium-connect-tools.md) for details.

>[!NOTE]
> Even after a successful conversion, the Open Semantic Model option may remain grayed out. However, deployments will succeed.








## Troubleshooting errors

Use this section to troubleshoot pipeline [rules](deployment-pipelines/create-rules.md) you created. If you don't see a rule error message name, review the [deployment rule limitations](deployment-pipelines/create-rules.md#considerations-and-limitations) and the [supported data sources for dataflow and semantic model rules](deployment-pipelines/create-rules.md#supported-data-sources-for-dataflow-gen1-and-semantic-model-rules), and try to reconfigure the rule.

|Error message |Solution |
|--------------|---------|
|Data source rule can't contain a parameter |Your rule can't be applied because the server name or database name referenced in the rule is controlled by a parameter. To change the server or database name, use a parameter rule or remove the controlling parameter from configured item. |
|Data source execution failure |A rule can't be applied due to a problem retrieving data from the data source. Remove the rule and make sure the semantic model has valid queries. Then try creating the rule again. |
|Rule property no longer exists |Some of the rule properties configured in the rule no longer exist. Refresh the page and configure the rule again.  |
|Illegal value |A value used in the configured rule isn't valid. Validate the rule's values and try configuring the rule again. |
|Multiple data sources aren't supported |A semantic model rule can't be applied due to its data source configuration. Either remove the rule, or rewrite the semantic model queries using standard Power BI Desktop tools. |
|Target semantic model can only be changed by its owner |Your rule will overwrite some semantic models in the destination workspace. You must be the owner of any semantic model that will be overwritten. |  

## Deployment plans

A deployment plan controls the order in which items deploy, and runs actions before or after they deploy. A plan can be attached to Git integration, a deployment pipeline, or the APIs, so a plan problem can surface on any of those surfaces.

For the full list, see [Troubleshoot deployment plans](deployment-plan/deployment-plan-troubleshoot.md).

### My plan isn't in the list when I try to attach it

The picker on each attach surface only lists plans you have access to. Confirm that the deployment plan item type is enabled for your tenant, that the plan is saved, and that you have at least the Contributor role on the workspace that holds the plan. For more information, see [The plan isn't in the picker](deployment-plan/deployment-plan-troubleshoot.md#the-plan-isnt-in-the-picker).

### I can't save my plan

A plan is validated when it's saved, and some problems block the save. The most common are a cycle between deployment groups, a duplicate name, a dependency that names something the plan doesn't contain, and the same item appearing in more than one group.

The canvas prevents most of these while you edit, so you're most likely to meet them when a plan arrives another way, such as through the REST API or a pull from Git. For the full list, see [The plan can't be saved](deployment-plan/deployment-plan-troubleshoot.md#the-plan-cant-be-saved).

### My plan saved, but it shows warnings

Warnings depend on the workspace the plan points at rather than on the plan itself, so they don't block saving or attaching. They usually mean the plan references an item that doesn't exist in the target workspace yet. For more information, see [The plan can be saved, but shows warnings](deployment-plan/deployment-plan-troubleshoot.md#the-plan-can-be-saved-but-shows-warnings).

### The deployment stopped partway through and some items deployed

This is expected behavior. When a deployed item or an action fails, the deployment halts. Whatever already deployed stays in the target workspace, and the items later in the order don't deploy. There's no automatic rollback.

For recovery guidance, see [The deployment stopped partway through](deployment-plan/deployment-plan-troubleshoot.md#the-deployment-stopped-partway-through).

### An action failed the first time I deployed into a new workspace

A deployment carries item definitions. It doesn't carry workspace settings, and neither does a plan. A new workspace, such as a branch-out workspace or a newly created pipeline stage, starts with default settings, so the items deploy correctly and then the first action fails.

Workspace identity, Spark settings, and connections are all workspace-level and must be configured on the target before the first deployment. For more information, see [An action failed because the workspace isn't configured](deployment-plan/deployment-plan-troubleshoot.md#an-action-failed-because-the-workspace-isnt-configured).

### An action failed and I can't tell why from the deployment

An action is a normal Fabric item run, so its failure details live with the item rather than with the plan. The deployment reports an error that identifies the action that failed. Open that item and review its run history.

### A variable reference in my plan couldn't be resolved

Variable resolution is evaluated with your permissions, so a reference can resolve for one user and fail for another. For the meaning of each resolution status, see [Variable reference resolution failures](variable-library/variable-reference-resolution-failure.md).

## Related content

* [Get started with deployment pipelines](deployment-pipelines/get-started-with-deployment-pipelines.md)
* [Assign a workspace to a pipeline stage](deployment-pipelines/assign-pipeline.md)
* [Deployment history](deployment-pipelines/deployment-history.md)
* [Troubleshoot deployment plans](deployment-plan/deployment-plan-troubleshoot.md)
* [Deployment plan permissions](deployment-plan/deployment-plan-permissions.md)
