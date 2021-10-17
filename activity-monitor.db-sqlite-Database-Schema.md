The schema for the Activity Monitor sqlite Database is maintained in `lib/activity-monitor.db` of the repository.  This page explains each column and it's use.

# `joinTable` - Tracks when members join and is primarily used by the auto-kick function

|Table Column|Type|Description|
|------------|----|-----------|
|joinTableId|Integer **Primary Key**|Primary key for the table|
|serverId|String|The snowflake ID of the server where a user joined|
|memberId|String|The snowflake ID of the user who joined serverId|
|joinDateTime|Integer|The unixtime of when the user joined.|

# `chatTable` - Tracks chat activity
|Table Column|Type|Description|
|------------|----|-----------|
|chatTableId|Integer **Primary Key**|Primary key for the table|
|serverId|String|The snowflake ID of the server where the message occurred|
|messageId|String|The snowflake ID of the message|
|channelId|String|The snowflake ID of the channel where the message was sent|
|lastChannelMessageDelta|Integer|The amount of time (in milliseconds) between the last message in the channel and this message|
|memberId|String|The snowflake ID of the user who sent the message|
|messageDateTime|Integer|The unixtime of when the user sent the message|
|messageLink|String|The URL to the message|
|messageWordCount|Integer|The number of words in the message|
|userLastMessageDetla|Integer|The amount of time (in milliseconds) between the the user's last message and this message|
|madeActive|Integer|(Added in 2.5.0) Boolean indicating whether the message made the user Active per the server's configuration|