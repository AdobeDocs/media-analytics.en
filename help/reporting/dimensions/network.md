---
title: Network
description: Reports the broadcast network or channel name.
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

# Network

>[!BEGINSHADEBOX]

*This page covers the **Network** reporting dimension. See [Network](/help/implementation/variables/standard-metadata/network.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Network** dimension reports the broadcast network or channel name (for example, `"Fox"` or `"ESPN"`). Use it to compare engagement across networks within the same streaming property.

## How this dimension is populated

Network is set by the player at session start.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.network` when [[!UICONTROL Video Metadata]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.network`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videonetwork`, `post_videonetwork` |
| Audience Manager | `c_contextdata.a.media.network` |

## Dimension items

Each item is the literal network value reported at session start. Use a stable, distinct name per network so data does not fragment across spelling variants.
