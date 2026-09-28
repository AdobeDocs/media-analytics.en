---
title: Chapter completes
description: Counts every chapter that played to completion.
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

# Chapter completes

The **Chapter completes** metric counts every chapter that played to completion. Pair it with [Chapter starts](chapter-starts.md) to compute the chapter completion rate.

## How this metric is calculated

The media backend sets this flag when a [chapter complete](/help/implementation/events/chapters/chapter-complete.md) event is received. The metric is reported on the chapter close call. Chapters skipped or abandoned mid-play do not count as completions.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.chapter.complete` when [[!UICONTROL Media Chapters]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.chapterDetails.isCompleted`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/chapter-details-reporting) |
| Data feeds | `event_list`, `post_event_list` (see [`event.tsv`](https://experienceleague.adobe.com/en/docs/analytics/export/analytics-data-feed/data-feed-contents/datafeeds-contents#lookup-files) lookup) |
| Audience Manager | `c_contextdata.a.media.chapter.complete` |
