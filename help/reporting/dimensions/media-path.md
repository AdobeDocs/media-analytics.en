---
title: Media path
description: Captures the content ID as a traffic variable for path analysis.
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

# Media path

The **Media path** dimension captures the content ID as a traffic variable (prop) so it can be used in pathing analysis (for example, the next-content and previous-content flow reports). It is unique to Adobe Analytics: Customer Journey Analytics does not store traffic variables, and pathing is performed on the Content (ID) dimension directly.

## How this dimension is populated

Media path is automatically derived from the content ID set at session start. There is no separate variable to set; the data feed column `videopath` is populated whenever Content (ID) is populated.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.name` as a traffic variable (prop) when [[!UICONTROL Media Core]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | N/A — use [Content](content.md) for path analysis. |
| Data feeds | `videopath`, `post_videopath` |
| Audience Manager | `c_contextdata.a.media.name` |

>[!NOTE]
>
>Adobe Analytics props have a 100-byte limit. Values longer than 100 bytes are truncated.

>[!IMPORTANT]
>
>Pathing reports compare the prop value across hits within the same visit. If Content (ID) changes within a visit (for example, when a viewer moves from one piece of content to another), the path report shows that flow.

## Dimension items

Each item is a content ID reported during a visit. You can use Flow panels to view content-to-content navigation paths.
