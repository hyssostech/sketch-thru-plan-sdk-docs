---
mdx:
  format: mdx
id: sessions
title: Sessions
sidebar_position: 6
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Sessions

A single STP Engine 5.11 or later supports **multiple sessions**. Sessions are isolated contexts — edits and task interpretation within a session do not affect other sessions.

## Key Properties

- **Isolation**: each session contains one scenario at a time; edits are scoped to that session
- **Independent roles**: apps sharing a session can each set their own role without affecting others
- **Independent TOs**: different TO/ORBATs can be active in each app instance, even within the same session
- **Collaboration**: clients joined to the same session receive notifications of edits made by others

## Specifying a Session

Sessions can be specified in two ways:

### 1. WebSocket URL suffix

JavaScript SDK only: the .NET SDK always sends a session id with its registration, so a URL suffix is not used (pass `session` instead). Append a session ID to the connection URL:

```
wss://stp.hyssos.com/ws/12349876
wss://stp.hyssos.com/ws/98761234
```

Instances connecting with the same suffix share a session. IDs are arbitrary alphanumeric sequences.

### 2. `connect()` / `ConnectAndRegisterAsync()` parameter {#2-connect-parameter}

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
let assignedSession = await stpsdk.connect(
    "MyApp",     // service name
    10,          // timeout
    machineId,   // optional machine id
    "mySession"  // session id
);
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
string assignedSession = await stp.ConnectAndRegisterAsync(
    "MyApp",                  // service name
    machineId: machineId,     // optional machine id
    session: "mySession",     // session id
    secondsToRetry: 10);      // timeout
```

</TabItem>
</Tabs>

### Resolution order

If multiple sources are available, the JavaScript SDK resolves the session ID in this order:

1. Explicit `sessionId` parameter in `connect()`
2. Suffix from the WebSocket connection string
3. The `machineId` parameter
4. A randomly generated unique ID

The .NET SDK uses the `session` argument, else `machineId`, else a machine id it derives from the network adapters (or the host name).

The assigned session is returned by `connect()` / `ConnectAndRegisterAsync()`.

## Session Startup Pattern

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
const sessionId = await stpsdk.connect(appName, 10, machineId, session);
map.load();

if (!(await stpsdk.hasActiveScenario())) {
    await stpsdk.createNewScenario(appName);
} else {
    log("Active scenario found — Join or Sync to display content");
}
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
string sessionId = await stp.ConnectAndRegisterAsync(
    appName, machineId: machineId, session: session, secondsToRetry: 10);

if (!await stp.HasActiveScenarioAsync())
    await stp.CreateNewScenarioAsync(appName);
else
    Console.WriteLine("Active scenario found — Join or Sync to display content");
```

</TabItem>
</Tabs>

## Roles and TOs within Sessions

Roles and TO selection are per-app-instance, not per-session:

- Two browser tabs can share edits on a common session while one is set to S2 and the other to S3
- TOs loaded by any client are available to all clients in the session, but only become active when explicitly selected by each instance

## MachineId in Browser Apps

This section is about the JavaScript SDK. A .NET app gets a stable machine id by default.

`machineId` is intended to represent a shared ID for all apps on a particular machine (useful for pairing with external speech recognizers). Since JavaScript has no hardware access, you can inject it via querystring:

```batch
rem Extract machine serial number (Windows)
for /f "tokens=2 delims==" %%a in ('wmic os get serialnumber /format:value') do set SERIALNUMBER=%%a
```

If `machineId` is not provided, STP assigns a random unique ID.

---

:::info Source & Samples
Full sessions sample: [sketch-thru-plan-sdk-js/samples/session](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/samples/session)

.NET: [sketch-thru-plan-sdk-net/samples/SessionSample](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/samples/SessionSample)
:::
