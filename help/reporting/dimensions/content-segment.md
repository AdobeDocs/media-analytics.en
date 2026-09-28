---
title: Content segment
description: Reports the playhead range viewed during a session, in minutes.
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

# Content segment

The **Content segment** dimension reports the playhead range viewed during a session, in minutes (for example, `[0-5]` for minutes 0 through 5). The backend computes the segment from the minimum and maximum playhead values reported during playback. Use it alongside the [Content segment views](/help/reporting/metrics/content-segment-views.md) metric to analyze which portions of long-form content viewers actually consume.

## How this dimension is populated

Content segment is computed by the media backend from the playhead values reported in the session's events. It is not set by the client. The value reported is derived from the playhead values seen during playback.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.segment` when [[!UICONTROL Media Core]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.segment`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videosegment`, `post_videosegment` |
| Audience Manager | `c_contextdata.a.media.segment` |

>[!IMPORTANT]
>
>If the playhead is not reported correctly during the session, the computed segment may be inaccurate. For live streams, segment is computed from the relative playhead values seen during the session.

## Dimension items

Each item is a string range covering the playhead values seen during a session (for example, `[0-5]`, `[5-10]`, `[10-15]`). The granularity is fixed at five minutes.
