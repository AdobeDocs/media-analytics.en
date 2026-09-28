---
title: App version
description: Reports the version of the media player application used for each streaming session.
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

# App version

>[!BEGINSHADEBOX]

*This page covers the **App version** reporting dimension. See [App version](/help/implementation/variables/core/app-version.md) for how to collect this variable.*

>[!ENDSHADEBOX]

The **App version** dimension reports the version string of the media player application configured at SDK initialization. Use it to identify which player versions are in active use, correlate quality or behavioral changes with specific releases, and prioritize support for widely used versions.

>[!NOTE]
>
>This dimension captures the version of your **media player application**, not Adobe's SDK library. Adobe's own SDK library version is collected automatically as a separate internal field.

## How this dimension is populated

The app version is set once at SDK initialization and is automatically included in every session start request.

| Reporting system | Source |
| --- | --- |
| Adobe Analytics | Automatically collected via XDM field mapping when using Edge implementations. For Analytics-only implementations, map context data `media.sdkVersion` to a custom eVar using a [processing rule](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/c-processing-rules/processing-rules.md). |
| Customer Journey Analytics | [`xdm.mediaReporting.sessionDetails.appVersion`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-reporting) |
| Data feeds | No dedicated data feed column. For Analytics-only implementations, use the data feed column of the custom eVar configured via processing rule. |
| Audience Manager | `c_contextdata.media.sdkVersion` (Analytics-only implementations) |

## Dimension items

Each item is the literal version string configured at SDK initialization. Use a consistent versioning scheme across your implementations so version strings roll up predictably in reports.
