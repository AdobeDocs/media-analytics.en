---
title: Genre
description: Reports content genre. Multi-genre content splits across line items, each receiving equal metric weight.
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

# Genre

>[!BEGINSHADEBOX]

*This page covers the **Genre** reporting dimension. See [Genre](/help/implementation/variables/standard-metadata/genre.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Genre** dimension reports content genre. Genre is collected as a comma-delimited string and stored as a list dimension. Multi-genre content splits across separate line items, each receiving equal metric weight. Use it to compare engagement across genres without double-counting time spent on a single multi-genre asset.

## How this dimension is populated

Genre is set by the player at session start.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.genre` (stored as a list variable) when [[!UICONTROL Video Metadata]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.genreList`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) or [`xdm.mediaReporting.sessionDetails.genre`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) (Legacy) |
| Data feeds | `videogenre`, `post_videogenre` |
| Audience Manager | `c_contextdata.a.media.genre` |

## Dimension items

Each item is a genre value. Multi-genre sessions (for example, `"Drama,Action"`) appear as two separate line items (`Drama` and `Action`), with each item receiving full credit for the session.
