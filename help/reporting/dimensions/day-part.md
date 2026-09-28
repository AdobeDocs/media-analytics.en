---
title: Day part
description: Reports the time-of-day bucket (Morning, Afternoon, Primetime, Late Night) when the content was broadcast or played.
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

# Day part

>[!BEGINSHADEBOX]

*This page covers the **Day part** reporting dimension. See [Day part](/help/implementation/variables/standard-metadata/day-part.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Day part** dimension reports the time-of-day bucket when the content was broadcast or played. Common values are `"Morning"`, `"Afternoon"`, `"Primetime"`, and `"Late Night"`. Use it to compare engagement across dayparts independently of the viewer's local time zone.

## How this dimension is populated

Day part is set by the player at session start.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.dayPart` when [[!UICONTROL Video Metadata]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.dayPart`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videodaypart`, `post_videodaypart` |
| Audience Manager | `c_contextdata.a.media.dayPart` |

## Dimension items

Each item is the literal daypart label reported at session start. Use a fixed set of values across implementations to keep line items consistent.
