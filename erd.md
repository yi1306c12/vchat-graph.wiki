# ER Diagram

```mermaid
erDiagram

    owner ||--|{ channel : "has"
    channel ||--o{ video : "streams"
    video ||--o{ video_tag : "tagged"
    tag ||--|{ video_tag : ""
    video ||--o{ video_topic : "tagged"
    topic ||--|{ video_topic : ""
    video ||--o{ chat : "has"
    chat }|--|| author : "written by"
    chat }|--|| message : ""

    owner {
        INT ownerNo PK "AUTOINCREMENT"
        STRING ownerName "UK, channel: ownerName"
    }

    channel {
        INT channelNo PK "AUTOINCREMENT"
        INT ownerNo FK
        STRING channelName
        STRING channelId "UK"
    }

    video {
        INT videoNo PK "AUTOINCREMENT"
        STRING videoId "UK, items.id"
        STRING title "items.snippet.title"
        INT channelNo FK
        INT categoryId "items.snippet.categoryId"
        INT actualStartTimestamp "items.liveStreamingDetails.actualStartTime"
        INT actualEndTimestamp "items.liveStreamingDetails.actualEndTime"
    }

    tag {
        INT tagNo PK "AUTOINCREMENT"
        STRING tagName "UK, video: items.snippet.tags"
    }

    video_tag {
        INT videoNo PK "FK"
        INT tagNo PK "FK"
    }

    topic {
        INT topicNo PK "AUTOINCREMENT"
        STRING topicName "UK, video: items.topicDetails.topicCategories"
    }

    video_topic {
        INT videoNo PK "FK"
        INT topicNo PK "FK"
    }

    author {
        INT authorNo PK "AUTOINCREMENT"
        STRING authorId "UK, chat: author.channelId"
        STRING authorName "chat: author.name"
    }

    message {
        INT messageNo PK "AUTOINCREMENT"
        STRING message "chat: message"
    }

    chat {
        INT chatNo PK "AUTOINCREMENT"
        STRING chatId "UK, id"
        INT chatTime "int(chat.timestamp*10^3)"
        INT authorNo FK
        INT messageNo FK
    }
```
