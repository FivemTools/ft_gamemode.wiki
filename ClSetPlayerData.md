# Arguments

* array: Array

# Examples

Client:
```
TriggerEvent("ft_debugBase:ClSetPlayerData", { data = "data" })
```

Server:
```
TriggerClientEvent("ft_debugBase:ClSetPlayerData", source, "data")
```