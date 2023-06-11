# Introduction to Filters

## Creating an Filter

The first thing you need to select is the type, then you need to add the desired parameters of this type.

You can see all available types below.

## DISCORD_BOT
Check bot id

### Parameters 
```toml
[[Filter]]
	type = "DISCORD_BOT" # (Type: String)
	id = "unique_id" # Filter id \n (Type: String)
	discordBotIds = [ "1046527933499572264" ] # Bots id (type: List.String)
        whitelist = true # discordBotIds is whitelisted? (type: true or false)
```