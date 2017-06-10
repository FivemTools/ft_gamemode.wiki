# Arguments

* source: PlayerId
* array: Array name in Player data
* callback : Function 

# Result

* players: Player array data

# Examples

```
#!lua
TriggerEvent("gl:SvGetPlayerData", 1, "data", function (player)

end)
```