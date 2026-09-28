---
title: Pause events
description: Counts every distinct pause that occurred during a session.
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

# Pause events

The **Pause events** metric counts every distinct [pause start](/help/implementation/events/playback/pause-start.md) event received during a session, including multiple pauses within the same session. Pair it with [Total pause duration](total-pause-duration.md) to derive the average pause length, and with [Paused impacted streams](paused-impacted-streams.md) to count sessions that paused at least once.

## How this metric is calculated

The media backend increments this count on every [pause start](/help/implementation/events/playback/pause-start.md) event. A single continuous pause generates one increment regardless of its duration. Heartbeat [pings](/help/implementation/events/playback/ping.md) sent while the player remains paused all belong to the same pause period and do not increment the count again. The metric is reported on the close call.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.pauseCount` when [[!UICONTROL Media Core]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.pauseCount`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `event_list`, `post_event_list` (see [`event.tsv`](https://experienceleague.adobe.com/en/docs/analytics/export/analytics-data-feed/data-feed-contents/datafeeds-contents#lookup-files) lookup) |
| Audience Manager | N/A |
