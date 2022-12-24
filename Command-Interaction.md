Here is an example of creating a command

```toml
[[command]]
	actionsIds = ["muteAction", "defaineAction", "sendSuccessMuteEmbed"] # Actions ids  (type: List.String)
	filtersIds = ["myfilter"] # Filters ids (type: List.String)
	name = "mute" # Command name and id (type: String)
	description = "mute selected user" # Command description (type: String)
	optionIds = ["users1"] # Сommand options. Read more about them below. (type: List.String)
        onlyGuild = true # Will this command only be in guilds? (type: true or false)
        isNSFW = true # Will this command only be in NSFW channels? (type: true or false)
```