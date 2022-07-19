# Showing in-game Help
Shows command usage in-game (or console), Only shows the commands that the player has permission

Examples:

```
twitchannounce
twitchannounce help
[Any other twitchannounce invalid command]
```

# Adding a Streamer
Adds a new streamer to query in the twitch API

Permission Node: `twitchannounce.add`

Examples:

```
twitchannounce add {twitchUser} {minecraftNick} [priority]
twitchannounce add Dream Dream
twitchannounce add Technoblade Technoblade 2
```

if the priority is not informed the plugin will save it as 0, If you don't use priorities you can just ignore

# List Streamers
List all streamers in the config

Permission Node: `twitchannounce.list`

Example:

```
twitchannounce list
```

# Remove Streamer
Remove a Streamer from config

Permission Node: `twitchannounce.remove`

Examples:

```
twitchannounce remove {twitchUser}
twitchannounce remove Dream
```

# Manually Announcing
This command will announce in chat without waiting for the timer, Ads will continue normally at the scheduled time

Permission Node: `twitchannounce.announce`

Example:

```
twitchannounce announce
```

# Receiving update announcements
Players with that permission receive new releases update on login

Permission Node: `twitchannounce.update`