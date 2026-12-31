---
mdx:
  format: mdx
id: installation
title: Installation
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Installation

Install the JavaScript SDK from npm or a CDN, or the .NET SDK from NuGet. Your
app also needs a running STP engine to connect to: see
[Installing and running the STP engine](./running-stp.md).

## NuGet (.NET)

```bash
dotnet add package HyssosTech.Sdk.STP
```

The [.NET quickstart](./getting-started-dotnet.md) continues from here. The rest
of this page is for the JavaScript SDK, except where it says otherwise.

## npm (JavaScript) {#npm}

```bash
npm install --save sketch-thru-plan-sdk
```

## CDN (script tag)

JavaScript SDK only.

Embed directly using [jsDelivr](https://www.jsdelivr.com/package/npm/sketch-thru-plan-sdk). It is recommended to pin a specific version rather than `@latest` to prevent breaking changes:

```html
<!-- Include _after_ external services such as Microsoft Cognitive Services Speech -->
<script src="https://cdn.jsdelivr.net/npm/sketch-thru-plan-sdk@latest/dist/sketch-thru-plan-sdk-bundle-min.js"></script>
```

## Referencing the SDK

The .NET SDK is an ordinary NuGet reference: add `using StpSDK;`. The JavaScript SDK is built as a **UMD** library, compatible with plain vanilla (IIFE), AMD, and CommonJS. An **ESM** bundle is also included (`sketch-thru-plan-sdk-bundle.esm.js`).

### Vanilla JavaScript (IIFE)

JavaScript SDK only.

When used in vanilla JavaScript, access types via the `StpSDK` global:

```javascript
const stpsdk = new StpSDK.StpRecognizer(stpconn);
```

### TypeScript / ES Modules, and C# {#typescript--es-modules}

Import the full namespace:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```typescript
import * as StpSDK from "sketch-thru-plan-sdk";
const stpsdk = new StpSDK.StpRecognizer(stpconn);
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
using StpSDK;

var connector = new StpJsonRpcConnector(url: "ws://localhost:9599");
var stp = new StpRecognizer(connector);
```

</TabItem>
</Tabs>

In JavaScript you can also import individual types:

```typescript
import { StpWebSocketsConnector, StpRecognizer, StpSymbol } from "sketch-thru-plan-sdk";
const stpsdk = new StpRecognizer(stpconn);
```

## Plugins

The SDK uses a plugin architecture. Install the plugins you need for your application.

### JavaScript plugins

| Plugin | Purpose | Source |
|--------|---------|--------|
| WebSocket Connector | Communication with STP Engine | Built into SDK |
| Azure Speech Plugin | Microsoft Azure Speech-to-Text | [`@hyssostech/azurespeech-plugin`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/speech/azurespeech-plugin) |
| AWS Speech Plugin | Amazon Transcribe | [`@hyssostech/awsspeech-plugin`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/speech/awsspeech-plugin) |
| Google Maps Adapter | Sketching on Google Maps | [`plugins/maps/googlemaps`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/maps/googlemaps) |
| Leaflet Adapter | Sketching on Leaflet maps | [`plugins/maps/leaflet`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/maps/leaflet) |
| ArcGIS Adapter | Sketching on ArcGIS maps | [`plugins/maps/arcgis`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/maps/arcgis) |
| JMS Renderer | MIL-STD-2525 symbology (milsymbol + mil-sym-js) | [`plugins/renderers/milsymjs`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/renderers/milsymjs) |
| MilsymTs Renderer | MIL-STD-2525D/E via WebRenderer | [`plugins/renderers/milsymts`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/renderers/milsymts) |

### .NET plugins

The .NET plugins are source projects in the SDK repository. Reference them from
your project.

| Plugin | Purpose | Source |
|--------|---------|--------|
| WebSocket connector | Communication with STP Engine | Built into the SDK (`StpJsonRpcConnector`) |
| Azure speech | Microsoft Azure Speech-to-Text | [`plugins/Speech/AzureSpeechPlugin`](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/plugins/Speech/AzureSpeechPlugin) |
| Simple map | Sketching on a map image (WinForms, Windows) | [`plugins/Mapping/SimpleMapPlugin`](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/plugins/Mapping/SimpleMapPlugin) |
