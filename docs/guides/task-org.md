---
mdx:
  format: mdx
id: task-org
title: Task Org / ORBAT
sidebar_position: 3
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Task Org / ORBAT

STP can employ pre-defined ORBATs or Task Orgs (TOs) defining unit organization and equipment. When loaded, TOs provide a streamlined ability to place units by just speaking their designators — sketching a point and saying "Alpha Three One" places an armored infantry company `A/3-1` if that unit is defined in the active TO.

## Structure

A TO is defined by three element types:

1. **Task Org** — properties of the TO (name, affiliation, update timestamp)
2. **Task Org Units** — unit definitions that are part of the TO
3. **Task Org Relationships** — hierarchy amongst the units

TO definitions are persisted in `.org` files by convention.

## Activation Rules

Multiple TOs can be loaded; one is selected as *active* (its unit language is what gets recognized). Selection is automatic based on these rules:

- **Role-less**: the last loaded TO is active
  - Load a friendly TO → it's active, default affiliation is friendly
  - Then load a hostile TO → the hostile TO is active, default affiliation is hostile
- **With roles**: switching role activates the TO matching that role's affiliation
  - Select S3 → friendly TO becomes active
  - Switch to S2 → hostile TO becomes active
- **Missing TO for a role**: if no TO matches the role's affiliation, the TO language is cleared (back to non-TO recognition)

## Lifecycle

- Multiple TOs can be loaded — they are **not active** until `setDefaultTaskOrg()` is called
- Setting a default triggers language model generation on the server (may take time for larger TOs — show progress indicators)
- Changes to TO elements are **not immediately applied** — call `setDefaultTaskOrg()` again after editing
- TOs should cover the units expected in a plan and should not include units never expected to appear

## Loading a TO

Use `importTaskOrgContent()` to load TO content, then `setDefaultTaskOrg()` to activate it (.NET: `ImportTaskOrgContentAsync()` and `SetDefaultTaskOrgAsync()`):

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
// Load from stored content (typically retrieved from persistent storage)
let toPoid = await stpsdk.importTaskOrgContent(content);

// Set as the default (triggers language model generation)
await stpsdk.setDefaultTaskOrg(toPoid);
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
// Load from stored content (typically retrieved from persistent storage)
string toPoid = await stp.ImportTaskOrgContentAsync(content);

// Set as the default (triggers language model generation)
await stp.SetDefaultTaskOrgAsync(toPoid);
```

</TabItem>
</Tabs>

## Saving a TO

Retrieve TO content for persistence with `getTaskOrgContent()` (.NET: `GetTaskOrgContentAsync()`):

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
let toContent = await stpsdk.getTaskOrgContent(toPoid);
// Save toContent to persistent storage
```

</TabItem>
<TabItem value="cs" label="C#">

Needs HyssosTech.Sdk.STP 0.6.1 or later: in 0.6.0 this method throws on real content.

```csharp
string toContent = await stp.GetTaskOrgContentAsync(toPoid, CancellationToken.None);
// Save toContent to persistent storage
```

</TabItem>
</Tabs>

## Handling TO Switch Events

The `onTaskOrgSwitched` (.NET: `OnTaskOrgSwitched`) event fires whenever the active TO changes:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
stpsdk.onTaskOrgSwitched = (taskOrg) => {
    if (taskOrg) {
        console.log("Active TO:", taskOrg.name, taskOrg.affiliation);
    } else {
        console.log("TO was reset (no active TO)");
    }
};
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
stp.OnTaskOrgSwitched += taskOrg =>
{
    if (taskOrg != null)
        Console.WriteLine($"Active TO: {taskOrg.Name} {taskOrg.Affiliation}");
    else
        Console.WriteLine("TO was reset (no active TO)");
};
```

</TabItem>
</Tabs>

:::info
When a TO is reset (e.g., switching to a role with no matching TO), the `taskOrg` parameter is `null`.
:::

## Entity Events

Subscribe to these events before connecting:

### Task Org events

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
stpsdk.onTaskOrgAdded = (taskOrg, isUndo) => { /* ... */ };
stpsdk.onTaskOrgModified = (poid, taskOrg, isUndo) => { /* ... */ };
stpsdk.onTaskOrgDeleted = (poid, isUndo) => { /* ... */ };
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
stp.OnTaskOrgAdded += (poid, taskOrg, isUndo) => { /* ... */ };
stp.OnTaskOrgModified += (poid, taskOrg, isUndo) => { /* ... */ };
stp.OnTaskOrgDeleted += (poid, isUndo) => { /* ... */ };
```

</TabItem>
</Tabs>

### Task Org Unit events

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
stpsdk.onTaskOrgUnitAdded = (toUnit, isUndo) => { /* ... */ };
stpsdk.onTaskOrgUnitModified = (poid, toUnit, isUndo) => { /* ... */ };
stpsdk.onTaskOrgUnitDeleted = (poid, isUndo) => { /* ... */ };
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
stp.OnTaskOrgUnitAdded += (poid, toUnit, isUndo) => { /* ... */ };
stp.OnTaskOrgUnitModified += (poid, toUnit, isUndo) => { /* ... */ };
stp.OnTaskOrgUnitDeleted += (poid, isUndo) => { /* ... */ };
```

</TabItem>
</Tabs>

### Task Org Relationship events

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
stpsdk.onTaskOrgRelationshipAdded = (toRel, isUndo) => { /* ... */ };
stpsdk.onTaskOrgRelationshipModified = (poid, toRel, isUndo) => { /* ... */ };
stpsdk.onTaskOrgRelationshipDeleted = (poid, isUndo) => { /* ... */ };
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
stp.OnTaskOrgRelationshipAdded += (poid, toRel, isUndo) => { /* ... */ };
stp.OnTaskOrgRelationshipModified += (poid, toRel, isUndo) => { /* ... */ };
stp.OnTaskOrgRelationshipDeleted += (poid, isUndo) => { /* ... */ };
```

</TabItem>
</Tabs>

## Types

The tables use the JavaScript names. .NET properties are PascalCase (`ParentTO`
stays `ParentTO`), and `fsTYPE` is `Type`.

### StpTaskOrg

| Property | Description |
|----------|-------------|
| `fsTYPE` | `task_org` |
| `poid` | Unique identifier |
| `name` | TO name, e.g. `2-69` |
| `affiliation` | `friend` or `hostile` |
| `timestamp` | Update date |

### StpTaskOrgUnit

Extends `StpSymbol` with additional properties:

| Property | Description |
|----------|-------------|
| `fsTYPE` | `task_org_unit` |
| `unitType` | Function description, e.g. `MECHANIZED INFANTRY` |
| `info` | Additional information |
| `name` | Speech name pattern. Supports grouping `()`, alternatives `|`, and optionals `[]`. Example: `(ONE \| FIRST) [ROYAL] IRISH [GUARDS]` accepts "ONE IRISH", "FIRST ROYAL IRISH GUARDS", etc. |
| `parentTO` | Unique id of the TO the unit belongs to |

Plus all standard `StpSymbol` properties (`sidc`, `affiliation`, `echelon`, `designator1`, etc.).

### StpTaskOrgRelationship

| Property | Description |
|----------|-------------|
| `fsTYPE` | `task_org_relationship` |
| `parent` | Parent Task Org Unit unique id |
| `child` | Child Task Org Unit unique id |
| `relationship` | `CommandRelationship` enum value |
| `parentTO` | Unique id of the TO the relationship belongs to |

### CommandRelationship Enum

| Value | Description |
|-------|-------------|
| `None` | No relationship |
| `Organic` | Organic |
| `Attached` | Attached |
| `Assigned` | Assigned |
| `AdCon` | Administrative Control |
| `OpCon` | Operational Control |
| `TaCon` | Tactical Control |
| `DirectSupport` | Direct Support |
| `Reinforcing` | Reinforcing |
| `GeneralSupportReinforcing` | General Support Reinforcing |
| `GeneralSupport` | General Support |

## Programmatic TO Manipulation

The .NET methods have the same names in PascalCase (`AddTaskOrg`, `UpdateTaskOrgUnit`, ...).

| Method | Description |
|--------|-------------|
| `addTaskOrg(taskOrg)` | Add a new TO to the scenario |
| `updateTaskOrg(poid, taskOrg)` | Update TO definition |
| `deleteTaskOrg(poid)` | Delete TO from scenario |
| `addTaskOrgUnit(toUnit)` | Add a unit to a TO |
| `updateTaskOrgUnit(poid, toUnit)` | Update a TO unit |
| `deleteTaskOrgUnit(poid)` | Delete a TO unit |
| `addTaskOrgRelationship(toRel)` | Add a relationship |
| `updateTaskOrgRelationship(poid, toRel)` | Update a relationship |
| `deleteTaskOrgRelationship(poid)` | Delete a relationship |

:::tip
Update your UI only in response to STP events, not immediately on user action, to keep all clients consistent.
:::

---

:::info Source & Samples
Full Task Org sample: [sketch-thru-plan-sdk-js/samples/to](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/samples/to)

.NET: [sketch-thru-plan-sdk-net/samples/TaskOrgSample](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/samples/TaskOrgSample)
:::
