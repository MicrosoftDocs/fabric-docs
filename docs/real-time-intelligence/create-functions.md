---
title: Create and Manage Stored Functions in Real-Time Intelligence
description: Learn how to use the `.create-or-alter function` command to create, manage, and edit stored functions in Real-Time Intelligence.
ms.reviewer: guregini
ms.author: oronkaiser
author: oronkaiser-msft-nonemu
ms.topic: how-to
ms.date: 06/15/2026
ms.subservice: rti-eventhouse
ms.search.form: product-kusto
---

# Create and manage stored functions

Functions are reusable queries or query parts. Real-Time Intelligence supports two kinds of functions:

* Built-in functions, which are hard-coded functions that you can't modify.
* User-defined functions, which are divided into two types:

  * **Stored functions:** user-defined functions that you store and manage as database schema entities, such as tables. For more information on how to create and manage stored functions, see [Stored functions management overview](/azure/data-explorer/kusto/management/functions?context=/fabric/context/context).
  * **Query-defined functions:** user-defined functions that you define and use within the scope of a single query. You define these functions through a `let` statement. For more information on how to create query-defined functions, see [Create a user defined function](/azure/data-explorer/kusto/query/letstatement?context=/fabric/context/context).

In this article, you learn how to create or alter an existing stored function by using the `.create-or-alter` `function`.

For more information on the `.create-or-alter` `function` command, see [`.create-or-alter function`](/azure/data-explorer/kusto/management/create-alter-function?context=/fabric/context/context).

## Prerequisites

* A [workspace](../fundamentals/create-workspaces.md) with a Microsoft Fabric-enabled [capacity](../enterprise/licenses.md#capacity)
* A [KQL database](create-database.md) with editing permissions

## Create functions

This feature enables you to create or alter an existing function by using the `.create-or-alter` `function` command. The command stores the function in the database metadata. If the function with the provided *functionName* doesn't exist in the database metadata, the command creates a new function. Otherwise, the command changes the named function.

1. Browse to your KQL database, and select **New** > **Function**. The `.create-or-alter` command automatically appears in the **Explore your data** window.

    :::image type="content" source="media/create-functions/function-command.png" alt-text="Screenshot of a KQL database landing page showing the New option dropdown menu. The option titled Function is highlighted."  lightbox="media/create-functions/function-command-extended.png":::

1. Enter the function name and query parameters for your function instead of the placeholder text, and then select **Run**.

    :::image type="content" source="media/create-functions/create-function.png" alt-text="Screenshot of the Explore your data window showing the newly created function in Real-Time Intelligence." lightbox="media/create-functions/create-function.png":::

    Stored functions appear under **Functions** in the **Explorer** pane.

    :::image type="content" source="media/create-functions/functions-object-tree.png" alt-text="Screenshot of Explorer pane showing the list of stored user-defined functions.":::

1. In the **Explore your data** window, run a query to check that you successfully created or altered your function.

    :::image type="content" source="media/create-functions/function-example.png" alt-text="Screenshot of the Explore your data window showing query results of a stored function in Real-Time Intelligence." lightbox="media/create-functions/function-example.png":::

## Stored functions list

You can view a list of all stored functions in the database. By left-clicking on the **Functions** option or by selecting **Show functions** in the dropdown menu, you can open the list of functions.    
:::image type="content" source="media/create-functions/function-tree.png" alt-text="Screenshot of the function tree in the Explorer pane.":::

The list includes:

* The function's folder and its description.
* Optional sort and search capabilities to help you find specific functions.

:::image type="content" source="media/create-functions/functions-list.png" alt-text="Screenshot of the list of stored functions." lightbox="media/create-functions/functions-list.png":::

Left-clicking on a function in the list opens a read-only [preview version](#view-and-preview-a-stored-function) of the function. In the dropdown menu, you can also select **Show function** to open the preview version of the function, [edit, or delete](#edit-or-delete-a-stored-function) the function.

## Organize functions with folders

To create a subfolder or move to an existing folder:

1. In the explorer pane, either:
    * Right-click on the function and select **Move to folder** > **+ New folder**.    
    :::image type="content" source="media/create-functions/create-function-folder.png" alt-text="Screenshot of the pop-up menu showing the option to create a new folder for the function.":::    
    * Or, select the ellipsis (...) next to the specific function and select **Move to folder** > **+ New folder** or choose an existing folder.    
    :::image type="content" source="media/create-functions/create-specific-function-folder.png" alt-text="Screenshot of the pop-up menu showing the option to move the function to an existing folder or create a new one.":::    
1. To create a folder, enter a name for the folder and select **Create**. The function is moved to the new folder.    
    :::image type="content" source="media/create-functions/functions-folder-pop-up.png" alt-text="Screenshot of the new folder being created.":::    
1. To move more than one function, either enter another folder name or select the dropdown menu and check the boxes next to the functions you want to move to the same folder.    
    :::image type="content" source="media/create-functions/multiple-functions-list.png" alt-text="Screenshot of the pop-up menu showing the option to move multiple functions to the same folder.":::    
1. You can also move functions to an existing folder. To do so, select **Move to folder** and then select the folder you want to move the function to, or drag and drop the function into the folder.

> [!NOTE]
>
> * If you delete a subfolder, the functions within the folder aren't deleted but are moved back to the parent folder.
> * A subfolder is automatically deleted when there are no functions within the folder.
> * Folders can be created per asset type and the name must be unique per asset type. For example, you can have a table folder and a functions folder with the same name, but you can't have two functions folders with the same name.


## View and preview a stored function

To view or preview an existing stored function, follow these steps:

1. In the **Explorer** pane, expand the **Functions** section. **Left-click** on the desired function to open the preview or select the three dots and **show function**.
1. A read-only version of the function script opens in the **Explore your data** window. 
    * You can select **Preview results** to preview the function results.
    * If the function includes parameters, you can enter values for those parameters. Then, select **Preview results** to see the output based on the parameter values you provided.
    * The preview results show up to 100 records based on the function query.

     :::image type="content" source="media/create-functions/view-function.png" alt-text="Screenshot of the Explore your data window showing a stored function script." lightbox="media/create-functions/view-function.png":::

## Edit or delete a stored function

To edit or delete an existing stored function, use the following steps:

1. In the **Explorer** pane, expand the **Functions** section. Select the three dots next to the desired function.

1. From the dropdown menu, choose either:
    * **Edit with code** to edit the function script in the **Explore your data** window.
    * **Delete**

    :::image type="content" source="media/create-functions/drop-down-menu.png" alt-text="Screenshot of the dropdown menu." lightbox="media/create-functions/drop-down-menu.png":::
1. If you modified the function script, select **Run** to save your changes.

## Related content

* [Query data in a KQL queryset](kusto-query-set.md)
* [Change data policies](data-policies.md)
* [Create a table update policy](table-update-policy.md)
