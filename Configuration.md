Once invited, the bot's role will need to be above the "New Arrival" or whichever role you choose.  The minimum role permissions for this bot are:

- Kick Members: To kick members
- Send Messages: For configuration purposes and (in the future) send messages to channels
- Embed Links: (Future) Post embedded messages

# Setup

Typically a different bot (like Carl Bot) is used to assign new members with a default role upon entry.  You should set up this behavior first before configuring the Activity Bot.

Configuration of the bot can occur either through Discord by running `config` commands or you may create a [`config.json` file](../config.json-Schema).

To invoke the bot, simply ping it, taking care you don't ping the bot's role.

```
@bot config <setting> [arguments]
```

Get and set bot settings.  Run without arguments to get the current setting.  Run with arguments to set the config setting.

The full list of configuration settings is available in [config.json Schema](../config.json-Schema)

