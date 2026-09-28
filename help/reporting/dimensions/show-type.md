---
title: Show type
description: Reports the content format (full episode, preview, clip, or other).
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

# Show type

>[!BEGINSHADEBOX]

*This page covers the **Show type** reporting dimension. See [Show type](/help/implementation/variables/standard-metadata/show-type.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Show type** dimension reports the content format using a string integer code. Use it to separate full-program viewing from short-form content like trailers and clips when measuring engagement.

## How this dimension is populated

Show type is set by the player at session start.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.type` when [[!UICONTROL Video Metadata]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.showType`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `videoshowtype`, `post_videoshowtype` |
| Audience Manager | `c_contextdata.a.media.type` |

## Dimension items

| Value | Description |
| --- | --- |
| `0` | Full episode |
| `1` | Preview or trailer |
| `2` | Clip |
| `3` | Other |

The values are reported as strings. Custom values are accepted but will not roll up into the four built-in buckets.
