---
title: Content length
description: Reports the total duration in seconds of each media session as set at session start.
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

# Content length

>[!BEGINSHADEBOX]

*This page covers the **Content length** reporting dimension. See [Content length](/help/implementation/variables/core/content-length.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Content length** dimension reports the total duration in seconds of each media session as set at session start. It powers backend metrics including [progress markers](/help/reporting/metrics/progress-markers.md) and [Average Minute Audience](/help/reporting/metrics/average-minute-audience.md).

## How this dimension is populated

Content length is set by the player at session start. The reported value is the asset's full duration in seconds, not the elapsed playhead.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.length` when [[!UICONTROL Media Core]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.length`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videolength`, `post_videolength` |
| Audience Manager | `c_contextdata.a.media.length` |

>[!NOTE]
>
>In Adobe Analytics, this value also corresponds to a **Video length** classification on the [Content](content.md) dimension. You are responsible for populating and maintaining that classification separately. Customer Journey Analytics uses this dimension directly. You can use [Value bucketing](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/component-settings/value-bucketing) if desired.

>[!IMPORTANT]
>
>If content length is not set, or is not greater than zero, then progress markers and Average Minute Audience are not produced for that session. For live streams with unknown duration, set `86400`.

## Dimension items

Each item is the literal length value, in seconds, reported at session start.
