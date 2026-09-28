---
title: Total buffer duration (metric)
description: Reports cumulative buffer time for sums and averages across sessions.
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

# Total buffer duration (metric)

>[!BEGINSHADEBOX]

*This page covers the **Total buffer duration** metric. Adobe Analytics auto-populates a paired [Total buffer duration (dimension)](/help/reporting/dimensions/total-buffer-duration.md) from the same `a.media.qoe.bufferTime` context data variable. Customer Journey Analytics exposes a single `xdm.mediaReporting.qoeDataDetails.bufferTime` field that you can use as either a dimension or a metric.*

>[!ENDSHADEBOX]

The **Total buffer duration** metric reports cumulative buffer time across sessions, suitable for sums, averages, and percentile rollups. Use the metric to compute total time customers spent waiting on buffers in a report period.

## How this metric is calculated

The media backend sums the duration of every buffer interval (from [buffer start](/help/implementation/events/playback/buffer-start.md) to the next state change). The metric is reported on the close call. Analysis Workspace shows the value as `HH:MM:SS`; Data Feeds, Data Warehouse, and Reporting APIs show the value in seconds.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.qoe.bufferTime` when [[!UICONTROL Media Quality]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.qoeDataDetails.bufferTime`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/qoe-data-details-reporting) |
| Data feeds | `event_list`, `post_event_list` (see [`event.tsv`](https://experienceleague.adobe.com/en/docs/analytics/export/analytics-data-feed/data-feed-contents/datafeeds-contents#lookup-files) lookup) |
| Audience Manager | `c_contextdata.a.media.qoe.bufferTime` |
