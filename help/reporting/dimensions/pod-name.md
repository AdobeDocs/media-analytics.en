---
title: Pod name
description: Reports the friendly name of each ad break. Collect it in Adobe Analytics using a classification or a custom processing rule.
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

# Pod name

>[!BEGINSHADEBOX]

*This page covers the **Pod name** reporting dimension. See [Ad break name](/help/implementation/variables/ads/ad-break-name.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Pod name** dimension reports the friendly name of each ad break (for example, `"pre-roll"`, `"mid-roll-1"`). In Customer Journey Analytics it is a discrete dimension populated directly from the implementation variable. In Adobe Analytics it is available through two approaches: a classification of the [Ad pod](ad-pod.md) dimension, or an eVar populated using a processing rule.

## How this dimension is populated

Pod name is sourced from the [Ad break name](/help/implementation/variables/ads/ad-break-name.md) value the player sets on [ad break start](/help/implementation/events/ads/ad-break-start.md).

| Reporting system | Source |
| --- | --- |
| Adobe Analytics (processing rule) | Create a [Processing rule](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/processing-rules/pr-overview) that maps `a.media.ad.podFriendlyName` to an eVar. |
| Adobe Analytics (classification) | Classification of the Ad pod dimension. Adobe automatically creates this classification when **[[!UICONTROL Media Ads]](/help/reporting/setup/analytics-reporting.md)** is enabled for the report suite. You are responsible for populating and maintaining classification values. |
| Customer Journey Analytics | [`xdm.mediaReporting.advertisingPodDetails.friendlyName`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/advertising-pod-details-reporting) |
| Data feeds (processing rule) | `evar1`-`evar250`, `post_evar1`-`post_evar250` (the eVar that your processing rule maps `a.media.ad.podFriendlyName` to) |
| Data feeds (classification) | N/A — Data feeds do not support classifications. |
| Audience Manager | `c_contextdata.a.media.ad.podFriendlyName` |

## Classification approach

Adobe creates the Pod name classification structure automatically when **[[!UICONTROL Media Ads]](/help/reporting/setup/analytics-reporting.md)** is enabled for the report suite. You are responsible for populating and maintaining the classification using [Classification sets](https://experienceleague.adobe.com/en/docs/analytics/components/classifications/sets/overview.html).

This approach provides a guaranteed 1:1 relationship between each pod ID and its friendly name. Classification updates apply retroactively across all historical data for that ID.

>[!IMPORTANT]
>
>Do not change the Pod name classification name. Renaming it can cause Adobe to recreate the original classification, resulting in a duplicate.

## Processing rule approach

Create a [Processing rule](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/processing-rules/pr-overview) that maps `a.media.ad.podFriendlyName` to an eVar. This approach captures the friendly name as a per-hit value without requiring classification maintenance.

The trade-off is that you lose the guaranteed 1:1 relationship between the pod name and the parent [Ad pod](ad-pod.md) dimension. If your implementation sends inconsistent values for the same pod ID across events, multiple names can appear under the same ad pod. Updating a value only applies to data moving forward.

## Dimension items

Each item is the literal ad break name reported on [ad break start](/help/implementation/events/ads/ad-break-start.md).
