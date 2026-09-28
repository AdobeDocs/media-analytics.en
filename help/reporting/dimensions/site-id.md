---
title: Site ID
description: Reports the ad site identifier for each ad.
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

# Site ID

>[!BEGINSHADEBOX]

*This page covers the **Site ID** reporting dimension. See [Site ID](/help/implementation/variables/ads/site-id.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Site ID** dimension reports the ad site identifier (typically an ID from your ad-server platform). Use the dimension to break out engagement by ad placement site.

## How this dimension is populated

Site ID is set by the player on every [ad start](/help/implementation/events/ads/ad-start.md) event.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Create a [Processing rule](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/processing-rules/pr-overview) that maps `a.media.ad.site` to an eVar. |
| Customer Journey Analytics | [`xdm.mediaReporting.advertisingDetails.siteID`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/advertising-details-reporting) |
| Data feeds | `evar1`-`evar250`, `post_evar1`-`post_evar250` (the eVar that your processing rule maps `a.media.ad.site` to) |
| Audience Manager | `c_contextdata.a.media.ad.site` |

## Dimension items

Each item is the literal site ID value reported on [ad start](/help/implementation/events/ads/ad-start.md).
