---
title: Ad loads
description: Reports the type of ad load used for each streaming media session.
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

# Ad loads

>[!BEGINSHADEBOX]

*This page covers the **Ad loads** reporting dimension. See [Ad load type](/help/implementation/variables/standard-metadata/ad-load-type.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Ad loads** dimension reports the type of ad loaded at the start of each streaming media session. The value is customer-defined, allowing organizations to classify sessions by their ad delivery mechanism (for example, `"linear"`, `"dynamic"`, or `"programmatic"`).

## How this dimension is populated

Ad load type is set by the player at session start.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.adLoad` when [[!UICONTROL Streaming Media]](/help/reporting/setup/analytics-reporting.md) is configured. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.adLoad`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videoadload`, `post_videoadload` |
| Audience Manager | `c_contextdata.a.media.adLoad` |

## Dimension items

Each item is the literal ad load type string set at session start. Values are not constrained to a standard enumeration. Define a taxonomy that is consistent across your implementations so values roll up predictably in reports.
