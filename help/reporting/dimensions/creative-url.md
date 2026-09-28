---
title: Creative URL
description: Reports the asset URL of each ad creative.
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

# Creative URL

>[!BEGINSHADEBOX]

*This page covers the **Creative URL** reporting dimension. See [Creative URL](/help/implementation/variables/ads/creative-url.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Creative URL** dimension reports the asset URL of each ad creative. Use the dimension when the URL itself is meaningful for analysis (for example, distinguishing CDN paths or creative versions).

## How this dimension is populated

Creative URL is set by the player on every [ad start](/help/implementation/events/ads/ad-start.md) event.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Create a [Processing rule](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/processing-rules/pr-overview) that maps `a.media.ad.creativeURL` to an eVar. |
| Customer Journey Analytics | [`xdm.mediaReporting.advertisingDetails.creativeURL`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/advertising-details-reporting) |
| Data feeds | `evar1`-`evar250`, `post_evar1`-`post_evar250` (the eVar that your processing rule maps `a.media.ad.creativeURL` to) |
| Audience Manager | `c_contextdata.a.media.ad.creativeURL` |

## Dimension items

Each item is the literal URL string reported on [ad start](/help/implementation/events/ads/ad-start.md).
