# Interactions feature (Old info, soon update)

Here is an explanation about all the interactions that are available for customization.

## Commands feature

Here is an example of creating a command

Note: Filters in interactions and in actions are different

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

### Options feature
Note: in [command.option.id] you must replace 'id' with the id you use in the 'optionIds' list

```toml
[command.option.id]
name = "listofusers" # Used in Actions and as the name of an Option (type: String)
description = "List of users" # Option description (type: String)
type = "user" # Type of option (type: Enum)
required = true # Is this option required? (type: true or false)
autocomplete = false # Whether to use autocomplete? (type: true or false)
choiceData = ["name::value"] # Options choices. Use in format name::value. (type: List.String)
```

### Types

* **UNKNOWN** - Placeholder for future option types
* **SUB_COMMAND** - Option which is serialized as subcommand, this is only used for internals and should be ignored by users.
* **SUB_COMMAND_GROUP** - Option which is serialized as subcommand groups, this is only used for internals and should be ignored by users.
* **STRING** - Options which accept text inputs. This also supports role/channel/user mentions.
* **INTEGER** - Options which accept Long integer inputs
* **BOOLEAN** - Options which accept boolean true or false inputs
* **USER** - Options which accept a single Member or User
* **CHANNEL** - Options which accept a single GuildChannel
* **ROLE** - Options which accept a single Role
* **MENTIONABLE** - Options which accept a single Role, User, or Member.
* **NUMBER** - Options which accept a Double value (also includes Long)
* **ATTACHMENT** - Options which accept a file attachment

## Buttons feature

```toml
[[button]]
	actionsIds = ["muteAction", "defaineAction", "sendSuccessMuteEmbed"] # Actions ids  (type: List.String)
	filtersIds = ["myfilter"] # Filters ids (type: List.String)
	id = "giverandomrolebutton" # Button id (type: String)
```


## Filters feature

[Explained here](https://github.com/mani1232/CustomBot/wiki/Filters-feature)

## Actions feature

[Explained here](https://github.com/mani1232/CustomBot/wiki/Actions-feature)