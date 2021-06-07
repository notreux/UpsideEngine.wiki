# Properties

#### [string](https://developer.roblox.com/en-us/articles/String) class *[readonly]*
A read-only string representing the object class name

#### [string](https://developer.roblox.com/en-us/articles/String) name
Is the object name, can be used to identify multiple objects with the same class

#### [number](https://developer.roblox.com/en-us/articles/Numbers) rotation
The object rotation at an angle

#### [boolean](https://developer.roblox.com/en-us/articles/Boolean) loaded *[readonly]*
Returns if object is fully initialized

#### [boolean](https://developer.roblox.com/en-us/articles/Boolean) canCollide
If object can collide with other objects

#### [boolean](https://developer.roblox.com/en-us/articles/Boolean) visible
If object should be rendered

#### [Vector2](https://developer.roblox.com/en-us/api-reference/datatype/Vector2) position
The object position in the workspace

***

# Methods
#### [boolean](https://developer.roblox.com/en-us/articles/Boolean) hasTag(`string` tagName)
Retruns if object has a tag(tagName)

#### [void](https://developer.roblox.com/en-us/articles/Nil) addTag(`string` tagName)
Sets a tag(tagName) to the object

#### [void](https://developer.roblox.com/en-us/articles/Nil) removeTag([string](https://developer.roblox.com/en-us/articles/String) **tagName**)
Removes the object tag(tagName) from the object

#### [void](https://developer.roblox.com/en-us/articles/Nil) destroy()
Destroys the object

#### [void](https://developer.roblox.com/en-us/articles/Nil) fire(eventName)
Fires event(eventName) in the object
