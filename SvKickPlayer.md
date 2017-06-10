# Arguments

* Source: PlayerId
* Reason: Message

# Examples

Server:
```
TriggerEvent("ft:SvKickPlayer", 1, "Ban message")
```

Client:
```
local source = exports.ft_gamemode:GetPlayerData("source")
TriggerServerEvent("ft:SvKickPlayer", source, "Ban message")
```