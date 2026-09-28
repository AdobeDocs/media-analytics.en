---
title: Ad pod
description: Reports each unique ad break, keyed by an auto-generated pod ID.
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

# Ad pod

The **Ad pod** dimension reports each unique ad break, keyed by an auto-generated pod ID. Every ad in a session belongs to a parent ad pod, and the pod groups multiple ads played back-to-back. Use the dimension to break out engagement by ad break and as the join key for the [Pod name](pod-name.md) and [Pod position](pod-position.md) classifications.

## How this dimension is populated

The ad pod ID is generated automatically by the SDK when an [ad break start](/help/implementation/events/ads/ad-break-start.md) event fires. Direct API implementations construct it from the break index and start time, or supply a custom pod ID.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.ad.pod` when [[!UICONTROL Media Ads]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.advertisingPodDetails.ID`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/advertising-pod-details-reporting) |
| Data feeds | `videoadpod`, `post_videoadpod` |
| Audience Manager | N/A |

## Dimension items

Each item is a unique ad pod ID. The ID is opaque (typically a hash of session ID, content ID, and break index) and is most useful as a grouping key when combined with [Pod name](pod-name.md) for the friendly label.
