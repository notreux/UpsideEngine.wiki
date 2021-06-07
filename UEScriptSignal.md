## Constructor

#### [UEScriptSignal](#) object.on([eventName](https://developer.roblox.com/en-us/articles/String) event, [function](https://developer.roblox.com/en-us/articles/Function) callback=nil)
This not is a [method](https://developer.roblox.com/en-us/articles/Method), it is an object [function](https://developer.roblox.com/en-us/articles/Function)

## Methods

#### [void](https://developer.roblox.com/en-us/articles/Nil) disconnect()
Disconnect the callback to the event

#### [string](https://developer.roblox.com/en-us/articles/String) wait()
Yields until event fired and returns the parameters

## Examples
```lua
local connection
connection = object.on("changed", function(property)
  print(property, ("was changed!, new %s: %s"):format(property, object[property]))
  connection:disconnect()
end)
```

```lua
local property = object.on("changed"):wait()
-- yields until a property of the object is changed

print(property, ("was changed!, new %s: %s"):format(property, object[property]))
```
