---
title: External error IDs
description: Reports unique error identifiers from external sources such as CDN errors.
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

# External error IDs

The **External error IDs** dimension reports unique error identifiers from any source outside the player SDK (for example, CDN errors). The player must provide the codes or IDs at implementation time via the error tracking API. Multiple error IDs per session are supported.

## How this dimension is populated

The player passes external error IDs to the tracker on [error](/help/implementation/events/error.md) events. The backend collects unique IDs across the session and reports them on the close call.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected from context data `a.media.qoe.externalErrors` when [[!UICONTROL Media Quality]](/help/reporting/setup/analytics-reporting.md) is enabled. |
| Customer Journey Analytics | [`xdm.mediaReporting.qoeDataDetails.externalErrors`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/qoe-data-details-reporting) |
| Data feeds | `videoqoeextneralerrors` |
| Audience Manager | `c_contextdata.a.media.qoe.externalErrors` |

## Dimension items

Each item is an error code or ID provided by the player. Use a stable taxonomy across implementations so error IDs roll up correctly across sessions.
