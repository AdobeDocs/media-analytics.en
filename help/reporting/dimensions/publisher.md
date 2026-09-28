---
title: Publisher
description: Reports the audio content publisher.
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

# Publisher

>[!BEGINSHADEBOX]

*This page covers the **Publisher** reporting dimension. See [Publisher](/help/implementation/variables/standard-metadata/publisher.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Publisher** dimension reports the audio content publisher (for example, a podcast network or audiobook publisher). Use it to compare engagement across publishers in a curated audio catalog.

## How this dimension is populated

Publisher is set by the player at session start for audio content.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.publisher` when [[!UICONTROL Audio Metadata]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.publisher`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videoaudiopublisher` |
| Audience Manager | `c_contextdata.a.media.publisher` |

## Dimension items

Each item is the literal publisher name reported at session start.
