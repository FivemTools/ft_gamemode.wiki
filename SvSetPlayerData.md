# Arguments

* Source: PlayerId
* Data: Array

# Examples

Server:
```
TriggerEvent("ft_gamemode:SvSetPlayerData", 1, { role = 3 })
```

Client:
```
local source = exports.ft_gamemode:GetPlayerData("source")
TriggerServerEvent("ft_gamemode:SvSetPlayerData", source, { role = 3 })
```