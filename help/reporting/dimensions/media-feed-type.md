---
title: Media feed type
description: Reports the broadcast feed (for example, East-HD or West-SD) when the same content is delivered via multiple feeds.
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

# Media feed type

>[!BEGINSHADEBOX]

*This page covers the **Media feed type** reporting dimension. See [Media feed type](/help/implementation/variables/standard-metadata/media-feed-type.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Media feed type** dimension reports the broadcast feed for each session (for example, `"East-HD"`, `"West-SD"`, or `"4K"`). Use it when the same content is delivered through multiple regional or quality feeds and engagement needs to be reported per feed.

## How this dimension is populated

Media feed type is set by the player at session start.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.feed` when [[!UICONTROL Video Metadata]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.feed`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videofeedtype`, `post_videofeedtype` |
| Audience Manager | `c_contextdata.a.media.feed` |

## Dimension items

Each item is the literal feed value reported at session start. Use a stable set of feed identifiers per regional or quality split.
