---
title: Bitrate changes (dimension)
description: Reports the count of bitrate-change events per session.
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

# Bitrate changes (dimension)

>[!BEGINSHADEBOX]

*This page covers the **Bitrate changes** dimension. Adobe Analytics auto-populates a paired [Bitrate changes (metric)](/help/reporting/metrics/bitrate-changes.md) from the same `a.media.qoe.bitrateChangeCount` context data variable. Customer Journey Analytics exposes a single `xdm.mediaReporting.qoeDataDetails.bitrateChangeCount` field that you can use as either a dimension or a metric. See [Bitrate change](/help/implementation/variables/quality/bitrate-change.md) for how to fire bitrate-change events.*

>[!ENDSHADEBOX]

The **Bitrate changes** dimension reports the count of bitrate-change events that occurred during a session. Use the dimension to break out engagement and quality by exact change-count value (for example, "sessions with 3 bitrate changes vs. sessions with 0").

## How this dimension is populated

The media backend increments the count on every [bitrate change](/help/implementation/events/playback/bitrate-change.md) event received during the session. The value is reported on the close call.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.qoe.bitrateChangeCount` when [[!UICONTROL Media Quality]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.qoeDataDetails.bitrateChangeCount`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/qoe-data-details-reporting) |
| Data feeds | `videoqoebitratechangecountevar`, `post_videoqoebitratechangecountevar` |
| Audience Manager | `c_contextdata.a.media.qoe.bitrateChangeCount` |

## Dimension items

Each item is the literal change-count value reported on the close call. For session-level boolean reporting (whether the session experienced any bitrate change at all), use [Bitrate change impacted streams](/help/reporting/metrics/bitrate-change-impacted-streams.md).
