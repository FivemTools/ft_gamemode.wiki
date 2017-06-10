# Arguments

* Source: PlayerId
* Data: Array

# Examples

Server:
```
TriggerEvent("ft:SvSetPlayerData", 1, { role = 3 })
```

Client:
```
local source = exports.ft_gamemode:GetPlayerData("source")
TriggerServerEvent("ft:SvSetPlayerData", source, { role = 3 })
```