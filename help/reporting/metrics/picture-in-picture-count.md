---
title: Picture in picture counts
description: Reports the number of times the viewer entered picture-in-picture during a session.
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

# Picture in picture counts

>[!BEGINSHADEBOX]

*This page covers the **Picture in picture counts** reporting metric. See [Picture in picture](/help/implementation/variables/player-state/picture-in-picture.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Picture in picture counts** metric reports the number of times the viewer entered picture-in-picture playback during a session. Each picture-in-picture state-start event increments the count. Pair with [Streams impacted by picture in picture](picture-in-picture-streams-impacted.md) for session-level boolean rollups and with [Picture in picture total duration](picture-in-picture-total-duration.md) for total time in state.

## How this metric is calculated

The media backend increments this count on every picture-in-picture state-start event. The metric is reported on the close call.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.states.pictureinpicture.count` when [[!UICONTROL Player State Tracking]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.states[]`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/media-reporting-details) entry where `name = "pictureInPicture"`, field `count` |
| Data feeds | `event_list`, `post_event_list` (see [`event.tsv`](https://experienceleague.adobe.com/en/docs/analytics/export/analytics-data-feed/data-feed-contents/datafeeds-contents#lookup-files) lookup) |
| Audience Manager | `c_contextdata.a.media.states.pictureinpicture.count` |
