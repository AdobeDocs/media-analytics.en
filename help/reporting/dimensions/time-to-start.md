---
title: Time to start (dimension)
description: Reports the elapsed time before the first frame rendered.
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

# Time to start (dimension)

>[!BEGINSHADEBOX]

*This page covers the **Time to start** dimension. Adobe Analytics auto-populates a paired [Time to start (metric)](/help/reporting/metrics/time-to-start.md) from the same `a.media.qoe.timeToStart` context data variable. Customer Journey Analytics exposes a single `xdm.mediaReporting.qoeDataDetails.timeToStart` field that you can use as either a dimension or a metric. See [Time to start](/help/implementation/variables/quality/time-to-start.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Time to start** dimension reports the elapsed time between session start and the first frame rendering. Use the dimension to break out engagement by startup-time bucket. Adobe stores the value in seconds and converts at ingest from the milliseconds the player reports.

## How this dimension is populated

The player sets `timeToStart` on the QoE object before session start fires. The backend reports the value on the close call.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.qoe.timeToStart` when [[!UICONTROL Media Quality]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.qoeDataDetails.timeToStart`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/qoe-data-details-reporting) |
| Data feeds | `videoqoetimetostartevar`, `post_videoqoetimetostartevar` |
| Audience Manager | `c_contextdata.a.media.qoe.timeToStart` |

## Dimension items

Each item is the literal startup-time value reported on the close call.
