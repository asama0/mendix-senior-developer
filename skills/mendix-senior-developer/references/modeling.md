# Modeling

Contents: naming, domain model, microflow or nanoflow, commits, error handling, retrieves and XPath,
expressions, task queues, integrations.

## Naming

If the app already has a convention, follow it. Otherwise use the Mendix one:
`{PREFIX}_{Entity}_{Operation}`, for example `ACT_Vendor_StartWorkflow`.

| Prefix | Use | Prefix | Use |
| --- | --- | --- | --- |
| `ACT_` | button or menu action (`IVK_` in old apps) | `SUB_` | sub-microflow |
| `DS_` | data source | `VAL_` | validation |
| `OCH_` / `OEN_` / `OLE_` | on change / enter / leave | `CAL_` | calculated attribute |
| `BCO_` / `ACO_` | before / after commit | `BCR_` / `ACR_` | before / after create |
| `BDE_` / `ADE_` | before / after delete | `BRO_` / `ARO_` | before / after rollback |
| `SCE_` | scheduled event | `ASU_` / `BSD_` / `HCH_` | after startup / before shutdown / health check |
| `CRS_` / `PRS_` | consumed / published REST | `CWS_` / `PWS_` / `POS_` | consumed / published SOAP, published OData |
| `WFA_` / `WFS_` / `WFC_` | workflow assignment / system action / on created | `TEST_` or `UT_`, `TF_` | unit test, testflow |
| `ENUM_`, `SNIP_` | enumeration, snippet | `IMM_` / `EXM_` / `JSON_` | import / export mapping, JSON structure |

Pages use suffixes: `_Overview`, `_New`, `_Edit`, `_NewEdit`, `_View`, `_Select`, `_Workflow`.
Entities and attributes: singular, PascalCase, no abbreviations or underscores. Technical attributes
start with `_`. Modules: UpperCamelCase, named after one responsibility.

## Domain model

- Treat a module as a replaceable service. Avoid circular module dependencies.
- Use non-persistable entities for wizard state, search filters and API payloads.
- Prefer an enumeration or a one-to-one association over inheritance. Keep inheritance to two levels
  at most, since each specialization adds joins and access rules to queries.
- Access rules are **not inherited** from a generalization. Define them, with XPath, on every
  specialization.
- Set delete behaviour on every association deliberately, or orphans pile up.
- Prefer stored attributes over calculated ones: a calculated attribute runs its microflow whenever
  the object is retrieved. When converting, migrate the existing rows, which only get the default.
- Uniqueness checked in a microflow can be beaten by two simultaneous requests. Add a unique
  validation rule on the entity as well.
- Event handlers run on every commit with events, including bulk ones. Keep them small and never let
  an after-commit handler commit its own object with events, which recurses.

## Microflow or nanoflow

Use a nanoflow for UI logic, offline apps, and logic without database work. Use a microflow for
several database actions, trusted validation, integrations with secrets, and anything that must be
atomic. Nanoflows run on the user's device, so treat their checks as convenience and repeat the
important ones on the server. Nanoflows do not support `$currentSession`, `$latestHttpResponse` or
`$latestSoapFault`.

## Commits

A Mendix commit sends an INSERT or UPDATE. The database COMMIT happens only when the outermost
microflow finishes. As a result:

- Other users, and systems you call mid-microflow, cannot see the change yet.
- *Rollback object* returns to the last Mendix commit. An error rolls the database back to the last
  savepoint.
- **After a database rollback, the object in memory keeps its values but is marked unchanged.
  Committing it again writes nothing.** Change the attributes again before the second commit.
- Deleting a new, never-committed object and then committing it does write it to the database.
- *With events = No* skips event handlers and most validation rules.
- *Refresh in client = Yes* reloads data sources. Use it once at the end, and not for bulk commits.
  Inside a microflow called from an offline or native app it is ignored.

Collect objects in a list and commit the list after the loop, in batches of about 1000 for volume.

## Error handling

| Option | Database changes | Flow |
| --- | --- | --- |
| Rollback (default) | all reverted | aborts, error goes to the caller |
| Custom with rollback | all reverted, including the caller's | follows the error flow |
| Custom without rollback | those made before the failing activity are kept | follows the error flow |
| Continue | kept | carries on, **nothing is logged** |

- End the error flow with an *error event* if the caller must know, or an *end event* if it is handled.
- Log first in every custom handler: `$latestError/Message`, `$latestError/ErrorType`,
  `$latestError/Stacktrace`, plus the business key. No personal data or secrets.
- With *Custom with rollback*, do not update an object that was created outside the error flow and
  has been rolled back. Create a new log object instead.
- Use *Custom without rollback* on REST calls whose failure you want to record. Avoid *Continue*.

## Retrieves and XPath

- **From database** applies XPath, sort and range in SQL and does not return new uncommitted objects.
- **By association** starts from the object in memory and can include uncommitted changes. A
  mismatch between these two explains many "missing" or "old" value bugs.
- Never retrieve or commit inside a loop. Retrieve once, then use list operations (Find, Filter).
- Set range to *First* when one object is expected, and always check the result for `empty`.
- For a count, use Retrieve followed by Aggregate list and do not use the list elsewhere, so the
  runtime can do it in SQL.

```
[Status = 'Submitted' and Sales.Order_Customer = $Customer]
[Sales.Order_Customer/Sales.Customer/Name = $Name]
[DueDate < '[%CurrentDateTime%]']
[not(Sales.Invoice_Order/Sales.Invoice)]
[Sales.Order_Account = '[%CurrentUser%]']
```

Enumeration values are compared by key as a string, Booleans with `true()` and `false()`, missing
values with `= empty`. Put cheap and specific conditions left of `and`; put `not()` and `contains()`
to the right. Calculate values before the XPath and pass them in as variables.

## Expressions

- Object path `$Order/Total`, over an association `$Order/Sales.Order_Customer/Sales.Customer/Name`.
- Enumeration `Sales.ENUM_OrderStatus.Submitted`; conditional `if ... then ... else ...`.
- Division is `div` or `:`, not `/`. Remainder is `mod`.
- Check the object before its member: `$Order != empty and $Order/Total != empty`.
- For blank text use `trim($Order/Reference) = ''`, which handles both `empty` and `''`. The two are
  different values in microflows, and in nanoflows on the new string behaviour (see `upgrades.md`).
- `[%CurrentDateTime%]` is a moment in time and has no UTC variant. Date functions such as
  `formatDateTime` use the user's time zone; use their `UTC` variants when it must not matter, and
  test around midnight.
- Use Decimal for money, never a floating-point type in Java.

## Task queues

Use one for slow, retryable or bulk work.

- The task starts only after the calling transaction succeeds, and gives no return value.
- Pass only committed persistable objects. A new or changed one raises a runtime error.
- One or two threads are normally enough. Total threads must stay below the database connections.
- A task can run more than once (retry, or a node that dies), so make it idempotent: check a status
  or external key before acting.
- Check outcomes in `System.ProcessedQueueTask`. Do not count or write `System.QueuedTask`.
- For volume, process a batch per task and let it queue the next batch.

## Integrations

Set a timeout on every call, handle non-2xx responses, and log a correlation key. Keep URLs in
constants per environment and secrets in private or encrypted settings. Do not hold a transaction
open around a slow call: commit, then call from a task queue. Map to non-persistable entities first,
validate, then write to persistable ones. Published services need authentication, a specific module
role, input validation and paging.
