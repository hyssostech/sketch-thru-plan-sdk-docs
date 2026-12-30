---
sidebar_label: Saved views and filters
sidebar_position: 18
description: How to read, add, change and delete the saved views of a plan and of the server's Shared library from an app with the JavaScript and .NET SDKs, how to write the filter a view holds, and how to follow changes made by other clients.
---

# Saved views and filters

:::caution Draft
This page needs STP 5.12.1 and version 0.7.0 of the JavaScript or .NET SDK.
**[DRAFT - lands when version 0.7.0 of each SDK is published]**
:::

This page answers these questions:

- What is a saved view, and where is it kept?
- How do I read the views of a plan, and how do I follow changes?
- How do I add, change and delete a view?
- What do I do when someone else changed the view first?
- How do I write a filter?
- What happens with an older STP?

The method and event names are those of the
[OpenRPC contract](../reference/json-api.md#openrpc-schema).

## What a saved view is

A saved view is a named filter that planners can apply to the plan, for example
"Friendly units". It is kept in one of two places:

| Place | Who sees it | Needs a loaded plan |
|---|---|---|
| **The plan** | Every client that has the plan loaded. The views are saved with the plan. | Yes |
| **The Shared library** | Every client of the server, in every plan | No |

STP returns each view (`StpStoredView` in JavaScript, `SavedView` in .NET) with
these properties:

| Property | Description |
|---|---|
| `id` | Unique id, chosen by the client that creates the view. A rename keeps it. |
| `name` | The name a planner sees |
| `filter` | What the view shows; null when the stored view is damaged |
| `author` | Who wrote this version |
| `stamp` | This version's stamp. Every write changes it. |
| `written` | When this version was written (UTC, ISO 8601) |

## Method summary

| Method | Kind | Answered by | JavaScript SDK | .NET SDK |
|---|---|---|---|---|
| `GetPlanViews` | request | the reply | `getPlanViews(timeout?)` | `GetPlanViewsAsync()` |
| `AddPlanView` | request | the reply; `PlanViewAdded` | `addPlanView(view, timeout?)` | `AddPlanViewAsync(view)` |
| `UpdatePlanView` | request | the reply; `PlanViewModified` if the view changed | `updatePlanView(view, baseStamp, timeout?)` | `UpdatePlanViewAsync(view, baseStamp)` |
| `DeletePlanView` | request | the reply; `PlanViewDeleted` | `deletePlanView(id, baseStamp, timeout?)` | `DeletePlanViewAsync(id, baseStamp)` |
| `ListSharedViews` | request | the reply | `listSharedViews(timeout?)` | `ListSharedViewsAsync()` |
| `PublishSharedView` | request | the reply; `SharedViewChanged` | `publishSharedView(view, baseStamp?, timeout?)` | `PublishSharedViewAsync(view, baseStamp)` |
| `DeleteSharedView` | request | the reply; `SharedViewChanged` | `deleteSharedView(id, baseStamp, timeout?)` | `DeleteSharedViewAsync(id, baseStamp)` |

The plan view events go to every client of the session. `SharedViewChanged`
goes to every client of the server, whatever its session.

## Reading views and following changes

Attach the handlers before you connect, then read the views once:

```javascript
stpsdk.onPlanViewAdded = (poid, view, isUndo) => show(view);
stpsdk.onPlanViewModified = (poid, view, isUndo) => show(view);
stpsdk.onPlanViewDeleted = (poid, isUndo) => remove(poid);
stpsdk.onSharedViewChanged = (action, id, view) => {
  // action is 'added', 'modified' or 'deleted'; view is null for 'deleted'
};
await stpsdk.connect('MyApp', 10);

const planViews = await stpsdk.getPlanViews();
const shared = await stpsdk.listSharedViews();
if (!shared.available) console.warn(shared.reason); // this server has no Shared library
```

**Read the views again after `NewScenario`.** A new or loaded plan replaces all
the plan's views, and STP does not send a `PlanViewDeleted` for each one.

## Adding a view

```javascript
const filter = StpSDK.StpFilter.from({
  op: 'and',
  args: [
    { op: 'eq', attr: 'affiliation', value: 'friend' },
    { op: 'eq', attr: 'kind', value: 'unit' }
  ]
});
const view = new StpSDK.StpSavedFilter(
  crypto.randomUUID(), 'Friendly units', 'All friendly units', filter);

const result = await stpsdk.addPlanView(view);
if (result.status !== 'done') console.warn(result.message);
```

In .NET, build the same `StpSavedFilter` and send it with
`SavedViewInput.FromSavedFilter(view)`:

```csharp
var result = await stpRecognizer.AddPlanViewAsync(SavedViewInput.FromSavedFilter(view));
if (result.Status != "done") Console.WriteLine(result.Message);
```

STP does not check that a name is free in a plan. If your app needs unique
names, compare with `GetPlanViews` first. The Shared library does check, and
answers `name_taken`.

## Changing and deleting a view

Send back the `stamp` of the version you read. STP stores the change only if
nobody wrote the view in between:

```javascript
const [stored] = await stpsdk.getPlanViews();
const edited = stored?.toSavedFilter(); // null when this SDK cannot read the view
if (edited) {
  const result = await stpsdk.updatePlanView(
    edited.with(stored.id, 'New name'), stored.stamp);
  if (result.status === 'stale') {
    // Someone changed it first. result.view is the version STP holds now:
    // apply your change to that one, and send its stamp.
  }
}
```

A refused write is an answer, not an error. **Always check `status`**:

| `status` | Meaning | Plan | Shared |
|---|---|---|---|
| `done` | Stored or deleted | Yes | Yes |
| `stale` | Someone wrote the view since you read it, or the id you add already exists | Yes | Yes |
| `gone` | The view no longer exists | Yes | Yes |
| `no_scenario` | The session has no plan | Yes | |
| `name_taken` | Another shared view has the name, ignoring case; `view` holds that one | | Yes |
| `plan_only` | The view picks tasks or hides symbols of one plan, so other plans cannot use it | | Yes |
| `invalid` | STP cannot use the view | | Yes |
| `unavailable` | This server has no Shared library it can use | | Yes |

Nothing is stored unless the status is `done`. `message` holds the reason, as
text to show the user. The call itself fails when STP cannot take it at all,
for example when an update or a delete has a blank stamp. See
[Errors, refusals and timeouts](./errors-and-timeouts.md).

## Writing a filter

A filter is plain JSON. Each node has an `op`:

| `op` | Example | Matches |
|---|---|---|
| `eq` | `{"op":"eq","attr":"affiliation","value":"friend"}` | The attribute has the value |
| `in` | `{"op":"in","attr":"echelon","values":["company","battalion"]}` | The attribute has one of the values |
| `range` | `{"op":"range","attr":"echelon","min":"company","max":"brigade"}` | An ordered attribute is within the limits, both included. You can leave one end out. |
| `subtree` | `{"op":"subtree","unit":{"designator":"2-66 AR"},"includeRoot":true}` | A unit and its subordinates at every level |
| `and`, `or` | `{"op":"and","args":[...]}` | All, or any, of the arguments match |
| `not` | `{"op":"not","arg":{...}}` | The argument does not match |

`STP_FILTER_ATTRIBUTES` in the JavaScript SDK lists every attribute and its
values. Check a filter before you send it: `validate()` returns one line for
each problem, and an empty list when the filter is valid.

`StpFilter`, `StpSavedFilter` and `StpFilterFile` work without a connection to
STP. The two SDKs read each other's filter files. The JavaScript SDK reads,
checks and writes filters; it does not apply them to objects.

:::note Views written by a newer STP
When a newer STP wrote a view that your SDK version cannot read,
`toSavedFilter()` returns null, and `StpFilterFile` lists the view in `skipped`
with the reason. Leave such a view as it is.
:::

## Older STP releases

STP releases before 5.12.1 do not serve these methods. The call fails with
`StpMethodNotServedError` in JavaScript and `StpMethodNotServedException` in
.NET, which name the first release that does.

An older STP never sends the events, and nothing tells you so. Call
`GetPlanViews` before you rely on the plan view events, and `ListSharedViews`
before you rely on `SharedViewChanged`.
