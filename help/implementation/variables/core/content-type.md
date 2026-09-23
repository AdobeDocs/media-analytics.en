---
title: Content type
description: Set the content type to identify the format of the stream (VOD, Live, Linear, podcast, song, and so on).
feature: Streaming Media
role: Developer
---

# Content type

>[!BEGINSHADEBOX]

*This page covers data collection for the **Content type** variable. See [Content type](/help/reporting/dimensions/content-type.md) for the corresponding reporting dimension.*

>[!ENDSHADEBOX]

The content type variable identifies the format of the stream (for example, VOD, Live, or Linear for video, or podcast or audiobook for audio). It is required for all streaming media implementations and must be set at session start. Adobe-defined values populate the built-in Content Type segments and reports; custom strings are also accepted but will not match the built-in segments. If unset, the value defaults to `missing_content_type`.

Recommended values:

* **Video:** `vod`, `live`, `linear`, `ugc`, `dvod`
* **Audio:** `song`, `podcast`, `audiobook`, `radio`

| Property | Value |
| --- | --- |
| **Context data variable** | `a.contentType` |
| **XDM collection field** | [`xdm.mediaCollection.sessionDetails.contentType`](https://experienceleague.adobe.com/en/docs/experience-platform/xdm/data-types/session-details-collection) |
| **Audience Manager trait** | `c_contextdata.a.contentType` |
| **Required** | Yes |
| **Sent with** | [Session start](/help/implementation/events/session/session-start.md), session close |

## Recommended implementation types

>[!BEGINTABS]

>[!TAB Web SDK]

Set `contentType` inside `xdm.mediaCollection.sessionDetails` when calling [`sendEvent`](https://experienceleague.adobe.com/en/docs/experience-platform/collection/js/commands/sendevent/overview):

```javascript
alloy("sendEvent", {
  xdm: {
    eventType: "media.sessionStart",
    mediaCollection: {
      sessionDetails: {
        name: "video-123",
        length: 128,
        contentType: "vod",
        playerName: "HTML5 Player",
        channel: "Sports",
        streamType: "video"
      },
      playhead: 0
    }
  }
});
```

>[!TAB iOS]

Pass the content type constant as the `streamType` argument to `createMediaObject`. Use `MediaConstants.StreamType.*` values such as `VOD`, `LIVE`, `LINEAR`, `AOD`, `PODCAST`. Note: in the Mobile SDK, the `streamType` argument controls Content Type. The Stream Type variable (audio vs. video) is the separate `mediaType` argument.

```swift
let mediaObject = Media.createMediaObjectWith(name: "My Video",
                                                id: "video-123",
                                            length: 128,
                                        streamType: MediaConstants.StreamType.VOD,
                                         mediaType: MediaType.Video)

tracker.trackSessionStart(info: mediaObject, metadata: nil)
```

>[!TAB Android]

Pass the content type constant as the `streamType` argument to `createMediaObject`. Use `MediaConstants.StreamType.*` values such as `VOD`, `LIVE`, `LINEAR`, `AOD`, `PODCAST`. Note: in the Mobile SDK, the `streamType` argument controls Content Type. The Stream Type variable (audio vs. video) is the separate `mediaType` argument.

```kotlin
var mediaInfo = Media.createMediaObject("My Video",
                                        "video-123",
                                        128,
                                        MediaConstants.StreamType.VOD,
                                        Media.MediaType.Video)

tracker.trackSessionStart(mediaInfo, null)
```

>[!TAB Roku Edge]

Set `contentType` inside `xdm.mediaCollection.sessionDetails` when calling `createMediaSession`:

```brightscript
m.aepSdk.createMediaSession({
    "xdm": {
        "eventType": "media.sessionStart",
        "mediaCollection": {
            "sessionDetails": {
                "name": "video-123",
                "length": 128,
                "contentType": "vod",
                "playerName": "Roku Player",
                "channel": "Sports",
                "streamType": "video"
            },
            "playhead": 0
        }
    }
})
```

>[!TAB Media Edge API]

Call the [sessionStart](https://developer.adobe.com/data-collection-apis/docs/endpoints/media/sessions/#sessionstart) endpoint with `contentType` inside `xdm.mediaCollection.sessionDetails`:

```json
{
  "events": [{
    "xdm": {
      "eventType": "media.sessionStart",
      "mediaCollection": {
        "sessionDetails": {
          "name": "video-123",
          "length": 128,
          "contentType": "vod",
          "playerName": "HTML5 Player",
          "channel": "Sports"
        },
        "playhead": 0
      }
    }
  }]
}
```

>[!ENDTABS]

## Legacy implementation types (Analytics-only)

>[!BEGINTABS]

>[!TAB Media SDK JS 3.x]

Pass an `ADB.Media.StreamType.*` constant as the fourth argument to `ADB.Media.createMediaObject`:

```javascript
var mediaInfo = ADB.Media.createMediaObject(
  "My Video",
  "video-123",
  128,
  ADB.Media.StreamType.VOD, // Content type — VOD, LIVE, LINEAR, etc.
  ADB.Media.MediaType.Video
);

tracker.trackSessionStart(mediaInfo, contextData);
```

>[!TAB Chromecast]

Pass an `ADBMobile.media.StreamType.*` constant as the fourth argument to `ADBMobile.media.createMediaObject`:

```javascript
var mediaInfo = ADBMobile.media.createMediaObject(
  "My Video",
  "video-123",
  128,
  ADBMobile.media.StreamType.VOD,
  ADBMobile.media.MediaType.Video
);
ADBMobile.media.trackSessionStart(mediaInfo, null);
```

>[!TAB Roku 2.x]

Pass a `MEDIA_STREAM_TYPE_*` constant as the fourth (`streamType`) argument to `adb_media_init_mediainfo`. In the Roku 2.x SDK, this argument carries the content type (`vod`, `live`, `linear`):

```brightscript
adb = ADBMobile()
mediaInfo = adb_media_init_mediainfo("My Video", "video-123", 128.0, adb.MEDIA_STREAM_TYPE_VOD, adb.MEDIA_TYPE_VIDEO)

adb.mediaTrackSessionStart(mediaInfo, invalid)
```

>[!TAB Media Collection API]

Include `media.contentType` in the `params` object of your `sessionStart` POST request:

```json
{
  "playerTime": { "playhead": 0, "ts": 1699523820000 },
  "eventType": "sessionStart",
  "params": {
    "media.contentType": "vod"
  }
}
```

See the [Media Collection API sessions reference](https://developer.adobe.com/analytics-collection-apis/methods/media-collection/sessions) for the full request structure.

>[!ENDTABS]
