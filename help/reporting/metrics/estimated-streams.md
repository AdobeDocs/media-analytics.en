---
title: Estimated streams
description: Approximates the number of audio or video streams per session.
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

# Estimated streams

The **Estimated streams** metric approximates the number of audio or video streams per session, with one stream counted for every 30 minutes of total playback. It is intended for content syndication agreements and reach approximations where each 30-minute block of consumption counts as a separate "stream."

## How this metric is calculated

The media backend computes this metric as `FLOOR(totalTimePlayed / 1800) + 1`, where `totalTimePlayed` is [Media time spent](media-time-spent.md) in seconds. The metric is reported on the close call.

| Media time spent | Estimated streams |
| --- | --- |
| 0–29 min | 1 |
| 30–59 min | 2 |
| 60–89 min | 3 |
| 90+ min | 4+ |

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Create a [Processing rule](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/processing-rules/pr-overview) that maps `a.media.estimatedStreams` to a custom event. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.estimatedStreams`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `event_list`, `post_event_list` (the custom event that your processing rule maps `a.media.estimatedStreams` to; see [`event.tsv`](https://experienceleague.adobe.com/en/docs/analytics/export/analytics-data-feed/data-feed-contents/datafeeds-contents#lookup-files) lookup) |
| Audience Manager | `c_contextdata.a.media.estimatedStreams` |
