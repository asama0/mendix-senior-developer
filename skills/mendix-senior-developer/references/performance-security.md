# Performance, security and review

## Performance: measure first

Decide whether the page or the server is slow. Many requests in the browser network tab points to
the page; one long request points to a microflow or query. Find the slow activity with timers,
`LogMinDurationQuery` or cloud metrics before changing anything, and report before and after figures.
Use production-like data volumes.

Common fixes, usually in this order of value (codes are Best Practice Recommender rules):

1. Move retrieves and commits out of loops (MXP004, MXP005). Commit an object once (MXP012).
2. Page large retrieves in batches and commit about 1000 at a time.
3. Replace calculated attributes used on pages with stored ones (MXP001). Delete unused ones (MXP002).
4. Index attributes used in sorting and XPath (MXP003, MXP007) on read-heavy entities with roughly
   10,000 or more rows. Skip Booleans and enumerations, which gain little. Indexes slow down writes.
5. Simplify access rules: remove duplicates (MXP010) and negated pairs (MXP013). They are added to
   every query, and users with several roles get them combined.
6. Order XPath cheap and specific first (MXP015).
7. Flatten nested data and list views (MXP011) and load tabs or pop-ups on demand.
8. Put create, change and delete near the end of the microflow so locks are short (MXP014).
9. Turn UI-only microflows into nanoflows (MXP006), except where security depends on them.
10. Use OQL or a view entity for reporting instead of looping over objects.

## Security

- Production security level in every shared environment. Build with it on from the start.
- Entity access is the real boundary. Hiding a button or page does not protect data, because the
  client can request any object the role may read.
- Start from no access. Give read and write per member, and constrain rows by XPath, for example
  `[Sales.Order_Account = '[%CurrentUser%]']`. Leave default rights for new members at None.
- Rules are additive: one loose rule for a role overrides all its strict ones.
- `System.User` has built-in rules that specializations such as `Administration.Account` cannot
  restrict. A role that manages other roles can read those users, so limit user management.
- Turn on *Apply entity access* for microflows started by users. If one needs more rights, keep it
  small and check in it that this user may act on **this** object.
- Validate on the server. Page and nanoflow validation can be bypassed.
- Protect status and ownership fields: read-only for the role, changed only by a microflow.
- Anonymous users: a dedicated user role and module roles (MXS005, MXS008), no write access to
  persistable entities (MXS006), no user management (MXS007), no Administration roles (MXS009).
- Published REST, OData and SOAP: authentication, specific roles, and only the needed attributes.
- Bind variables in Java XPath. For Database Connector or JDBC use parameters.
- Secrets never go in the model, client-exposed constants, logs or version control.
- Keep the platform patch level and Marketplace modules up to date.

`mendix legacy export-security-overview` exports roles and rights for review.

## Review checklist

- **Data:** delete behaviour, unique rules, migration of existing rows, transaction boundaries.
- **Security:** access per role, entity access setting, published services, microflow access.
- **Correctness:** empty checks, error handlers that log, idempotent tasks, time zones, rounding.
- **Performance:** database work in loops, indexes, unbounded retrieves, events on bulk commits.
- **Maintainability:** one purpose per microflow, about 25 activities at most, names that match the
  convention, no copied logic, annotations that explain why, unused documents removed.
- **Tests:** important rules covered by unit tests or testflows, and tried with every role.

Finding format: `[Severity] Module.Document - problem -> consequence -> fix`.
