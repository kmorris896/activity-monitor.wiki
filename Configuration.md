Once invited, the bot's role will need to be above the "New Arrival" or whichever role you choose.  The minimum role permissions for this bot are:

- Kick Members: To kick members
- Send Messages: For configuration purposes and (in the future) send messages to channels
- Embed Links: (Future) Post embedded messages

# Setup

The bot needs to know which role a user will have upon entry.  It's best to set this up ahead of time.  To invoke the bot, simply ping it, taking care you don't ping the bot's role.

```
@bot config <setting> [arguments]
```

Get and set bot settings.  Run without arguments to get the current setting.  Run with arguments to set the config setting.

## Config settings

`hasrole`: user entry role

When set, users will be kicked only if they still have the role set.  If not set, users **WILL** get kicked after their the set time horizon.

*To do: Add a way to remove the setting.*

## Future Config Settings

`checkinterval`: how often the bot checks users.

Set how often the bot will check the server in the following format:

```
xxy
```

Where `xx` is a number and `y` is one of the following time units:

- m: minutes
- h: hours (default)
- d: days

Default is 1 hour, maximum is 24 hours, minimum is 30 minutes.

Do not send more than one value.  For example `1h30m` will parse 1 hour.  Instead, send `90m`.  Also, decimals and trailing numbers are removed and ignored. If not unit is provided, hours is assumed.


`timehorizon`: time before a member is kicked.

Set how long the user is allowed to be a member before they are kicked.  Uses the same time format as `checkinterval`

