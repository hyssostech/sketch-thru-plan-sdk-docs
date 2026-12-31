---
mdx:
  format: mdx
id: map-adapters
title: Map Adapters
sidebar_position: 3
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Map Adapters

**SDKs: JavaScript (Google Maps, Leaflet, ArcGIS adapters) and .NET (simple map plugin).**

STP is **map-agnostic** — any mapping library can serve as the sketching surface as long as lat/lon coordinates (decimal degrees) are available for user input and feature placement. Adapters wire common sketching and selection events and render STP features on the chosen map provider.

## Available Adapters

These three adapters and the basic sample are for the JavaScript SDK only.

| Adapter | Folder |
|---------|--------|
| Google Maps | [`plugins/maps/googlemaps`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/maps/googlemaps) |
| Leaflet | [`plugins/maps/leaflet`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/maps/leaflet) |
| ArcGIS | [`plugins/maps/arcgis`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/maps/arcgis) |

The [basic sample](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/samples/basic) demonstrates switching between Google Maps and Leaflet at runtime.

## .NET SDK

The .NET SDK has one map plugin, the
[simple map plugin](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/plugins/Mapping/SimpleMapPlugin), class `Mapping` in the
`StpSDK.Mapping` namespace. It draws on a static map image in a WinForms
`PictureBox` (Windows), and converts coordinates linearly between the image's
corners. It is meant for the samples. It has no browser map, no selection event
and no info popup. For another map control, write your own adapter with the same
events. The C# tabs below use it as `map`.

## Core Responsibilities

Any adapter must support:

1. **Pen-down event** — fired at gesture start with location and timestamp
2. **Stroke-completed event** — fired on pen-up with viewport info and full stroke
3. **Selection event** — fired when a rendered feature is clicked
4. **Feature rendering** — add/remove STP features as GeoJSON; display info; clear ink

## Generic API

### Pen down (stroke start)

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
map.onStrokeStart = (location, timestamp) => {
    stpsdk.sendPenDown(location, timestamp);
    recognizeSpeech(); // start speech async
};
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
map.OnPenDown += (sender, location) =>
{
    stp.SendPenDown(location, DateTime.Now);
    _ = speechreco.RecognizeOnceAsync(audioDeviceId: null); // start speech async
};
```

</TabItem>
</Tabs>

### Stroke completed (pen up)

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
map.onStrokeCompleted = (
    pixelBoundsWindow,
    topLeftGeoMap,
    bottomRightGeoMap,
    strokePoints,
    timeStrokeStart,
    timeStrokeEnd,
    intersectedPoids
) => {
    stpsdk.sendInk(
        pixelBoundsWindow, topLeftGeoMap, bottomRightGeoMap,
        strokePoints, timeStrokeStart, timeStrokeEnd,
        intersectedPoids
    );
};
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
map.OnStrokeCompleted += (sender, stroke) =>
{
    // Poids of the symbols the stroke crosses, for edit-by-sketch
    List<string> intersectedPoids = map.IntesectedSymbols(symbols.Values.ToList()) ?? new();

    stp.SendInk(
        new System.Drawing.Size(stroke.PixelBounds.Width, stroke.PixelBounds.Height),
        stroke.TopLeftGeo,
        stroke.BotRightGeo,
        stroke.Stroke,
        stroke.TimeStart,
        stroke.TimeEnd,
        intersectedPoids);
};
```

</TabItem>
</Tabs>

#### Intersected features (`intersectedPoids`)

This array is critical for **edit-by-sketch** workflows ("delete this", "move here"). It should contain the `poid` values of all displayed features that the stroke crosses.

- Use hit-shape polygons from renderers (if available) for precise intersection
- For multipoint features, segment intersection tests suffice
- Pass an empty array if you cannot compute hit-testing (edit commands will be disabled)

### Feature selection

JavaScript adapters only.

```javascript
map.onSelection = (symbol) => {
    // Display info, enable delete, etc.
};
```

### Load the map

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
map.load();
```

</TabItem>
<TabItem value="cs" label="C#">

There is no `load` call: the constructor loads the image into your `PictureBox`.

```csharp
using StpSDK.Mapping;

var map = new Mapping(logger, pictureBox, "map.jpg",
    new LatLon(58.98, 11.16),    // top left corner of the image
    new LatLon(58.95, 11.23));   // bottom right corner
```

</TabItem>
</Tabs>

### Add / remove features

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
map.addFeature(symbolGeoJSON);
map.removeFeature(poid);
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
map.RenderSymbol(symbol);
map.ClearMap();     // no single-symbol removal: clear and render the rest
```

</TabItem>
</Tabs>

### Display contextual info

JavaScript adapters only.

```javascript
map.displayInfo(html, { lat, lon }, [
    { selector: '#delete', handler: () => { /* ... */ }, closeInfo: true }
]);
```

### Clear sketch ink

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
map.clearInk();
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
map.ClearInk();
```

</TabItem>
</Tabs>

## Building a Custom Adapter

Implement the same event contract and methods described above. The adapter should:

1. Initialize the chosen mapping library (API keys, CSS/JS, etc.)
2. Capture mouse/pen/touch events to produce stroke data
3. Convert pixel coordinates to lat/lon decimal degrees
4. Render GeoJSON features from STP on the map
5. Fire `onStrokeStart`, `onStrokeCompleted`, and `onSelection` with the documented parameters

See the existing adapter source code for reference implementations.

---

:::info Source & Samples
Map adapter plugin source and documentation: [sketch-thru-plan-sdk-js/plugins/maps](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/maps)

.NET: [sketch-thru-plan-sdk-net/plugins/Mapping](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/plugins/Mapping)
:::
