---
title: Stored Procedures in Fabric Warehouse and SQL Analytics Endpoint
description: Learn stored procedure syntax, parameters, supported options, permissions, and metadata for Fabric Warehouse and the SQL analytics endpoint.
ms.reviewer: jovanpop
ms.date: 11/16/2026
ms.topic: concept-article
ai-usage: ai-generated
---

# Use stored procedures in Fabric Warehouse and SQL analytics endpoint

**Applies to:** [!INCLUDE [fabric-se-and-dw](includes/applies-to-version/fabric-se-and-dw.md)]

A stored procedure is a named group of T-SQL statements that you save in Fabric Warehouse or
the [SQL analytics endpoint](../data-engineering/lakehouse-sql-analytics-endpoint.md).
Run it with `EXECUTE` or `EXEC`. Use procedures to encapsulate business logic and share queries
and transformations across applications and pipelines.

The SQL analytics endpoint supports read-only access to table data; a procedure can't create
or modify persisted tables or their data.

## Why use stored procedures?

Use stored procedures when your applications or pipelines need to run a business operation:

- **Run a workflow in one call.** Combine validation, branching, queries, and transformations.
- **Reuse a workflow with different inputs.** Run it for different dates, customers, or batches.
- **Expose approved actions.** Grant access to specific operations through `EXECUTE`.
- **Update business rules.** Change validation or transformation logic without changing
  the calling interface.

Procedures don't automatically improve query performance. Follow the
[performance guidelines](guidelines-warehouse-performance.md).

## Supported syntax

Use the following syntax to define and run procedures, and to manage their permissions.

### Create or alter a procedure

For T-SQL syntax, see
[CREATE PROCEDURE (Transact-SQL)](/sql/t-sql/statements/create-procedure-transact-sql?view=fabric&preserve-view=true#syntax)
and [ALTER PROCEDURE (Transact-SQL)](/sql/t-sql/statements/alter-procedure-transact-sql?view=fabric&preserve-view=true).

```syntaxsql
CREATE [ OR ALTER ] { PROC | PROCEDURE }
    [ schema_name. ] procedure_name
    [ @parameter_name data_type [ OUT | OUTPUT ] [ = default ] [ ,...n ] ]
    [ WITH { ENCRYPTION | RECOMPILE } [ ,...n ] ]
AS
[ BEGIN ]
    sql_statement [;] [ ...n ]
[ END ]
[;]

ALTER { PROC | PROCEDURE }
    [ schema_name. ] procedure_name
    [ @parameter_name data_type [ OUT | OUTPUT ] [ = default ] [ ,...n ] ]
    [ WITH { ENCRYPTION | RECOMPILE } [ ,...n ] ]
AS
[ BEGIN ]
    sql_statement [;] [ ...n ]
[ END ]
[;]
```

Square brackets indicate optional syntax, braces indicate alternatives, and `n` indicates
repetition. Use `CREATE OR ALTER` to create a procedure or update its definition.
`ALTER` requires an existing procedure. You can omit `BEGIN` and `END`, and use either
`PROC` or `PROCEDURE`.

> [!NOTE]
> CLR procedures (`AS EXTERNAL NAME`) aren't supported. For custom Python logic, use
> [Fabric user data functions (preview)](fabric-user-data-functions.md).

Place procedure options in `WITH` before `AS`. `EXECUTE AS`, `FOR REPLICATION`,
`NATIVE_COMPILATION`, and `SCHEMABINDING` aren't supported.

If you alter a procedure that uses `ENCRYPTION` or `RECOMPILE`, include the option again to
retain it.

### Drop a procedure

For T-SQL syntax, see
[DROP PROCEDURE (Transact-SQL)](/sql/t-sql/statements/drop-procedure-transact-sql?view=fabric&preserve-view=true).

```syntaxsql
DROP { PROC | PROCEDURE } [ IF EXISTS ]
    [ schema_name. ] procedure_name
[;]
```

### Execute a procedure

For T-SQL syntax, see
[EXECUTE (Transact-SQL)](/sql/t-sql/language-elements/execute-transact-sql?view=fabric&preserve-view=true).

```syntaxsql
{ EXEC | EXECUTE } [ @return_status = ]
    [ schema_name. ] procedure_name
    [ [ @parameter_name = ] { literal | @variable [ OUT | OUTPUT ] | DEFAULT } [ ,...n ] ]
    [ WITH <execute_option> [ ,...n ] ]
[;]

<execute_option> ::=
    RECOMPILE
    | RESULT SETS UNDEFINED
    | RESULT SETS NONE
    | RESULT SETS ( <result_set_definition> [ ,...n ] )

<result_set_definition> ::=
    ( { column_name data_type [ COLLATE collation_name ] [ NULL | NOT NULL ] } [ ,...n ] )
```

`RECOMPILE` compiles a fresh plan for the call. `RESULT SETS` specifies the expected result-set
metadata; `UNDEFINED` leaves it unchanged, and `NONE` rejects returned result sets.

### Grant permissions on a procedure

For T-SQL syntax, see
[GRANT object permissions (Transact-SQL)](/sql/t-sql/statements/grant-object-permissions-transact-sql?view=fabric&preserve-view=true).

```syntaxsql
GRANT <procedure_permission> [ ,...n ]
    ON OBJECT::[ schema_name. ] procedure_name
    TO principal [ ,...n ]
    [ WITH GRANT OPTION ]
[;]

<procedure_permission> ::=
    ALTER | CONTROL | EXECUTE | TAKE OWNERSHIP | VIEW DEFINITION
```

`WITH GRANT OPTION` lets the recipient grant the permission to others. Table permissions such
as `SELECT`, `INSERT`, `UPDATE`, and `DELETE` don't apply to procedures.

### Deny permissions on a procedure

Use the same `procedure_permission` list as for `GRANT`. For T-SQL syntax, see
[DENY (Transact-SQL)](/sql/t-sql/statements/deny-transact-sql?view=fabric&preserve-view=true).

```syntaxsql
DENY <procedure_permission> [ ,...n ]
    ON OBJECT::[ schema_name. ] procedure_name
    TO principal [ ,...n ]
    [ CASCADE ]
[;]
```

`CASCADE` also denies the permission to principals who received it from the target principal.
It's required when the target holds the permission with `GRANT OPTION`.

### Revoke permissions on a procedure

Use the same `procedure_permission` list as for `GRANT`. For T-SQL syntax, see
[REVOKE (Transact-SQL)](/sql/t-sql/statements/revoke-transact-sql?view=fabric&preserve-view=true).

```syntaxsql
REVOKE <procedure_permission> [ ,...n ]
    ON OBJECT::[ schema_name. ] procedure_name
    FROM principal [ ,...n ]
    [ CASCADE ]
[;]
```

`CASCADE` also revokes permissions delegated by the recipient.

## Create, alter, and drop a procedure

Use schema-qualified names. Avoid the `sp_` prefix reserved for system procedures.

When you alter a procedure, include the complete parameter list, options, and body.
`ALTER` and `CREATE OR ALTER` preserve object-level permissions.

Keep each procedure definition in its own batch. `GO` separates batches in SQL tools.
If you're using an application driver, submit each batch separately without sending `GO`.

For example, create or update a procedure with one input parameter:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_GetValue @Value int
AS
    SELECT @Value AS Result;
GO
```

Use `DROP PROCEDURE IF EXISTS` to remove a procedure without an error if it doesn't exist.
Dropping the procedure removes its object-level permissions and can break callers that depend
on it. If you recreate the procedure, reapply its grants.

```sql
DROP PROCEDURE IF EXISTS dbo.usp_ObsoleteExample;
```

For an end-to-end example, see
[Tutorial: Transform data with a stored procedure](tutorial-transform-data.md).

## Procedure body

The procedure body starts after `AS` and contains one or more T-SQL statements. Use `BEGIN` and `END`
to group statements. Within the supported [T-SQL surface area](tsql-surface-area.md), you can:

- Query data with `SELECT`, joins, aggregations, and nonrecursive CTEs.
- Declare and assign local variables, branch with `IF...ELSE`, loop with `WHILE`, and exit with
  `RETURN`.
- In Warehouse, modify data with `INSERT`, `UPDATE`, `DELETE`, and `MERGE`, and create, alter,
  or drop tables. The SQL analytics endpoint doesn't support these changes to persisted tables.

You can't put `CREATE` or `ALTER` statements for procedures, views, or functions directly in
the body. `CREATE SCHEMA` and `USE` aren't supported in the body either. Deploy these objects
in separate batches. `GO` is a client-side batch separator, not a statement in a procedure body.
For details, see
[CREATE PROCEDURE (Transact-SQL)](/sql/t-sql/statements/create-procedure-transact-sql?view=fabric&preserve-view=true#limitations-and-restrictions).

### Session settings

Place runtime `SET` statements in the body and creation-time settings in a preceding batch:

| Setting | Support | Description |
| --- | --- | --- |
| [SET NOCOUNT ON (Transact-SQL)](/sql/t-sql/statements/set-nocount-transact-sql?view=fabric&preserve-view=true) | Supported. | Suppresses row-count messages, not `SELECT` results or updates to `@@ROWCOUNT`. Put it at the start of the body. |
| [SET QUOTED_IDENTIFIER ON (Transact-SQL)](/sql/t-sql/statements/set-quoted-identifier-transact-sql?view=fabric&preserve-view=true) | Supported. | Treats double-quoted text as identifiers and single-quoted text as literals. Set it before creating or altering the procedure, not inside its body. Bracketed identifiers aren't affected. |
| [SET ANSI_WARNINGS ON (Transact-SQL)](/sql/t-sql/statements/set-ansi-warnings-transact-sql?view=fabric&preserve-view=true) | Supported. | Enables ANSI warning and error behavior, including warnings when aggregates eliminate nulls. |
| [SET ARITHABORT ON (Transact-SQL)](/sql/t-sql/statements/set-arithabort-transact-sql?view=fabric&preserve-view=true) | Supported. | Controls arithmetic overflow and divide-by-zero behavior with `ANSI_WARNINGS`; it isn't a general transaction rollback setting. |
| [SET XACT_ABORT ON (Transact-SQL)](/sql/t-sql/statements/set-xact-abort-transact-sql) | Not supported. | In SQL Server, rolls back the current transaction on runtime errors. |
| [SET ROWCOUNT (Transact-SQL)](/sql/t-sql/statements/set-rowcount-transact-sql?view=fabric&preserve-view=true) | Not supported. | Use `TOP` or query predicates to limit rows. |
| [SET TRANSACTION ISOLATION LEVEL (Transact-SQL)](/sql/t-sql/statements/set-transaction-isolation-level-transact-sql?view=fabric&preserve-view=true) | Not supported. | Fabric enforces snapshot isolation. |

Fabric saves the `ANSI_NULLS` and `QUOTED_IDENTIFIER` settings when you create or alter a
procedure. Use `IS NULL` and `IS NOT NULL` for null comparisons, not legacy `ANSI_NULLS OFF`
behavior. Runtime settings such as `NOCOUNT` revert when the procedure returns.

For T-SQL syntax, see
[SET statements (Transact-SQL)](/sql/t-sql/statements/set-statements-transact-sql?view=fabric&preserve-view=true).

### Error handling and transactions

Validate inputs, raise errors with `THROW`, and handle errors with `TRY...CATCH`. In Warehouse,
use an explicit transaction for changes that must succeed or fail together; a procedure call
alone isn't atomic. See [Transactions](transactions.md).

### Nested and recursive calls

Call another procedure with `EXECUTE` or `EXEC` inside the caller's body:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_GetValueCaller @Value int
AS
    EXEC dbo.usp_GetValue @Value = @Value;
GO
```

You can nest procedure calls up to **32 levels**. If you exceed the limit, the entire call
chain fails. Direct recursion (a procedure calls itself) and indirect recursion (a call chain
returns to an earlier procedure) count toward the same limit. Include a termination condition
for recursive calls.
See [CREATE PROCEDURE (Transact-SQL)](/sql/t-sql/statements/create-procedure-transact-sql?view=fabric&preserve-view=true#remarks).

Procedure recursion is separate from recursive CTEs, which aren't supported. See the
[T-SQL surface area](tsql-surface-area.md#limitations).

## Execute stored procedures

Run a procedure with `EXECUTE` or `EXEC`. For T-SQL syntax, see
[EXECUTE (Transact-SQL)](/sql/t-sql/language-elements/execute-transact-sql?view=fabric&preserve-view=true).

In this example, `dbo.usp_MyProcedure` is a placeholder for an existing procedure that doesn't
require arguments:

```sql
EXEC dbo.usp_MyProcedure;
```

### Pass parameter values

When you define a parameter, use an `@` prefix and specify its data type, including string
length or decimal precision and scale. Match the type to your source data. You can use some
data types for parameters and variables even though they're not supported for table columns.
For details, see [Data types](data-types.md).

Pass input values as literals or variables. Prefer named arguments. If you pass arguments by
position, follow the parameter declaration order. After the first named argument, you must
name all remaining arguments.

> [!NOTE]
> Expressions such as `20 + 5` and function calls such as `GETDATE()` aren't valid arguments
> directly in a procedure call. Assign the result to a variable, then pass the variable.

For the `dbo.usp_GetValue` procedure defined earlier:

```sql
EXEC dbo.usp_GetValue @Value = 25;     -- Returns 25.

DECLARE @Input int = 20 + 5;
EXEC dbo.usp_GetValue @Value = @Input; -- Returns 25.
```

For further examples, see
[Specify parameters (Transact-SQL)](/sql/relational-databases/stored-procedures/specify-parameters?view=fabric&preserve-view=true).

### Use default parameter values

A parameter default must be a constant or `NULL`. Omit an optional parameter or pass `DEFAULT`
to use its default. Passing `NULL` supplies a null value, not a request for the default.

```sql
CREATE OR ALTER PROCEDURE dbo.usp_GetValueOrDefault @Value int = 10
AS
    SELECT @Value AS Result;
GO

EXEC dbo.usp_GetValueOrDefault;                  -- Returns 10.
EXEC dbo.usp_GetValueOrDefault @Value = DEFAULT; -- Returns 10.
EXEC dbo.usp_GetValueOrDefault @Value = NULL;    -- Returns NULL.
```

### Return data

A procedure can return data in three ways:

| Mechanism | Use |
| --- | --- |
| Result set | Return rows from a `SELECT` statement to the caller. A procedure can return more than one result set. |
| `OUTPUT` parameter | Return a scalar value, such as a total or row count, into a caller variable. |
| `RETURN` code | Return an integer status code. Use result sets or output parameters for business data instead. |

For more information, see
[Return data from a stored procedure (Transact-SQL)](/sql/relational-databases/stored-procedures/return-data-from-a-stored-procedure?view=fabric&preserve-view=true).

#### Use output parameters

Specify `OUTPUT` in both the definition and the call. Pass a variable to capture the value:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_GetOutput @Value int, @Result int OUTPUT
AS
    SET @Result = @Value;
GO

DECLARE @OutputValue int;
EXEC dbo.usp_GetOutput @Value = 25, @Result = @OutputValue OUTPUT;
SELECT @OutputValue AS OutputValue; -- Returns 25.
```

#### Use return codes

Capture the integer status code in a variable; it isn't a result set:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_ReturnStatus
AS
    RETURN 0;
GO

DECLARE @Status int;
EXEC @Status = dbo.usp_ReturnStatus;
SELECT @Status AS ReturnCode; -- Returns 0.
```

## Security and permissions

To connect to the warehouse or SQL analytics endpoint, you need at least **Read** permission
on the item, either directly or through a workspace role. See [Fabric security](security.md) and
[SQL granular permissions](sql-granular-permissions.md).

If you're a workspace **Admin**, **Member**, or **Contributor**, you can create procedures.

| Operation | Required SQL permission |
| --- | --- |
| Create a procedure | `CREATE PROCEDURE` in the database and `ALTER` on the target schema. |
| Alter a procedure | `ALTER` on the procedure. |
| Drop a procedure | `CONTROL` on the procedure or `ALTER` on its schema. |
| Run a procedure | `EXECUTE` on the procedure. Permissions on statements and referenced objects also depend on ownership chaining. |
| Read a procedure definition | `VIEW DEFINITION` on the procedure. |
| Deny or revoke a permission | `CONTROL` on the procedure. |

You can also meet these requirements through higher-level permissions. To grant a permission,
you need `GRANT OPTION` or a higher permission that lets you grant it.

For example, grant execution and definition access separately. Replace `ProcedureReaders`
with the name of your Microsoft Entra user or group.

```sql
GRANT EXECUTE ON OBJECT::dbo.usp_GetValue TO [ProcedureReaders];
GRANT VIEW DEFINITION ON OBJECT::dbo.usp_GetValue TO [ProcedureReaders];
```

You can't run `CREATE USER`. Fabric creates the database user automatically when you grant
or deny permissions.

Prefer object-level grants. A schema-level `EXECUTE` grant includes current and future
executable objects in that schema.

Use `DENY` to block a permission, including grants inherited through roles or groups.
It doesn't restrict the procedure's owner. For example, block execution:

```sql
DENY EXECUTE ON OBJECT::dbo.usp_GetValue TO [ProcedureReaders];
```

Use `REVOKE` to remove an explicit `GRANT` or `DENY` without blocking other grants.
For example, remove the preceding denial:

```sql
REVOKE EXECUTE ON OBJECT::dbo.usp_GetValue FROM [ProcedureReaders];
```

Removing the denial doesn't restore the earlier explicit `GRANT`. Other grants can still
allow access.

Ownership chaining can allow access to tables through static SQL when the procedure and tables
have the same owner. Dynamic SQL and broken ownership chains require separate permission checks.
See [Permissions (Transact-SQL)](/sql/relational-databases/security/permissions-database-engine?view=fabric&preserve-view=true).

SQL permissions don't secure other access paths to the same lakehouse data, such as Spark.
See [SQL analytics endpoint security](../data-engineering/lakehouse-sql-analytics-endpoint.md#security).

Use parameters for values to avoid
[SQL injection (Transact-SQL)](/sql/relational-databases/security/sql-injection?view=fabric&preserve-view=true).
Parameters can't replace table or column names; concatenating untrusted input is still unsafe.

## Metadata and procedure definitions

Query these catalog views and functions in the database that contains the procedure:

| Catalog view or function | Information |
| --- | --- |
| [sys.objects (Transact-SQL)](/sql/relational-databases/system-catalog-views/sys-objects-transact-sql?view=fabric&preserve-view=true) | T-SQL stored procedures have `type = 'P'` and `type_desc = 'SQL_STORED_PROCEDURE'`. |
| [sys.procedures (Transact-SQL)](/sql/relational-databases/system-catalog-views/sys-procedures-transact-sql?view=fabric&preserve-view=true) | Procedure object IDs, names, schema IDs, and creation and modification dates. |
| [sys.parameters (Transact-SQL)](/sql/relational-databases/system-catalog-views/sys-parameters-transact-sql?view=fabric&preserve-view=true) | Parameter order, names, types, lengths, precision, scale, and output direction. |
| [sys.sql_modules (Transact-SQL)](/sql/relational-databases/system-catalog-views/sys-sql-modules-transact-sql?view=fabric&preserve-view=true) | Procedure source text in `definition`, matched to the procedure by `object_id`. |
| [OBJECT_ID (Transact-SQL)](/sql/t-sql/functions/object-id-transact-sql?view=fabric&preserve-view=true) | Returns a procedure's object ID from its schema-qualified name. Specify `'P'` as the object type. |
| [OBJECT_NAME (Transact-SQL)](/sql/t-sql/functions/object-name-transact-sql?view=fabric&preserve-view=true) | Returns a procedure's name, without its schema, from its object ID. |
| [OBJECT_SCHEMA_NAME (Transact-SQL)](/sql/t-sql/functions/object-schema-name-transact-sql?view=fabric&preserve-view=true) | Returns a procedure's schema name from its object ID. |
| [SCHEMA_NAME (Transact-SQL)](/sql/t-sql/functions/schema-name-transact-sql?view=fabric&preserve-view=true) | Returns a schema name from a schema ID, such as `sys.procedures.schema_id`. |
| [OBJECT_DEFINITION (Transact-SQL)](/sql/t-sql/functions/object-definition-transact-sql?view=fabric&preserve-view=true) | Returns a procedure's T-SQL source text from its object ID, not its name. |
| [sys.sql_expression_dependencies (Transact-SQL)](/sql/relational-databases/system-catalog-views/sys-sql-expression-dependencies-transact-sql?view=fabric&preserve-view=true) | Dependencies recorded from names in procedure definitions, including calls to other procedures. |

For example, resolve a procedure's ID, then retrieve its schema, name, and definition:

```sql
DECLARE @ProcedureId int = OBJECT_ID('dbo.usp_GetValue', 'P');
SELECT @ProcedureId AS ProcedureId,
    OBJECT_SCHEMA_NAME(@ProcedureId) AS SchemaName,
    OBJECT_NAME(@ProcedureId) AS ProcedureName,
    OBJECT_DEFINITION(@ProcedureId) AS ProcedureDefinition;
```

The metadata you can see depends on the objects you own and the permissions you have.
Name and definition lookups can return `NULL` if the procedure doesn't exist or you don't
have metadata permissions.
`EXECUTE` doesn't let you read the definition. These lookups use the current database.
Object IDs aren't globally unique.

To find a T-SQL procedure's parameter defaults, read its definition. `sys.parameters` doesn't
store them in `default_value`.

You can't retrieve the definition if you use `WITH ENCRYPTION`. Keep your original scripts
in source control.

In `sys.sql_expression_dependencies`, filter `referencing_id` by a procedure's object ID to
find its dependencies, or `referenced_id` to find resolved callers in the current database.
Cross-database, unresolved, or caller-dependent references can have a `NULL` `referenced_id`;
also inspect `referenced_database_name`, `referenced_schema_name`, `referenced_entity_name`,
and `is_caller_dependent`. References constructed in dynamic SQL aren't tracked.
To read this catalog view, you need database-level `VIEW DEFINITION` and `SELECT` on
`sys.sql_expression_dependencies`.

For definition-query examples, see
[View the definition of a stored procedure (Transact-SQL)](/sql/relational-databases/stored-procedures/view-the-definition-of-a-stored-procedure?view=fabric&preserve-view=true).

## Related content

- [Tutorial: Transform data with a stored procedure](tutorial-transform-data.md)
- [T-SQL surface area in Fabric Data Warehouse](tsql-surface-area.md)
- [SQL granular permissions in Microsoft Fabric](sql-granular-permissions.md)
- [Views](develop-views.md)
- [Scalar functions](develop-scalar-functions.md)
- [Inline table-valued functions](develop-table-valued-function.md)
- [External functions](develop-external-functions.md)
- [Develop warehouse projects in Visual Studio Code](develop-warehouse-project.md)
- [Stored procedures (Transact-SQL)](/sql/relational-databases/stored-procedures/stored-procedures-database-engine?view=fabric&preserve-view=true)
- [CREATE PROCEDURE (Transact-SQL)](/sql/t-sql/statements/create-procedure-transact-sql?view=fabric&preserve-view=true)
- [ALTER PROCEDURE (Transact-SQL)](/sql/t-sql/statements/alter-procedure-transact-sql?view=fabric&preserve-view=true)
- [DROP PROCEDURE (Transact-SQL)](/sql/t-sql/statements/drop-procedure-transact-sql?view=fabric&preserve-view=true)
- [EXECUTE (Transact-SQL)](/sql/t-sql/language-elements/execute-transact-sql?view=fabric&preserve-view=true)
- [GRANT database permissions (Transact-SQL)](/sql/t-sql/statements/grant-database-permissions-transact-sql?view=fabric&preserve-view=true)
- [GRANT schema permissions (Transact-SQL)](/sql/t-sql/statements/grant-schema-permissions-transact-sql?view=fabric&preserve-view=true)
- [GRANT object permissions (Transact-SQL)](/sql/t-sql/statements/grant-object-permissions-transact-sql?view=fabric&preserve-view=true)
- [DENY (Transact-SQL)](/sql/t-sql/statements/deny-transact-sql?view=fabric&preserve-view=true)
- [REVOKE (Transact-SQL)](/sql/t-sql/statements/revoke-transact-sql?view=fabric&preserve-view=true)
- [SET statements (Transact-SQL)](/sql/t-sql/statements/set-statements-transact-sql?view=fabric&preserve-view=true)
