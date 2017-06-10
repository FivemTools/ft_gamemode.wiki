# Arguments

* source: PlayerId
* array: Array name in Player data
* data: Array

# Result

# Examples

Server/Server
```
#!lua
TriggerEvent("gl:SvSetPlayerData", 1, "data", { rpName = "Name" })
```
Client/Server
```
#!lua
local source = exports.gtalife:GetPlayerData("source")
TriggerServerEvent("gl:SvSetPlayerData", source, "data", { rpName = "Name" })
```