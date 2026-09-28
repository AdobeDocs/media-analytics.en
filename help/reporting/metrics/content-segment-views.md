---
title: Content segment views
description: Counts segments in which active main-content playback occurred.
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

# Content segment views

The **Content segment views** metric counts five-minute content segments in which active main-content playback occurred. The metric confirms that the viewer played content in that segment rather than just loading or buffering. Pair it with the [Content segment](/help/reporting/dimensions/content-segment.md) dimension to break down which portions of long-form content viewers actually consumed.

## How this metric is calculated

The media backend sets this flag for any close call that covers a segment in which at least one [play](/help/implementation/events/playback/play.md) event for main content was received. The metric is reported on the close call. On the Media Edge API path, segment views fire under the same condition as Content starts. Both require a [play](/help/implementation/events/playback/play.md) event on main content.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.segmentView` when [[!UICONTROL Media Core]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.hasSegmentView`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `event_list`, `post_event_list` (see [`event.tsv`](https://experienceleague.adobe.com/en/docs/analytics/export/analytics-data-feed/data-feed-contents/datafeeds-contents#lookup-files) lookup) |
| Audience Manager | N/A |
