---
title: Use deployment configurations in Fabric Data Warehouse
description: Learn how to configure warehouse deployment rules for data, SQL objects, and verification errors, and map the settings to SqlPackage publish properties.
ms.date: 11/05/2026
ms.reviewer: pvenkat, wiassaf
ms.topic: how-to
ms.search.form: Warehouse Source Control
ai-usage: ai-generated
---

# Use deployment configurations in Fabric Data Warehouse

**Applies to:** [!INCLUDE [fabric-dw](includes/applies-to-version/fabric-dw.md)]

Deployment configurations control how schema changes affect your warehouse during Git updates and deployments through a deployment pipeline. Use them to protect existing data, choose which SQL object types to deploy, and control how deployment verification errors are handled.

In the Fabric portal, you configure these settings on the warehouse's **Deployment rules** page. Changes apply to future updates and deployments; changing a rule doesn't immediately change the warehouse schema or data.

Deployment configurations and [pre-deployment and post-deployment scripts](deployment-scripts.md) serve different purposes. Configurations control the schema deployment plan that the Data-tier Application Framework (DacFx) generates. Scripts run your custom Transact-SQL before or after the schema changes.

> [!IMPORTANT]
> Review deployment rules and scripts together before deploying. Test schema changes in a development or test warehouse before applying them to production. Data-loss protection for the generated schema plan doesn't make destructive statements in your custom scripts safe.

## Prerequisites

Before you begin, you need:

- An existing warehouse in a Fabric workspace.
- Access to the warehouse's **Settings** to configure deployment rules.
- A [Git integration workflow](how-to-git-integration.md) or a [deployment pipeline](deploy-pipelines.md) to apply and test schema changes.
- For external deployments, a built SQL database project and [SqlPackage](/sql/tools/sqlpackage/sqlpackage-download).

## Open deployment configurations

Configure the rules from the warehouse item, rather than from the deployment pipeline's stage settings.

1. Open your warehouse in the Fabric portal.
1. Open the warehouse's **Settings**.
1. Select **Deployment rules**.
1. Select **Data handling**, **Object handling**, or **Error handling** to configure the corresponding settings.
1. Review your selections before the next Git update or pipeline deployment.

The following sections describe the available controls and their equivalent [SqlPackage Publish properties](/sql/tools/sqlpackage/sqlpackage-publish?view=sql-server-ver17&preserve-view=true#properties-specific-to-the-publish-action).

## Configure data handling

Use **Data handling** to control potentially destructive schema changes and changes to tables that already contain data.

1. On the **Deployment rules** page, select **Data handling**.
1. Keep **Prevent schema changes that remove existing data** selected to block schema changes that could cause data loss.
1. Select **Allow table rebuilding** only when you review and test a change that requires rebuilding a table.
1. Select **Generate values for new non-nullable columns** only when generated values are appropriate for existing rows.

:::image type="content" source="media/deployment-configurations/data-handling.png" alt-text="Screenshot of the Data handling tab with data-loss protection selected, table rebuilding cleared, and generated values for non-nullable columns cleared." lightbox="media/deployment-configurations/data-handling.png":::

| Fabric setting | Equivalent publish property | Fabric default | Behavior |
|---|---|---|---|
| **Prevent schema changes that remove existing data** | `BlockOnPossibleDataLoss` | Selected (`True`). | Blocks the deployment during schema validation if a change could cause data loss, such as dropping a column or reducing data precision. |
| **Allow table rebuilding** | `AllowTableRecreation` | Cleared (`False`). | When selected, permits table recreation if a schema change requires it. When cleared, a deployment that requires table recreation fails. |
| **Generate values for new non-nullable columns** | `GenerateSmartDefaults` | Cleared (`False`). | When selected, generates values for existing rows when a schema change introduces a column that doesn't allow null values. |

Clearing data-loss protection doesn't guarantee that a deployment succeeds. For example, existing values might still fail conversion to the new data type during execution.

Table rebuilding can have a significant performance impact. Rebuilt tables don't preserve their previous identity seed or clustering state. Review changes to identity columns and clustering configuration before allowing a rebuild.

Generated values aren't a substitute for business-specific data. If a new column needs meaningful values, plan and test an explicit data migration rather than relying on generated defaults.

## Configure object handling

Use **Object handling** to control deployment of SQL object types and removal of objects that exist only in the target warehouse.

1. On the **Deployment rules** page, select **Object handling**.
1. Under **Object type rules**, review the **Deploy** selection for each object type.
1. Clear **Deploy** for any object type you want the schema deployment to ignore.
1. To remove target-only objects, select **Drop objects not in the deployment source**. Review the object-type drop controls available when this setting is on.

:::image type="content" source="media/deployment-configurations/object-handling.png" alt-text="Screenshot of the Object handling tab with dropping target-only objects cleared and all eight displayed object types selected for deployment." lightbox="media/deployment-configurations/object-handling.png":::

By default, **Drop objects not in the deployment source** is cleared. Its equivalent publish property is `DropObjectsNotInSource=False`. Objects that exist only in the target aren't automatically removed by this setting, so the target can retain objects that aren't in your source project.

The **Deploy** column includes the following object types. Each is selected by default.

| Fabric object type | SqlPackage object-type name |
|---|---|
| **Database role** | `DatabaseRoles` |
| **Table** | `Tables` |
| **View** | `Views` |
| **Stored procedure** | `StoredProcedures` |
| **External table** | `ExternalTables` |
| **Table-valued function** | `TableValuedFunctions` |
| **External data source** | `ExternalDataSources` |
| **Scalar-valued function** | `ScalarValuedFunctions` |

For an external SqlPackage deployment, use these properties to express object-type rules:

- `ExcludeObjectTypes`: A semicolon-delimited list of object types to ignore during schema deployment. Excluding a type is equivalent to clearing its **Deploy** selection.
- `DoNotDropObjectTypes`: A semicolon-delimited list of object types to protect from target-only removal when `DropObjectsNotInSource=True`.

These properties aren't interchangeable. Excluding a type prevents its deployment, including creation, modification, and removal. Protecting a type from target-only removal still allows other schema changes to that type.

For example, `ExcludeObjectTypes=Views` ignores views during schema deployment. `DoNotDropObjectTypes=Views` retains target-only views when dropping target-only objects is enabled, but doesn't exclude source-defined views from deployment.

> [!WARNING]
> Enabling target-only removal can delete tables and their data. Review the target-only objects and object-type protections before you deploy. Don't turn off data-loss protection just to bypass an unexpected deployment failure.

Object-type rules don't add unsupported Transact-SQL capabilities or supply objects that are absent from the source. Verify that your project uses the [Transact-SQL surface area supported in Fabric Data Warehouse](tsql-surface-area.md).

## Configure error handling

Use **Error handling** to control whether deployment-plan verification errors stop deployment.

1. On the **Deployment rules** page, select **Error handling**.
1. Leave **Treat verification errors as warnings** cleared to stop deployment when verification detects an error.
1. Select the setting only after reviewing the verification errors and determining that it's appropriate to continue.

:::image type="content" source="media/deployment-configurations/error-handling.png" alt-text="Screenshot of the Error handling tab with Treat verification errors as warnings cleared." lightbox="media/deployment-configurations/error-handling.png":::

The equivalent publish property is `TreatVerificationErrorsAsWarnings`. Its default is `False`.

Verification checks the generated deployment plan before execution. It can detect problems such as missing dependencies or the removal of target-only objects needed to apply a change.

Treating these errors as warnings doesn't fix the underlying issues or guarantee success. It doesn't turn SQL execution errors, including failures in pre-deployment or post-deployment scripts, into warnings. It also doesn't replace the separate `BlockOnPossibleDataLoss` setting.

## Manage deployment configurations in a SQL database project

Deployment configurations materialize as an XML file in the warehouse's SQL database
project. By default, the file is named `publishprofile.xml`.

### Reference the configuration file

Include a reference to the configuration file in an `ItemGroup` in the warehouse's
`.sqlproj` file:

```xml
<ItemGroup>
  <None Include="publishprofile.xml" />
</ItemGroup>
```

You can use a different file name. If you rename the file, update the `None Include`
reference to match, and ensure the referenced file exists in the project. For example,
if you rename the file to `warehouse.publish.xml`, use:

```xml
<ItemGroup>
  <None Include="warehouse.publish.xml" />
</ItemGroup>
```

Fabric preserves the custom file name when the matching reference and file exist.

### Update supported properties through Git

You can edit supported deployment-configuration properties in the XML file, commit and
push the changes to your Git repository, and update the workspace from Git to apply them.
If you rename the configuration file, include the updated `.sqlproj` reference in the
same commit.

> [!NOTE]
> You can override all supported deployment-configuration property values. Fabric ignores
> unsupported properties in the configuration file; adding a SqlPackage property doesn't
> make it supported by Fabric.

After the workspace update, review the configuration on the warehouse's **Deployment rules**
page and test the deployment before applying the changes to production.

### Use public APIs

Fabric public APIs also support deployment configurations, so you can use the APIs as part
of your automated deployment workflows.

## Use equivalent properties in a SQL publish profile

For deployments you run outside Fabric Git integration or deployment pipelines, you can specify equivalent settings in a SQL publish profile (`.publish.xml`) or pass properties to SqlPackage with `/p:PropertyName=Value`.

The Fabric settings described in this article aren't the complete SqlPackage property list. SqlPackage supports multiple database platforms, and not every property applies to Fabric Data Warehouse or appears on the **Deployment rules** page.

Also, Fabric defaults aren't necessarily SqlPackage defaults. For example, the Fabric UI defaults to `AllowTableRecreation=False`, while the SqlPackage Publish reference lists `True` as the default. Specify your intended values explicitly for external deployments.

The following example uses the five Boolean defaults shown in the Fabric UI. It also includes warehouse-specific settings documented in [deployment configurations for pipelines](deploy-pipelines.md#deployment-configurations), such as excluding security principals and not scripting database options.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="4.0"
         xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
    <BlockOnPossibleDataLoss>True</BlockOnPossibleDataLoss>
    <AllowTableRecreation>False</AllowTableRecreation>
    <GenerateSmartDefaults>False</GenerateSmartDefaults>
    <DropObjectsNotInSource>False</DropObjectsNotInSource>
    <TreatVerificationErrorsAsWarnings>False</TreatVerificationErrorsAsWarnings>
    <ScriptDatabaseOptions>False</ScriptDatabaseOptions>
    <DoNotAlterReplicatedObjects>False</DoNotAlterReplicatedObjects>
    <IncludeTransactionalScripts>False</IncludeTransactionalScripts>
    <ExcludeObjectTypes>Logins;Users;Permissions</ExcludeObjectTypes>
    <ProfileVersionNumber>1</ProfileVersionNumber>
  </PropertyGroup>
</Project>
```

For this external deployment example, save the file as `publishprofile.xml`. Supply your
target warehouse connection separately, using Microsoft Entra authentication:

```bash
SqlPackage /Action:Publish \
  /SourceFile:"<path-to-warehouse.dacpac>" \
  /Profile:"publishprofile.xml" \
  /TargetConnectionString:"Server=tcp:<warehouse-sql-endpoint>,1433;Initial Catalog=<warehouse-name>;Authentication=Active Directory Interactive;Encrypt=True;TrustServerCertificate=False;"
```

This command publishes changes to the target warehouse. Before publishing, [generate and review a deployment script](/sql/tools/sqlpackage/sqlpackage-script) by using the same profile and target connection.

If you add object-type exclusions, preserve any existing exclusions in the profile. For example, use `Logins;Users;Permissions;Views` to exclude views in addition to the security principals in this example.

For external SqlPackage deployments, `IgnorePreDeployScript=True` and `IgnorePostDeployScript=True` omit the corresponding script from the deployment plan. Both default to `False`. These are SqlPackage properties, not controls shown on the Fabric **Deployment rules** page. Configure Fabric script designations as described in [Use pre-deployment and post-deployment scripts](deployment-scripts.md).

Using `/Profile` applies the file to that SqlPackage invocation; it doesn't directly
configure the warehouse's portal settings. To apply supported configuration properties
through Fabric Git integration, reference the XML file in the warehouse's `.sqlproj`,
commit the changes, and update the workspace as described in
[Update supported properties through Git](#update-supported-properties-through-git).

## Validate your deployment

Check the resulting warehouse, not just the deployment status.

1. Review the schema differences before the Git update or pipeline deployment.
1. Review deployment rules and any designated pre-deployment and post-deployment scripts.
1. Apply the change to a development or test warehouse first.
1. Inspect errors and warnings. Fix unexpected data-loss, rebuild, or dependency issues before retrying.
1. Verify the expected tables, columns, and other SQL objects in the target. Check retained target-only objects, excluded object types, and data affected by schema changes or scripts.
1. Repeat the deployment to verify that your scripts are safe to run more than once.

## Related content

- [Use pre-deployment and post-deployment scripts](deployment-scripts.md)
- [Development and deployment overview](development-deployment.md)
- [Deploy a warehouse using pipelines](deploy-pipelines.md)
- [Develop warehouse projects in Visual Studio Code](develop-warehouse-project.md)
- [SqlPackage Publish parameters and properties](/sql/tools/sqlpackage/sqlpackage-publish?view=sql-server-ver17&preserve-view=true)
