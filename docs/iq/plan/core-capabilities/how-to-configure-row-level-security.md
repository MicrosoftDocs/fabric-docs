---
title: Row-Level Security (RLS) Behavior in Planning
description: Learn how Row-Level Security (RLS) behaves in planning in Fabric. Understand data access rules, role-based visibility, and key differences from Power BI security models.
ms.date: 12/03/2026
ms.topic: concept-article
ai-usage: ai-assisted
#customer intent: As a user, I want to understand row level security behavior of planning sheets.
---

# Row-level security (RLS) behavior in planning

Row-Level Security (RLS) in planning restricts data access at the row level so that users view, plan on, and write back only the specific slices of enterprise data they are authorized to access. By enforcing security at the semantic model level, RLS eliminates the need to maintain separate planning sheets for different departments, regions, or managers.

## How RLS works in planning

RLS in planning is inherited directly from your underlying Power BI semantic model or data source. Rather than duplicating security rules inside each planning item, planning evaluates your semantic model's DAX filter expressions at query time for every user interaction, ensuring consistent enforcement across views, calculations, data inputs, and writebacks.

* Query-time filtering: Whenever a user opens or interacts with a planning sheet, RLS evaluates their user context and returns only permitted rows.
* Scoped data entry and writeback: Users can enter values only into the cells visible to them, and writeback commits only the rows permitted by their RLS rules.
* Manual and formula row protection: When inserting custom data input or formula rows into a planning sheet, enabling **Bind for cross filter/RLS** ensures security rules automatically apply to manually created rows so users cannot view data outside their scope.
* Static and dynamic patterns: Supports both Static RLS (fixed DAX filters per role, such as `[Region] = "West"`) and Dynamic RLS (filtering dynamically based on the signed-in user's identity via `USERPRINCIPALNAME()`).

## Workspace roles, build permission, and RLS behavior

How a user interacts with a semantic model in planning, both when creating a plan and when viewing an existing plan depends on the following factors:

* Their role in the workspace where the semantic model resides.
* Whether they have build permission on that semantic model.

### Creating and connecting a plan to a semantic model

The following table shows the scenarios where RLS is enforced when you create a plan and connect it to a semantic model.

| Workspace role | RLS Defined | RLS Assigned | Expected behavior |
|---|---|---|---|
| **Plan workspace role:** <br>Admin, Member, or Contributor<br><br>**Semantic Model Access:** <br>Admin, Member, Contributor, or Viewer with Build | Any <br>(No / Yes) | Any <br>(No / Yes) | **Full access:** <br>Can connect to the model; RLS is not enforced (sees all data). |
| **Plan workspace role:** <br>Admin, Member, or Contributor<br><br>**Semantic Model Access:** <br>Viewer without Build | Any <br>(No / Yes) | Any <br>(No / Yes) | **Error:** <br>Missing Build permission (requires at least Read + Build). |
| **Plan workspace role:** <br>Viewer<br><br>**Semantic Model Access:** <br>Viewer without Build | Any <br>(No / Yes) | Any <br>(No / Yes) | **Blocked:** <br>Can't create a plan or edit an existing plan because the user is only a Viewer in the plan workspace. |
| **Plan workspace role:** <br>Viewer<br><br>**Semantic Model Access:** <br>Admin, Member, or Contributor, or Viewer with Build | Any <br>(No / Yes) | Any <br>(No / Yes) | **Full data access:** <br>RLS is not enforced (sees all data); can't create a plan or edit an existing plan because the user is only a Viewer in the plan workspace. |

### Viewing a plan

The following table shows the scenarios where RLS is enforced when you view a plan.

| Workspace role | RLS Defined | RLS Assigned | Expected behavior |
|---|---|---|---|
| **Plan workspace role:** <br>Admin, Member, or Contributor<br><br>**Semantic Model Access:** <br>Admin, Member, Contributor, or Viewer with Build | Any <br>(No / Yes) | Any <br>(No / Yes) | **Full access:** <br>Can connect to the model; RLS is not enforced (sees all data). |
| **Plan workspace role:** <br>Admin, Member, or Contributor<br><br>**Semantic Model Access:** <br>Viewer without Build | No | No | **Full access:** <br>RLS is not enforced (sees all data). |
| **Plan workspace role:** <br>Admin, Member, or Contributor<br><br>**Semantic Model Access:** <br>Viewer without Build | Yes | No | **Error:** <br>Can't access semantic model. |
| **Plan workspace role:** <br>Admin, Member, or Contributor<br><br>**Semantic Model Access:** <br>Viewer without Build | Yes | Yes | **Filtered access:** <br>RLS is enforced (sees only data matching the RLS rule). |
| **Plan workspace role:** <br>Viewer<br><br>**Semantic Model Access:** <br>Admin, Member, Contributor, or Viewer with Build | Any <br>(No / Yes) | Any <br>(No / Yes) | **Read-only, full data:** <br>RLS is not enforced (sees all data). |
| **Plan workspace role:** <br>Viewer<br><br>**Semantic Model Access:** <br>Viewer without Build | No | No | **Read-only, full data:** <br>RLS is not enforced (sees all data). |
| **Plan workspace role:** <br>Viewer<br><br>**Semantic Model Access:** <br>Viewer without Build | Yes | No | **Error:** <br>Can't access semantic model. |
| **Plan workspace role:** <br>Viewer<br><br>**Semantic Model Access:** <br>Viewer without Build | Yes | Yes | **Read-only, filtered data:** <br>RLS is enforced (sees only data matching the RLS rule). |

### Quick takeaways for RLS enforcement

* RLS is bypassed whenever a user is an Admin, Member, or Contributor in the semantic model workspace, has Build permission on the semantic model, or when no RLS is defined.
* RLS is enforced when a Viewer without Build permission on the semantic model reads a plan with RLS defined and assigned.
* Unassigned RLS edge case: When a Viewer without Build reads an RLS-enabled model with no role assigned, access fails.

:::image type="content" source="../media/core-capabilities/how-to-configure-row-level-security/viewer-semantic-model-error.png" alt-text="Screenshot of error when a user tries to access a semantic model without appropriate role permissions." lightbox="../media/core-capabilities/how-to-configure-row-level-security/viewer-semantic-model-error.png":::

## Configure RLS for planning

Configure row-level security on your semantic model first so planning sheets automatically inherit your access rules. Define roles and DAX filters in Power BI Desktop, and test each role before opening the planning item to end users.

1. Open the semantic model and, in the Modeling ribbon, select **Manage roles**.
1. Under the **Roles** section, select **+ New** and define a relevant role name.
1. Under **Tables**, choose the dimension table you want to filter (such as your geography or employee table), so filters propagate automatically to connected fact tables.
1. Define a static or dynamic filter rule. Configure your rule using either the default editor or the DAX editor (select **Switch to DAX editor** for expressions that cannot be built in the dropdown UI):
   * Static rule (fixed slice): Enter a filter expression that evaluates to `TRUE` or `FALSE` for each row—for example, `[Location] = "Germany"` or `[Continent] = "Europe"`.
   * Dynamic rule (user-scoped): Switch to the DAX editor and use `USERPRINCIPALNAME()` (or `USERNAME()`) against a security mapping table—for example, `[UserEmail] = USERPRINCIPALNAME()`

    :::image type="content" source="../media/core-capabilities/how-to-configure-row-level-security/configure-row-level-security-semantic-model.png" alt-text="Screenshot of adding an RLS rule in the semantic model to display data when location equals 'Germany'." lightbox="../media/core-capabilities/how-to-configure-row-level-security/configure-row-level-security-semantic-model.png":::

1. Save the rule and the semantic model, and publish the semantic model to your target Fabric workspace.
1. In your workspace, select **More options (...)** for the semantic model, and select **Security**.
1. Select a role, enter individual email addresses or security groups to assign members, then select **Add** followed by **Save,** to apply the changes.

    :::image type="content" source="../media/core-capabilities/how-to-configure-row-level-security/assign-members-role-fabric.png" alt-text="Screenshot of assigning members to the created role." lightbox="../media/core-capabilities/how-to-configure-row-level-security/assign-members-role-fabric.png":::

1. Create your plan using the semantic model, then validate it as an intended end user for whom RLS is enforced. For example, a user assigned only to the *Germany Finance* role sees only rows related to Germany when RLS applies.

    :::image type="content" source="../media/core-capabilities/how-to-configure-row-level-security/data-row-level-security-enabled.png" alt-text="Screenshot of user seeing data for Germany only as per the RLS rule." lightbox="../media/core-capabilities/how-to-configure-row-level-security/data-row-level-security-enabled.png":::

1. To test or enforce RLS on someone inside the workspace, assign them the Viewer role. Only a workspace Viewer without build permission on the semantic model sees RLS enforcement. The following screenshot shows the same plan viewed by a user who has higher role privileges in the semantic model's workspace. The user sees the full dataset.

    :::image type="content" source="../media/core-capabilities/how-to-configure-row-level-security/row-level-security-all-data-workspace-role.png" alt-text="Screenshot of a user with higher semantic model workspace privileges seeing the full dataset without RLS filtering." lightbox="../media/core-capabilities/how-to-configure-row-level-security/row-level-security-all-data-workspace-role.png":::

## Design and deployment checklist

Before rolling out row-level security to end users, align your semantic model design, role assignments, and testing workflow with how planning evaluates DAX filters. Use the checklist below before publishing.

* Apply filters to dimension tables: Define DAX RLS rules on dimension tables rather than fact tables so filters propagate cleanly across all planning measures.
* Publish, assign, and validate: After creating roles in Power BI Desktop, publish the semantic model, assign users or security groups under **Semantic model settings** > **Security**, and validate each role before sharing the planning item.
