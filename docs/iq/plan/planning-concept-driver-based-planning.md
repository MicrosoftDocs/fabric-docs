---
title: Driver-Based Planning in Fabric Plan
description: Driver-based planning in Fabric Plan calculates target rows from business drivers and assumptions. Learn the concept of drivers and driver-based planning in Fabric Plan.
ms.date: 12/02/2026
ms.topic: concept-article
---

# Driver-based planning - the business planning methodology

Driver-based planning is a business planning methodology that uses key business drivers, historical data, and planning assumptions to calculate and project business outcomes. Instead of entering values independently for every planning period, you define relationships between business inputs and calculated outputs. These relationships help you build dynamic budgets, plans, and forecasts that respond to changes in business assumptions.

:::image type="content" source="media/planning-concept-driver-based-planning/how-driver-works.png" alt-text="Diagram showing a target row calculated from a driver row, an operation (×), and an operand that's either a constant or a value by period.":::

> [!NOTE]
> The operand can be a constant value throughout the years or you can introduce values by month. So, for a year, you can enter up to 12 different values.

Fabric Plan supports driver-based planning through its [Row Model](./planning-row-model/planning-concept-row-model.md), which transforms planning sheet rows into dynamic planning elements called drivers. By setting drivers on a row model, you can define how target rows derive their values from other rows, apply additional calculation logic, and quickly adjust planning assumptions. This extends the row model's capabilities to support flexible budgeting, planning, and forecasting.

## How driver-based planning works

Driver-based planning starts with identifying the business variables that influence the outcomes you want to plan. These variables can include operational metrics, financial measures, historical values, or planning assumptions.

You define relationships between these inputs and business outputs using formulas, calculations, or proportional logic. When you change a driver value or assumption, the dependent values recalculate based on the defined relationship.

For example, you can forecast current-year revenue using previous-year revenue and an expected growth rate.

Common driver relationships include:

- Revenue = Selling Price x Units Sold
- Current Year Revenue Forecast = Previous Year Revenue × (1 + Expected Growth Rate)
- Marketing Spend = Revenue × Marketing Allocation Percentage

| Target or output row | Driver or source row | Operation | Operand |
|---|---|---|---|
| Revenue | Selling Price | Multiplication | Units Sold (constant or value by month) |
| Current Year Revenue Forecast | Previous Year Revenue (offset by 1 year) | Multiplication | 1 + Expected Growth Rate (constant) |
| Marketing Spend | Revenue | Multiplication | Marketing Allocation Percentage (constant or value by month) |

By adjusting driver values and assumptions, you can evaluate different business scenarios and understand their impact on the overall plan.

> [!NOTE]
>
> Fabric plan's driver configuration currently supports one driver row for each target row. It doesn't support multiple driver rows for a single target row.
>
> For calculations involving relatively constant drivers, such as `Cost = Headcount × Cost per Employee`, use the basic row model to define the target row and its driver relationships. You can then apply forecasting feature to derive planning values.

## When to set drivers and use driver-based planning

Use driver-based planning when you need to:

- Introduce additional metrics as drivers beyond the relationships defined in the basic row model.
- Quickly adjust assumptions and evaluate their impact on target values.
- Use the output of one calculation as a driver for another row.

### Key concept

**Business drivers along with configured operation with operands determine planning outcomes.**

A driver can represent an input, historical value, assumption, calculation, or even a business outcome. You define relationships between drivers and target rows to create a connected planning model.

## How Fabric plan supports driver-based planning

Fabric plan supports driver-based planning through the row model and its driver input configuration capabilities.

### Row model: the foundation for driver-based planning

The row model is the agile driver framework that transforms rows in a planning sheet into dynamic planning elements called drivers. You build the model by representing business inputs, calculations, and outcomes as rows and defining relationships between them.

For example, you can create a *Revenue* calculation using two driver rows: *Units Sold* and *Selling Price*.

`Revenue = Units Sold × Selling Price`

The row model provides the structure for organizing these drivers and defining the relationships between them. However, building a model using drivers as rows is only the foundation. To make the model more dynamic and support additional planning logic, you can **set driver inputs on target rows**.

### Setting drivers: Extending the row model

Driver-based planning builds on the row model by allowing you to configure how a target row derives its values from other rows. When you set a driver, you configure a target row by specifying its source driver row, measure, calculation, and other parameters that determine how plan derives the target values.

When you set a driver, you configure a target row by specifying its source driver row, measure, calculation, and other parameters that determine how Plan derives the target values.

### Example

For example, consider a basic profit model built using income and costs. The row model establishes the relationship:

`Total Profit = Total Income - Total Costs`

You can extend this model by setting a driver on the *Commercial Operational Expenses* and configuring it to calculate 10% of *Revenue*.

:::image type="content" source="media/planning-concept-driver-based-planning/example.png" alt-text="Screenshot of the Set Driver option and Edit Driver pane configuring Commercial Opex as 10 percent of Revenue forecast." lightbox="media/planning-concept-driver-based-planning/example.png":::

Similarly, you can configure a driver on the current year revenue row to reference previous year revenue using an offset and apply an expected growth rate.

`Current Year Revenue = Previous Year Revenue × (1 + Growth Rate)`

:::image type="content" source="media/planning-concept-driver-based-planning/revenue-offset-example.png" alt-text="Screenshot of a planning grid with the Revenue row highlighted, showing a Forecast driver using a -1Y offset of Sum of Amount multiplied by 1.10." lightbox="media/planning-concept-driver-based-planning/revenue-offset-example.png":::

These examples show how driver-based planning builds on the row model and introduces additional flexibility beyond the relationships defined in the row model. The row model establishes the underlying business relationships, while setting drivers introduces additional calculations, historical references, and planning assumptions to derive target values.

## Driver and Distribution modes

Fabric plan supports two modes for configuring driver-based inputs: **Driver** and **Distribution**.

- **Driver mode** calculates target values using values from another row and a defined calculation. You specify a driver row, measure, operation, and operand. For example, calculate operating expenses as 5% of revenue.

- **Distribution mode** allocates a total value across planning periods. You can distribute values equally or use the proportions of another row to determine how much each period receives. For example, distribute an annual marketing budget across quarters based on the quarterly Revenue distribution.

Both modes help reduce manual data entry and establish consistent planning logic. Driver mode derives values from business relationships, while Distribution mode allocates known values across periods.

## Benefits of driver-based planning

Driver-based planning helps you build flexible, connected budgets, plans, and forecasts while reducing manual effort. It provides the following benefits:

- **Simplified and consistent planning:** Define relationships between business inputs and outputs, and apply consistent calculation logic across planning periods instead of entering values independently.
- **Dynamic calculations:** Change driver values or assumptions and automatically recalculate dependent target rows without manually updating each period.
- **Flexible budgeting and forecasting:** Use operational metrics, historical performance, and planning assumptions to derive budgets and forecasts. Reference values from previous periods using offsets, and apply growth rates or percentages to project future outcomes.
- **Additional planning logic:** Extend existing Row Model calculations by introducing additional drivers and assumptions. For example, calculate *Marketing Spend* as 5% of *Revenue*, even when this relationship isn't part of the original Row Model.
- **Faster scenario analysis:** Quickly adjust assumptions, such as expected revenue growth or cost percentages, to evaluate their impact on business outcomes.
- **Improved transparency and connected planning:** Understand how business inputs and assumptions influence calculated outputs. Use the output of one calculation as a driver for another row to maintain connected planning logic.
- **Greater planning agility:** Adapt planning models as business requirements change, enabling finance and operational teams to respond quickly to new assumptions and business scenarios.

## Common use cases

Use driver-based planning for the following business planning scenarios:

| Use case | Description |
|---|---|
| **Financial planning and analysis (FP&A)** | Build connected financial plans using revenue, expenses, margins, and other financial drivers. |
| **Budgeting** | Calculate departmental budgets using historical expenses, expected growth, and allocation assumptions. |
| **Revenue planning and forecasting** | Project revenue using sales volumes, pricing assumptions, historical performance, and expected growth rates. |
| **Profit and loss (P&L) planning** | Model relationships between revenue, operating costs, and profitability. |
| **Headcount planning** | Forecast workforce requirements and salary expenses using headcount and average compensation. |
| **Sales planning** | Project sales performance using sales representatives, sales targets, units sold, and average selling prices. |
| **Supply chain planning** | Estimate production requirements, inventory needs, and procurement costs using demand and operational drivers. |
| **Operations planning** | Forecast resource requirements and operating expenses using production volumes and resource consumption assumptions. |

## How driver-based planning relates to other planning models

Fabric plan provides two modeling frameworks that support different approaches to building planning logic:

- **Measure Model - the semantic enrichment framework:** Uses existing semantic model measures as a foundation for planning. It allows you to extend established business measures with planning-specific calculations and assumptions.
- **Row Model - the agile driver framework:** Transforms planning sheet rows into dynamic drivers. It allows you to define relationships and calculations directly within the planning layer.

**Driver-based planning** is a business planning methodology that builds on the row model. The row model provides the structure for defining business drivers and their relationships, while driver configuration enables users to introduce additional calculation logic, reference values across periods, and adjust assumptions to derive target values.

Together, these capabilities help you build flexible, connected budgets, plans, and forecasts using business inputs, historical data, and planning assumptions.

## Related content

[Configure driver-based planning](./planning-how-to-configure-driver-based-planning.md).
