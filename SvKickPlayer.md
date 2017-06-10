# Arguments

* Source: PlayerId
* Reason: Message

# Examples

Server/Server
```
#!lua
TriggerEvent("ft:SvKickPlayer", 1, "Ban message")
```
Client/Server
```
#!lua
local source = exports.ft_gamemode:GetPlayerData("source")
TriggerServerEvent("ft:SvKickPlayer", source, "Ban message")
```