---
title: Average bitrate (metric)
description: Reports the raw weighted-average bitrate of each session, in kbps.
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

# Average bitrate (metric)

>[!BEGINSHADEBOX]

*This page covers the **Average bitrate** event metric, which reports the raw weighted-average bitrate per session. See [Average bitrate (dimension)](/help/reporting/dimensions/average-bitrate.md) for the bucketed dimension. See [Bitrate](/help/implementation/variables/quality/bitrate.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Average bitrate** metric reports the raw weighted-average playback bitrate, in kbps, for each session. Unlike the [bucketed dimension](/help/reporting/dimensions/average-bitrate.md), the metric is a continuous numeric value suitable for sums, averages, and percentile rollups across sessions.

## How this metric is calculated

The media backend computes a weighted average of all bitrate values reported during the session, weighted by the duration each bitrate was active. The metric is reported on the close call.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.qoe.bitrateAverage` when [[!UICONTROL Media Quality]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.qoeDataDetails.bitrateAverage`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/qoe-data-details-reporting) |
| Data feeds | `event_list`, `post_event_list` (see [`event.tsv`](https://experienceleague.adobe.com/en/docs/analytics/export/analytics-data-feed/data-feed-contents/datafeeds-contents#lookup-files) lookup) |
| Audience Manager | `c_contextdata.a.media.qoe.bitrateAverage` |
