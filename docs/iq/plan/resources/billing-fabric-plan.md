---
title: Planning in Fabric Billing and Pricing Model
description: The Billing Model for Planning in Fabric uses an active-session, capacity-based pricing model that aligns costs with actual usage. Learn how role-based and session billing work.
ms.date: 09/11/2026
ms.topic: concept-article
---

# Billing and usage for planning in Fabric

Planning in Fabric uses a rolling session-based pricing model where you pay for active 30-day user sessions rather than fixed per-user licenses.

Key benefits include:

* Pay only for active user sessions.
* Allow occasional users, such as budget reviewers and approvers, to participate without purchasing dedicated licenses.
* Share unused capacity with other Microsoft Fabric workloads.
* Use eligible Microsoft Azure Consumption Commitment (MACC) credits for Fabric capacity.
* Avoid license commitment and administration.

## User sessions in planning

Planning in Fabric defines three types of sessions with different capabilities and capacity consumption.

* **Planner**: Builds and manages planning models, configures business rules, and authors planning sheets.
* **Stakeholder**: Enters and approves data, collaborates with business users, creates scenarios, builds reports and dashboards, performs analysis, and manages reference data applications.
* **Viewer**: Accesses plan items, dashboards, and reports in read-only mode with support for filtering, sorting, and bookmarks.

For more information, see [Sessions in Fabric planning](../overview-roles.md).

## Billing meters and rates

Capacity consumption depends on the user's assigned session type over a 30-day period. Once a session starts, it is billed as a background job for 30 days. Sessions run 24/7, and consumption accrues overnight.

> [!IMPORTANT]
> Paid Capacity Overage (3× PAYG, on by default for newly created capacities) applies to sessions in planning.

| Session type                                                  | 30 day consumption rate |
| ------------------------------------------------------------- | ----------------------- |
| <p>Planner</p><p>FP\&A analysts, modelers, administrators</p> | 847 CU-hour             |
| <p>Stakeholder</p><p>Business users, reviewers, approvers</p> | 168 CU-hour             |
| <p>Viewer</p><p>Executives and report consumers</p>           | 37 CU-hour              |

> [!NOTE]
> The CU-hours in the table are rounded from 846.8, 167.9, and 36.5 for each session type.

When a user upgrades their persona mid-session, the active session closes, prorated strictly for the hours used, and a brand-new 730-hour (30-day) session immediately begins at the higher tier. The following example shows how consumption is calculated for mid-session upgrades.

| Stage | Session Tier | Active Duration | Hourly Rate | Total CU-Hours Consumed |
|---|---|---|---|---|
| <p>Stage 1</p> | Viewer | 4 days (96 hours) | 0.05 CU (36.50 CU-hours per full 730-hour session) | 96 × 0.05 = 4.80 CU-hours |
| <p>Stage 2</p> | Stakeholder | 10 days (240 hours) | 0.23 CU (167.90 CU-hours per full 730-hour session) | 240 × 0.23 = 55.20 CU-hours |
| <p>Stage 3</p> | Planner | 30 days (730 hours) | 1.16 CU (846.80 CU-hours per full 730-hour session) | 730 × 1.16 = 846.80 CU-hours |

Use the [Fabric Planning Capacity Estimator](https://community.fabricplan.com/capacity-pricing/) to estimate capacity requirements for your deployment.

### Billing impact when pausing or resuming a capacity

Pausing or deleting a capacity settles its remaining active-session consumption. The session clock continues to run during a pause when access is blocked, and reserved capacity charges also continue where applicable. Prepaid time converts to the higher type on a later upgrade and is calculated using the formula:

`remaining time × current rate ÷ new rate`

The following example shows how capacity is consumed during a pause:

| Event | Billing impact |
|---|---|
| Pause after 240 hours as Viewer | 490 hours remain.<br><br>The settlement is 490 × 0.05 CU = 24.5 CU-hours. |
| Resume at hour 360 | 370 hours remain.<br><br>Prepaid value is 370 × 0.05 = 18.5 CU-hours. |
| Upgrade to Stakeholder on resume | 18.5 ÷ 0.23 CU gives about 80.4 Stakeholder hours. |
| Upgrade to Planner on resume | 18.5 ÷ 1.16 CU gives about 16 Planner hours.<br><br>A fresh 730-hour Planner session starts in this example. |

### Billing for automation jobs and connected planning

PowerTable automations streamline workflows by automatically creating, updating, or deleting records in response to user actions, form submissions, and business events.

Connected planning links multiple planning sheets or connects planning sheets directly with intelligence dashboards and reports.

Automation jobs and connected planning workloads consume capacity independently of user sessions. Account for job-based CU consumption and extra capacity for Microsoft Fabric workloads outside planning in Fabric.

Automation jobs in PowerTable that cascade updates across two or more tables and connected planning that updates two or more sheets are considered jobs and billed independently of user sessions.

* Each successful job consumes **2 CU,** incurring a one-time charge of 2 CU per job. Estimate its value by multiplying the applicable CU-hour price by two.
* Failed jobs don't incur any job charges.
* Job billing applies regardless of the user's session type.
* Job consumption is spread over the following 24 hours for capacity reporting.

For more information, see [PowerTable automation](../powertable-concept-automation.md) and [connected planning in Infobridge](../infobridge-concept-connected-planning.md).

### Capacity action session and billing impact

The following table lists the impact of capacity lifecycle actions on planning sessions:

| Capacity action | Session impact |
|---|---|
| Scale up or down in place | Preserves active sessions without starting new ones. |
| Move workspace to another capacity | Starts a new session on the target capacity upon the next interaction, while the original session continues running until expiry. |
| Pause or delete capacity | Immediately bills all remaining CU-hours for active sessions on that capacity. |
| Trial-to-paid transition | Starts a fresh 30-day session upon a user's first planning interaction on the paid capacity. |

## How active sessions work

* **Trigger**: A Viewer session starts when a user opens, creates, or edits a planning item on a capacity that doesn't have any active sessions. External B2B guests, Org Apps, and direct shares start sessions (tied to Entra ID + capacity), while Service Principals, Public APIs, and Deployment Pipelines do not.
* **Duration**: Once active, a session lasts 730 hours (30 days and 10 hours). Sessions don't auto-renew after expiry.
* **Scope**: Sessions are tracked per unique combination of tenant + user (Microsoft Entra ID) + capacity. All the plan items on the same capacity use the same session. Because sessions are scoped to User + Capacity, a workspace Viewer in Workspace A who holds Contributor/Member/Admin in Workspace B on the same capacity can still reach Planner via Workspace B.
* **Session type changes**: Upgrading a session closes the existing session, counts only the hours used, and starts billing at the higher tier.

## Additional capacity usage

Microsoft Fabric services outside Fabric planning, such as Fabric SQL, OneLake, Power BI XMLA operations, and other native Fabric workloads, consume capacity separately.

Event Triggers in planning (pipelines, notebooks, refreshes, stored procedures) are not PowerTable automation jobs; they meter under their own Fabric workloads. To learn more about event triggers, see [Automate processes with event triggers](../planning-writeback/planning-how-to-configure-event-triggers.md).

Reserve extra capacity to support these workloads. Consider an estimated **30% capacity buffer**, although actual usage varies by deployment. The recommended 30% buffer covers supporting compute. Fabric services outside planning, such as OneLake and Fabric SQL storage, are billed on their own meters.

Copilot/AI meters separately.

## Supported capacities and regions

Planning in Fabric is supported on Microsoft Fabric (F) SKUs and Power BI Premium (P) SKUs across all Fabric regions. It isn't supported on Power BI Embedded (A) SKUs or Premium Per User (PPU) workspaces. Below F64, only people who build and modify semantic models need Power BI Pro to work in Fabric Planning.

#### 3 ways to buy capacity:

| Capacity type | Details |
|---|---|
| **Pay-as-you-go capacity**<br>No commitment | Billed for the time the capacity runs. Scale when you need to. |
| **Reserved capacity**<br>Lowest rate | About 41% below pay-as-you-go, on an annual or multi-year term. Best for steady, predictable use. |
| **F0 serverless capacity**<br>Preview · Coming soon | No capacity to buy or size up front. Fabric Planning sessions and automation jobs cost 1.5x the pay-as-you-go price, about $0.27 per CU-hour. Best for surges, pilots and occasional use. |

## Billing on an F0 capacity SKU

When using an F0 capacity, capacity consumption is billed at 1.5x the base CU-hours assigned to each session type (Planner, Stakeholder, or Viewer). For example, a full Stakeholder session represents 167.9 × 1.5 = 251.85 CU-hours on F0.

F0 applies the 1.5× pay-as-you-go multiplier to all three session types and to successful jobs (PowerTable automation and connected planning). Use the regional pay-as-you-go price without a reservation discount.

## Capacity sizing for planning in Fabric

To see how sizing works in practice, start with a team of 10 Planners and 90 Stakeholders running about 500 automation/connected planning jobs each month.

| Step | Calculation |
|---|---|
| **Count active sessions**<br>Users active in a 30-day window, each at the highest session type they reach:<br>Planners × 1.16 + Stakeholders × 0.23 + Viewers × 0.05 | <br>10 × 1.16 + 90 × 0.23 = 32.3 CU |
| **Add automation and connected planning jobs**<br>Successful jobs in a month × 2 ÷ 730 | 500 × 2 ÷ 730 = 1.4 CU |
| **Add 30% for supporting Fabric workloads**<br>For SQL database, OneLake, and XMLA operations | (32.3 + 1.4) + 30% of (32.3 + 1.4) = 43.8 CU |
| **Select the F SKU**<br>The smallest SKU that keeps this consumption under 75%, or under 50% if it's shared and F 32 or smaller | <br>43.8 ÷ 64 = 68% of an F 64 |

> [!NOTE]
> The 30% buffer is a budgeting estimate for supporting Fabric workloads rather than reserved spare capacity. Adjust it based on your actual Microsoft Fabric Capacity Metrics data, and evaluate SKU sizing separately using the 75% headroom threshold (or 50% on a shared F32 or smaller).

## Understanding capacity-level billing reports

To understand planning consumption and charges, review the data at the capacity level, as this is the level at which billing is calculated and reported.

* “Planning” is a capacity-level reporting label - the workspace name "Planning" shown in the billing data doesn't represent an actual workspace created in your tenant. The reported numbers reflect billed Planner, Stakeholder, and Viewer sessions. To support capacity-level reporting, the workspace and artifact fields are populated with the value "Planning". These fields shouldn't be interpreted as actual workspace or artifact names.
* Active sessions draw capacity overnight and on weekends. Successful jobs appear over the following 24 hours.
* Match capacity, date range, and the four Azure meters for Viewer Sessions, Stakeholder Sessions, Planner Sessions, and Automated Jobs.
* Divide CU-seconds by 3,600. A reading of 6.45 million CU-seconds is about 1,792 CU-hours. One Planner session is about 100,000 CU(s) a day.

For more information about tenant upgrade settings, see [Admin settings to control session upgrades](https://docs.fabricplan.com/resources/roles-in-fabric-plan.md#admin-settings-to-control-session-upgrades).

## Best practices for capacity optimization

Combining reserved capacity, pay-as-you-go scaling, and separate capacities for surges or pilots helps control costs while keeping planning sessions predictable.

* **Lock in steady pricing with reservations**: A capacity reservation's discount often outweighs unused off-season capacity, and spare capacity units can support other ad-hoc Microsoft Fabric workloads.
* **Reserve a baseline and scale for peaks**: Keep planning on a reserved capacity for steady baseline usage, then scale up in place during budget season so added units bill at pay-as-you-go rates only while scaled up.
* **Use pay-as-you-go or F0 for surges and pilots**: Run occasional teams, pilots, or off-peak surges on pay-as-you-go capacity—or on F0 where applicable—and keep each user's planning activity on a single capacity when possible so they don't start separate sessions on multiple capacities.
* **Reserve for workloads running over seven months a year**: Because a 1-year reservation costs roughly the same as 7.1 months of pay-as-you-go usage, reserve capacity for workloads you plan to run for more than about seven months annually.
* **Give planning its own capacity:** Don’t share the capacity with other heavy Fabric workloads. If you must, keep sessions under 50% on a shared F32 or smaller. Consolidate planning workspaces as each capacity starts its own session.
* **Assign session types by need:** Contributor, Member, or Admin for builders; Viewer for readers and for data entry, comments, and approvals. Use tenant upgrade controls to set who can upgrade, and turn on the oversubscription warning.
* **Design for Stakeholders:** PowerTable and intelligence authoring is Stakeholder work. Keep planning-sheet authoring to a small modeling team.
* **Size on active people, not headcount:** Count who will open a plan item in the same 30-day window, once each, at the highest thing they’ll do.
* **Budget 30%, then hold the load under 75%:** The 30% is real Fabric work. Keep the total under 75% of a dedicated capacity, or 50% on a shared F32 or smaller.
* **Reserve the base:** Reserve the capacity you always need, and scale up in place, or add a pay-as-you-go capacity, for budget season.
* **Scale up in place; never move mid-cycle**. Moving a workspace starts new sessions, and pausing bills the remainder at once. Change SKUs at cycle boundaries.
* **Watch the 30-day clock**. Plan go-lives, pilots, and clean-ups so sessions expire naturally.
* **Monitor and alert**. Use the Capacity Metrics app with Experience set to Planning, capacity alerts and surge protection, and fix failing jobs even though they’re free.

## FAQs

#### **Why do sessions contribute to paid overage costs?**

Sessions consume capacity resources just like any other workload. Fabric capacity overage pays for usage above the SKU instead of throttling, at three times the pay-as-you-go rate on its own meter. When session activity exceeds available capacity, it can contribute to paid overage consumption, billed at 3x the standard pay-as-you-go rate. Paid overage is enabled by default on new capacities.

To avoid unexpected overage charges:

* Review the [Tenant upgrade settings](../overview-roles.md#admin-settings-to-control-session-upgrades) to determine whether users can upgrade to Stakeholder or Planner sessions.
* Monitor capacity utilization and pay attention to oversubscription warnings, which indicate that workload demand is approaching or exceeding available capacity.
* Consider scaling the capacity or adjusting usage patterns if oversubscription warnings occur frequently.

To learn more about overage, see [Capacity overage overview](../../../enterprise/capacity-overage-overview.md).

#### Does planning work on a Fabric trial?

Yes. Use the trial capacity to measure your real session mix before you buy. When you move the workspace to a paid capacity, each person starts a new session there at first engagement.

#### How long does a session last?

Each session runs for a rolling window of 730 hours, equivalent to 30 days and 10 hours. Any planning users under the same tenant and capacity, returning within the 30-day period will not start a new session.

#### Can you stop a session before 30 days?

No. After a session starts, it remains active for the full 30 days, and you can't end it manually. If you upgrade your persona during that window, the previous session closes, billing only for the hours used, and a new session starts at the higher tier.

#### What happens when a session ends?

When the 30-day period expires, sessions do not auto-renew. Creating or opening a plan item after expiry starts a new Viewer session. If you do not engage again after expiry, a new session does not start.

#### What if your persona changes mid-session?

You can upgrade your persona (for example, from Viewer to Stakeholder or from Stakeholder to Planner), but you can't downgrade within an active session. When you upgrade, the current session closes, counting only the hours used, and a new 730-hour session starts at the higher type.

#### What if I work across multiple capacities?

Each unique combination of tenant, user, and capacity creates a separate session that's billed independently. If you work across two capacities, you have two active sessions.

#### What if multiple workspaces share the same capacity?

If you assign the same capacity to multiple workspaces, you're billed at the highest tier active across all workspaces under that capacity. Billing is calculated using the combination of Tenant ID, Capacity ID, User ID, and Session Type. A single user session can involve activity across multiple workspaces and artifacts, so the billing records aren't attributed to a specific workspace.

#### What if I move the workspace to another capacity?

Moving a workspace to another capacity, including from a trial to a paid capacity, starts a new session for each person when they first interact with a planning item.

#### How does moving a workspace to another capacity differ from resizing a capacity?

* Resizing the same capacity: Scaling your existing capacity up or down (for example, from F4 to F8) keeps the same capacity ID, so active user sessions remain intact without starting a new session.
* Moving to a different capacity: Reassigning a workspace to a different capacity changes the capacity ID. Any subsequent planning activity on the new capacity starts a new 30-day session for that user, while their original session on the previous capacity continues running until it expires.

#### Are automation jobs in PowerTable billed separately?

Yes. Automation jobs are billed at a fixed amount of 2 CU per completed job and charged once per job, regardless of whether a Planner, Stakeholder, or Viewer ran the job. Only successful jobs are billed. Failed jobs aren't charged.

#### What happens if a planning item is deleted mid-session?

Active sessions continue to run and are billed through to the end of the 30 days, even if the planning item is deleted.

#### What if the capacity runs out of credits before the session ends?

Sessions continue to be recorded even if the capacity is exhausted through other workloads. Credits aren't reserved exclusively for Fabric planning; billing continues periodically.

#### What if too many users are assigned to a small-capacity SKU?

If the number of active sessions exceeds what the SKU supports, you overcommit the SKU. This condition is particularly relevant for smaller SKUs such as F2 and F4, as well as for capacities shared with other Fabric workloads. You might need to dynamically control the number of users assigned to a capacity to avoid overcommitting the SKU.

## Related content

[On-demand billing in Microsoft Fabric ](../../../enterprise/on-demand-billing.md)

