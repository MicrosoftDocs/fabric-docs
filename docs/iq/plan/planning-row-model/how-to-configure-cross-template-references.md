---
title: Configure cross-template references in a row model
description: Learn how to configure cross-template references between templates associated with members at the same or different hierarchy levels.
ms.date: 12/28/2026
ms.topic: how-to
---

# Configure cross-template references in a row model

Cross-template references let a formula in one template retrieve a value from a node in another template. You can reference another template associated with a member at the same hierarchy level, a higher hierarchy level, or a lower hierarchy level in the dimension hierarchy.

A cross-template reference is defined in the formula by specifying the source template and the path to the referenced node. The reference allows a template instance to use values from another template instance associated with a different dimension member.

This article demonstrates three cross-template reference patterns:

- Reference another template associated with a member at the same hierarchy level.
- Reference a template associated with an ancestor member at a higher hierarchy level.
- Reference a template associated with descendant members at lower hierarchy levels and aggregate values from multiple template instances.

## Understand cross-template references

A row model template contains nodes and their configurations. You can create a template separately and then insert it for the dimension members where it applies. Creating a template and inserting it are separate actions.

A cross-template formula specifies the source template and the path to the referenced node within that template. The source template can be associated with a member at the same hierarchy level, an ancestor member, or one or more descendant members relative to the member associated with the referencing template.

| Reference pattern | Relationship between the template instances | What to consider |
|---|---|---|
| Same-level reference | The source and referencing template instances are associated with members at the same hierarchy level. | Specify the source template and the path to the referenced node. |
| Higher-level reference | The source template instance is associated with an ancestor member of the member associated with the referencing template. | Specify the higher-level template and the path to the referenced node. |
| Lower-level reference | The source template instances are associated with descendant members of the member associated with the referencing template. | Account for multiple source template instances. Use an aggregation function in the formula when you need to combine values from those instances. |

:::image type="content" source="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-reference-patterns.png" alt-text="Diagram showing same-level, higher-level broadcast, and lower-level rollup cross-template reference patterns." lightbox="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-reference-patterns.png":::

### Understand the reference syntax

A cross-template reference specifies the template name between pipe characters, followed by the path to the node you want to read. The path starts at the template's top node and includes each parent node before the referenced node.

:::image type="content" source="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-reference-syntax.png" alt-text="Diagram explaining the parts of a cross-template reference: the template name, the top node, and the referenced node." lightbox="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-reference-syntax.png":::

> [!NOTE]
> The examples use illustrative template and node names from the product demonstrations. Your template names, node names, dimension hierarchy, and formulas depend on your planning model.

## Configure cross-template references

Before you begin, ensure that you have:

- The dimension members where you want to insert the templates.
- Permission to edit the planning sheet and row model.

## Reference a template at the same hierarchy level

A template can reference a node from another template instance associated with a member at the same hierarchy level. This allows the referencing template instance to use values from the source template instance.

In this example, the **Trading Contribution** node in the **Dept trading** template references the **Sales & Direct Costs** node.

- In Row Model, select **Manage Template**.
- Open the **Dept trading** template.
- Review the nodes involved in the reference. In this example, the **Trading Contribution** node references the **Sales & Direct Costs** node through the **Dept trading** template.

   :::image type="content" source="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-same-level-reference.png" alt-text="Screenshot of the Dept trading template showing the Trading Contribution formula referencing Sales & Direct Costs." lightbox="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-same-level-reference.png":::

### Configure the reference within the template

Open the **Dept trading** template and locate the node that needs the referenced value.

- In Row Model, select **Manage Template** and open the **Dept trading** template.
- Locate the **Trading Contribution** node.
- In its **Configuration** field, reference the **Sales & Direct Costs** node within the same template.

   In this example, the formula uses the following row path:

   - **Dept trading** > **Trading Contribution** > **Sales & Direct Costs**

   The formula is:

   ```text
   [Dept trading].[Trading Contribution].[Sales & Direct Costs]
   ```

### Review the same-level reference result

Apply the formula and save the planning sheet. Verify the calculated value in the **Trading Contribution** node.

:::image type="content" source="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-same-level-result.png" alt-text="Screenshot of the planning sheet showing the Trading Contribution and Sales & Direct Costs nodes with their values." lightbox="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-same-level-result.png":::

In this example, **Trading Contribution** displays the value returned by **Sales & Direct Costs** within the **Dept trading** template.

## Reference a higher-level template from a lower-level template

A template can reference another template associated with a member above its own member in the dimension hierarchy. This approach lets a template instance retrieve values from another template instance associated with an ancestor member.

In this example, the **Department allocation** template references the **Occupancy cost** node in the **Store overhead** template.

- In Row Model, select **Manage Template**.
- Open the **Store overhead** template.
- Review the nodes that provide the values used by the other template. In this example, the template contains the **Store overhead pool** node and its child nodes, including **Occupancy cost**.

   :::image type="content" source="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-higher-level-store-overhead-template.png" alt-text="Screenshot of the Store overhead template showing the Store overhead pool node and its child nodes." lightbox="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-higher-level-store-overhead-template.png":::

### Configure the reference to the higher-level template

Open the **Department allocation** template and locate the node that needs the occupancy cost.

- In Row Model, select **Manage Template** and open the **Department allocation** template.
- Locate the **Occupancy charge** node.
- In its **Configuration** field, reference the **Occupancy cost** node from the **Store overhead** template and multiply it by the **Share of store floor area %** node from the **Department allocation** template.

   :::image type="content" source="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-higher-level-reference-formula.png" alt-text="Screenshot of the Occupancy charge formula referencing the Occupancy cost node in Store overhead and the Share of store floor area % node in Department allocation." lightbox="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-higher-level-reference-formula.png":::

   In this example, the formula uses the following row paths:

   - **Store overhead** > **Store overhead pool** > **Occupancy cost**
   - **Department allocation** > **Profit After Overhead** > **Allocation Shares** > **Share of store floor area %**

   The formula multiplies the **Occupancy cost** from the corresponding **Store overhead** template instance by the **Share of store floor area %** from the corresponding **Department allocation** template instance to calculate the **Occupancy charge**.

   The formula is:

   ```text
   [Store overhead].[Store overhead pool].[Occupancy cost] * [Department allocation].[Profit After Overhead].[Allocation Shares].[Share of store floor area %]
   ```

### Review the higher-level reference result

Apply the formula and save the planning sheet. Verify the calculated value in the **Occupancy charge** node.

:::image type="content" source="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-higher-level-result.png" alt-text="Screenshot of the planning sheet showing the Occupancy charge and Share of store floor area % nodes." lightbox="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-higher-level-result.png":::

In this example, **Occupancy charge** displays the result of multiplying the **Occupancy cost** from the corresponding **Store overhead** template instance by the **Share of store floor area %** from the **Department allocation** template instance.

## Reference a lower-level template from a higher-level template

A template can reference another template associated with members below its own member in the dimension hierarchy. This allows a template instance to retrieve values from multiple instances of the referenced template.

In this example, the **Group overhead** template references the **Head-office charge** node in the **Region overhead** template. The **Region overhead** template is inserted for Region members, such as North and South, under the Group member.

- In Row Model, select **Manage Template**.
- Open the **Region overhead** template.
- Review the nodes that provide the values used by the other template. In this example, the template contains the **Region overhead pool** node and its child nodes, including **Head-office charge**.

   :::image type="content" source="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-lower-level-region-overhead-template.png" alt-text="Screenshot of the Region overhead template showing the Region overhead pool node and its child nodes." lightbox="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-lower-level-region-overhead-template.png":::

### Configure the reference to the lower-level template

Open the **Group overhead** template and locate the node that needs values from the **Region overhead** template instances.

- In Row Model, select **Manage Template** and open the **Group overhead** template.
- Locate the **Head-office cost allocated** node.
- In its **Configuration** field, reference the **Head-office charge** node from **Region overhead** and use **SUM** to aggregate the values from the corresponding Region members.

   :::image type="content" source="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-lower-level-aggregation-formula.png" alt-text="Screenshot of the Group overhead formula using SUM to aggregate Head-office charge values from Region overhead." lightbox="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-lower-level-aggregation-formula.png":::

   In this example, the formula uses the following row path:

   - **Region overhead** > **Region overhead pool** > **Head-office charge**

   The formula is:

   ```text
   SUM([Region overhead].[Region overhead pool].[Head-office charge])
   ```

### Review the lower-level reference result

Apply the formula and save the planning sheet. Verify the calculated value in the **Head-office cost allocated** node.

:::image type="content" source="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-lower-level-result.png" alt-text="Screenshot of the planning sheet showing the Head-office charge values for North and South and the Head-office cost allocated node." lightbox="../media/planning-row-model/how-to-configure-cross-template-references/cross-template-lower-level-result.png":::

In this example, **Head-office cost allocated** displays the sum of the **Head-office charge** values from the **Region overhead** template instances associated with North and South.

## Review cross-template reference patterns

Cross-template references let a template use values from nodes in other templates. You can use them to:

- Reference another template associated with a member at the same hierarchy level to reuse calculations.
- Reference a template associated with an ancestor member to use its values in calculations.
- Reference templates associated with descendant members to retrieve and aggregate values from multiple template instances.
