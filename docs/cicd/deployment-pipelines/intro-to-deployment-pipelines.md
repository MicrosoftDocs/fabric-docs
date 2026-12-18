---
title: Overview of Fabric deployment pipelines
description: An introduction to deployment pipelines in the Fabric Application lifecycle management (ALM) tool. Learn which items can be deployed, the structure of a pipeline, and how to pair items.
ms.topic: overview
ms.date: 11/24/2026
ai-usage: ai-assisted
ms.search.form: Create deployment pipeline, View deployment pipeline, Introduction to Deployment pipelines
#customer intent: As a developer, I want to learn about deployment pipelines in the Fabric service so that I can manage my development process efficiently.
---

# Introduction to deployment pipelines

> [!NOTE]
> The articles in this section describe how to deploy content to your app. For version control, see the [Git integration](../git-integration/intro-to-git-integration.md) documentation.

Fabric's deployment pipelines tool provides content creators with a production environment where they can collaborate with others to manage the lifecycle of organizational content. Deployment pipelines enable creators to develop and test content in the service before it reaches the users. See the full list of [Supported item types](#supported-items) that you can deploy.

For deployments that require an explicit item order or actions before or after an item deploys, you can attach an optional [deployment plan](../deployment-plan/deployment-plan-overview.md). The items you select remain the deployment scope, while the plan adds order and actions to the deployment process.

> [!NOTE]
>
> * The new Deployment pipeline user interface is currently in **preview**. To turn on or use the new UI, see [Begin using the new UI](./deployment-pipelines-new-ui.md#begin-using-the-new-ui).
> * Some of the items for deployment pipelines are in preview. For more information, see the list of [supported items](#supported-items).

## Learn to use deployment pipelines

You can learn how to use the deployment pipelines tool by following these links.

* [Create and manage a deployment pipeline](/training/modules/power-bi-deployment-pipelines) - A Learn module that walks you through the entire process of creating a deployment pipeline.

* [Get started with deployment pipelines](./get-started-with-deployment-pipelines.md) - An article that explains how to create a pipeline and perform key functions such as deployment, comparing content in different stages, and creating deployment rules.

* [What is a deployment plan?](../deployment-plan/deployment-plan-overview.md) - An overview of how a plan controls deployment order and runs actions.

* [Deploy with a deployment plan](./deploy-content.md#deploy-with-a-deployment-plan-preview) - Instructions for attaching a plan in the deployment dialog.

## Supported items

When you deploy content from one pipeline stage to another, the copied content can contain the following items:

>[!IMPORTANT]
>Beginning February 12, 2026, Fabric deployment pipelines retire support for semantic models that aren't upgraded to Enhanced Metadata. For more information, see [Retirement of semantic model support for deployment pipelines](../troubleshoot-cicd.md#retirement-of-semantic-model-support-for-deployment-pipelines).

* Power BI:

  * Dashboard *(preview)*
  * Dataflow *(preview)*
  * [Org app](/power-bi/developer/embedded/org-app-cicd#org-apps-in-deployment-pipelines)
  * [Paginated report](/power-bi/paginated-reports/paginated-reports-report-builder-power-bi#use-deployment-pipelines-with-paginated-reports) *(preview)*
  * [Report](/power-bi/create-reports/tutorial-end-to-end-power-bi#phase-5-publish-the-report-to-the-power-bi-service) (based on supported semantic models)
  * Semantic model (that originates from a .pbix file and isn't a PUSH dataset) *(preview)*

* Data Factory:

  * [Copy Job](../../data-factory/cicd-copy-job.md#deployment-pipelines-for-git)
  * [Dataflows gen2](../../data-factory/dataflow-gen2-cicd-and-git-integration.md)
  * [Pipeline](../../data-factory/cicd-pipelines.md#get-started-with-deployment-pipelines-for-git)
  * [Mount ADF](../../data-factory/tutorial-bring-azure-data-factory-to-fabric.md)
  * [Airflow](../../data-factory/cicd-apache-airflow-jobs.md#deployment-pipelines) *(preview)*
  * [dbt Job](../../data-factory/simplify-cicd-for-dbt-jobs.md)

* Databases:

  * [SQL database](../../database/sql/deployment-pipelines.md)
  * [Cosmos database](../../database/cosmos-db/how-to-continuous-integration-deployment.md#configure-deployment-pipeline)

* Real-Time Intelligence:

  * [Activator](../../real-time-intelligence/git-deployment-pipelines.md#deployment-pipelines)
  * [Eventhouse](../../real-time-intelligence/git-deployment-pipelines.md#deployment-pipelines)
  * [Eventstream](../../real-time-intelligence/event-streams/eventstream-cicd.md#deploy-eventstream-items-from-one-stage-to-another)
  * [KQL database](../../real-time-intelligence/git-deployment-pipelines.md#deployment-pipelines)
  * [KQL queryset](../../real-time-intelligence/git-deployment-pipelines.md#deployment-pipelines)
  * [Real-Time Dashboard](../../real-time-intelligence/git-deployment-pipelines.md#deployment-pipelines)
  * [Maps](../../real-time-intelligence/map/about-fabric-maps.md)
  * [Event Schema Set](../../real-time-hub/automate-event-consumption-rest-api-cicd.md#use-deployment-pipelines)
  * [Digital twin builder](../../real-time-intelligence/digital-twin-builder/concept-integrating-fabric.md#lifecycle-management-and-cicd) *(preview)*
  * [Anomaly detection](../../real-time-intelligence/multivariate-anomaly-overview.md) *(preview)*
  * [Operations Agent](../../data-factory/operations-agent-for-pipelines.md) *(preview)*

* Fabric IQ:

  * [Plan](../../iq/plan/resources/cicd-planning.md#deploy-planning-items-to-other-workspaces) *(preview)*
  * [Ontology](../../iq/ontology/overview.md) *(preview)*
  * [Graph Model](../../graph/overview.md)
  * [Graph QuerySet](../../graph/overview.md)

* Data Engineering:

  * [Environment](../../data-engineering/environment-git-and-deployment-pipeline.md#set-up-a-deployment-pipeline-for-an-environment)
  * [GraphQL](../../data-engineering/graphql-source-control-and-deployment.md#api-for-graphql-in-deployment-pipeline)
  * [Lakehouse](../../data-engineering/lakehouse-git-deployment-pipelines.md#deployment-pipelines)
  * [Notebook](../../data-engineering/notebook-source-control-deployment.md#notebook-in-deployment-pipelines)
  * [Spark Job Definitions](../../data-engineering/spark-job-definition-deployment-pipeline.md)
  * [User Data Functions](../../data-engineering/user-data-functions/git-and-deployment-pipelines.md#user-data-functions-in-deployment-pipelines)

* Data Science:

  * [Machine learning experiments](../../data-science/machine-learning-artifacts-git-deployment-pipelines.md#machine-learning-experiments-and-models-in-deployment-pipelines) *(preview)*
  * [Machine learning models](../../data-science/machine-learning-artifacts-git-deployment-pipelines.md#machine-learning-experiments-and-models-in-deployment-pipelines) *(preview)*
  * [Data Agents](../../data-science/data-agent-source-control.md#deployment-pipelines-for-data-agents)

* Data Warehouse:

  * [Warehouse](../../data-warehouse/development-deployment.md#fabric-deployment-pipelines)

* CI/CD:

  * [Deployment plan](../deployment-plan/deployment-plan-overview.md) *(preview)*
  * [Variable Library](../variable-library/variable-library-cicd.md#variable-libraries-and-deployment-pipelines)

* Mirroring:

  * [Mirrored database](../../mirroring/mirrored-database-cicd.md#mirrored-database-in-deployment-pipelines)
  * [Mirrored snowflake](../../mirroring/mirrored-database-cicd.md#mirrored-database-in-deployment-pipelines) *(preview)*
  * Mirrored Azure Databricks Catalog

* Fabric Apps:

  * [Fabric app](../../apps/source-control.md#use-with-deployment-pipelines)

* Governance and administration:

  * [Fabric policies](../../governance/fabric-policies-overview.md) *(preview)*
  * [Workspace monitoring](../../fundamentals/workspace-monitoring-overview.md) *(preview)*

* Industry solutions: Healthcare:

  * [Healthcare](/industry/healthcare/healthcare-data-solutions/application-lifecycle-management#workflow) *(preview)*
  * HealthCare Cohort *(preview)*

## Pipeline structure

You decide how many stages you want in your deployment pipeline. There can be anywhere from two to 10 stages. When you create a pipeline, the default three typical stages are given as a starting point, but you can add, delete, or rename the stages to suit your needs. Regardless of how many stages there are, the general concepts are the same:

* **<a name="development"></a>Development**

    The first stage in deployment is where you upload new content with your fellow creators. You can design build, and develop here, or in a different stage.

* **<a name="test"></a>Test**

    After you make all the needed changes to your content, you're ready to enter the test stage. Upload the modified content so it can be moved to this test stage. Here are three examples of what can be done in the test environment:

  * Share content with testers and reviewers

  * Load and run tests with larger volumes of data

  * Test your app to see how it looks for your end users

* **<a name="production"></a>Production**

    After testing the content, use the production stage to share the final version of your content with business users across the organization.

### [New pipeline design](#tab/new-ui)

:::image type="content" source="media/intro-to-deployment-pipelines/full-pipeline-new.gif" alt-text="A screenshot of a working deployment pipeline with all three stages, development, test, and production, populated.":::

### [Original pipeline design](#tab/old-ui)

:::image type="content" source="media/intro-to-deployment-pipelines/full-pipeline-old.gif" alt-text="A screenshot the original working deployment pipeline design with all three stages, development, test, and production, populated.":::

---

## Item pairing

Pairing is the process by which an item (such as a report, dashboard, or semantic model) in one stage of the deployment pipeline is associated with the same item in the adjacent stage. Pairing occurs when you assign a workspace to a deployment stage or when you deploy new unpaired content from one stage to another (a clean deploy).

A good understanding of pairing is crucial to help you understand when items are copied, when they're overwritten, and when a deployment fails.

If items aren't paired, even if they appear to be the same (have the same name, type, and folder), they don't overwrite on a deployment. Instead, a duplicate copy is created and paired with the item in the previous stage.

Paired items appear on the same line in the pipeline content list. Items that aren't paired, appear on a line by themselves:

### [New pairing design](#tab/new-ui)

:::image type="content" source="./media/intro-to-deployment-pipelines/paired-items-new.png" alt-text="Screenshot showing adjacent stages with paired items listed on the same line in the new UI.":::

### [Original pairing design](#tab/old-ui)

:::image type="content" source="./media/intro-to-deployment-pipelines/paired-items.png" alt-text="Screenshot showing adjacent stages with paired items listed on the same line and one item in the second stage that's not in the first stage.":::

---

* Items that are paired remain paired even if you change their names. Therefore, paired items can have different names.
* Items added after the workspace is assigned to a pipeline aren't automatically paired. Therefore, you can have identical items in adjacent workspaces that aren't paired.

For a detailed explanation of which items are paired and how pairing works, see [Item pairing](./assign-pipeline.md#item-pairing).

## Deployment method
Deployment pipelines provide content creators with a production environment where they can collaborate with others to manage the lifecycle of organizational content. 

The deployment pipeline is composed of stages.  You decide how many stages you want in your deployment pipeline. There can be anywhere from two to 10 stages. The default is 3.

The deployment process lets you clone content from one stage in the deployment pipeline to another, typically from development to test, and from test to production. During deployment, Fabric copies the content from the source stage to the target stage.

Folders enable users to efficiently organize and manage workspace items in a familiar way. When you deploy content that contains folders to a different stage, the folder hierarchy of the applied items is automatically applied.

With the current view of the folders hierarchy, you can select for deployment, only items in the same folder level. You cannot select items across folders.
 
Flat list view of deployment pipelines allows you to select items regardless of its location. With the flat list view, you can select items across folders, regarding their location in the workspace. For more information, see [flat list view](deploy-content.md#flat-list-view).

To deploy content to another stage, at least one item must be selected. When you deploy content from one stage to another, the items being copied from the source stage overwrite the paired item in the stage you're in according to the [pairing rules](./assign-pipeline.md#item-pairing). Items that don't exist in the source stage remain as is.

After you select **Deploy**, you get a confirmation message.

:::image type="content" source="media/intro-to-deployment-pipelines/confirm-deploy.png" alt-text="A screenshot of the replaced content warning displayed when a deployment is about to cause changes to items in the stage you're deploying to.":::

Learn more about [which item properties are copied to the next stage](understand-the-deployment-process.md#item-properties-copied-during-deployment), and which properties aren't copied, in [Understand the deployment process](understand-the-deployment-process.md#item-properties-that-are-not-copied).

### Control deployment order and actions with a deployment plan (preview)

By default, deployment pipelines use Fabric lineage to determine the dependencies and order required to deploy the selected content. When a deployment requires an explicit order or work that item deployment alone can't perform, attach a deployment plan in the deployment dialog.

When you attach a plan, deployment pipelines use the deployment plan in the target workspace by default. In the deployment dialog, you can instead select a deployment plan from the source workspace.

For plan components and action behavior, see [Deployment plan actions](../deployment-plan/deployment-plan-actions.md). For how the selected items, plan relationships, Fabric lineage, and actions determine the deployment, see [How a deployment plan works](../deployment-plan/deployment-plan-overview.md#how-a-deployment-plan-works).

## Automation

You can also deploy content programmatically by using the Power BI or Fabric deployment pipelines REST APIs. To attach a deployment plan through automation, use the Fabric deployment pipelines deploy API. Learn more in [Automate your deployment pipeline with Fabric APIs](pipeline-automation-fabric.md) and [Automate your deployment pipeline for Power BI items](pipeline-automation.md).

## Related content

* [Understand the deployment pipelines process](understand-the-deployment-process.md)
* [Get started with deployment pipelines](get-started-with-deployment-pipelines.md)
* [Deploy content to the next stage](deploy-content.md)
* [What is a deployment plan?](../deployment-plan/deployment-plan-overview.md)
* [Deployment plan actions](../deployment-plan/deployment-plan-actions.md)
