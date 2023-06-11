# Interactions feature

Here is an explanation about all the interactions that are available for customization.

## Commands interaction

Here is an example of creating a command

```toml
[[Interaction]]
	id = "info" # id and name of command (type: String)
	description = "send info embed" # Command description (type: String)
	type = "COMMAND_INTERACTION" # Type interaction (type: String)
	actionIds = [ "info_command" ] # Actions and Filters ids  (type: List.String)
        allowedGuilds = [ "1041851761796841554" ] # Guild ids  (type: List.String)
        allowedBots = [ "1040761244442968185" ] # Bot ids  (type: List.String)
        guildOnly = true # Will this command only be in guilds, need for allowedGuilds set to true? (type: true or false)
        nsfw = false # Will this command only be in NSFW channels? (type: true or false)
```


## Filters feature

[Explained here](https://github.com/mani1232/CustomBot/wiki/Filters-feature)

## Actions feature

[Explained here](https://github.com/mani1232/CustomBot/wiki/Actions-feature)