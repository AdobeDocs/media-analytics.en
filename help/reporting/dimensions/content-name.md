---
title: Content name
description: Reports the human-readable title of each media session.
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

# Content name

>[!BEGINSHADEBOX]

*This page covers the **Content name** reporting dimension. See [Content name](/help/implementation/variables/core/content-name.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Content name** dimension reports the human-readable title of each media session.

## How this dimension is populated

The friendly name is set by the player at session start. The reported value matches what was sent.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.friendlyName` when [[!UICONTROL Media Core]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.friendlyName`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videoname`, `post_videoname` |
| Audience Manager | `c_contextdata.a.media.friendlyName` |

>[!NOTE]
>
>In Adobe Analytics, this value also corresponds to a **Video name** classification on the [Content](content.md) dimension. You are responsible for populating and maintaining that classification separately. Customer Journey Analytics uses this dimension directly.

>[!IMPORTANT]
>
>If content name is not set, the dimension is unpopulated for that session.

## Dimension items

Each item is the literal title reported at session start (for example, `"Blinding Light"`).
