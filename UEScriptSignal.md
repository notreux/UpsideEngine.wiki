## Constructor

#### [UEScriptSignal](#) object:on([string](https://developer.roblox.com/en-us/articles/String) eventName, [function](https://developer.roblox.com/en-us/articles/Function) callback=nil)
Method to UEScriptSignal creation
## Methods

#### [void](https://developer.roblox.com/en-us/articles/Nil) disconnect()
Disconnects the callback to the event

#### [any](#) wait()
Yields until event fired and returns the parameters

## Examples
```lua
local connection
connection = object:on("changed", function(property)
  print(property, ("was changed!, new %s: %s"):format(property, object[property]))
  connection:disconnect()
end)
```

```lua
local property = object:on("changed"):wait()
-- yields until a property of the object is changed

print(property, ("was changed!, new %s: %s"):format(property, object[property]))
```
