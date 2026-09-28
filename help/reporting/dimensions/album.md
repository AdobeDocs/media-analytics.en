---
title: Album
description: Reports the album the audio track belongs to.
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

# Album

>[!BEGINSHADEBOX]

*This page covers the **Album** reporting dimension. See [Album](/help/implementation/variables/standard-metadata/album.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Album** dimension reports the album the audio track belongs to (for example, `"Pinegrove"`). Use it to roll up engagement across tracks from the same album.

## How this dimension is populated

Album is set by the player at session start for audio content.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.album` when [[!UICONTROL Audio Metadata]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.album`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videoaudioalbum` |
| Audience Manager | `c_contextdata.a.media.album` |

## Dimension items

Each item is the literal album title reported at session start. Two albums with the same title from different artists collapse to a single line item. Pair with the [Artist](artist.md) dimension to disambiguate.
