# Introduction to Filters

## Creating an Filter

The first thing you need to select is the type, then you need to add the desired parameters of this type.

You can see all available types below.

## DISCORD_BOT
Check bots id

### Parameters 
```toml
[[Filter]]
	type = "DISCORD_BOT" # (Type: String)
	id = "unique_id" # Filter id (Type: String)
        denyOrdersAfterFilter = 0 # If filter return false how actions we need run in interaction, same denyOrders (type: Integer)
        denyOrders = [ "ids_of filter and actions" ] # run if filter is false (type: List.String)
	discordBotIds = [ "1046527933499572264" ] # Bots id (type: List.String)
        whitelist = true # discordBotIds is whitelisted? (type: true or false)
```
## ROLE
Check roles in interaction_user

### Parameters 
```toml
[[Filter]]
	type = "ROLE" # (Type: String)
	id = "unique_id" # Filter id (Type: String)
        denyOrdersAfterFilter = 0 # If filter return false how actions we need run in interaction, same denyOrders (type: Integer)
        denyOrders = [ "ids_of filter and actions" ] # run if filter is false (type: List.String)
	roles = [ "1046527933499572264" ] # Roles ids (type: List.String)
        whitelist = true # roles is whitelisted? (type: true or false)
        containsALL = false # need contains ALL roles? (type: true or false)
```
## USER
Check users by ids

### Parameters 
```toml
[[Filter]]
	type = "USER" # (Type: String)
	id = "unique_id" # Filter id (Type: String)
        denyOrdersAfterFilter = 0 # If filter return false how actions we need run in interaction, same denyOrders (type: Integer)
        denyOrders = [ "ids_of filter and actions" ] # run if filter is false (type: List.String)
	users = [ "1046527933499572264" ] # Users id (type: List.String)
        whitelist = true # Users is whitelisted? (type: true or false)
```