---
sidebar_label: Naming conventions
sidebar_position: 19
description: How to read the naming convention STP uses for unit and graphic names, add names for one plan or for the whole server while STP runs, check a change before publishing it, and follow changes, with the JavaScript and .NET SDKs.
---

# Naming conventions

:::caution Draft
This page needs STP 5.12.1 and version 0.7.0 of the JavaScript or .NET SDK.
**[DRAFT - lands when version 0.7.0 of each SDK is published]**
:::

This page answers these questions:

- Which names does STP recognize, and how do I read the convention in force?
- How do I add names for one plan, or for every plan on the server?
- How do I see what a change does before I publish it?
- What do I do when someone else published first?
- How does my app follow changes?

The method and event names are those of the
[OpenRPC contract](../reference/json-api.md#openrpc-schema).

## What a naming convention is

STP comes with lists of names (word lists) and with rows that say which lists
apply to which symbols. You can change both while STP runs. Your changes are
kept in layers over what STP comes with:

| Layer | Applies to |
|---|---|
| `global` | Every plan on the server |
| `plan` | The loaded plan. The names are saved with it. |

Each layer has a **stamp** that identifies its content. You send the stamp back
when you publish, so that two people cannot overwrite each other's changes.

## Method summary

| Method | Kind | Answered by | JavaScript SDK | .NET SDK |
|---|---|---|---|---|
| `GetNaming` | request | the reply | `getNaming(timeout?)` | `GetNamingAsync()` |
| `PublishNaming` | request | the reply; `NamingChanged` if the convention of the loaded plan changed | `publishNaming(target, layer, baseStamp?, checkOnly?, timeout?)` | `PublishNamingAsync(target, layer, baseStamp, checkOnly)` |

:::caution A publish replaces the whole layer
Start from the layer's current content and send all of it with your change. A
name that you leave out is removed. A null layer removes all the customizations
of that layer.
:::

## Reading the convention

`GetNaming` returns everything that differs from what STP comes with:

| Property | Description |
|---|---|
| `stamp` | Identifies the whole convention in force |
| `layers` | The layers in it, each with its own `stamp` |
| `word_lists` | Every word list that differs |
| `naming_rows` | Every naming row that differs |
| `registrations` | Every added list, with the part of the name it fills |
| `issues` | Conflicts STP found, and the items it left out |

If your app builds something from the convention, such as name suggestions or a
speech model, keep the `stamp` with it. Do the work again only when the stamp
changes.

## Publishing names

Check first, then publish. This example adds one name for every plan on a
server that has no `global` layer yet:

```javascript
const naming = await stpsdk.getNaming();
const base = naming.layers.find((l) => l.layer === 'global')?.stamp; // undefined: no layer yet
const layer = {
  word_lists: [
    { name: 'MISCELLANEOUSDESIGNATORS', mode: 'extend', entries: ['COBALT'] }
  ]
};

// Stores nothing: check.effects says what would change
const check = await stpsdk.publishNaming('global', layer, base, true);
if (check.status === 'check_only') {
  const result = await stpsdk.publishNaming('global', layer, base);
  if (result.status !== 'applied') console.warn(result.status, result.message);
}
```

The same change in .NET:

```csharp
var naming = await stpRecognizer.GetNamingAsync();
var baseStamp = naming.Layers?.FirstOrDefault(l => l.Layer == "global")?.Stamp ?? "";
var layer = new NamingCustomization
{
    WordLists = new List<WordListChange>
    {
        new WordListChange
        {
            Name = "MISCELLANEOUSDESIGNATORS",
            Mode = "extend",
            Entries = new List<string> { "COBALT" }
        }
    }
};
var result = await stpRecognizer.PublishNamingAsync(NamingTarget.Global, layer, baseStamp);
```

A word list change has a `mode`. `extend` adds `entries` to the list and drops
the names in `remove`. `replace`, the default, makes `entries` the whole list.

Read `status` in the answer:

| `status` | Meaning |
|---|---|
| `applied` | Stored and in force. Items that STP could not use are left out and listed in `notice.issues`. |
| `check_only` | Nothing stored; `effects` says what would change |
| `stale_base` | Someone published since your `baseStamp`. Nothing stored: read the convention again, apply your change to it and publish again. |
| `refused` | Nothing stored; `message` says why. A `plan` publish with no plan loaded is refused. |

To make sure that a `plan` publish goes to the plan you read, send the
`baseStamp` as `STAMP@PLAN_ID`, with the `plan_id` of the plan layer. STP then
refuses it for any other plan.

`PublishNaming` is classed as destructive, because it replaces a layer. See
[Method safety classes](../reference/method-safety.md).

## Following changes

`NamingChanged` carries the whole convention each time, not only the change, so
your app can use it in place of the one it holds:

```javascript
stpsdk.onNamingChanged = (notice) => showNames(notice);
```

## Older STP releases

STP releases before 5.12.1 do not serve these methods. The call fails with
`StpMethodNotServedError` in JavaScript and `StpMethodNotServedException` in
.NET, which name the first release that does. An older STP never sends
`NamingChanged`, and nothing tells you so: call `GetNaming` before you rely on
the event.
