#### [UEScriptSignal](https://github.com/NotReux/UpsideEngine/wiki/UEScriptSignal) object.on([eventName](https://developer.roblox.com/en-us/articles/String) event, [function](https://developer.roblox.com/en-us/articles/Function) callback=nil)
This not is a [method](https://developer.roblox.com/en-us/articles/Method), it is an object [function](https://developer.roblox.com/en-us/articles/Function)

## Examples
```lua
object.on("changed", function(property)
  print(property, ("was changed!, new %s: %s"):format(property, object[property]))
end)
```

```lua
local property = object.on("changed"):wait()
-- yields until a property of the object is changed

print(property, ("was changed!, new %s: %s"):format(property, object[property]))
```
