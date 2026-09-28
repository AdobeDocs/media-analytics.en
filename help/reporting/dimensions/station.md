---
title: Station
description: Reports the radio station name or ID for audio broadcast content.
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

# Station

>[!BEGINSHADEBOX]

*This page covers the **Station** reporting dimension. See [Station](/help/implementation/variables/standard-metadata/station.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Station** dimension reports the radio station name or ID broadcasting the audio content (for example, `"NPR"` or `"WXYZ-FM"`). Use it to compare engagement across stations in a syndicated network.

## How this dimension is populated

Station is set by the player at session start for audio content.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.station` when [[!UICONTROL Audio Metadata]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.station`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videoaudiostation` |
| Audience Manager | `c_contextdata.a.media.station` |

## Dimension items

Each item is the literal station name or ID reported at session start. Use a single canonical identifier per station so engagement does not fragment across call-sign variants.
