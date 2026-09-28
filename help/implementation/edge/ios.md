---
title: Set up iOS for streaming media
description: Configure the Adobe Experience Platform Mobile SDK on iOS to send streaming media data to the Edge Network.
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
# Set up iOS for streaming media

The Adobe Streaming Media for Edge Network extension (`AEPEdgeMedia`) collects media session data in your iOS or tvOS app and sends it to the Edge Network. This page covers in-code configuration. To configure the SDK through a Tags mobile property instead, see [Set up iOS for streaming media with Tags](ios-tags.md).

* **Prerequisites**:
  * Complete the [Edge implementation overview](overview.md) (schema, dataset, datastream with [!UICONTROL Media Analytics] enabled).
  * Add the `AEPCore`, `AEPEdge`, `AEPEdgeIdentity`, and `AEPEdgeMedia` extensions to your app. See [Adobe Streaming Media for Edge Network](https://developer.adobe.com/client-sdks/edge/media-for-edge-network/) for installation and registration.

## Configure media for iOS

Set the media configuration keys when you initialize the SDK:

```swift
let configuration = [
  "edgeMedia.channel": "sample_channel",
  "edgeMedia.playerName": "player_name",
  "edgeMedia.appVersion": "app_version"
]
MobileCore.updateConfiguration(configuration)
```

Then create a tracker to manage a media session:

```swift
let tracker = Media.createTracker()
```

For configuration keys and the full tracker API, see the [Media for Edge Network API reference](https://developer.adobe.com/client-sdks/edge/media-for-edge-network/api-reference/).

## Track media events

With the tracker created, track each media event using its tracker method. See the **iOS** tab on each [event](/help/implementation/events/overview.md) and [variable](/help/implementation/variables/overview.md) page for the exact calls.

## Next step

Once your implementation is complete, you can [Set up reporting for Edge implementations](/help/reporting/setup/edge-reporting.md).

>[!MORELIKETHIS]
>
>* [Adobe Streaming Media for Edge Network](https://developer.adobe.com/client-sdks/edge/media-for-edge-network/)
>* [Set up iOS for streaming media with Tags](ios-tags.md)
>* [Events overview](/help/implementation/events/overview.md)
