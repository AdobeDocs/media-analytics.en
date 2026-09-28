---
title: Set up the Media Edge API for streaming media
description: Send streaming media data directly to the Edge Network using the Media Edge API.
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
# Set up the Media Edge API for streaming media

If you cannot use the Web SDK, Mobile SDK, or Roku Edge SDK (for example, on a custom or unsupported runtime), you can send streaming media data directly to the Edge Network with the Media Edge API. The API uses RESTful HTTP calls and is fully customizable.

* **Prerequisites**: Complete the [Edge implementation overview](overview.md) (schema, dataset, datastream with [!UICONTROL Media Analytics] enabled).

## Send media events to the Edge Network

Media events are sent to the `/ee/va/v1/` endpoints, keyed to your datastream by the `configId` query parameter. For example, a session starts with a POST to `sessionStart`:

```sh
curl -X POST "https://edge.adobedc.net/ee/va/v1/sessionStart?configId=<datastreamID>" \
--header 'Content-Type: application/json' \
--data '{
  "events": [{
    "xdm": {
      "eventType": "media.sessionStart",
      "mediaCollection": {
        "sessionDetails": { "name": "video-123", "playerName": "player_name", "contentType": "vod", "length": 128, "channel": "sample_channel" },
        "playhead": 0
      }
    }
  }]
}'
```

The response returns the session ID that all subsequent events must include. For the full endpoint set, request/response formats, and the OpenAPI specification, see the [Media Edge API reference](https://developer.adobe.com/data-collection-apis/docs/endpoints/media/).

## Track media events

See the **Media Edge API** tab on each [event](/help/implementation/events/overview.md) and [variable](/help/implementation/variables/overview.md) page for the exact payloads.

## Next step

Once your implementation is complete, you can [Set up reporting for Edge implementations](/help/reporting/setup/edge-reporting.md).

>[!MORELIKETHIS]
>
>* [Media Edge API reference](https://developer.adobe.com/data-collection-apis/docs/endpoints/media/)
>* [Events overview](/help/implementation/events/overview.md)
>* [Variables overview](/help/implementation/variables/overview.md)
