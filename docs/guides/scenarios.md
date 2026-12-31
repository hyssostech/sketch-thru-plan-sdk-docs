---
mdx:
  format: mdx
id: scenarios
title: Scenarios
sidebar_position: 5
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Scenarios

STP scenarios are collections of related objects. A scenario consists of a friendly and a hostile Course of Action (COA), each of which may include Symbols, Tasks, and Task Org/ORBATs.

STP supports **collaboration** — multiple UI apps connected to the Engine can share edits, observe each other's actions, and build upon each other's work. This shared context is a *scenario*.

:::note
Client apps should always load a scenario as the basis for interaction — a new blank one, one loaded from storage, or one joined from the Engine.
:::

## Creating a New Scenario

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
await stpsdk.createNewScenario("MyApp");
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
await stp.CreateNewScenarioAsync("MyApp");
```

</TabItem>
</Tabs>

Any previously loaded scenario is discarded. Connected clients may see delete events as the previous context is cleared.

## Joining an Active Scenario

If a scenario is already loaded in STP (from a previous run or another client), join it:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
if (await stpsdk.hasActiveScenario()) {
    await stpsdk.joinScenarioSession();
}
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
if (await stp.HasActiveScenarioAsync())
    await stp.JoinScenarioSessionAsync();
```

</TabItem>
</Tabs>

This replays symbol and task events locally (via your `onSymbolAdded`, `onTaskAdded`, etc. handlers; `OnSymbolAdded`, `OnTaskAdded` in .NET) so your app can render the current state. **Events are not broadcast to other clients** — each client joins independently.

:::info
`hasActiveScenario()` checks for a "planning_scenario" object created by `createNewScenario()` or `loadNewScenario()`. If you receive `false` even though objects exist, use `getScenarioContent()` as a fallback.
:::

## Writing Without a Scenario

STP does not refuse a write when no scenario is active. `addSymbol`, `addTask`,
the imports and the other writes create their objects as usual, but
`hasActiveScenario()` stays `false` until a client calls `createNewScenario()`
or `loadNewScenario()`. Create or load a scenario before you write.

Clients that apply the contract's call validations refuse such writes before
sending them, because each write lists the `activeScenario` precondition. The
STP MCP server does this, and so does the .NET SDK's `StpCallValidations` when
you run it before a call. An SDK call made without those checks is sent as it is.

## Saving Scenarios

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
if (await stpsdk.hasActiveScenario()) {
    let content = await stpsdk.getScenarioContent();
    // Save 'content' to persistent storage
}
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
if (await stp.HasActiveScenarioAsync())
{
    string content = await stp.GetScenarioContentAsync();
    // Save 'content' to persistent storage
}
```

</TabItem>
</Tabs>

The returned string is STP's native serialization format, ready for `loadNewScenario()`.

## Loading Scenarios

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
await stpsdk.loadNewScenario(content);
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
await stp.LoadNewScenarioAsync(content);
```

</TabItem>
</Tabs>

Unlike `joinScenarioSession()`, load events **are propagated to all clients** in the session, updating everyone with the same content.

## Synchronizing Content

`syncScenarioSession()` is a **bidirectional** merge of local content with STP's state:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
await stpsdk.syncScenarioSession(content, 90);
```

</TabItem>
<TabItem value="cs" label="C#">

The .NET call has a fixed 30-second timeout for string content.

```csharp
await stp.SyncScenarioSessionAsync(content);
```

</TabItem>
</Tabs>

This is useful when parts of a plan were developed offline and need to be reconciled with a collaborative session. Synchronization rules:

1. Objects only in the loaded content → **added** to the session
2. Objects in both → the **more recent** version (by timestamp) wins
3. Objects marked as deleted in the loaded content → **deleted** in the session (but not vice-versa)

The order in which events arrive after a load, a join or a sync is described in [Event ordering and concurrent edits](./events-and-ordering.md).

:::caution
These rules are lenient and leave space for potential conflicts. Proper division of labor — so users know who "owns" which objects — is the primary conflict avoidance strategy.
:::

## Startup Pattern

A recommended startup sequence:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
map.load();

if (!(await stpsdk.hasActiveScenario())) {
    await stpsdk.createNewScenario(appName);
    log("New scenario created");
} else {
    log("Active scenario found — Join or Sync to display content");
}
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
if (!await stp.HasActiveScenarioAsync())
{
    await stp.CreateNewScenarioAsync(appName);
    Console.WriteLine("New scenario created");
}
else
{
    Console.WriteLine("Active scenario found — Join or Sync to display content");
}
```

</TabItem>
</Tabs>

## All Methods

| Method (JavaScript) | Description |
|--------|-------------|
| `createNewScenario(name, timeout?)` | Create a blank scenario, discarding any previous one |
| `hasActiveScenario()` | Check if a scenario is loaded in STP |
| `joinScenarioSession(timeout?)` | Replay current scenario locally |
| `getScenarioContent(timeout?)` | Retrieve scenario as a serialized string |
| `loadNewScenario(content, timeout?)` | Load scenario from string (broadcasts to all clients) |
| `syncScenarioSession(content, timeout?)` | Bidirectional merge of content with session state |

All JavaScript methods return Promises and accept an optional `timeout` in seconds (default: 30). The .NET methods have the same names in PascalCase with an `Async` suffix, return tasks, and take a `CancellationToken`; their request timeout is fixed at 30 seconds.

---

:::info Source & Samples
Full scenario management sample: [sketch-thru-plan-sdk-js/samples/scenario](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/samples/scenario)

.NET: [sketch-thru-plan-sdk-net/samples/ScenarioSample](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/samples/ScenarioSample)
:::
