# Arguments

* source: PlayerId
* reason: Message

# Result

# Examples

Server/Server
```
#!lua
TriggerEvent("gl:SvKickPlayer", 1, "Ban message")
```
Client/Server
```
#!lua
local source = exports.gtalife:GetPlayerData("source")
TriggerServerEvent("gl:SvKickPlayer", source, "Ban message")
```