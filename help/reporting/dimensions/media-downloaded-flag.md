---
title: Media downloaded
description: Flags sessions that played downloaded offline content.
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

# Media downloaded

>[!BEGINSHADEBOX]

*This page covers the **Media downloaded** reporting dimension. See [Media downloaded flag](/help/implementation/variables/core/media-downloaded-flag.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **Media downloaded** dimension flags sessions that played previously downloaded offline content rather than a live stream from the internet. Use it to separate offline playback from streamed sessions when comparing engagement, completion, or quality.

## How this dimension is populated

The downloaded flag is set by the player in one of three ways. Initialize the tracker with the flag (Mobile SDK), send the `sessionStart` to the `/downloaded` endpoint variant (Media Edge API direct), or include `media.downloaded: true` in the `sessionStart` params (Media Collection API).

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Create a [Processing rule](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/processing-rules/pr-overview) that maps `a.media.downloaded` to an eVar. |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.isDownloaded`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | `evar1`-`evar250`, `post_evar1`-`post_evar250` (the eVar that your processing rule maps `a.media.downloaded` to) |
| Audience Manager | `c_contextdata.a.media.downloaded` |

## Dimension items

| Value | Description |
| --- | --- |
| `true` | The session played downloaded offline content. |
| (empty) | The session played a live stream. The field is omitted rather than set to `false`. |
