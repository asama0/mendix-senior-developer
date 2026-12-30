# Java, JavaScript and widgets

## Java actions

Write Java only when microflow activities cannot do it well: libraries, streaming files, heavy
algorithms. Studio Pro regenerates the file, so code outside these markers is lost:

- imports, above the class
- `// BEGIN USER CODE` to `// END USER CODE`
- `// BEGIN EXTRA CODE` to `// END EXTRA CODE`

The action itself (name, parameters, return type) is defined in Studio Pro, which generates the file.
Creating a `.java` file by hand does not create an action. Do not edit generated `proxies`. Deploy the app once so proxies exist before compiling in an IDE.
Prefer managed dependencies (module settings) over jars dropped in `userlib`.

### Retrieve safely

Bind values with `setVariable`. Joining user input into the query string allows XPath injection.

```java
List<IMendixObject> orders = Core.createXPathQuery("//Sales.Order[Status = $status]")
    .setVariable("status", "Submitted")
    .setAmount(1000)
    .setOffset(0)
    .addSort("OrderNumber", true)
    .execute(context);
```

Always set a sort when paging. If the loop changes `Status`, keep the offset at 0, because processed
rows drop out of the result.

### Call microflows and queue work

```java
Boolean ok = Core.microflowCall("Sales.VAL_Order_Submit")
    .withParam("Order", order.getMendixObject())
    .execute(context);

Core.microflowCall("Sales.SUB_Order_SendToERP")
    .withParam("Order", order.getMendixObject())
    .withExponentialRetry(8, Duration.ofSeconds(3), Duration.ofMinutes(1))
    .executeInBackground(context, "Sales.TQ_ERP");
```

Java actions use `Core.userActionCall("Module.Action").withParams(context, ...)`. The generated proxy
`sales.proxies.microflows.Microflows` is type-safe and preferred when the name is fixed.

### Rules

- Use the given context (`getContext()`). A system context bypasses entity access, so use it only
  when the action needs it, and check the user's rights first.
- Log with `Core.getLogger("ModuleName")`, and pass the exception as the last argument.
- Let exceptions propagate, or wrap them with their cause, so the microflow can roll back. An empty
  `catch` hides data loss.
- Close streams with try-with-resources, including `Core.getFileDocumentContent(...)`. Do not read
  large files into a byte array.
- Commit lists with `Core.commit(context, list)`.
- Do not start your own threads for app work. A task queue survives restarts and clustering.
- Do not keep state in static fields: it is not shared between nodes and leaks between users.

### Removed or deprecated

| Old | Use | Since |
| --- | --- | --- |
| `Core.retrieveXPath...` | `Core.createXPathQuery` | removed in 11.0 |
| `commitAsync`, `changeAsync`, `deleteAsync`, `instantiateAsync`, `rollbackAsync` | the synchronous method | removed in 11.0 |
| `Core.isSubClassOf(...)` | `IMetaObject#isSubClassOf` | removed in 11.0 |
| `IContext#clone()`, `IMendixObject#clone()` | `createClone()` | removed in 11.0 |
| `UserAction#context()` | `getContext()` | removed in 11.0 |
| `IMendixObjectMember#setValue(ctx, v, boolean)` | `setValue(ctx, v)` | removed in 11.0 |
| `ICore#addSessionCookies` | `addMendixCookies` | removed in 11.0 |
| `Metrics#counters()`, `gauges()` | `createCounter`, `createGauge` | removed in 11.0 |
| maths inside an XPath query | add `.allowMathOperators(true)` | default changed in 11.0 |
| `IMendixObject#getMember(context, name)` | `getMember(name)` | deprecated |
| `Consumer` event listeners | `BiConsumer<IContext, IMendixObject>` | deprecated in 11.14 |

The Java Migration Tool rewrites many of these. See `upgrades.md`.

## JavaScript actions

Used by nanoflows, and like Java actions defined in Studio Pro first. Keep code between the `BEGIN USER CODE` / `END USER CODE` markers, return a
Promise for asynchronous work, and reject with an `Error` so the nanoflow can handle it. `mx.logger`
was removed in 11.0: use `console`. Studio Pro's consistency check does not catch faults in
JavaScript actions, so test in the browser console with the React client on. Never put secrets here,
since all of it is sent to the user.

## Pluggable widgets

Check the Marketplace and Atlas first. Scaffold with `@mendix/generator-widget`. Use the Pluggable
Widgets API, handle the `loading`, `unavailable` and `available` states of every value, respect
`readOnly`, and check `canExecute` before `execute()`. Studio Pro 11.6 and later ship React 19, where
`findDOMNode` is gone; an incompatible widget still builds, so test it at runtime. Dojo widgets do
not work in the React client.

## Styling

Put custom styles in `theme/web` or a UI module's `themesource/<module>/web`. Do not edit Atlas Core,
because an update overwrites it. Prefer design properties and CSS variables (Atlas 4). Retest styles
when moving to the React client, whose DOM differs slightly.
