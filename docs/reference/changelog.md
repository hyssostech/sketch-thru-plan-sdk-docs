---
id: changelog
title: Changelog
sidebar_position: 3
---

# Changelog

Release history for the `sketch-thru-plan-sdk` package.

## 0.7.0

**[DRAFT - lands when version 0.7.0 is published]**

- Works with STP 5.9.9 and later. The saved view and naming calls need STP 5.12.1
- **Upgrade the plugins together with the SDK.** Older plugin versions accept only SDK 0.6.x. The first versions that accept 0.7.0 are arcgis 0.1.5, googlemaps 0.1.3, leaflet 0.1.2, jmsrenderer 0.1.1, awsspeech 0.1.3, azurespeech 0.3.6 and voskspeech 0.1.2
- **Breaking:** the values of `TaskWhat`, `TaskHow`, `TaskWhy` and `TaskROE` now match what STP sends, for example `"AMBUSH"` instead of `"ambush"`. Update any comparison that uses the old text
- Added saved views and filters: see [Saved views and filters](../guides/saved-views.md)
- Added naming conventions: see [Naming conventions](../guides/naming.md)
- A method that the connected STP does not serve now fails with `StpMethodNotServedError`, which names the first STP release that serves it
- When STP does not answer, the timeout message now names the method. It still starts with "Operation timed out"
- Added `StpTask.roe`. Rules of engagement now arrive from STP and are sent to it; `rulesOfEngagement` is deprecated
- Fixed the C2SIM `rulesOfEngagement` option, which STP ignored. Use `'Hold'`, `'Free'` or `'Tight'`
- Fixed `resetCoaTaskOrg()`, which sent the wrong request
- Fixed `disconnect()`, which left an open connection open

## 0.6.16

- Fixed `connect()` opening a second WebSocket when the instance was already connected. It now updates the registration in place

## 0.6.15

- Added 17 methods that STP already served: `advertiseViewport`, `changeTimeOut`, `getActiveScenarioDescription`, `getAllObjects`, `getDeletedObjects`, `getPoidObject`, `getScenarioTaskOrgList`, `getTaskOrgObjects`, `recognizeNow`, `resetRole`, `resetSegmentationTimeout`, `resetStpScenario`, `sendAudioCaptureState`, `sendListen`, `setAutoTasking`, `setSpeechListening`, `undoLastOp`
- Added the events `onNewScenario`, `onSpeechDiscarded` and `onSpeechParsed`, and restored `onCoaSwitched`
- Added `refreshSubscriptions()`, so that handlers attached after `connect()` receive events

## 0.6.14

- **Breaking:** symbol property values renamed: `assumedfriend` to `assumed_friend`, `suspected` to `suspect`, `armygroup` to `army_group`, and `dummy*` to `feint_dummy*`. Update any comparison that uses the old text
- Fixed the `modifier` type, which declared `'task_force '` with a space at the end

## 0.6.13-alpha.0

- Added `sendSimulatedSpeechRecognition()` method to send typed text as simulated speech recognition
- Added `extensions` property to `StpItem`, `StpTaskOrg`, and `StpTaskOrgRelationship` for roundtripping custom client data through STP

## 0.6.12

- Updated package versions

## 0.6.11

- Added C2SIM task property: `rulesOfEngagement`
- Added parameter to toggle task confirmation from/to un/confirmed
- Added Task Org Unit property that contains the speech phrases generated from the `name`

## 0.6.10

- Added C2SIM configuration parameters: `includeMapGraphicId`, `entityNameCharLimit`, `rulesOfEngagement`

## 0.6.9

- Added C2SIM properties to symbols: DIS code, federate, resources

## 0.6.8

- Fixed issue that caused C2SIM Export operation error messages not to be received
- Added `importPlanData()` method that loads additional data into an existing scenario

## 0.6.7

- Added C2SIM generation options to proxy constructor

## 0.6.6

- Added C2SIM report event propagation
- Moved C2SIM methods to proxy object (prep for adding options)

## 0.6.5

- Added C2SIM interaction support

## 0.6.4

- Added `syncScenarioSession()` method that reconciles app content with a session context
- Returning session id on `connect()`

## 0.6.3

- Added optional `sessionId` parameter to `connect()`

## 0.6.2

- Added custom command events
- Removed redundant `poids` parameter from `onSymbolEdited` event (same as `location.candidatePoids`)

## 0.6.1

- Added support for TO import/export
- Fixed typedoc definitions

## 0.6.0

- Added support for role switching
- Added support for scenario management

## 0.5.1

- Added support for Task Orgs — Units and Relationships
- For symbols created from a Task Org/ORBAT, the unique id of the Task Org Unit is included as a `toUnitPoid` property

## 0.5.0

- Added support for Tasks
- Updated package versions to remove vulnerabilities

## 0.4.0

- Removed speech code from the SDK — speech must now be provided via the separate [`@hyssostech/azurespeech-plugin`](https://github.com/hyssostech/sketch-thru-plan-sdk-resources/tree/main/plugins/speech) or a compatible plugin

## 0.3.1

- Restricting the speech display to the client that produced it
- Added `asGeoJSON()` method to `StpSymbol`

## 0.3.0

- Added support for symbol update, deletion, N-best selection
- Strict mode compliance changes

## 0.2.0

- Switched from gulp to npm scripts
- Moved to rollup from browserify, added prettier
- Connector code refactoring and cleanup

## 0.1.5 – 0.1.3

- Documentation improvements
- Package and connector code cleanup

## 0.1.2

- Added typedoc documentation
- Hosting docs on GitHub Pages

## 0.1.1

- Refactored to isolate speech recognition into a plugin-based architecture
- Moved samples and quickstart to a separate resources project

## 0.1.0

- Initial release — sketch and speech collection, symbol recognition handling
