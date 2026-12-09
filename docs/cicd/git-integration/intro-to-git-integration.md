---
title: Overview of Fabric Git integration
description: An introduction to integrating Git version control with the Fabric Application lifecycle management (ALM) tool
ms.reviewer: NimrodShalit
ms.topic: overview
ms.date: 11/24/2026
ms.search.form: Git integration supported items, Introduction to Git integration
#customer intent: As a developer I want to learn about the Git integration feature in Fabric so that my team can collaborate more effectively.
---

# What is Microsoft Fabric Git integration?

This article explains how developers can integrate Git version control with the Fabric Application lifecycle management (ALM) tool.

> [!NOTE]
> Some of the items for Git integration are in preview. For more information, see the list of [supported items](#supported-items).

Git integration in Fabric enables developers to integrate their development processes, tools, and best practices straight into the Fabric platform. It allows developers who are developing in Fabric to:

* Backup and version their work
* Revert to previous stages as needed
* Collaborate with others or work alone using Git branches
* Apply the capabilities of familiar source control tools to manage Fabric items

The integration with source control is on a workspace level. Developers can version items they develop within a workspace in a single process, with full visibility to all their items. The workspace structure, including [subfolders](./git-integration-process.md#folders), is preserved in the Git repository.

For supported Git operations, you can optionally attach a [deployment plan](../deployment-plan/deployment-plan-overview.md) to control deployment order and run action steps.

See the list of [supported items](#supported-items).

* Read up on basic [Git](/devops/develop/git/what-is-git) and [version control](/devops/develop/git/what-is-version-control) concepts.  

* Read more about the [Git integration process](./git-integration-process.md).

* Read about the best way to manage your [Git branches](./manage-branches.md).


## Network security for Git integration
Workspace-level security in Fabric provides granular control over data access and network connectivity by allowing administrators to configure both inbound and outbound protections for individual workspaces. These controls ensure that sensitive data remains within trusted network boundaries, and they integrate with CI/CD tools like Git integration. For more information, see [Network security for continuous integration/continuous deployment](../cicd-security.md).

## Privacy information

Before you enable Git integration, make sure you review the following privacy statements:

* <a href="https://go.microsoft.com/fwlink/?LinkId=521839" target="_blank">Microsoft privacy statement</a>
* [Azure DevOps Services Data protection overview](/azure/devops/organizations/security/data-protection)
* <a href="https://github.com/customer-terms/github-data-protection-agreement" target="_blank">GitHub Data protection agreement</a>

## Supported Git providers

The following Git providers are supported:

* [Azure DevOps](/en-us/azure/devops/user-guide/code-with-git) (cloud-based only)
* [GitHub](https://github.com/) (cloud-based only)
* [GitHub Enterprise](https://github.com/enterprise) (cloud-based only)

## Supported items

The following items currently support Git integration:

* Power BI:

  * [Org app](/power-bi/developer/embedded/org-app-cicd#org-apps-and-git-integration)
  * [Paginated report](/power-bi/paginated-reports/paginated-github-integration) *(preview)*
  * [Report](./source-code-format.md#report-files) (except reports connected to semantic models hosted in [Azure Analysis Services](/azure/analysis-services/analysis-services-overview), [SQL Server Analysis Services](/analysis-services/analysis-services-overview), or reports exported by Power BI Desktop that depend on semantic models hosted in [MyWorkspace](../../admin/portal-workspaces.md#govern-my-workspaces))
  * [Semantic model](./source-code-format.md#semantic-model-files) (except push datasets, live connections to Analysis Services, model v1) *(preview)*

* Data Factory:

  * [Copy Job](../../data-factory/cicd-copy-job.md#git-integration-for-copy-job)
  * [Dataflow gen2](../../data-factory/dataflow-gen2-cicd-and-git-integration.md)
  * [Pipeline](../../data-factory/cicd-pipelines.md)
  * [Mount ADF](../../data-factory/tutorial-bring-azure-data-factory-to-fabric.md)
  * [Airflow](../../data-factory/cicd-apache-airflow-jobs.md#git-integration-for-airflow) *(preview)*
  * [dbt Job](../../data-factory/dbt-job-overview.md)

* Databases:

  * [SQL database](../../database/sql/source-control.md)
  * [Cosmos database](../../database/cosmos-db/how-to-continuous-integration-deployment.md#integrate-with-git)

* Real-Time Intelligence:

  * [Activator](../../real-time-intelligence/git-activator.md)
  * [Eventhouse](../../real-time-intelligence/git-eventhouse-kql-database.md)
  * [Eventstream](../../real-time-intelligence/git-eventstream.md)
  * [KQL database](../../real-time-intelligence/git-eventhouse-kql-database.md)
  * [KQL queryset](../../real-time-intelligence/git-kql-queryset.md)
  * [Real-Time Dashboard](../../real-time-intelligence/git-real-time-dashboard.md)
  * [Maps](../../security/experience-specific-guidance.md#map)
  * [Event Schema Set](../../real-time-hub/automate-event-consumption-rest-api-cicd.md#use-git-integration)
  * [Digital twin builder](../../real-time-intelligence/digital-twin-builder/concept-integrating-fabric.md#lifecycle-management-and-cicd) *(preview)*
  * [Anomaly detection](../../real-time-intelligence/multivariate-anomaly-overview.md) *(preview)*
  * [Operations Agent](../../security/experience-specific-guidance.md#operations-agents) *(preview)*

* Fabric IQ:

  * [Plan](../../iq/plan/resources/cicd-planning.md#configure-git-integration) *(preview)*
  * [Ontology](../../security/experience-specific-guidance.md#ontology) *(preview)*
  * [Graph Model](../../graph/overview.md)
  * [Graph QuerySet](../../graph/overview.md)

* Data Engineering:

  * [Environment](../../data-engineering/environment-git-and-deployment-pipeline.md#integrate-git-for-fabric-environments)
  * [GraphQL](../../data-engineering/graphql-source-control-and-deployment.md#api-for-graphql-git-integration)
  * [Lakehouse](../../data-engineering/lakehouse-git-deployment-pipelines.md#git-integration)
  * [Notebooks](../../data-engineering/notebook-source-control-deployment.md#notebook-git-integration)
  * [Spark Job Definitions](../../data-engineering/spark-job-definition-source-control.md)
  * [User Data Functions](../../data-engineering/user-data-functions/git-and-deployment-pipelines.md#set-up-a-connection)

* Data Science:

  * [Machine learning experiments](../../data-science/machine-learning-artifacts-git-deployment-pipelines.md#machine-learning-experiments-and-models-git-integration) *(preview)*
  * [Machine learning models](../../data-science/machine-learning-artifacts-git-deployment-pipelines.md#machine-learning-experiments-and-models-git-integration) *(preview)*
  * [Data Agents](../../data-science/data-agent-source-control.md#git-integration)

* Data Warehouse:

  * [Warehouse](../../data-warehouse/git-integration.md)

* CI/CD:

  * [Deployment plan](../deployment-plan/deployment-plan-overview.md) *(preview)*
  * [Variable Library](../variable-library/variable-library-cicd.md#variable-libraries-and-git-integration)

* Mirroring:

  * [Mirrored database](../../mirroring/mirrored-database-cicd.md#mirrored-database-git-integration)
  * [Mirrored snowflake](../../mirroring/mirrored-database-cicd.md#mirrored-database-git-integration) *(preview)*
  * Mirrored Azure Databricks Catalog

* Fabric Apps:

  * [Fabric app](../../apps/source-control.md)

* Governance and administration:

  * [Fabric policies](../../governance/fabric-policies-rest-api.md#git-integration-and-cicd-for-fabric-policy-sets) *(preview)*
  * [Workspace monitoring](../../fundamentals/workspace-monitoring-overview.md) *(preview)*

* Industry solutions: Healthcare:

  * [Healthcare](/industry/healthcare/healthcare-data-solutions/application-lifecycle-management) *(preview)*
  * HealthCare Cohort *(preview)*

If the workspace or Git directory has unsupported items, it can still be connected, but the unsupported items are ignored. They aren't saved or synced, but they're not deleted either. They appear in the source control panel but you can't commit or update them.

## Permissions

The actions you can take on a workspace depend on the permissions you have in both the workspace and the Git repo. For a more detailed discussion of permissions, see [Permissions](./git-integration-process.md#permissions).

## Related content

* [Get started with Git integration](./git-get-started.md)
* [Understand the Git integration process](./git-integration-process.md)
* [Attach a deployment plan](../deployment-plan/deployment-plan-attach.md)
