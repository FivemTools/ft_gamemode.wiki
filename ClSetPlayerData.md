# Arguments

* array: Array

# Examples

Client:
```
TriggerEvent("ft:ClSetPlayerData", { data = "data" })
```

Server:
```
TriggerClientEvent("ft:ClSetPlayerData", source, "data")
```