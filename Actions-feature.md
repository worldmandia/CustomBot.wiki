# Introduction to Actions

## Creating an Action

The first thing you need to select is the type, then you need to add the desired parameters of this type.

You can see all available types below.

TODO (Note: If the Action interacts with something, then you need to add it to TempData)

## SEND_EMBED
Sends Embed to where the interaction was

### Parameters 
```toml
[[Action]]
	id = "unique_id" # Action id \n (Type: String)
	type = "SEND_EMBED" # (Type: String)
	title = "title" # Supports new lines by \n (Type: String)
	url = "url" # Link in title (Type: String.url)
	timestamp = "NOW" # NOW for time when it run or empty for disable (Type: String.time)
	description = "description" # Supports new lines by \n (Type: String)
	thumbnail = "link" # Url to image (Type: String.url)
	author = "author " # Supports new lines by \n (Type: String)
	footer = "footer " # Supports new lines by \n (Type: String)
	image = "link" # Url to image (Type: String.url)
	ephemeral = false # Works only where possible (Type: true or false)
	color = "ffffff" # The # sign is optional (Type: String.ColorInHex)
	reply = true # Works only where possible and need for answer any interaction (Type: true or false)
```
[Example](https://raw.githubusercontent.com/DV8FromTheWorld/JDA/assets/assets/docs/embeds/01-Overview.png)

## SEND_MESSAGE
Sends message to where the interaction was

### Parameters 
```toml
[[Action]]
	id = "unique_id" # Action id \n (Type: String)
	type = "SEND_MESSAGE" # (Type: String)
	message = "message " # Supports new lines by \n (Type: String)
	reply = true # Works only where possible and need for answer any interaction (Type: true or false)
	ephemeral = false # Works only where possible (Type: true or false)
```