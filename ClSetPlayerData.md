# Arguments

* array: Array

# Examples

Client:
```
TriggerEvent("ft_gamemode:ClSetPlayerData", { data = "data" })
```

Server:
```
TriggerClientEvent("ft_gamemode:ClSetPlayerData", source, "data")
```