---
title: Pause start
description: Signal that the user paused media playback.
feature: Streaming Media
role: Developer
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
subfeature_v2:
  - id: c9bb7ea6-c04f-4262-b69c-fbb8d91e3559
    internal-label: Streaming Media
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---

# Pause start

The pause start event signals that the user paused playback. There is no separate resume event; send a [Play](play.md) event when playback resumes.

* **Prerequisites**: [Session start](../session/session-start.md)
* **Associated metric**: [[!UICONTROL Pause events]](/help/reporting/metrics/pause-events.md)

>[!NOTE]
>
>There is no resume event type. Resume is inferred when you send a [`play`](play.md) event after `pauseStart`.

## Recommended implementation types

>[!BEGINTABS]

>[!TAB Web SDK]

Call [`sendEvent`](https://experienceleague.adobe.com/en/docs/experience-platform/collection/js/commands/sendevent/overview) with `eventType: "media.pauseStart"`:

```javascript
alloy("sendEvent", {
  xdm: {
    eventType: "media.pauseStart",
    mediaCollection: {
      sessionID: "{sid}",
      playhead: 30
    }
  }
});
```

>[!TAB iOS]

Call `trackPause` when the user pauses playback.

```swift
tracker.trackPause()
```

>[!TAB Android]

Call `trackPause` when the user pauses playback.

```kotlin
tracker.trackPause()
```

>[!TAB Roku Edge]

Call `sendMediaEvent` with `eventType: "media.pauseStart"`:

```brightscript
m.aepSdk.sendMediaEvent({
    "xdm": {
        "eventType": "media.pauseStart",
        "mediaCollection": {
            "playhead": 30
        }
    }
})
```

>[!TAB Media Edge API]

Call the [pauseStart](https://developer.adobe.com/data-collection-apis/docs/endpoints/media/pausestart/) endpoint:

```sh
curl -X POST "https://edge.adobedc.net/ee/va/v1/pauseStart?configId={datastreamID}" \
--header 'Content-Type: application/json' \
--data '{
  "events": [{
    "xdm": {
      "eventType": "media.pauseStart",
      "mediaCollection": {
        "sessionID": "{sid}",
        "playhead": 30
      },
      "timestamp": "YYYY-08-20T22:41:40+00:00"
    }
  }]
}'
```

>[!ENDTABS]

## Legacy implementation types (Analytics-only)

>[!BEGINTABS]

>[!TAB Media SDK JS 3.x]

Call `trackPause` when the user pauses playback:

```javascript
tracker.trackPause();
```

>[!TAB Chromecast]

Call `trackPause` when the user pauses playback:

```javascript
ADBMobile.media.trackPause();
```

>[!TAB Roku 2.x]

Call `mediaTrackPause` when the user pauses playback:

```brightscript
ADBMobile().mediaTrackPause()
```

>[!TAB Media Collection API]

Send a `pauseStart` POST to the [events endpoint](https://developer.adobe.com/analytics-collection-apis/methods/media-collection/events):

```json
{
  "playerTime": { "playhead": 30, "ts": 1699523820000 },
  "eventType": "pauseStart"
}
```

>[!ENDTABS]
