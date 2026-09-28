---
title: Buffer events (metric)
description: Counts buffering events for sums and averages across sessions.
feature: Metrics
role: User, Admin
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---

# Buffer events (metric)

>[!BEGINSHADEBOX]

*This page covers the **Buffer events** metric. Adobe Analytics auto-populates a paired [Buffer events (dimension)](/help/reporting/dimensions/buffer-events.md) from the same `a.media.qoe.bufferCount` context data variable. Customer Journey Analytics exposes a single `xdm.mediaReporting.qoeDataDetails.bufferCount` field that you can use as either a dimension or a metric.*

>[!ENDSHADEBOX]

The **Buffer events** metric counts buffering events across sessions, suitable for sums, averages, and percentile rollups. Use the metric to compute total buffer volume across a report period and to compare buffer-stability across content, networks, or players.

## How this metric is calculated

The media backend increments the count every time the player enters a [buffer start](/help/implementation/events/playback/buffer-start.md) state. The metric is reported on the close call.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.qoe.bufferCount` when [[!UICONTROL Media Quality]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.qoeDataDetails.bufferCount`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/qoe-data-details-reporting) |
| Data feeds | `event_list`, `post_event_list` (see [`event.tsv`](https://experienceleague.adobe.com/en/docs/analytics/export/analytics-data-feed/data-feed-contents/datafeeds-contents#lookup-files) lookup) |
| Audience Manager | `c_contextdata.a.media.qoe.bufferCount` |

For session-level boolean reporting (whether the session experienced any buffering at all), use [Buffer impacted streams](buffer-impacted-streams.md).
