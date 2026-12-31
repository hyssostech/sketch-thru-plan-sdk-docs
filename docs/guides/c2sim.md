---
mdx:
  format: mdx
id: c2sim
title: C2SIM Interoperability
sidebar_position: 8
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# C2SIM Interoperability

Command and Control Systems to Simulation Systems Interoperation ([C2SIM](https://github.com/OpenC2SIM/OpenC2SIM.github.io)) is defined in SISO-STD-019-2020 as a standard for expressing and exchanging C2 information among C2 systems, simulation systems, and robotic/autonomous systems.

C2SIM provides a standardized representation of:

1. **Plan Initialization** — initial entity state (units, equipment, etc.)
2. **Plan Orders** — tasking of entities in the initialization
3. **Reports** — entity updates from simulation/C2 execution

:::note Prerequisites
This feature requires an STP deployment with a **C2SIM Connector** component configured to interact with a C2SIM Server. Contact Hyssos for configuration details.
:::

## Creating a C2SIM Proxy

In JavaScript, all C2SIM interaction goes through a proxy created by the SDK. The .NET SDK has no proxy: the C2SIM calls are methods of `StpRecognizer`, and each takes an options dictionary.

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
const c2simProxy = stpsdk.createC2SIMProxy();
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
// There is no proxy object: the C2SIM calls are methods of StpRecognizer
var c2simOptions = new Dictionary<string, object>();   // empty: the engine's defaults
```

</TabItem>
</Tabs>

With options to override defaults:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
const c2simProxy = stpsdk.createC2SIMProxy({
    restUrl: 'http://mydomain.com:8080/C2SIMServer',
    stompUrl: 'http://mydomain.com:61613/topic/C2SIM',
    systemName: 'MySystemName',
});
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
var c2simOptions = new Dictionary<string, object>
{
    ["restUrl"] = "http://mydomain.com:8080/C2SIMServer",
    ["stompUrl"] = "http://mydomain.com:61613/topic/C2SIM",
    ["systemName"] = "MySystemName",
};
```

</TabItem>
</Tabs>

### StpC2SIMOptions

The option names below are the keys on the wire. HyssosTech.Sdk.STP 0.7.0 or
later also has a typed `StpC2SIMOptions` class, a dictionary with a property per
option (`RestUrl`, `StompUrl`, `PhaseDuration`, ...).

| Option | Description |
|--------|-------------|
| `restUrl` | Full C2SIM server endpoint (host:port/path) |
| `restPassword` | REST endpoint password |
| `stompUrl` | Full STOMP service endpoint |
| `serverProtocol` | Protocol version: `"1.0.0"`, `"1.0.1"`, `"1.0.2"` |
| `systemName` | SystemName element in the C2SIM Initialization document |
| `resetBeforeInitialize` | Force transition to Uninitialized before pushing |
| `runAfterInitialize` | Force transition to Running after pushing |
| `fullTO` | Include full TO in Initialization/Order (vs. only placed elements) |
| `schemaVersion` | C2SIM schema version for compatibility |
| `includeMapGraphicId` | Add TG MapGraphicID elements |
| `entityNameCharLimit` | Max characters for entity names (0 = no limit) |
| `rulesOfEngagement` | `'ROEHold'`, `'ROEFree'`, or `'ROETight'` |
| `exportFileDir` | Folder to write export JSON files |
| `startDate` | Scenario start date |
| `phaseDuration` | Minutes per STP phase |

## Export to C2SIM Server

Push the current scenario to C2 and simulators:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
await c2simProxy.exportPlanDataToC2SIMServer(
    'ScenarioName',   // label
    'initialization', // or 'order'
    'friend'          // or 'hostile' or 'all'
);
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
string content = await stp.GetC2SIMContentAsync(
    "ScenarioName",                   // label
    C2CIMDataType.Initialization,     // or C2CIMDataType.Order
    "friend",                         // or "hostile" or "all"
    null,                             // COA filter
    c2simOptions,
    CancellationToken.None);

await stp.PushC2SIMContentAsync(
    content, C2CIMDataType.Initialization, c2simOptions, CancellationToken.None);
```

</TabItem>
</Tabs>

Parameters (in C#, the arguments of `GetC2SIMContentAsync`, in the same order; `dataType` is the `C2CIMDataType` enum):

| Parameter | Description |
|-----------|-------------|
| `name` | Scenario label |
| `dataType` | `'initialization'` or `'order'` |
| `affiliation` | Filter: `'friend'`, `'hostile'`, or `'all'` |
| `coaPoids` | Optional COA filter |
| `timeout` | Optional timeout in seconds |

Internally, the JavaScript `exportPlanDataToC2SIMServer` makes the two calls the C# tab makes:
1. `getC2SIMContent()` — retrieve C2SIM XML
2. `pushC2SIMContent()` — push to the server

## Import from C2SIM Server

Import Initialization data to populate a baseline scenario:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
if (!(await stpsdk.hasActiveScenario())) {
    await stpsdk.createNewScenario(appName);
}
await c2simProxy.importInitializationFromC2SIMServer();
```

</TabItem>
<TabItem value="cs" label="C#">

`PullC2SIMInitializationContentAsync` needs HyssosTech.Sdk.STP 0.7.0 or later.

```csharp
if (!await stp.HasActiveScenarioAsync())
    await stp.CreateNewScenarioAsync(appName);

string c2sim = await stp.PullC2SIMInitializationContentAsync(c2simOptions);
string stpContent = await stp.ConvertC2SIMContentAsync(c2sim, c2simOptions);
if (stpContent != null)   // null: this engine does not convert C2SIM content
    await stp.SyncScenarioSessionAsync(stpContent);
```

</TabItem>
</Tabs>

Internally, the JavaScript method does what the C# tab does:
1. `pullC2SIMInitialization()` — retrieve from the server
2. `convertC2SIMContent()` — convert C2SIM XML to STP native format
3. `syncScenarioSession()` — load into the current scenario

## Report Events

Simulators and C2 systems may update entity properties (location, status). The `onSymbolReport` event of the proxy (.NET: `OnSymbolReport` of the recognizer) fires for these updates:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
c2simProxy.onSymbolReport = (poid, symbol) => {
    map.removeFeature(poid);
    const gj = new JmsRenderer(symbol, map.getBounds()).asGeoJSON();
    map.addFeature(gj);
};
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
// Attach before connecting, like any other handler
stp.OnSymbolReport += (poid, item) =>
    Console.WriteLine($"Report for {poid}: {item.FullDescription}");
```

</TabItem>
</Tabs>

:::tip
Some reports may contain unchanged properties. For large numbers of entities, check for actual changes before re-rendering.
:::

## Lower-Level Methods

The .NET names are the same in PascalCase with an `Async` suffix, for example `GetC2SIMContentAsync`.

| Method | Description |
|--------|-------------|
| `getC2SIMContent(name, dataType, affiliation?, coaPoids?, timeout?)` | Get C2SIM XML for current scenario |
| `pushC2SIMContent(content, dataType, timeout?)` | Push XML to C2SIM server |
| `pullC2SIMInitialization(timeout?)` | Retrieve Initialization from server |
| `convertC2SIMContent(content, timeout?)` | Convert C2SIM XML to STP native format |

See the [C2SIM Overview](https://github.com/hyssostech/OpenC2SIM.github.io/blob/master/Reference/C2SIM-Overview1.pdf) and the [OpenC2SIM repository](https://github.com/OpenC2SIM/OpenC2SIM.github.io) for full C2SIM documentation.

---

:::info Source & Samples
Full C2SIM sample: [sketch-thru-plan-sdk-js/samples/c2sim](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/samples/c2sim)

.NET: [sketch-thru-plan-sdk-net/samples/C2SIMSample](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/samples/C2SIMSample)
:::
