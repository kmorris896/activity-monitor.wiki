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

#### `activeQuery` - Object
TODO

#### `roles` - object

##### `inactive` - string

The role ID to indicate someone is inactive.

##### `active` - string

The role ID to indicate someone is active.

##### `ignoreAny` - array of strings

##### `ignoreAll` - array of strings

Users with ANY/ALL of the roles listed in the array will be ignored and their activity will not be checked.  This means that if a user has a role listed in this array, whatever activity role they have will remain.

You can only use one.  If both are present, `ignoreAll` will have priority.