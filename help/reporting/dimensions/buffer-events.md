---
title: Buffer events (dimension)
description: Reports the count of buffering events per session.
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

# Buffer events (dimension)

>[!BEGINSHADEBOX]

*This page covers the **Buffer events** dimension. Adobe Analytics auto-populates a paired [Buffer events (metric)](/help/reporting/metrics/buffer-events.md) from the same `a.media.qoe.bufferCount` context data variable. Customer Journey Analytics exposes a single `xdm.mediaReporting.qoeDataDetails.bufferCount` field that you can use as either a dimension or a metric.*

>[!ENDSHADEBOX]

The **Buffer events** dimension reports the count of buffering events that occurred during a session. Use the dimension to break out engagement by exact buffer count.

## How this dimension is populated

The media backend increments the count every time the player enters a `buffer` state. The value is reported on the close call.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.qoe.bufferCount` when [[!UICONTROL Media Quality]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.qoeDataDetails.bufferCount`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/qoe-data-details-reporting) |
| Data feeds | `videoqoebuffercountevar`, `post_videoqoebuffercountevar` |
| Audience Manager | `c_contextdata.a.media.qoe.bufferCount` |

## Dimension items

Each item is the literal buffer-count value reported on the close call. For session-level boolean reporting (whether the session experienced any buffering at all), use [Buffer impacted streams](/help/reporting/metrics/buffer-impacted-streams.md).
