# configTable Schema

## Primary Key

### `serverId`

The ServerID that the configuration belongs to.

## Properties

### `config` - object

An object with properties defined below.

#### `hasRole` - string

Defined by running `config hasrole`

When set, users will be kicked only if they still have the role set. If not set, users WILL get kicked after their the set time horizon.

#### `checkInterval` - string

Defined by running `config checkinterval`

How often the bot will check the server.  This value is parsed and converted to milliseconds when the configuration is loaded.

#### `timeHorizon` - string

Defined by running `config timehorizon`

How much time will pass between when the user joins and when they will be considered kickable.  This value is parsed and converted to milliseconds when the configuration is loaded.

#### `kickMessage` - string

Defined by running `config kickmessage`

The message that will be sent in a DM when they are kicked.

#### `kickAnnouncementChannel` - string

Defined by running `config kickannouncementchannel`

What channel in the server will be used to announce user kicks.
