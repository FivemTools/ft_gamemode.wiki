# Arguments

* Source: PlayerId
* Reason: Message

# Examples

Server:
```
TriggerEvent("ft_gamemode:SvKickPlayer", 1, "Ban message")
```

Client:
```
local source = exports.ft_gamemode:GetPlayerData("source")
TriggerServerEvent("ft_gamemode:SvKickPlayer", source, "Ban message")
```