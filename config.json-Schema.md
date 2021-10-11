# config.json Schema

`config.json` sits within the `config/` directory of the application.  If you are running a docker container, you can mount a config directory by issuing the following parameter:

```
   -v /path/to/your/config:/usr/src/app/config
```

It is required that this directory be left read/writable so that the configuration as well as the sqlite database can be saved and retained.

## Primary Key

### `serverId`

The ServerID that the configuration belongs to.

## Properties

### `hasRole` - string

Defined by running `config hasrole`

When set, users will be kicked only if they still have the role set. If not set, users WILL get kicked after their the set time horizon.

### `checkInterval` - string

Defined by running `config checkinterval`

How often the bot will check the server.  This value is parsed and converted to milliseconds when the configuration is loaded.

### `timeHorizon` - string

Defined by running `config timehorizon`

How much time will pass between when the user joins and when they will be considered kickable.  This value is parsed and converted to milliseconds when the configuration is loaded.

### `kickMessage` - string

Defined by running `config kickmessage`

The message that will be sent in a DM when they are kicked.

### `kickAnnouncementChannel` - string

Defined by running `config kickannouncementchannel`

What channel in the server will be used to announce user kicks.

### `watchChannel` - array of strings

Defined by running `config watchchannel`

What channel in the server you would like the bot to log user activity.

Channels can be removed by running `config unwatchchannel`.

### `chatActivity` - object ![Under Development](https://img.shields.io/badge/Status-Under%20Development-brightgreen)

Please note: this configuration object is currently under active development and may not survive the next PR.  It is recommended that you do not enable or add this object until it has merged.  If you do, it may get ignored or, worse, overwritten.

#### `enabled` - boolean

Enables the Chat Activity discriminator.  (I might move `watchChannel` to this object since it's related)

#### `activeQuery` - object
#### `inactiveQuery` - object

Both objects have the same structure.  The difference is that `activeQuery` is used to determine whether someone is active while `inactiveQuery` is used to determine whether someone is inactive.

##### `columns` - array of strings

Column definitions that will be part of the `SELECT` statement of the `chatTable` table.  Any valid SQL expression is permitted here, including (but not limited to) `COUNT`, `SUM`, etc.  It is *HIGHLY RECOMMENDED* if not required to assign aliases to these aggregate columns since they can be used in the `attributes` object.

If you are going to use an aggregate, your entire statement must be aggregates as there is no `GROUP BY` clause.

Examples:
```
[
  "COUNT(messageId) AS MESSAGES",
  "AVG(messageWordCount) AS AVG_WORDS"
]
```

Be advised that while special characters are escaped, absolutely no validation is done prior to sending these values to the database.  Naming incorrect values will result in a failure in the script.

You may see all of the columns available in the [SQL Schema](https://github.com/kmorris896/activity-monitor/wiki/activity-monitor.db-sqlite-Database-Schema).

##### `where` - array of strings

The SQL query will automatically include `serverId` and `memberId` in the query so it is not required to include them here.  If you want to further filter your query results, you can include a line for each `WHERE` clause that will be `join`ed with ` AND `.  You can provide more complex statements in the where clause if needed but like the columns selection, no validation is done prior to adding to the `SELECT` statement.

Examples:
```
[
  "DATETIME(messageDateTime/1000, 'unixepoch') >= DATE('now', '-30 minutes')",
  "chatTableId <> 666",
  "messageWordCount > 5"
]
```

##### `attributes` - array of objects

This is where output of the database is evaluated.  All of the results from the database are evaluated against the attributes defined below.  Evaluation of attributes follows an `ALL PASS` model; in other words, all attributes must equal TRUE in order for the function to return that a user is active.  Full details on how this works will be provided in dedicated wiki page.

If you define an attribute, all keys are required.  If the attributes array is not defined, users will always return as not active.

Key Name|Type|Description
-|-|-
`column`|string|Column name defined in the `columns` array.  Can be an alias or actual column name
`operator`|string|evaluation operator.  One of `['==', '>', '<', '>=', '<=']`
`value`|string|comparison value for the operator

For example, using the `columns` declared, say we want to ensure that the user has had 50 messages with at least 10 words on average per message.

```
[{
  "column": "MESSAGES",
  "operator": ">=",
  "value": "50"
}, {
  "column": "AVG_WORDS",
  "operator": ">=",
  "value": "10"
}]
```

Attributes that are configured incorrectly or where the operator is not permitted are silently ignored.  If all attributes fail to parse accurately, the function will return `inactive`.

#### `roles` - object

##### `inactive` - string

The role ID to indicate someone is inactive.

##### `active` - string

The role ID to indicate someone is active.

##### `ignoreAny` - array of strings

##### `ignoreAll` - array of strings

Users with ANY/ALL of the roles listed in the array will be ignored and their activity will not be checked.  This means that if a user has a role listed in this array, whatever activity role they have will remain.

You can only use one.  If both are present, `ignoreAll` will have priority.