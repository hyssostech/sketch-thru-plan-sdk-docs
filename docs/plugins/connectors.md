---
mdx:
  format: mdx
id: connectors
title: Connectors
sidebar_position: 1
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Connection Plugins

**SDKs: JavaScript and .NET.**

The STP recognizer requires a **connector** to send and receive messages to/from the STP Engine. The connector services are mostly used internally by the SDK, but understanding the interface is important for developers creating custom connectors.

## Built-in WebSocket Connector

Both SDKs include a WebSocket connector that talks to STP's native OAA Publish/Subscribe system:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
const stpconn = new StpSDK.StpWebSocketsConnector(webSocketUrl);
const stpsdk = new StpSDK.StpRecognizer(stpconn);
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
var connector = new StpJsonRpcConnector(url: webSocketUrl);
var stp = new StpRecognizer(connector);
```

</TabItem>
</Tabs>

## IStpConnector Interface

Custom connectors (e.g., REST-based, or backed by a message queue) must implement the `IStpConnector` interface. The two SDKs have different
shapes of it; the C# tab shows a class that implements the .NET one. Implement
`IStpExtendedConnector` as well if your connector can send a user name or a
per-call timeout (`IStpExtendedConnector` needs .NET SDK 0.7.0 or later).

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```typescript
export interface IStpConnector {
    /** Name of the connected service */
    baseName: string;
    /** Unique instance name (if multiple concurrent instances) */
    name: string;
    /** True if the connection is open */
    isConnected: boolean;

    /** Connect and register subscriptions */
    connect(serviceName: string, solvables: string[], timeout?: number): Promise<void>;
    /** Disconnect from STP */
    disconnect(timeout?: number): Promise<void>;

    /** Send a fire-and-forget message to STP */
    inform(message: string, timeout?: number): Promise<void>;
    /** Make an RPC-style request to STP */
    request(message: string, timeout?: number): Promise<string[]>;

    /** Handler invoked when STP sends a subscribed message */
    onInform: (message: string) => void;
    /** Handler invoked when STP makes a request this connector handles */
    onRequest: (message: string) => string;
    /** Handler invoked on connection errors */
    onError: (error: string) => void;
}
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
using StpSDK;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Logging.Abstractions;

public class MyConnector : IStpConnector
{
    public event StpMessageReceivedDelegate OnMessage;     // raise for each message from STP
    public event StpConnectionErrorDelegate OnConnectionError;

    public string Name => "MyConnector";
    public string BaseName => "MyConnector";
    public ILogger Logger => NullLogger.Instance;
    public bool Connected { get; private set; }

    public Task<bool> ConnectAsync(string url, int secondsToRetry = 0, CancellationToken ct = default)
        => throw new NotImplementedException();   // open your transport

    /// <summary>Register the message names to receive; answers the session id</summary>
    public Task<string> RegisterAsync(string serviceName, List<string> solvables,
        string machineId = null, string sessionId = null, CancellationToken ct = default)
        => throw new NotImplementedException();

    public void Send(string jsonMessage)          // fire and forget
        => throw new NotImplementedException();

    public Task<string> SendRequestAsync(string jsonMessage, int cookie,
        int timeoutMs = 30000, CancellationToken ct = default)   // answers the result
        => throw new NotImplementedException();

    public void Disconnect() => Connected = false;
    public void Dispose() => Disconnect();
}
```

</TabItem>
</Tabs>

### Key concepts

- **`inform`** (.NET `Send`) — asynchronous, fire-and-forget messages (no return data)
- **`request`** (.NET `SendRequestAsync`) — RPC-style queries that return results
- **`solvables`** — on connection, the component declares which message types it handles or wants to receive. The routing system uses this to deliver matching messages via `onInform` / `onRequest` (.NET `OnMessage`).

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
let solvables = [
    "SpeechRecognized", "PenDown", "InkProcessed",
    "SymbolAdded", "SymbolModified", "SymbolDeleted", "StpMessage"
];
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
// StpRecognizer builds this list from the handlers you attached
var solvables = new List<string>
{
    "SpeechRecognized", "PenDown", "InkProcessed",
    "SymbolAdded", "SymbolModified", "SymbolDeleted", "StpMessage"
};
```

</TabItem>
</Tabs>

## Securing WebSocket Connections

The browser `WebSocket` API does not support custom HTTP headers, so `Authorization` header-based auth is not available. The built-in .NET connector takes only a URL, so it does not send one either. The recommended approach is a **reverse proxy with authentication**.

### Architecture

```
Browser ──wss://proxy.example.com/stp?token=abc──► Reverse Proxy ──ws://stp-server:port──► STP
                                                       │
                                                       ├─ Validates token
                                                       ├─ Rejects if invalid (401/403)
                                                       └─ Forwards if valid
```

### Proxy options

| Proxy | Auth Mechanisms |
|-------|-----------------|
| **nginx** | Querystring token via Lua/njs, or `auth_request` |
| **Azure API Management** | Subscription keys, OAuth 2.0, JWT validation |
| **AWS API Gateway** | IAM auth, Lambda authorizers, Cognito |
| **Caddy** | JWT middleware, forward_auth |

**Benefits**: TLS termination gives you `wss://` for free; token validation can be simple or sophisticated; the STP server stays on a private network.

---

:::info Source & Samples
Connector plugin source and documentation: [sketch-thru-plan-sdk-js/plugins/connectors](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/connectors)

.NET: [sketch-thru-plan-sdk-net/src/StpSDK.JsonRpc/Transport](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/src/StpSDK.JsonRpc/Transport)
:::
