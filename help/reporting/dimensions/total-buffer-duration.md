---
title: Total buffer duration (dimension)
description: Reports the cumulative seconds spent buffering per session.
feature: Dimensions
role: User, Admin
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
subfeature_v2:
  - id: b22bc0f7-b089-4966-95a1-31e7b3b69b79
    internal-label: Dimensions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---

# Total buffer duration (dimension)

>[!BEGINSHADEBOX]

*This page covers the **Total buffer duration** dimension. Adobe Analytics auto-populates a paired [Total buffer duration (metric)](/help/reporting/metrics/total-buffer-duration.md) from the same `a.media.qoe.bufferTime` context data variable. Customer Journey Analytics exposes a single `xdm.mediaReporting.qoeDataDetails.bufferTime` field that you can use as either a dimension or a metric.*

>[!ENDSHADEBOX]

The **Total buffer duration** dimension reports the cumulative time, in seconds, that the player spent in a buffer state during a session. Use the dimension to break out engagement by exact buffer-duration value.

## How this dimension is populated

The media backend sums the duration of every buffer interval (from [buffer start](/help/implementation/events/playback/buffer-start.md) to the next state change). The value is reported on the close call. Analysis Workspace shows the value as `HH:MM:SS`; Data Feeds, Data Warehouse, and Reporting APIs show the value in seconds.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.qoe.bufferTime` when [[!UICONTROL Media Quality]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.qoeDataDetails.bufferTime`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/qoe-data-details-reporting) |
| Data feeds | `videoqoebuffertimeevar`, `post_videoqoebuffertimeevar` |
| Audience Manager | `c_contextdata.a.media.qoe.bufferTime` |

## Dimension items

Each item is the literal duration value, in seconds, reported on the close call.
