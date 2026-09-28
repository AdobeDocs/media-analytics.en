---
title: Content starts
description: Counts sessions in which main content actually began playing.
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

# Content starts

The **Content starts** metric counts sessions in which main content actually began playing. Unlike [Media starts](media-starts.md), it excludes sessions that ended during pre-roll ads, buffering, or stalls. This makes it the right denominator for completion and engagement rates.

## How this metric is calculated

The media backend sets this flag the first time a [play](/help/implementation/events/playback/play.md) event for main content is received. The metric is triggered on that play event but reported on the close call. To compute the pre-roll drop rate, use `(Media starts − Content starts) / Media starts`.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.play` when [[!UICONTROL Media Core]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.isPlayed`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `event_list`, `post_event_list` (see [`event.tsv`](https://experienceleague.adobe.com/en/docs/analytics/export/analytics-data-feed/data-feed-contents/datafeeds-contents#lookup-files) lookup) |
| Audience Manager | `c_contextdata.a.media.play` |
