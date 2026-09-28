---
title: Show
description: Reports the program or series name for video content that is part of a series.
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

# Show

>[!BEGINSHADEBOX]

*This page covers the **Show** reporting dimension. See [Show](/help/implementation/variables/standard-metadata/show.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Show** dimension reports the program or series name. Episodes from multiple seasons roll up to the same show line item, so use it to compare engagement across the full lifetime of a series.

## How this dimension is populated

Show is set by the player at session start when the content is part of a series.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.show` when [[!UICONTROL Video Metadata]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.show`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videoshow`, `post_videoshow` |
| Audience Manager | `c_contextdata.a.media.show` |

## Dimension items

Each item is the literal show name reported at session start (for example, `"Blinding Light"`). Use stable, distinct names per show so that data does not collapse across unrelated programs that share a word.
