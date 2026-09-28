---
title: Content channel
description: Reports the distribution station, network, or property where each session played.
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

# Content channel

>[!BEGINSHADEBOX]

*This page covers the **Content channel** reporting dimension. See [Content channel](/help/implementation/variables/core/content-channel.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Content channel** dimension reports the distribution station, network, or property where each session played. Use it to break out playback by network or section of a property.

## How this dimension is populated

Channel is set by the player at session start and persists for the duration of the session.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.channel` when [[!UICONTROL Media Core]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.channel`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videochannel`, `post_videochannel` |
| Audience Manager | `c_contextdata.a.media.channel` |

>[!IMPORTANT]
>
>If channel is not set, the dimension is unpopulated for that session.

## Dimension items

Each item is the literal string set at session start. Any string is accepted. Typical values are a network name, a portion of a site path, or an internal property identifier.
