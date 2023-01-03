# Introduction to Actions (Old info, soon update)

To add a new list of actions you need to create it in the folder actions/id.toml, where 'id' is both the name of the file and the name of the actions

Note: Filters in interactions and in actions are different

## Creating an Action

The first thing you need to select is the type, then you need to add the desired parameters of this type.

You can see all available types below.

Note: If the Action interacts with something, then you need to add it to TempData

### SEND_EMBED
Sends Embed to where the interaction was

Parameters 
```toml
[[action]]
type = "SEND_EMBED" # (Type: String)
title = "title" # (Type: String)
description = "description" # (Type: String)
ephemeral = false # Works only where possible (Type: true or false)
color = "ffffff" # The # sign is optional (Type: String.ColorInHex)
```