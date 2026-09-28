---
title: Episode
description: Reports the episode number within a season.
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

# Episode

>[!BEGINSHADEBOX]

*This page covers the **Episode** reporting dimension. See [Episode](/help/implementation/variables/standard-metadata/episode.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Episode** dimension reports the episode number within a season. Use it alongside [Show](show.md) and [Season](season.md) to break out engagement at the individual episode level.

## How this dimension is populated

Episode is set by the player at session start.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.episode` when [[!UICONTROL Video Metadata]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.episode`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videoepisode`, `post_videoepisode` |
| Audience Manager | `c_contextdata.a.media.episode` |

## Dimension items

Each item is the literal episode value reported at session start (typically a string integer such as `"13"`). Episode numbers alone are not unique across seasons; pair with Season for unambiguous breakouts.
