---
title: OneLake security integrations reference
description: View the API references for integrating with OneLake security.
ms.reviewer: aamerril # Product team ms alias(es)
# author: Do not use - assigned by folder in docfx file
# ms.author: Do not use - assigned by folder in docfx file
ms.topic: how-to
ms.custom:
ms.date: 12/09/2026
ai-usage: ai-assisted
#customer intent: As a Fabric user, I want to learn how to create and manage OneLake security so that I can control access to specific folders in my lakehouse and ensure data security.
---

# OneLake security integration reference

The integration reference includes the API specifications for integrating with OneLake security to read data and enforce security. Today OneLake supports APIs for using authorized engine access to data.

## Authorized engine APIs

Use [Get Principal Access Records](/rest/api/fabric/core/onelake-data-access-security/get-principal-access-records) for new and existing integrations. The legacy Get authorized access for a principal API is deprecated and will be completely disabled on **July 1, 2027**. Complete the [full API migration](./onelake-security-integrations-external-engines.md#migrate-from-the-deprecated-api) before that date.

| API | Description | Status |
| --- | --- | --- |
| [Get Principal Access Records](/rest/api/fabric/core/onelake-data-access-security/get-principal-access-records) | Returns a principal's effective access, including permitted and denied paths and row-level and column-level constraints. | Preview; use this API. |
| [Get authorized access for a principal](./authorized-access-for-principal-reference.md) | Retained legacy contract for existing integrations. | Deprecated; completely disabled July 1, 2027. |

## Related content

* [OneLake security integrations overview](./onelake-security-integrations-overview.md)
* [OneLake security integrations guide](./onelake-security-integrations-external-engines.md)