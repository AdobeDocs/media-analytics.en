---
title: Ad
description: Reports each unique ad played, keyed by the ad ID.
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

# Ad

>[!BEGINSHADEBOX]

*This page covers the **Ad** reporting dimension. See [Ad ID](/help/implementation/variables/ads/ad-id.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Ad** dimension reports each unique ad played, keyed by the ad ID set on [ad start](/help/implementation/events/ads/ad-start.md). The dimension is the primary breakdown for ad reporting and the join key for ad-level classifications such as Ad name, Ad length, and Creative ID.

## How this dimension is populated

Ad is set by the player on every [ad start](/help/implementation/events/ads/ad-start.md) event as a stable identifier for the ad.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.ad.name` when [[!UICONTROL Media Ads]](/help/reporting/setup/analytics-reporting.md) is enabled. Persists for the duration of the visit. |
| Customer Journey Analytics | [`xdm.mediaReporting.advertisingDetails.name`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/advertising-details-reporting) |
| Data feeds | `videoad`, `post_videoad` |
| Audience Manager | `c_contextdata.a.media.ad.name` |

>[!IMPORTANT]
>
>Ad ID is required. If it is unset or empty, the ad is dropped from streaming media ad reporting.

## Dimension items

Each item is a unique ad ID reported on [ad start](/help/implementation/events/ads/ad-start.md). Use a stable identifier per creative so the same ad rolls up to a single line item across sessions.
