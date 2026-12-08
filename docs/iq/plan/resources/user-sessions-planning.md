---
title: Fabric Planning Session Types and Permissions
description: Fabric Planning sessions use least-privilege access that adjusts as you work. Learn how Viewer, Stakeholder, and Planner sessions differ and when to upgrade.
#customer intent: As a business user, I want to learn what each planning session type lets me do so that I can tell whether I can view, enter data, or build plans in Fabric Planning.
ms.date: 12/05/2026
ms.topic: overview
---

# User sessions and access management in planning

Planning sessions provide a flexible, least-privilege access model for plan items. Instead of assigning fixed permissions, planning automatically adjusts your session based on the actions you perform. With dynamic assignment, you start with the minimum required access and gain more capabilities only when necessary.

Planning in Fabric supports three types of sessions:

* *Viewer*: Has read-only access to consume and analyze plans, reference data, and dashboards. Viewers can explore data, filter information, and compare scenarios without modifying planning data or structures. This session is intended for executives and business users who consume plans, dashboards, and forecasts.
* *Stakeholder*: Can collaborate on plans by entering data and writing back values. Stakeholders can't permanently modify the structure of planning sheets. While they can temporarily customize layouts for analysis, planning doesn't persist these changes, and other users can't see them. This session is intended for business leads who enter data, validate assumptions, and approve plans. Stakeholders can also create and edit data apps and advanced reports.
* *Planner*: Acts as an author and modeler with administrative privileges and can create planning input structures. Planners can manage planning structures, configure business rules, manage writeback destinations, create forecasts and scenarios, and perform advanced planning operations. Planners can create master data, reports, and dashboards. This session is intended for FP\&A teams and analysts who design models, run scenarios, and orchestrate the planning cycle.

> [!NOTE]
> Planning treats creating or editing PowerTable sheets and intelligence sheets as Stakeholder session activities. Planning assigns the Planner persona only when you create or edit planning sheets.

Session permission matrix:

| Workload                                                                          | Viewer | Stakeholder | Planner |
| --------------------------------------------------------------------------------- | ------ | ----------- | ------- |
| **Planning**<br>Budgets, forecasts, scenarios, allocations | Read   | Contribute  | Model   |
| **PowerTable**<br>Reference and master data management     | Read   | Create      | Create  |
| **Intelligence**<br>Reports, dashboards, and analysis      | Read   | Create      | Create  |

## How do planning sessions work?

When you open or create a plan item and have no active session on that capacity, planning starts a Viewer session. The session covers every plan item you use in that tenant and capacity. It runs for 730 hours (30 days and 10 hours). Viewing a plan item once will also start a full 30-day session.

Every session starts as a Viewer session, including when creating a new plan item, and only moves up when the user performs actions that require extra privileges.

Each session automatically expires after 30 days. After the 30-day session expires, a new session begins only when you perform a new action on a plan item. Expired sessions do not auto-renew. Returning to a plan item after expiry starts a new Viewer session.

With this dynamic model, administrators don't need to manually assign roles. However, they can control which users can upgrade to Planner and Stakeholder sessions. To learn more, see [Control session upgrades](#admin-settings-to-control-session-upgrades).

Examples of planning actions and session impact:

| Customer action | Billing consequence |
|---|---|
| Create a plan item with no active session | Starts a Viewer session. Workspace permissions govern who can create the item. |
| Read, filter, or apply a bookmark | Viewer is sufficient. |
| Enter or submit data, comment, approve, or write back | Requires Stakeholder. Fabric upgrades an eligible Viewer. |
| Create or edit a PowerTable or Intelligence sheet | Stakeholder is sufficient. An existing Planner keeps the active Planner session. |
| Create a planning sheet or change its design | Requires Planner, edit rights in that workspace, and upgrade eligibility. |

## Check your current planning session

The planning toolbar shows your assigned session. Select the session indicator to display more information, including the current session type, expiration details, and the capabilities of the current session.

:::image type="content" source="../media/resources/user-sessions-planning/planner-session-toolbar-tag.png" alt-text="Screenshot of a planner session toolbar badge with the capabilities and end time." lightbox="../media/resources/user-sessions-planning/planner-session-toolbar-tag.png":::

## Understanding action types and sessions

To help clarify what you can do based on your session type, actions are divided into read and edit operations.

* Edit actions: Include any data assignment, manipulation, or entry.
* Read operations: Include viewing actions such as filtering, formatting, and sorting.

Required sessions:

 * Create or edit PowerTable and intelligence sheets, or enter data in an existing planning sheet: Stakeholder.
 * Create or edit the design of a planning sheet: Planner.

## How to upgrade your session

You can upgrade sessions only to a higher privilege level:

* Upgrade from a Viewer to a Stakeholder.
* Upgrade from a Stakeholder to a Planner.

Starting Persona: Opening or creating a plan item begins a Viewer session scoped to the unique combination of your tenant, user identity (Microsoft Entra ID), and Fabric capacity.

Upgrading to Stakeholder: Actions such as entering data, commenting, approving, or creating/editing PowerTable and Intelligence sheets map to Stakeholder activities and upgrade a Viewer session to Stakeholder (if allowed).

Upgrading to Planner: Switching to editing mode and creating or editing planning sheets (or performing authoring actions such as adding data input fields or conditional formatting and saving changes) upgrades the session to Planner. Creating or editing PowerTable or Intelligence sheets no longer upgrades a session to Planner.

On an upgrade, the earlier session closes at its elapsed cost, and a new 730-hour session starts at the higher rate.

> [!IMPORTANT]
> Planning doesn't support manual downgrades within an active session.

## Admin settings to control session upgrades

Administrators can control which users can upgrade to **Planner** and **Stakeholder** sessions. They can also configure whether users receive a warning when creating or upgrading a session that could result in capacity oversubscription.

The following tenant settings are available:

* **Users can upgrade to a Planner session**
* **Users can upgrade to a Stakeholder session**
* **Show Oversubscription Warning**

> [!NOTE]
> * **Capacity-level override**: All three settings are configured at the tenant level and can be overridden at the capacity level for individual capacities by using **Delegated Tenant Settings**. This feature allows capacity administrators to apply different plan settings to specific capacities based on their governance and capacity requirements.
>
> * Changes to tenant settings can take up to 30 minutes to take effect.

### Users can upgrade to a Planner persona

Use this setting to manage who can upgrade to a Planner session. Administrators can enable session upgrades for:

* The entire organization – Allows all users to upgrade to Planner sessions.
* Specific security groups – Restricts upgrade access to selected security groups.

:::image type="content" source="../media/resources/user-sessions-planning/users-upgrade-planner-option.png" alt-text="Screenshot of the Users can upgrade to a Planner persona setting with options for the entire organization or specific security groups." lightbox="../media/resources/user-sessions-planning/users-upgrade-planner-option.png":::

### Users can upgrade to a Stakeholder persona

Use this setting to manage who can upgrade to a Stakeholder session. Administrators can enable session upgrades for:

* The entire organization – Allows all users to upgrade to Stakeholder sessions.
* Specific security groups – Restricts upgrade access to selected security groups.

:::image type="content" source="../media/resources/user-sessions-planning/users-upgrade-stakeholder-option.png" alt-text="Screenshot of the Users can upgrade to Stakeholder setting with options for the entire organization or specific security groups." lightbox="../media/resources/user-sessions-planning/users-upgrade-stakeholder-option.png":::

If upgrades are restricted to specific security groups, to upgrade to a Stakeholder session, users must either

* Belong to a security group configured for Stakeholder access, or
* Belong to a security group configured for Planner access.

Users who don't have either type of upgrade access can't create or edit plan items, enter data, write back changes, or collaborate. They can only use existing plan items in reading view.

> [!IMPORTANT]
> Implicit permission inheritance
>
> If the **Users can upgrade to a Planner session** setting is enabled, users can automatically upgrade to a Stakeholder session as well. If you enable Planner access for the entire organization, all users in the organization can also upgrade to a Stakeholder session. Administrators can grant Stakeholder access independently to specific users or security groups.
>
> To guarantee read-only Viewer billing, exclude the security group from both the **Users can upgrade to a Planner session** and **Users can upgrade to a Stakeholder session** tenant settings, and check for any delegated capacity overrides.

### Show oversubscription warning

Use this setting to alert users before an action leads to capacity oversubscription.

A warning message appears before a user creates or upgrades a session that might exceed available capacity, helping them understand the impact before proceeding.

> [!NOTE]
> Users see an oversubscription warning only when this setting is enabled. The oversubscription warning is suppressed when the setting is disabled, even if the action would exceed available capacity.

:::image type="content" source="../media/resources/user-sessions-planning/show-oversubscription-warning-tenant-setting.png" alt-text="Screenshot of the show oversubscription warning tenant setting." lightbox="../media/resources/user-sessions-planning/show-oversubscription-warning-tenant-setting.png":::

## Automatic upgrades and oversubscription prompts

When your capacity has sufficient resources, session upgrades occur automatically without a confirmation prompt, and the session indicator in the toolbar updates to the new session type. This streamlines workflows on properly sized capacities by preventing repetitive confirmation dialogs during routine editing. Control comes from the [tenant upgrade controls](#admin-settings-to-control-session-upgrades), which set who can become a Stakeholder or a Planner at all.

The warning is intended for capacities that are close to full. When an admin has turned on the **Show Oversubscription Warning** tenant setting and a new or upgraded session is likely to oversubscribe the capacity, planning shows the *Upgrade required to proceed* notification.

It warns that the capacity may exceed its limit, names the current session, says what the new one allows, and states that the upgrade is active for 30 days and may add charges. **Go Back** keeps the current session.

**Viewer-to-Stakeholder upgrades:** When the oversubscription warning setting is enabled, and capacity is nearly full, the upgrade notification appears before data entry, comments, or approvals in reading view, and before building PowerTable or intelligence sheets.

:::image type="content" source="../media/resources/user-sessions-planning/viewer-upgrade-to-stakeholder-dialog.png" alt-text="Screenshot of the upgrade notification from viewer to stakeholder." lightbox="../media/resources/user-sessions-planning/viewer-upgrade-to-stakeholder-dialog.png":::

**Planner upgrades:** Under the same conditions, the notification is shown when a user switches to edit mode to create or change a planning sheet.

> [!TIP]
> To avoid starting a new 30-day Planner session for a minor model change, select **Go Back** on the upgrade prompt and ask a teammate who already has an active Planner session to make the update instead.

:::image type="content" source="../media/resources/user-sessions-planning/stakeholder-upgrade-to-planner-dialog.png" alt-text="Screenshot of the upgrade notification from stakeholder to planner." lightbox="../media/resources/user-sessions-planning/stakeholder-upgrade-to-planner-dialog.png":::

## How Fabric workspace roles relate to session types

Fabric workspace roles and planning sessions are independent and serve different purposes. Fabric workspace roles determine your ability to access and manage workspace items. The workspace role decides what someone *can* do. What they actually do decides the session type.

| Fabric workspace role | Fabric planning mode | Viewer | Stakeholder | Planner |
|---|---|:---:|:---:|:---:|
| **Viewer**<br>For collaborators who read plans, enter data, approve changes, and add comments | **Reading view only**<br>Can enter numbers, comment, approve, and write back. Can't author planning sheets. | ✅ | ✅ | ❌ |
| **Contributor, Member, or Admin**<br>For authors and modelers who create plan items, design planning sheets, and configure models | **Reading view and edit mode**<br>Can author PowerTable, intelligence and planning sheets in edit mode. | ✅ | ✅ | ✅ |

A workspace Viewer has read-only access to the workspace and can't create new plans there. Within an existing plan item, they can upgrade to a Stakeholder session to enter data, write back changes, comment, and create PowerTable or intelligence sheets, subject to tenant upgrade settings. A workspace viewer can't upgrade to a Planner session in that workspace.

### Cross-workspace sessions

A workspace Viewer can't author a planning sheet in that workspace, although they can upgrade to a Stakeholder session to enter data, add comments, write back, or approve changes. If the same user is a Member, Contributor, or Admin in a second workspace on the same capacity, they can author plans and create planning sheets there. The resulting Planner session covers their activity across both workspaces, while their read-only permissions in the first workspace remain unchanged.

### How workspace roles and tenant settings work together

Fabric workspace roles and tenant settings for planning control different aspects of access:

* **Workspace roles** determine whether you can access and manage plan items in the workspace. For example, a user with the Viewer workspace role has read-only access to workspace items and can't edit a plan item.
* **Plan tenant settings** determine which users can upgrade to Planner or Stakeholder sessions. These settings don't grant workspace permissions.

For example, if a user has the Viewer workspace role and belongs to a security group that is allowed to upgrade to a Planner session, the user can upgrade to a Planner session when the required action is performed. However, the Planner session doesn't change the user's workspace role. The user can't edit a plan item unless their workspace permissions allow them to do so.

Similarly, allowing Stakeholder session upgrades doesn't grant a user access to a plan item that they can't access through their workspace permissions.

To perform a planning action, both the user's workspace permissions and the planning session must allow the action.

## Capabilities by session

### Formatting and layout

| Capability | Planner | Stakeholder | Viewer |
|---|---|---|---|
| Change the layout | ✅ | ✅ | ✅ |
| Sort, search, filter, rank, and bookmark planning sheets | ✅ | ✅ | ✅ |
| Promote bookmark to public | ✅ | | |
| Enable totals and subtotals | ✅ | ✅ | ✅ |
| Number formatting—convert to percentage, change scaling, and adjust decimal places | ✅ | ✅ | ✅ |
| Change the font style | ✅ | ✅ | ✅ |
| Change value alignment in cells | ✅ | ✅ | ✅ |
| Enable the ruler | ✅ | ✅ | ✅ |
| Configure conditional formatting | ✅ | | |
| Apply semantic formatting | ✅ | | |
| Undo/redo and reset formats, values, notes, header order, and row order | ✅ | | |
| Pivot data | ✅ | ✅ | |
| Add language translations | ✅ | | |
| Add page breaks and enable row highlights, gridlines, and table outline | ✅ | | |

### Data input, forecasting, and what-if analysis

| Capability | Planner | Stakeholder | Viewer |
|---|---|---|---|
| Insert rows | ✅ | ✅ | |
| Insert calculated and data input columns | ✅ | | |
| Enter values and distribute them to lower levels in the dimensional hierarchy | ✅ | ✅ | |
| Bulk edit values | ✅ | ✅ | |
| Extend time for data input fields | ✅ | | |
| Create and manage forecasts | ✅ | | |
| Close forecast periods, reforecast, and distribute deficits | ✅ | | |
| Insert simulation measures | ✅ | ✅ | |
| Create scenarios, update settings, copy to base, bulk edit, select input method, and pivot | ✅ | ✅ | |
| Compare scenarios | ✅ | ✅ | ✅ |
| Use Optimizer | ✅ | ✅ | |
| Use model builder | ✅ | | |
| Create locking, distribution, and min/max rules | ✅ | | |

### Writeback and export

| Capability | Planner | Stakeholder | Viewer |
|---|---|---|---|
| Export plans to Excel or PDF files | ✅ | ✅ | |
| Add and manage destinations | ✅ | | |
| Write back and save planning data | ✅ | ✅ | |
| Enable autowriteback | ✅ | | |
| Select the writeback type, create writeback filters, and rename columns | ✅ | | |
| View writeback logs | ✅ | ✅ | |
| Export writeback logs | ✅ | | |
| Writeback scenarios and view logs | ✅ | ✅ | |
| Add destination to writeback scenarios | ✅ | | |

### Commenting and collaboration

| Capability | Planner | Stakeholder | Viewer |
|---|---|---|---|
| Add notes | ✅ | ✅ | |
| Add and assign comments, tag users, and enable the comments column | ✅ | ✅ | |
| Add report-level comments | ✅ | ✅ | |
| Edit comments settings | ✅ | | |
| Enable the comments pane to view all comments | ✅ | ✅ | |

### Build planning models

| Capability | Planner | Stakeholder | Viewer |
|---|---|---|---|
| Connect the planning workspace directly to enterprise semantic models in Power BI/Fabric | ✅ |✅ | |
| Browse the organizational semantic model catalog (metadata) natively within the planning interface | ✅ |✅| |
| Create planning sheets | ✅ | | |
| Create PowerTable, and intelligence sheets | ✅ | ✅ | |
| Visualize planning sheets with Intelligence | ✅ | | |
| Import and save data from internal sources such as Planning and PowerTable sheets, as well as external sources such as CSV, Excel, and JSON | ✅ | ✅ | |

### PowerTable

> [!NOTE]
> PowerTable actions require at most a Stakeholder session and don't trigger a Planner upgrade. An existing Planner session remains active, including when the plan item contains only PowerTable sheets.

| Capability | Stakeholder | Viewer |
|------------|:-----------:|:------:|
| Browse reference data and PowerTable grids. | ✅ | ✅ |
| Build and edit no-code reference data apps. | ✅ |  |
| Integrate multilevel approval workflows. | ✅ |  |
| Configure event-driven automation. | ✅ |  |
| Control row and column access permissions. | ✅ |  |
| Integrate with planning and intelligence. | ✅ |  |
| Export tables | ✅ |  |
| Participate in approval workflows. | ✅ |  |
| Fill data collection forms. | ✅ |  |
| Update status and contribute project and time entries. | ✅ |  |

### Intelligence

> [!NOTE]
> For plan items that contain only intelligence sheets, only the Stakeholder and Viewer roles are available.

| Capability | Stakeholder | Viewer |
|------------|:-----------:|:------:|
| View intelligence sheets in read-only mode. | ✅ | ✅ |
| Build and edit dashboards and reports. | ✅ |  |
| Perform ad-hoc analysis. | ✅ |  |
| Use more than 100 chart types in dashboards. | ✅ |  |
| Run plan vs. actual variances. | ✅ |  |
| Use annotations. | ✅ |  |
| Apply report level filters from the filter side pane     | ✅ | ✅ |
| Apply report level bookmarks from the bookmark side pane | ✅ | ✅ |
| Export visuals to Excel PDF, or CSV files                | ✅ | |
| Writeback reports                                        | ✅ | |

## FAQs

#### Can I share sessions across capacities?

No. Each capacity evaluates sessions independently.

#### Can I downgrade sessions?

No, planning doesn't support downgrades. You can only upgrade sessions to higher privilege levels; however, your assigned session automatically expires after 30 days.

#### What happens when my session expires?

Sessions automatically expire after 730 hours (30 days and 10 hours) and do not auto-renew. A new Viewer session starts only when you open, create, or interact with a plan item on that capacity again, covering all plan items you use within that tenant and capacity.

#### Does closing my browser start a new session?

No. Closing your browser, signing out, or remaining inactive does not end an active session, it continues running until its 30-day (730-hour) window expires. For example, a budget owner might approve one number and sign out. The approval can start a full Stakeholder window, while an abandoned upgrade leaves the Viewer session in place.

#### Does opening multiple plan items start a new session?

Opening multiple plan items (for example, 10 different plans) across workspaces on the same capacity shares that single active session rather than starting new ones.

#### Do planning sessions affect Fabric workspace permissions?

No. Planning sessions and Fabric workspace roles are independent security models that Fabric evaluates separately.
