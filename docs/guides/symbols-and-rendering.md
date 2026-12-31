---
mdx:
  format: mdx
id: symbols-and-rendering
title: Symbols & Rendering
sidebar_position: 1
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Symbols & Rendering

This guide covers production-quality MIL-STD-2525 rendering, symbol properties, and programmatic symbol manipulation.

## Rendering with JMS

The JMS Renderer is a JavaScript plugin. In .NET, `StpSymbol` draws itself from
the JMSML symbol set: see [Renderers](../plugins/renderers.md#net-sdk).

The quickstart uses placeholder shapes. For real applications, the **JMS Renderer** provides standard 2525 symbology:

- **Single-point SVG icons** via Spatial Illusions `milsymbol`
- **Multipoint tactical graphics** via Mission Command `mil-sym-js`

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
const gj = new JmsRenderer(alternates[0], map.getBounds()).asGeoJSON();
map.addFeature(gj);
```

</TabItem>
<TabItem value="cs" label="C#">

`item` is what `OnSymbolAdded` passes.

```csharp
if (item is StpSymbol symbol)
{
    // Cross-platform: the symbol's layers composed as SVG text
    string svg = symbol.CompositeSvg(100, 100);
}
```

</TabItem>
</Tabs>

The renderer is included as a local bundle. See the [Renderers plugin](../plugins/renderers) for the full renderer contract.

## Map adapter selection

JavaScript SDK only. The .NET SDK has one
[simple map plugin](../plugins/map-adapters.md#net-sdk).

The basic sample supports both Google Maps and Leaflet adapters, switchable at runtime:

- **Dropdown** at the top of the page (reloads with your choice)
- **Querystring**: `?map=gmaps` or `?map=leaflet`

See the [Map Adapters plugin](../plugins/map-adapters) for the generic adapter API.

## Symbol Events

Wire these handlers to keep the map display in sync with STP:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
stpsdk.onSymbolAdded = (alternates, isUndo) => {
    const gj = new JmsRenderer(alternates[0], map.getBounds()).asGeoJSON();
    map.addFeature(gj);
};

stpsdk.onSymbolModified = (poid, symbol, isUndo) => {
    map.removeFeature(poid);
    const gj = new JmsRenderer(symbol, map.getBounds()).asGeoJSON();
    map.addFeature(gj);
};

stpsdk.onSymbolDeleted = (poid, isUndo) => {
    map.removeFeature(poid);
};
```

</TabItem>
<TabItem value="cs" label="C#">

`map` is the [simple map plugin](../plugins/map-adapters.md#net-sdk). In a WinForms app, marshal to the UI thread first, as in [Getting Started](../getting-started.md#step-3-subscribe-to-events).

```csharp
stp.OnSymbolAdded += (poid, item, isUndo) =>
{
    if (item is StpSymbol symbol)
        map.RenderSymbol(symbol);
};

stp.OnSymbolModified += (poid, item, isUndo) =>
{
    if (item is StpSymbol symbol)
        map.RenderSymbol(symbol);      // redraw your map to drop the old image
};

stp.OnSymbolDeleted += (poid, isUndo) =>
    Console.WriteLine($"Remove {poid} from your display");
```

</TabItem>
</Tabs>

Each handler receives an `isUndo` flag that is `true` when the event results from an undo/redo operation.

## Programmatic Symbol Manipulation

The SDK exposes methods for programmatically adding, updating, and deleting symbols outside of the normal sketch-and-speech flow. All of these are **requests** — wait for the corresponding STP event before updating your own state.

The .NET methods have the same names in PascalCase (`AddSymbol`, `UpdateSymbol`, ...).

| Method | Description |
|--------|-------------|
| `addSymbol(symbol)` | Request that a new symbol be added. STP responds with `onSymbolAdded`. |
| `updateSymbol(poid, symbol)` | Request that an existing symbol be modified. STP responds with `onSymbolModified`. |
| `deleteSymbol(poid)` | Request that a symbol be removed. STP responds with `onSymbolDeleted`. |
| `chooseAlternate(poid, nBestIndex)` | Select a different recognition alternate for a symbol. |

### Deleting on selection

A common pattern: clicking a symbol opens an info popup with a Delete button:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
map.onSelection = (symbol) => {
    map.displayInfo(
        buildInfo(symbol),
        symbol.location.centroid,
        [{
            selector: '#delButton',
            handler: () => stpsdk.deleteSymbol(symbol.poid),
            closeInfo: true,
        }]
    );
};
```

</TabItem>
<TabItem value="cs" label="C#">

The .NET map plugin has no selection event or popup.

```csharp
// Wire this to the Delete button or key of your own selection UI
void DeleteSelected(StpSymbol symbol) => stp.DeleteSymbol(symbol.Poid);
```

</TabItem>
</Tabs>

## Symbol Properties

STP provides a rich set of properties on each `StpSymbol`. The table uses the JavaScript names. In .NET they are PascalCase (`Poid`, `ParentCoa`, `ShortDescription`), except where the table says otherwise.

| Property | Description |
|----------|-------------|
| `fsTYPE` (.NET `Type`) | Symbol type: `unit`, `mootw`, `equipment`, `tg`, `task` |
| `poid` | STP unique identifier |
| `parentCoa` | Unique id of the COA this symbol belongs to |
| `creatorRole` | Role that created the symbol: `s2`, `s3`, `s4`, `fso` or `engineer` |
| `interval` | Symbol creation time interval |
| `confidence` | Recognition confidence score (1.0 = 100%) |
| `alt` (.NET: order of `Alternates`) | Rank among interpretation hypotheses |
| `sidc.partA` | Part A of the 2525D id |
| `sidc.partB` | Part B of the 2525D id |
| `sidc.partC` | Part C of the 2525D id |
| `sidc.symbolSet` | 2525D Symbol Set |
| `sidc.legacy` (.NET `Sidc.Legacy`) | 2525C SIDC |
| `location` | Location of the symbol (see below) |
| `shortDescription` | Essential distinguishing elements, e.g. designators |
| `description` | Name/type plus designators |
| `fullDescription` | Complete description including affiliation, status, all decorators |
| `affiliation` | `pending`, `unknown`, `assumedfriend`, `friend`, `neutral`, `suspected`, `hostile` |
| `echelon` | `none` through `command` |
| `parent` (.NET `UnitParent`) | Parent unit designator |
| `designator1` | Main designator |
| `designator2` | Additional designator |
| `status` | `present`, `anticipated` |
| `modifier` | HQ/Task Force: `none`, `dummy`, `hq`, `task_force`, etc. |
| `strength` | `none`, `reduced`, `reinforced`, `reduced_reinforced` |
| `branch` | `weapon`, `ground_unit`, `equipment`, `installation`, etc. |
| `timeFrom` / `timeTo` | Time window (e.g., Restricted Operations Zone), ISO 8601 UTC (see [Timing and synchronization](./timing-and-synchronization.md)) |
| `altitude` | Altitude, if applicable |
| `minAltitude` / `maxAltitude` (.NET `MinAlt` / `MaxAlt`) | Altitude range, if supported |
| `toUnitPoid` (.NET `TaskOrgUnitPoid`) | For symbols from a Task Org, the source Task Org Unit id |

### Location Properties

In .NET: the `Location` class, with PascalCase names (`Type` for `fsTYPE`).

| Property | Description |
|----------|-------------|
| `fsTYPE` | `point`, `line`, `area` |
| `width` | Location width, if applicable |
| `shape` | Gesture type: `point`, `line`, `area`, `straightline`, `arrowthin`, `arrowfat`, `hook`, `ubend`, `vee`, `opencircle`, `multipoint` |
| `radius` | Radius of the containing area (0 for points) |
| `coords` | Array of `{ lat, lon }` coordinates |
| `centroid` | Location centroid `{ lat, lon }` |
| `candidatePoids` | Unique ids of symbols intersected by the gesture |

---

:::info Source & Samples
Full sample with rendering and symbol manipulation: [sketch-thru-plan-sdk-js/samples/basic](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/samples/basic)

.NET: [sketch-thru-plan-sdk-net/samples/EditingSample](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/samples/EditingSample)
:::
