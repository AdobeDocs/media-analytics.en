---
title: Artist
description: Reports the performing artist for audio content.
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

# Artist

>[!BEGINSHADEBOX]

*This page covers the **Artist** reporting dimension. See [Artist](/help/implementation/variables/standard-metadata/artist.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Artist** dimension reports the performing artist for audio content (for example, `"Crested Larks"`). Use it to break out engagement on music or podcast catalogs by performer.

## How this dimension is populated

Artist is set by the player at session start for audio content.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.artist` when [[!UICONTROL Audio Metadata]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.artist`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videoaudioartist` |
| Audience Manager | `c_contextdata.a.media.artist` |

## Dimension items

Each item is the literal artist name reported at session start. Use a stable, canonical name per artist so data does not fragment across formatting variants.
