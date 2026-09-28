---
title: Learn About Media Tracking Timelines - User abandons session
description: Learn about the playhead timeline and corresponding user�s action when a video session is abandoned. Learn about the details for each action and requests.
uuid: 74b89e8f-ef56-4e0c-b9a8-40739e15b4cf
exl-id: 0c6a89f4-7949-4623-8ed9-ce1d1547bdfa
feature: Streaming Media
role: User, Admin, Developer
TQID: 'https://experienceleague.adobe.com/e0p6PwQPp5P2RG5M-0IeWtSebVa8rH20SZBRExC9Q7c'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
subfeature_v2:
  - id: c9bb7ea6-c04f-4262-b69c-fbb8d91e3559
    internal-label: Streaming Media
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---
# Timeline 2 - User abandons session {#timeline--2-user-abandons-session}

## VOD, Pre-roll ad, mid-roll ads, user abandons content early

The following diagrams illustrate the playhead timeline and the corresponding timeline of a user's actions. The details for each action and its accompanying requests are presented below.

![API content](assets/va_api_content_2.png)

![API actions](assets/va_api_actions_2.png)

## Action details

### Action 1 - Start session {#Action-1}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| Auto-play or Play button pressed | 0 | 0 | `/api/v1/sessions`  |

This call signals _the user's intention to play_ a video. It returns a Session ID ( `{sid}` ) to the client that is used to identify all subsequent tracking calls within the session. The player state is not yet "playing", but is instead "starting".  Mandatory session parameters must be included in the `params` map in the request body.  On the backend, this call generates an Adobe Analytics initiate call. For information about sessions, see the Media Collection API documentation.

```json
{
    "playerTime": {
        "playhead": 0,
        "ts": "<timestamp>"
    },
    "eventType": "sessionStart",
    "params": {
        "media.playerName": "sample-html5-api-player",
        "analytics.trackingServer": "[ _YOUR-TS_ ]",
        "analytics.reportSuite": "[ _YOUR-RSID_ ]",
        "analytics.visitorId": "[ _YOUR-VISITOR-ID_ ]",
        "media.contentType": "VOD",
        "media.length": 60.3333333333333,
        "media.id": "VA API Sample Player",
        "visitor.marketingCloudOrgId": "[YOUR-MCID]",
        "media.name": "ClickMe",
        "media.channel": "sample-channel",
        "media.sdkVersion": "va-api-0.0.0",
        "analytics.enableSSL": false
    }
}
```

### Action 2 - Ping timer start {#Action-2}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| App starts ping event timer | 0 | 0 | |

Start your app's ping timer. First ping event should then fire 1 second in if there are pre-roll ads, 10 seconds in otherwise.

### Action 3 - Ad break start {#Action-3}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| Track pre-roll ad break start | 0 | 0 | `/api/v1/sessions/{sid}/events`  |

Pre-roll ads must be tracked. Ads can only be tracked within an ad break.

```json
{
    "playerTime": {
        "playhead": 0,
        "ts": "<timestamp>"
    },
    "eventType": "adBreakStart",
    "params": {
        "media.ad.podFriendlyName": "ad_pod1",
        "media.ad.podIndex": 0,
        "media.ad.podSecond": 0
    }
}
```

### Action 4 - Ad start {#Action-4}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| Track pre-roll Ad #1 start | 0 | 0 | `/api/v1/sessions/{sid}/events`  |

A 12 second ad starts.

```json
{
    "playerTime": {
        "playhead": 0,
        "ts": "<timestamp>"
    },
    "eventType": "adStart",
    "params": {
        "media.ad.podFriendlyName": "ad_pod1",
        "media.ad.name": "Ad 1",
        "media.ad.id": "002",
        "media.ad.length": 7,
        "media.ad.podPosition": 1,
        "media.ad.playerName": "Sample Player",
        "media.ad.advertiser": "Ad Guys",
        "media.ad.campaignId": "1",
        "media.ad.creativeId": "42",
        "media.ad.siteId": "XYZ",
        "media.ad.creativeURL": "https://xyz-creative.com",
        "media.ad.placementId": "sample-placement2"
    },
}
```

### Action 5 - Ad pings {#Action-5}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| App sends ping event | 1 | 0 | `/api/v1/sessions/{sid}/events`  |

Ping the backend every 1 second. (Subsequent ad pings not shown, in the interest of brevity.)

```json
{
    "playerTime": {
        "playhead": 0,
        "ts": "<timestamp>"
    },
    "eventType": "ping"
}
```

### Action 6 - Ad complete {#Action-6}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| Track pre-roll Ad #1 complete | 12 | 0 | `/api/v1/sessions/{sid}/events`  |

The first pre-roll ad is over.

```json
{
    "playerTime": {
        "playhead": 0,
        "ts": "<timestamp>"
    },
    "eventType": "adComplete"
}
```

### Action 7 - Ad break complete {#Action-7}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| Track pre-roll ad break complete | 12 | 0 | `/api/v1/sessions/{sid}/events`  |

The ad break is over. Throughout the ad break, the player has remained in the "playing" state.

```json
{
    "playerTime": {
        "playhead": 0,
        "ts": "<timestamp>"
    },
    "eventType": "adBreakComplete"
}
```

### Action 8 - Play content {#Action-8}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| Track play event | 12 | 0 | `/api/v1/sessions/{sid}/events`  |

Move the player to the "playing" state; begin tracking the start of content playback.

```json
{
    "playerTime": {
        "playhead": 0,
        "ts": "<timestamp>"
    },
    "eventType": "play",
    "qoeData": {
        "bitrate": 10000
    }
}
```

### Action 9 - Ping {#Action-9}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| App sends ping event | 20 | 8 | `/api/v1/sessions/{sid}/events`  |

Ping the backend every 10 seconds.

```json
{
    "playerTime": {
        "playhead": 8,
        "ts": "<timestamp>"
    },
    "eventType": "ping"
}
```

### Action 10 - Ping {#Action-10}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| App sends ping event | 30 | 18 | `/api/v1/sessions/{sid}/events`  |

Ping the backend every 10 seconds.

```json
{
    "playerTime": {
        "playhead": 18,
        "ts": "<timestamp>"
    },
    "eventType": "ping"
}
```

### Action 11 - Error {#Action-11}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| Error occurs, app sends error information.  | 32 | 20 | `/api/v1/sessions/{sid}/events`  |

```json
{
    "playerTime": {
        "playhead": 20,
        "ts": "<timestamp>"
    },
    "eventType": "error"
}
```

### Action 12 - Play content {#Action-12}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| App recovers from error, user presses Play | 37 | 20 | `/api/v1/sessions/{sid}/events`  |

```json
{
    "playerTime": {
        "playhead": 18,
        "ts": "<timestamp>"
    },
    "eventType":"play",
    "qoeData": {
        "bitrate": 10000
    }
}
```

### Action 13 - Ping {#Action-13}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| App sends ping event | 40 | 28 | `/api/v1/sessions/{sid}/events`  |

Ping the backend every 10 seconds.

```json
{
    "playerTime": {
        "playhead": 28,
        "ts": "<timestamp>"
    },
    "eventType": "ping"
}
```

### Action 14 - Ad break start {#Action-14}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| Track mid-roll ad break start | 45 | 33 | `/api/v1/sessions/{sid}/events`  |

Mid-roll ad of 8 seconds duration: send `adBreakStart` .

```json
{
    "playerTime": {
        "playhead": 33,
        "ts": "<timestamp>"
    },
    "eventType":"adBreakStart",
    "params": {
        "media.ad.podFriendlyName": "ad_pod2",
        "media.ad.podIndex": 1,
        "media.ad.podSecond": 33
    }
}
```

### Action 15 - Ad start {#Action-15}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| Track mid-roll Ad #1 start | 45 | 33 | `/api/v1/sessions/{sid}/events`  |

Track the mid-roll ad.

```json
{
    "playerTime": { "playhead": 33, "ts": "<timestamp>"
    },
    "eventType": "adStart",
    "params": {
        "media.ad.podFriendlyName": "ad_pod1",
        "media.ad.name": "Ad 1",
        "media.ad.id": "002",
        "media.ad.length": 8,
        "media.ad.podPosition": 1,
        "media.ad.playerName": "Sample Player",
        "media.ad.advertiser": "Ad Guys",
        "media.ad.campaignId": "7",
        "media.ad.creativeId": "40",
        "media.ad.siteId": "XYZ",
        "media.ad.creativeURL": "https://example.com",
        "media.ad.placementId": "sample_placement2"
    },
}
```

### Action 16 - Close app {#Action-16}

| Action | Action Timeline (Seconds) | Playhead Position (Seconds) | Client Request |
| --- | :---: | :---: | --- |
| User closes the app. The app determines that the user has abandoned viewing and isn't returning to this session.  | 48 | 33 | `/api/v1/sessions/{sid}/events`  |

Send `sessionEnd` to the VA backend to indicate that the session should be closed immediately, with no further processing.

```json
{
    "playerTime": {
        "playhead": 33,
        "ts": "<timestamp>"
    },
    "eventType": "sessionEnd"
}
```
