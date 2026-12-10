---
title: "Use query templates in Microsoft Fabric HorizonDB"
description: Use query templates in the Fabric HorizonDB SQL editor to start PostgreSQL scripts that create schemas, tables, views, procedures, and functions.
ms.reviewer: scoriani
ms.date: 12/09/2026
ms.topic: how-to
ms.search.form: Fabric HorizonDB query templates
ai-usage: ai-assisted
---
# Use query templates in Microsoft Fabric HorizonDB

Query templates open a new query in the Fabric HorizonDB SQL editor with a starter PostgreSQL statement for a common database object. Use a template when you want the basic `CREATE` syntax in place, and then replace the placeholder names, columns, and logic with your own.

A template only adds text to a new query. Nothing is created in the database until you run the statement.

> [!IMPORTANT]
> Fabric HorizonDB is in public preview. Capabilities, limits, and behavior might change before general availability. For more information, see [Microsoft Fabric preview features](../../fundamentals/preview.md).

## Prerequisites

- Access to the Fabric workspace and HorizonDB database.
- Sign in as the Microsoft Entra user who created the database.

Other users and principals can't connect to PostgreSQL in the current preview, even if they can open the item. See [Validate PostgreSQL access](configure-postgresql-access-controls.md).

## Available templates

| Menu item | Opens a query that creates | Placeholder names to replace |
|---|---|---|
| **New Schema** | A schema | `schema_name` |
| **New Table** | A table with an `INT` primary key and two `VARCHAR(50)` columns | `public`, `table_name`, `column_name2`, `column_name3` |
| **New View** | A view that selects all columns from a table | `public`, `view_name`, `table_name` |
| **New Procedure** | A PL/pgSQL procedure with two parameters that have default values | `public`, `procedure_name`, `param1`, `param2` |
| **New Function** | A PL/pgSQL function that takes two integers and returns an integer | `public`, `function_name`, `param1`, `param2` |

## Open a template

You can open a template from the ribbon or from the database home page. The template menus are available after the database finishes loading.

### From the ribbon

1. Open the HorizonDB database in the Fabric portal.
1. On the **Home** tab, in the **Query** group, select **Templates**.
1. Select the template you want, such as **New Table**.


### From the database home page

When the database already contains objects, the home page shows **Query, preview, or connect your data**.

1. Select **New**.
1. Select **Templates**, and then select the template you want.


In a database that doesn't contain any objects yet, the **Start developing** section of the home page includes a card that opens a new query with the **New Table** template.

A new query tab opens with the template text. Review it before you run it.

## Adapt the template

Each template uses placeholder names. Most templates also create the object in the `public` schema. Before you run a template:

- Replace each placeholder with a meaningful, lowercase, unquoted identifier.
- Replace `public` with the schema that owns your application objects, unless you intentionally use `public`.
- Use PostgreSQL data types and syntax.
- Keep the terminating semicolon.

### New Schema

```sql
CREATE SCHEMA schema_name;
```

Replace `schema_name`. Create the schema before you create objects in it.

### New Table

```sql
CREATE TABLE public.table_name
(
id INT NOT NULL PRIMARY KEY,
column_name2 VARCHAR(50) NOT NULL,
column_name3 VARCHAR(50) NOT NULL
);
```

Rename the table and columns, and change the column list and data types to fit your data. Keep a primary key on tables that you plan to use for analytics. Mirroring normally requires a stable primary key. For details, see [Mirroring limitations](mirroring-limitations.md).

For example:

```sql
CREATE TABLE inventory.products
(
    product_id INT NOT NULL PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    category VARCHAR(50) NOT NULL
);
```

### New View

```sql
CREATE VIEW public.view_name
AS
SELECT * FROM public.table_name;
```

Replace `view_name` and the source table. The source table must already exist. Consider listing the columns you need instead of `SELECT *` so that the view's columns are explicit.

### New Procedure

```sql
CREATE PROCEDURE public.procedure_name(
    param1 INT DEFAULT 0, -- parameter name, datatype and default value for param1
    param2 INT DEFAULT 0 -- parameter name, datatype and default value for param2
    -- add more procedure parameters here
)
LANGUAGE plpgsql
AS $$
BEGIN
-- body of the procedure
RAISE NOTICE '%, %', param1, param2;
END;
$$;
```

Rename the procedure and parameters, and replace the `RAISE NOTICE` line with the procedure logic. After you create the procedure, run it with `CALL`:

```sql
CALL public.procedure_name(1, 2);
```

`RAISE NOTICE` output appears with the query messages, not in the results grid.

### New Function

```sql
CREATE FUNCTION public.function_name(
    param1 INT,
    param2 INT
)
RETURNS INT
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN param1 + param2;
END;
$$;
```

Rename the function and parameters, set the return type, and replace the `RETURN` expression with the function logic. After you create the function, call it in a query:

```sql
SELECT public.function_name(1, 2);
```

## Run the template and verify the object

1. Select the complete statement in the query tab.
1. Select **Run**.
1. Review the messages area for errors or notices.
1. In the object explorer, refresh the schema, and confirm that the new object appears.

For more information about running statements, reading results, and using transactions, see [Query with the SQL editor](query-editor.md).

## Troubleshoot templates

| Symptom | Resolution |
|---|---|
| **Templates** is unavailable | Wait for the database to finish loading, and then try again. |
| Object already exists | Choose a different name, or inspect the existing object before you change it. |
| Schema or relation doesn't exist | Create the schema or source table first, and check the spelling and schema qualification. |
| Permission denied | Confirm that you're signed in as the database creator, and check ownership of the target schema. |
| Object doesn't appear in the object explorer | Confirm that the statement succeeded, and refresh the object explorer. |

## Related content

- [Query with the SQL editor](query-editor.md).
- [Create a table](create-table.md).
- [Mirroring limitations](mirroring-limitations.md).
- [PostgreSQL SQL commands](https://www.postgresql.org/docs/current/sql-commands.html).
