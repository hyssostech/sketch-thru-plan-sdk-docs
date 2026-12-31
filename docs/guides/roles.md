---
mdx:
  format: mdx
id: roles
title: Roles
sidebar_position: 4
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Roles

STP supports multiple planning roles: **S2** (Intel), **S3** (Operations), **S4** (Logistics), **Engineer** (Engineering), and **FSO** (Fire Support Officer). Selecting a role causes the following effects:

- A **TO/ORBAT** matching the role's default affiliation (`hostile` for S2, `friend` for the rest) is activated, if available
- Symbols created under the role are **tagged** with the `creatorRole` property
- Recognition may be **biased** toward role-related language

## Switching Roles

Use `setCurrentRole()` (.NET: `SetRoleAsync()`) to change the active role:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
await stpsdk.setCurrentRole('S3');
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
await stp.SetRoleAsync("S3");
```

</TabItem>
</Tabs>

Role switching triggers language model loading for the associated TO/ORBAT, which may take some time. The default timeout is 30s. In JavaScript the optional `timeout` parameter changes it; in .NET it is fixed, and a `CancellationToken` gives up sooner.

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
await stpsdk.setCurrentRole('S2', 60); // 60 second timeout
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
// The request itself times out after 30 s; a token can only give up sooner
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(20));
await stp.SetRoleAsync("S2", cts.Token);
```

</TabItem>
</Tabs>

:::tip Robust UI pattern
Undo any visual selection (e.g., uncheck a radio button) immediately after sending the switch command, then re-apply the visual indicator only in the `onRoleSwitched` (.NET: `OnRoleSwitched`) handler. This prevents your UI from being out of sync with STP if the switch fails.
:::

## Handling Role Switch Events

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
stpsdk.onRoleSwitched = (role) => {
    if (role) {
        console.log("Role switched to:", role);
    } else {
        console.log("Role was reset");
        // No role is active
    }
};
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
stp.OnRoleSwitched += role =>
{
    if (!string.IsNullOrEmpty(role))
        Console.WriteLine($"Role switched to: {role}");
    else
        Console.WriteLine("Role was reset");   // No role is active
};
```

</TabItem>
</Tabs>

When the role is reset (e.g., no matching context), the `role` parameter is `null` (in .NET, check with `string.IsNullOrEmpty`).

## StpRole Enum

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```typescript
export enum StpRole {
    s2 = 'S2',
    s3 = 'S3',
    s4 = 'S4',
    fso = 'FSO',
    engineer = 'ENGINEER',
    /** @deprecated Use StpRole.engineer */
    eng = 'ENG',
}
```

</TabItem>
<TabItem value="cs" label="C#">

`StpRole` needs HyssosTech.Sdk.STP 0.7.0 or later; earlier versions take the same strings.

```csharp
// StpRole is a static class of string constants:
// S2 = "S2", S3 = "S3", S4 = "S4", FSO = "FSO", ENGINEER = "ENGINEER"
// (ENG is an alias of ENGINEER)
foreach (string role in StpRole.All)
    Console.WriteLine(role);
```

</TabItem>
</Tabs>

The engine names the engineer role `engineer`; use `StpRole.engineer` (.NET: `StpRole.ENGINEER`). `ENG` is
still accepted as an alias: from STP-1159 the engine takes `eng` as `engineer`,
and `onRoleSwitched` reports `engineer` for either. An engine before STP-1159
confirms a switch to `eng`, but its task recognizer does not know that role and
keeps the previous one, so the client's tasks are stamped and described for
that role. Use `ENGINEER` with those engines.

`onRoleSwitched` reports the role in lower case, as the engine names it: `s2`,
`s3`, `s4`, `fso` or `engineer`.

## Effect on Task Orgs

Role switching automatically selects the TO that matches the role's default affiliation:

| Role | Default Affiliation | Active TO |
|------|--------------------| ----------|
| S2 | Hostile | Hostile TO (if loaded) |
| S3 | Friend | Friendly TO (if loaded) |
| S4 | Friend | Friendly TO (if loaded) |
| FSO | Friend | Friendly TO (if loaded) |
| Engineer | Friend | Friendly TO (if loaded) |

If no TO matching the affiliation has been loaded, the TO language is cleared. See [Task Org / ORBAT](./task-org) for full details on activation rules.

---

:::info Source & Samples
Full roles sample: [sketch-thru-plan-sdk-js/samples/roles](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/samples/roles)

.NET: [sketch-thru-plan-sdk-net/samples/RolesSample](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/samples/RolesSample)
:::
