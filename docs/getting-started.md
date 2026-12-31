---
mdx:
  format: mdx
id: getting-started
title: Getting Started
sidebar_position: 3
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Getting Started

Writing a C# app? Each step below has a C# tab. The [.NET quickstart](./getting-started-dotnet.md) is a shorter console version.

This tutorial walks through building a browser app that uses the STP SDK to create military symbols via combined speech and sketch on a Leaflet map. By the end you will have a working app that:

1. Connects to an STP Engine
2. Collects strokes (sketches) from the user
3. Activates speech recognition while sketching
4. Displays recognized military symbols on the map

The C# tabs build the same app on Windows as a WinForms app, with the two
plugins that come with the .NET SDK as source: the
[simple map plugin](./plugins/map-adapters.md#net-sdk) (a map image in a
`PictureBox`) and the [Azure speech plugin](./plugins/speech.md). Add them as
project references, plus the `HyssosTech.Sdk.STP` package. In those snippets
`map` is the map plugin, `speech` the speech recognizer and `form` your window.

## Prerequisites

- **STP Engine** 5.11 or later, running on an accessible server. See [Installing and running the STP engine](./running-stp.md)
- A subscription key for Microsoft Azure [Speech service](https://docs.microsoft.com/azure/cognitive-services/speech-service/get-started)
- A PC or Mac with a working microphone
- JavaScript: a way to serve the page over HTTPS (for microphone access)

## Configuration

The SDK and samples rely on three categories of configuration:

1. **Map**: the mapping provider API credential, initial center (lat/lon in decimal degrees), and zoom level
2. **Speech**: the service subscription key, region, recognition language, and optional custom endpoint
3. **STP Engine**: the WebSocket endpoint for the STP Engine (hostname and port, or a reverse-proxy URL)

### Provide via querystring (JavaScript) {#provide-via-querystring}

A .NET app has no querystring: it reads these values from its own settings, for
example `appsettings.json`, as the
[.NET samples](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/samples) do.

```
https://your-host/quickstart/ts/dist/index.html?stpurl=ws://localhost:9599&lat=58.96&lon=11.19&zoom=13&azkey=YOUR_KEY&azregion=eastus&azlang=en-US
```

| Parameter | Description |
|-----------|-------------|
| `stpurl` | STP WebSocket URL |
| `lat`, `lon` | Map center (decimal degrees) |
| `zoom` | Initial zoom level |
| `azkey` | Azure Speech subscription key |
| `azregion` | Azure Speech service region |
| `azlang` | Recognition language (default `en-US`) |
| `azendp` | Optional custom speech model endpoint |
| `mapkey` | Google Maps API key (if using Google Maps) |

### Provide via code

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
const webSocketUrl = "ws://<STP server>:<STP port>"; // e.g., ws://localhost:9599
const azureSubscriptionKey = "<YOUR_AZURE_SPEECH_KEY>";
const azureServiceRegion = "<YOUR_AZURE_REGION>";     // e.g., eastus
const azureLanguage = "en-US";
const mapCenter = { lat: 58.967774948, lng: 11.196062412 };
const zoomLevel = 13;
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
var webSocketUrl = "ws://<STP server>:<STP port>"; // e.g., ws://localhost:9599
var azureSubscriptionKey = "<YOUR_AZURE_SPEECH_KEY>";
var azureServiceRegion = "<YOUR_AZURE_REGION>";     // e.g., eastus
var azureLanguage = "en-US";
var mapTopLeft = new LatLon(58.98, 11.16);          // corners of the map image
var mapBottomRight = new LatLon(58.95, 11.23);
```

</TabItem>
</Tabs>

## Step 1: Create the Connector

The connector provides communication services to STP. The built-in WebSocket connector talks to STP's native Publish/Subscribe system (`StpWebSocketsConnector` in JavaScript, `StpJsonRpcConnector` in .NET):

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
const stpconn = new StpSDK.StpWebSocketsConnector(webSocketUrl);
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
using StpSDK;

var connector = new StpJsonRpcConnector(logger: null, url: webSocketUrl);
```

</TabItem>
</Tabs>

## Step 2: Initialize the Recognizer

The `StpRecognizer` takes the connector (and optional speech plugins) as parameters:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
const stpsdk = new StpSDK.StpRecognizer(stpconn);
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
var stp = new StpRecognizer(connector);
```

</TabItem>
</Tabs>

## Step 3: Subscribe to Events

**Subscribe before connecting** — the SDK uses your subscriptions to tell STP which events to send.

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```typescript
// A new symbol has been recognized and added
stpsdk.onSymbolAdded = (alternates: StpSymbol[], isUndo: boolean) => {
    let gj = new BasicRenderer(alternates[0]).asGeoJSON();
    map.addFeature(gj);
};

// An existing symbol was modified
stpsdk.onSymbolModified = (poid: string, symbol: StpSymbol, isUndo: boolean) => {
    map.removeFeature(poid);
    let gj = new BasicRenderer(symbol).asGeoJSON();
    map.addFeature(gj);
};

// A symbol was deleted
stpsdk.onSymbolDeleted = (poid: string, isUndo: boolean) => {
    map.removeFeature(poid);
};

// Processed ink can be cleared
stpsdk.onInkProcessed = () => {
    map.clearInk();
};

// Speech feedback
stpsdk.onSpeechRecognized = (phrases: string[]) => {
    if (phrases && phrases.length > 0) {
        log(phrases[0]);
    }
};

// STP system messages
stpsdk.onStpMessage = (msg: string, level: StpMessageLevel) => {
    log(msg, level, true);
};
```

</TabItem>
<TabItem value="cs" label="C#">

Create `map` first (see [Map adapters](./plugins/map-adapters.md#net-sdk)). The speech recognizer is in Step 6.

```csharp
using StpSDK.Mapping;

var symbols = new Dictionary<string, StpSymbol>();

void Redraw()
{
    map.ClearMap();
    foreach (var s in symbols.Values)
        map.RenderSymbol(s);
}

// Events arrive on a background thread: hand map updates to the UI thread
stp.OnSymbolAdded += (poid, item, isUndo) =>
{
    if (item is StpSymbol symbol)
        form.BeginInvoke(() => { symbols[poid] = symbol; map.RenderSymbol(symbol); });
};
stp.OnSymbolModified += (poid, item, isUndo) =>
{
    if (item is StpSymbol symbol)
        form.BeginInvoke(() => { symbols[poid] = symbol; Redraw(); });
};
stp.OnSymbolDeleted += (poid, isUndo) =>
    form.BeginInvoke(() => { symbols.Remove(poid); Redraw(); });

// Processed ink can be cleared
stp.OnInkProcessed += () => form.BeginInvoke(() => map.ClearInk());

// Speech feedback
stp.OnSpeechRecognized += phrases =>
{
    if (phrases.Count > 0)
        Console.WriteLine(phrases[0]);
};

// STP system messages
stp.OnStpMessage += (level, message) => Console.WriteLine($"[{level}] {message}");
```

</TabItem>
</Tabs>

### Event summary

| Event (JavaScript; .NET name is `On...`) | Triggered when... |
|-------|-------------------|
| `onSymbolAdded` | A new symbol is created from speech + sketch |
| `onSymbolModified` | A symbol's properties are changed |
| `onSymbolDeleted` | A symbol is removed |
| `onInkProcessed` | Strokes have been processed (clear the ink) |
| `onSpeechRecognized` | Speech-to-text results are available (for display) |
| `onStpMessage` | STP has a system message for the user |

## Step 4: Connect to STP

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```typescript
try {
    await stpsdk.connect("MyApp", 10);
} catch (error) {
    console.error("Failed to connect:", error);
}
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
try
{
    await stp.ConnectAndRegisterAsync("MyApp", secondsToRetry: 10);
}
catch (StpCommunicationException ex)
{
    Console.WriteLine($"Failed to connect: {ex.Message}");
}
```

</TabItem>
</Tabs>

## Step 5: Send Sketch Events

STP needs two events from the user's sketching:

### Pen down — stroke start

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```typescript
map.onStrokeStart = (location: LatLon, timestamp: string) => {
    // Notify STP
    stpsdk.sendPenDown(location, timestamp);
    // Start speech recognition (async)
    recognizeSpeech();
};
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
map.OnPenDown += (sender, location) =>
{
    // Notify STP
    stp.SendPenDown(location, DateTime.Now);
    // Start speech recognition (see Step 6); not awaited, so sketching continues
    _ = speech.RecognizeOnceAsync(audioDeviceId: null);
};
```

</TabItem>
</Tabs>

### Stroke completed — pen up

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```typescript
map.onStrokeCompleted = (
    pixelBoundsWindow: Size,
    topLeftGeoMap: LatLon,
    bottomRightGeoMap: LatLon,
    strokePoints: LatLon[],
    timeStrokeStart: string,
    timeStrokeEnd: string,
    intersectedPoids: string[]
) => {
    stpsdk.sendInk(
        pixelBoundsWindow,
        topLeftGeoMap,
        bottomRightGeoMap,
        strokePoints,
        timeStrokeStart,
        timeStrokeEnd,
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

:::info Intersected Symbols
`intersectedPoids` should contain the unique identifiers of symbols that the stroke crosses. This enables edit-by-sketch operations (e.g., "delete this", "move here"). Pass an empty array if you do not compute hit-testing.
:::

## Step 6: Collect Speech

Speech is collected via a speech plugin. The simplest strategy activates the microphone at stroke start:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```typescript
async function recognizeSpeech() {
    try {
        const speechreco = new StpSDK.AzureSpeechRecognizer(
            azureSubscriptionKey, azureServiceRegion
        );
        let recoResult = await speechreco.recognizeOnce();
        if (recoResult) {
            stpsdk.sendSpeechRecognition(
                recoResult.results, recoResult.startTime, recoResult.endTime
            );
        }
    } catch (e) {
        console.error("Speech error:", e.message);
    }
}
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
using StpSDK.Speech;

var speech = new AzureSpeechRecognizer(azureSubscriptionKey, azureServiceRegion, azureLanguage);
speech.OnRecognized += result =>
    stp.SendSpeechRecognition(result.Results, result.StartTime, result.EndTime);
speech.OnError += error => Console.WriteLine($"Speech error: {error}");
```

</TabItem>
</Tabs>

## Step 7: Handle Feature Selection

When a user clicks a rendered symbol, display info and enable actions:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```typescript
map.onSelection = (symbol: StpSymbol) => {
    let contentString = buildInfo(symbol);
    if (contentString && symbol.poid && symbol.location?.centroid) {
        map.displayInfo(contentString, symbol.location.centroid, [
            {
                selector: '#delButton',
                handler: () => stpsdk.deleteSymbol(symbol.poid!),
                closeInfo: true,
            },
        ]);
    }
};
```

</TabItem>
<TabItem value="cs" label="C#">

The .NET map plugin has no selection event. Select symbols in your own UI and call `DeleteSymbol`.

```csharp
// Call this from your own selection UI, for example a list of symbols
void DeleteSelected(StpSymbol symbol)
{
    Console.WriteLine(symbol.FullDescription);
    stp.DeleteSymbol(symbol.Poid);
}
```

</TabItem>
</Tabs>

## Try It

Once running, enter symbols by sketching and speaking:

| Sketch | Speak | Result |
|--------|-------|--------|
| Point (or small line) | "Infantry Company" | Unit symbol |
| Point | "Recon Platoon" | Unit symbol |
| Line | "Phase Line Blue" | Tactical graphic |
| Line | "Main Attack Boston" | Tactical graphic |
| Area | "Objective Bravo" | Tactical graphic |
| Area | "Assembly Area" | Tactical graphic |

:::tip Pan and zoom (JavaScript)
Hold the **Ctrl** key while dragging to pan and zoom the map.
:::

## Next Steps

- [Symbols & Rendering](./guides/symbols-and-rendering) — production-quality MIL-STD-2525 rendering and symbol properties
- [Tasks](./guides/tasks) — auto-detected tasks from multiple symbols
- [Task Org / ORBAT](./guides/task-org) — pre-defined unit organizations
- [Speech Plugin](./plugins/speech) — recognition strategies and alternative services

---

:::info Source & Samples
Quickstart source code and working examples: [sketch-thru-plan-sdk-js/quickstart](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/quickstart)

.NET: [sketch-thru-plan-sdk-net/quickstart](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/quickstart)
:::
