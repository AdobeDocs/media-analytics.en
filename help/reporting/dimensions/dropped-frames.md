---
title: Dropped frames (dimension)
description: Reports the cumulative dropped-frame count per session.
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

# Dropped frames (dimension)

>[!BEGINSHADEBOX]

*This page covers the **Dropped frames** dimension. Adobe Analytics auto-populates a paired [Dropped frames (metric)](/help/reporting/metrics/dropped-frames.md) from the same `a.media.qoe.droppedFrameCount` context data variable. Customer Journey Analytics exposes a single `xdm.mediaReporting.qoeDataDetails.droppedFrames` field that you can use as either a dimension or a metric. See [Dropped frames](/help/implementation/variables/quality/dropped-frames.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Dropped frames** dimension reports the cumulative count of frames dropped during a session. Use the dimension to break out engagement by exact drop count.

## How this dimension is populated

The player updates the QoE object's `droppedFrames` value as it accumulates drops. The backend reports the latest value on the close call.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.qoe.droppedFrameCount` when [[!UICONTROL Media Quality]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.qoeDataDetails.droppedFrames`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/qoe-data-details-reporting) |
| Data feeds | `videoqoedroppedframecountevar`, `post_videoqoedroppedframecountevar` |
| Audience Manager | `c_contextdata.a.media.qoe.droppedFrameCount` |

## Dimension items

Each item is the literal drop-count value reported on the close call. For session-level boolean reporting (whether any frames were dropped at all), use [Dropped frame impacted streams](/help/reporting/metrics/dropped-frame-impacted-streams.md).
