---
title: Advertiser
description: Reports the company or brand featured in each ad.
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

# Advertiser

>[!BEGINSHADEBOX]

*This page covers the **Advertiser** reporting dimension. See [Advertiser](/help/implementation/variables/ads/advertiser.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Advertiser** dimension reports the company or brand featured in each ad (for example, `"Ford"` or `"Coca-Cola"`). Use the dimension to break out engagement and completion by advertiser.

## How this dimension is populated

Advertiser is set by the player on every [ad start](/help/implementation/events/ads/ad-start.md) event.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.ad.advertiser` when [[!UICONTROL Media Ads]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.advertisingDetails.advertiser`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/advertising-details-reporting) |
| Data feeds | `videoadvertiser`, `post_videoadvertiser` |
| Audience Manager | `c_contextdata.a.media.ad.advertiser` |

## Dimension items

Each item is the literal advertiser name reported on [ad start](/help/implementation/events/ads/ad-start.md).
