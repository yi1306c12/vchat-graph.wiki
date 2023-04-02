# ER Diagram

```mermaid
erDiagram

    channel ||--o{ video : "streams"
    owner }|--|| channel : "authorized"
    video ||--o{ chat : "has"
    chat }|--|| author : "written by"
    chat }|--|| message : ""

    owner {
        INT ownerNo PK
        STRING ownerName UK "channel:ownerName"
    }

    channel {
        INT channelNo PK
        INT ownerNo FK
        STRING channelName "channel:channelName"
        STRING channelId UK "channel:channelId"
    }

    video {
        INT videoNo PK
        STRING videoId UK "video:items.id"
        STRING title "video:items.snippet.title"
        INT channelNo FK
        INT categoryId "video:items.snippet.categoryId"
        INT actualStartTimestamp "video:items.liveStreamingDetails.actualStartTime"
        INT actualEndTimestamp "video:items.liveStreamingDetails.actualEndTime"
    }

    message {
        INT messageNo PK
        STRING message UK "chat:message"
    }

    author {
        INT authorNo PK
        STRING authorId UK "chat:author.channelId"
        STRING authorName "chat:author.name"
    }

    chat {
        INT chatNo PK
        STRING chatId UK "chat:id"
        INT chatTimestamp "int(chat:timestamp*10^3)"
        INT authorNo FK
        INT messageNo FK
    }
```
