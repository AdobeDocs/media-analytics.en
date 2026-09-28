---
title: Stream format
description: Reports the quality tier of each session (typically HD or SD).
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

# Stream format

>[!BEGINSHADEBOX]

*This page covers the **Stream format** reporting dimension. See [Stream format](/help/implementation/variables/standard-metadata/stream-format.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Stream format** dimension reports the quality tier of each session (typically `"HD"` or `"SD"`, but any string is accepted). Use it to compare engagement, completion, and quality across delivery quality tiers.

## How this dimension is populated

Stream format is set by the player at session start.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Create a [Processing rule](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/processing-rules/pr-overview) that maps `a.media.format` to an eVar. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.streamFormat`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `evar1`-`evar250`, `post_evar1`-`post_evar250` (the eVar that your processing rule maps `a.media.format` to) |
| Audience Manager | `c_contextdata.a.media.format` |

## Dimension items

Each item is the literal format value reported at session start. Use a stable set of values (`HD`, `SD`, `4K`, `UHD`) so that line items do not fragment across spelling variations.
