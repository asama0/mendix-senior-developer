# Debugging

## Method

1. **Pin it down.** Exact message, version, environment, role, one record that fails and one that works.
2. **Place it.** Studio Pro error (design time), startup, server, client, or data.
3. **Read the whole stack trace.** The last `Caused by` is usually the cause. The Mendix part names
   the microflow and activity.
4. **Split the difference.** Works for admin but not for a user means security. Works locally but not
   in the cloud means configuration, data volume, database type or network. Works once and then
   fails means state or concurrency.
5. **Test one cause at a time**, fix, then prove it by repeating the failing case with the same role.

## Tools

- Microflow and nanoflow debugger with conditional breakpoints. Do not leave breakpoints on in production.
- Log levels per node. Raise only the node you need and set it back: `ConnectionBus` nodes at Debug
  or Trace show retrieves and can contain data.
- `LogMinDurationQuery` runtime setting (for example 500) logs slow queries.
- Browser dev tools for page loads, failed requests and client errors.
- From 11.18 the error dialog shows an **Error ID** that also starts the matching log line. Ask for it.
- `mx check` or `mendix app check` for consistency errors, warnings and deprecations.

## Symptom to cause

| Symptom | Check first |
| --- | --- |
| Commit runs but the value is not saved | Rolled back by a later error, then recommitted while marked unchanged; a before-commit handler returning false; a different instance changed; no write access |
| Value is saved but the page shows the old one | *Refresh in client* off; the widget's data source not reloaded; a second instance of the object |
| Grid or list is empty for one role | Entity access XPath, missing read access on an association in the path, module role not mapped to the user role |
| Attribute is blank or read-only for one role | Member access in the access rule; rules on a specialization are not inherited |
| Queued task fails once and never retries | Its error flow ends in an end event, so the task counts as `Completed`. End with an error event |
| Failure log or status is missing after an error | The error flow ends in an error event, which rolls it back. See `modeling.md` |
| User sees people an XPath on `Administration.Account` should hide | The role's *User management* in App Security gives built-in read access to `System.User`; then a second access rule |
| Button is not visible | Microflow or page access for the role, then conditional visibility |
| Works in the microflow, fails when called from another | *Apply entity access* differs between the two |
| Object is `empty` after a retrieve | Not committed yet, XPath too narrow, entity access applied, time zone in a date filter |
| Null or empty error in an expression | A missing object on the path. Add the check at the source, not only where it fails |
| Duplicate records | Double-click (disable the button during the action), a retried task, no unique rule |
| Update conflict or concurrent modification error | Two processes writing the same object. Shorten the transaction, commit once, or queue the work |
| Scheduled event or task does not run | Disabled in that environment, still running, status in `System.ProcessedQueueTask` (`Failed`, `Incompatible` after a model change) |
| "Timeout waiting for idle object" / connection pool error | Long transactions, REST calls inside them, or more queue threads than connections |
| `OutOfMemoryError`, Java heap space | Unbounded retrieve, large files read into memory, lists kept in a session |
| REST works in Postman but not in Mendix | Headers, encoding, proxy, TLS certificate, timeout, constant value in that environment |
| `NoSuchMethodError`, `ClassNotFoundException` | Two versions of one jar in `userlib`/`vendorlib`, or a module built for another version |
| Java compile errors after an upgrade | Removed APIs. See `upgrades.md` |
| Page or widget breaks after an upgrade | Outdated widget, React client incompatibility, old Atlas Core |
| Nanoflow condition changed after moving to 11 | `empty` and `''` are no longer the same on the client |
| "A microflow that does not apply entity access can only call microflows that also do not apply entity access" | Often `System.ShowHomePage` after upgrading to 11. Use the *Show home page* activity directly |
| CE error in Studio Pro | Double-click it to open the exact element. Fix the first error in a chain, since others often follow from it |

## Stuck local environment

In this order, testing after each: F4 (synchronize app directory), *App > Clean Deployment Directory*,
update widgets, check the Java version in App Settings. Version control conflicts are resolved in
Studio Pro, never in the raw files. Do not delete the local database or a branch without the user's
explicit agreement.

## Production incident

Restore service first (roll back the deployment or disable the scheduled event), and save logs and
metrics before restarting. Test data repairs on a restored backup, take a fresh backup, and write
the repair as a repeatable batch microflow with logging.

## Bug report format

```
Cause:     what is wrong, and the evidence for it (or "most likely", with what would confirm it)
Fix:       build spec or code
Verify:    steps, role and data that prove it
Also check: other places with the same pattern
```
