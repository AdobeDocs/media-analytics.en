---
title: Bitrate changes (metric)
description: Counts bitrate-change events for sums and averages across sessions.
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

# Bitrate changes (metric)

>[!BEGINSHADEBOX]

*This page covers the **Bitrate changes** metric. Adobe Analytics auto-populates a paired [Bitrate changes (dimension)](/help/reporting/dimensions/bitrate-changes.md) from the same `a.media.qoe.bitrateChangeCount` context data variable. Customer Journey Analytics exposes a single `xdm.mediaReporting.qoeDataDetails.bitrateChangeCount` field that you can use as either a dimension or a metric. See [Bitrate change](/help/implementation/variables/quality/bitrate-change.md) for how to fire bitrate-change events.*

>[!ENDSHADEBOX]

The **Bitrate changes** metric counts bitrate-change events across sessions, suitable for sums, averages, and percentile rollups. Use the metric to compute the total volume of bitrate changes in a report period and to compare bitrate-stability across content, networks, or players.

## How this metric is calculated

The media backend increments the count on every [bitrate change](/help/implementation/events/playback/bitrate-change.md) event received during the session. The metric is reported on the close call.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.qoe.bitrateChangeCount` when [[!UICONTROL Media Quality]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.qoeDataDetails.bitrateChangeCount`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/qoe-data-details-reporting) |
| Data feeds | `event_list`, `post_event_list` (see [`event.tsv`](https://experienceleague.adobe.com/en/docs/analytics/export/analytics-data-feed/data-feed-contents/datafeeds-contents#lookup-files) lookup) |
| Audience Manager | `c_contextdata.a.media.qoe.bitrateChangeCount` |

For session-level boolean reporting (whether the session experienced any bitrate change at all), use [Bitrate change impacted streams](bitrate-change-impacted-streams.md).
