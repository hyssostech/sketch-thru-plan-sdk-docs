---
mdx:
  format: mdx
id: speech
title: Speech Recognition
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Speech Recognition Plugins

**SDKs: JavaScript (Azure, AWS and Vosk plugins) and .NET (Azure plugin).**

STP operates by combining **speech** and **sketch** modalities. Speech collected near a sketch (within a few seconds) is considered for combined interpretation. Several strategies for handling speech are possible.

## Recognition Strategies

### 1. Sketch-to-talk

Start recognition when the sketch completes (pen-up). Best for long, detailed sketches (e.g., MSR, Axis of Advance) where speech might time out during drawing.

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
let result = await speechreco.recognizeOnce();
if (result) {
    stpsdk.sendSpeechRecognition(result.results, result.startTime, result.endTime);
}
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
map.OnStrokeCompleted += async (sender, stroke) =>
{
    // Send the ink here, then listen; OnRecognized delivers the result
    await speechreco.RecognizeOnceAsync(audioDeviceId: null);
};
```

</TabItem>
</Tabs>

### 2. While sketching

Activate speech at sketch start, deactivate ~5 seconds after sketch end. This is the strategy used in most samples.

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
// On pen down:
speechreco.startRecognizing();

// On pen up:
speechreco.stopRecognizing(5); // wait 5 seconds
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
map.OnPenDown += (sender, location) =>
{
    // Listens until one utterance completes; there is no separate stop call
    _ = speechreco.RecognizeOnceAsync(audioDeviceId: null);
};
```

</TabItem>
</Tabs>

### 3. Continuous recognition

JavaScript SDK only: the .NET plugin recognizes one utterance per call.

Keep the microphone open continuously. STP has mechanisms to consider only relevant speech. Maximizes capture but adds computational cost.

### 4. Pre-stroke audio buffering

Capture ~2 seconds of audio before stroke start to avoid losing speech that begins slightly before sketching. Requires specific audio techniques beyond the scope of this guide.

## Available Plugins

### JavaScript

| Plugin | Service | Package |
|--------|---------|---------|
| Azure Speech | Microsoft Cognitive Services Speech-to-Text | [`azurespeech-plugin`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/speech/azurespeech-plugin) |
| AWS Speech | Amazon Transcribe | [`awsspeech-plugin`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/speech/awsspeech-plugin) |
| Vosk Speech | Offline recognition via WebAssembly (no cloud required) | [`voskspeech-plugin`](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/speech/voskspeech-plugin) |

### .NET

| Plugin | Service | Project |
|--------|---------|---------|
| Azure Speech | Microsoft Cognitive Services Speech-to-Text | [`AzureSpeechPlugin`](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/plugins/Speech/AzureSpeechPlugin) |

The class is `AzureSpeechRecognizer`, in the `StpSDK.Speech` namespace. The .NET
snippets on this page call it `speechreco`.

## ISpeechRecognizer Interface

### One-shot recognition

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```typescript
/**
 * Activate microphone and attempt recognition
 * @param maxRetries Number of retries before returning error
 * @returns Recognized hypotheses, or null
 */
recognizeOnce(maxRetries?: number): Promise<ISpeechRecoResult | null>;
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
Task RecognizeAsync(ISpeechRecognizer recognizer, CancellationToken ct) =>
    recognizer.RecognizeOnceAsync(audioDeviceId: null, ct);
```

</TabItem>
</Tabs>

### Continuous / while-sketching recognition

JavaScript SDK only.

```typescript
/** Start recognition. Results arrive via events. */
startRecognizing(): void;

/** Stop recognition after an optional wait period (seconds). */
stopRecognizing(wait?: number): void;
```

### Events

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```typescript
/** Final phrase recognized */
onRecognized: ((result: ISpeechRecoResult | null) => void) | undefined;

/** Partial/interim hypothesis (for user feedback) */
onRecognizing: ((snippet: string) => void) | undefined;

/** Recognition error */
onError: ((error: Error) => void) | undefined;
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
speechreco.OnRecognized += result => { /* final phrase */ };
speechreco.OnRecognizing += snippet => { /* partial hypothesis, for user feedback */ };
speechreco.OnError += message => { /* recognition error */ };
speechreco.OnCanceled += message => { /* recognition canceled */ };
speechreco.OnSpeechStart += () => { };
speechreco.OnSpeechEnd += () => { };
speechreco.OnListeningStateChanged += isListening => { };
```

</TabItem>
</Tabs>

:::tip
JavaScript: call `stopRecognizing()` when `onRecognized` fires the first phrase. Otherwise the microphone stays open and additional (likely unrelated) phrases may be captured.
:::

## Recognition Results

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```typescript
export interface ISpeechRecoResult {
    /** Ranked hypotheses */
    results: ISpeechRecoItem[];
    /** Time speech started */
    startTime: Date;
    /** Time speech ended */
    endTime: Date;
}

export interface ISpeechRecoItem {
    /** Transcribed text */
    text: string;
    /** Interpretation confidence */
    confidence: number;
}
```

</TabItem>
<TabItem value="cs" label="C#">

The .NET types are `SpeechRecoResult` and `SpeechRecoItem`.

```csharp
speechreco.OnRecognized += result =>
{
    DateTime started = result.StartTime, ended = result.EndTime;
    foreach (SpeechRecoItem item in result.Results)   // ranked hypotheses
        Console.WriteLine($"{item.Text} ({item.Confidence})");
};
```

</TabItem>
</Tabs>

## Sending Results to STP

Once speech is recognized, forward it to STP for fusion with sketch data:

<Tabs groupId="sdk">
<TabItem value="js" label="JavaScript">

```javascript
stpsdk.sendSpeechRecognition(recoResult.results, recoResult.startTime, recoResult.endTime);
```

</TabItem>
<TabItem value="cs" label="C#">

```csharp
speechreco.OnRecognized += result =>
    stp.SendSpeechRecognition(result.Results, result.StartTime, result.EndTime);
```

</TabItem>
</Tabs>

STP may select a different hypothesis than the top-ranked one, based on mutual disambiguation with the sketch modality.

---

:::info Source & Samples
Speech plugin source and documentation: [sketch-thru-plan-sdk-js/plugins/speech](https://github.com/hyssostech/sketch-thru-plan-sdk-js/tree/main/plugins/speech)

.NET: [sketch-thru-plan-sdk-net/plugins/Speech](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/plugins/Speech) and [samples/SpeechSample](https://github.com/hyssostech/sketch-thru-plan-sdk-net/tree/main/samples/SpeechSample)
:::
