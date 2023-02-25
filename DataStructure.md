# Raw Data Structures
## channel

|channelNo|ownerName|channelName|channelId|
|---|---|---|---|
|1|Alice|Alice.ch|UCXXXX...XXXX|
|2|Bob|Bob.ch|UCXXXX...XXXX|
|...|...|...|...|

## video

```json
{"kind": "youtube#videoListResponse",
 "etag": "ETAGXXXXX", 
 "items": [
    {
      "kind": "youtube#video",
      "etag": "ETAGXXXXX", 
      "id": "VIDEOIDXXXXX",
      "snippet": {
        "publishedAt": "20XX-XX-XXTXX:XX:XXZ",
        "channelId": "CHANNELIDXXXXX", 
        "title": ,
        "description":
      "thumbnails": {
        "default": {"url": "https://i.ytimg.com/vi/XXXXX/default.jpg", "width": 120, "height": 90}, 
        "maxres": {"url": "https://i.ytimg.com/vi/XXXXX/maxresdefault.jpg", "width": 1280, "height": 720}
      }, 
      "channelTitle": "TITLEXXXXX",
      "tags": ["TAG_A", "TAG_B", "TAG_C"], 
      "categoryId": "NN",
      "liveBroadcastContent": "none", 
      "localized": {
        "title": "", 
        "description": ""
      }
    }, 
    "contentDetails": {
      "duration": "PT3H5M45S", "dimension": "2d", "definition": "hd", "caption": "false", "licensedContent": true, "contentRating": {}, "projection": "rectangular"
    }, 
    "status": {
      "uploadStatus": "processed", "privacyStatus": "public", "license": "youtube", "embeddable": true, "publicStatsViewable": true, "madeForKids": false
    },
    "statistics": {
      "viewCount": "NNNNN", "likeCount": "NNNN", "favoriteCount": "N", "commentCount": "NN"
    }, 
    "topicDetails": {"topicCategories": ["https://en.wikipedia.org/wiki/XXX", "https://en.wikipedia.org/wiki/YYY"]}, 
    "liveStreamingDetails": {"actualStartTime": "20XX-XX-XXTXX:XX:XXZ", "actualEndTime": "20XX-XX-XXTXX:XX:XXZ", "scheduledStartTime": "20XX-XX-XXTXX:00:00Z"}
  }], 
 "pageInfo": {"totalResults": 1, "resultsPerPage": 1}
}
```

## chat

```json
{"author": 
 {
  "badgeUrl": "https://yt3.ggpht.com/BUDGEURLXXX", 
  "type": "MEMBER", 
  "isVerified": false, 
  "isChatOwner": false, 
  "isChatSponsor": true, 
  "isChatModerator": false, 
  "channelId": "CHANNELIDXXX", 
  "channelUrl": "http://www.youtube.com/channel/CHANNELURLXXX", 
  "name": "first last", 
  "imageUrl": "https://yt4.ggpht.com/ytc/XXX"
 }, 
 "type": "textMessage", 
 "id": "CHATIDXXX",
 "timestamp": 1234567890, 
 "elapsedTime": "-1:38", 
 "datetime": "20YY-MM-DD hh:mm:ss", 
 "message": "brah...", 
 "messageEx": ["brah", "..."], 
 "amountValue": 0.0, 
 "amountString": "", 
 "currency": "", 
 "bgColor": 0
}
```
