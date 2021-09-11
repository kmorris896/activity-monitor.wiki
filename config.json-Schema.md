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

### `watch` - array of strings

Defined by running `config watchchannel` in the channel that you would like the bot to log user activity or by adding the channel name as an argument.

Channels can be removed by running `config unwatchchannel` either in the channel that it's enabled or by adding the channel name as an argument.
