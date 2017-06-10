# Arguments

* name: Text
* buttons:
    * text : Buttom name
    * action: Callback (optional)
    * hover: Callback (optional)
    * data: Array (optional)
* options:
    * title: String
    * menuTitle: String
    * back: Callback (optional)
    * closable: Bool (optional)

# Result

# Examples

```
#!lua

local buttons = {
   { text = "Text", action = callback, hover = callback, data = {test, test} },
}

local options = {
   title = "Title",
   menuTitle = "Sub Title",
   back = callback,
   closable = true,
}

exports.gtalife:AddMenu("menu", buttons, options)
```