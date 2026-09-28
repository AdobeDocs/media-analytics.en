---
title: Season
description: Reports the season number for episodic content.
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

# Season

>[!BEGINSHADEBOX]

*This page covers the **Season** reporting dimension. See [Season](/help/implementation/variables/standard-metadata/season.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Season** dimension reports the season number for episodic content. Use it alongside [Show](show.md) and [Episode](episode.md) for full episodic breakouts.

## How this dimension is populated

Season is set by the player at session start when the content is part of a series.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.season` when [[!UICONTROL Video Metadata]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.season`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videoseason`, `post_videoseason` |
| Audience Manager | `c_contextdata.a.media.season` |

## Dimension items

Each item is the literal season value reported at session start (typically a string integer such as `"1"`, `"2"`). Be consistent across episodes within the same show; the dimension does not normalize `"1"` and `"01"` to the same line item.
