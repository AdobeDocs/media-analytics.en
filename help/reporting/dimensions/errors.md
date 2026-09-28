---
title: Errors
description: Reports the count of error events per session.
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

# Errors

>[!BEGINSHADEBOX]

*This page covers the **Errors** dimension. Adobe Analytics auto-populates a paired [Error events metric](/help/reporting/metrics/error-events.md) from the same `a.media.qoe.errorCount` context data variable. Customer Journey Analytics exposes a single `xdm.mediaReporting.qoeDataDetails.errorCount` field that you can use as either a dimension or a metric.*

>[!ENDSHADEBOX]

The **Errors** dimension reports the count of error events received during a session. Use the dimension to break out engagement by exact error count.

## How this dimension is populated

The media backend increments the count on every error reported by the player. The value is reported on the close call.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.qoe.errorCount` when [[!UICONTROL Media Quality]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.qoeDataDetails.errorCount`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/qoe-data-details-reporting) |
| Data feeds | `videoqoeerrorcountevar`, `post_videoqoeerrorcountevar` |
| Audience Manager | `c_contextdata.a.media.qoe.errorCount` |

## Dimension items

Each item is the literal error-count value reported on the close call. For session-level boolean reporting (whether any error occurred at all), use [Error impacted streams](/help/reporting/metrics/error-impacted-streams.md). For unique error IDs, use [External error IDs](external-error-ids.md) and [Player SDK error IDs](player-sdk-error-ids.md).

>[!NOTE]
>
>If you use the legacy Heartbeat SDK (Media SDK 1.5.x–2.x), error IDs generated internally by the SDK are automatically collected under context data key `a.media.qoe.mediaSdkErrors` and accessible in Adobe Analytics via a custom processing rule. The Audience Manager trait is `c_contextdata.a.media.qoe.mediaSdkErrors`. This field is not applicable to Media Collection API or Media Edge API implementations.
