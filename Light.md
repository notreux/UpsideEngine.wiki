## Properties

#### [string](https://developer.roblox.com/en-us/articles/String) image
The light image("rbxassetid://yourimageid")

#### [Color3](https://developer.roblox.com/en-us/api-reference/datatype/Color3) imageColor3
The light color

#### [number](https://developer.roblox.com/en-us/articles/Numbers) range
The ligth range

#### [number](https://developer.roblox.com/en-us/articles/Numbers) imageTransparency
The light transparency

#### [Vector2](https://developer.roblox.com/en-us/api-reference/datatype/Vector2) size *[read-only]*
A read-only vector2 represnting the object size in the workspace

### Inherited from [BaseClass](https://github.com/NotReux/UpsideEngine/wiki/BaseObject):

#### [dictionary](https://developer.roblox.com/en-us/articles/Boolean) setParallax([Vector2](https://developer.roblox.com/en-us/api-reference/datatype/Vector2) tileSize)
Returns a dictionary with 2 functions:

[void](https://developer.roblox.com/en-us/articles/Nil) rotate([Vector2](https://developer.roblox.com/en-us/api-reference/datatype/Vector2)): rotates the image

[void](https://developer.roblox.com/en-us/articles/Nil) disable(): disables the parallax mode

#### [string](https://developer.roblox.com/en-us/articles/String) class *[read-only]*
A read-only string representing the object class name

#### [string](https://developer.roblox.com/en-us/articles/String) name
Is the object name, can be used to identify multiple objects with the same class

#### [number](https://developer.roblox.com/en-us/articles/Numbers) rotation
The object rotation at an angle

#### [boolean](https://developer.roblox.com/en-us/articles/Boolean) loaded *[read-only]*
Returns if object is fully initialized

#### [boolean](https://developer.roblox.com/en-us/articles/Boolean) canCollide
If object can collide with other objects

#### [boolean](https://developer.roblox.com/en-us/articles/Boolean) visible
If object should be rendered

#### [Vector2](https://developer.roblox.com/en-us/api-reference/datatype/Vector2) position
The object position in the workspace

***

## Methods

### Inherited from [BaseClass](https://github.com/NotReux/UpsideEngine/wiki/BaseObject):

#### [BaseObject]() extend([string](https://developer.roblox.com/en-us/articles/String) **className**, [table](https://developer.roblox.com/en-us/articles/Table) properties)
Can be used to create a new class

#### [boolean](https://developer.roblox.com/en-us/articles/Boolean) hasTag([string](https://developer.roblox.com/en-us/articles/String) tagName)
Retruns if object has a tag(tagName)

#### [void](https://developer.roblox.com/en-us/articles/Nil) addTag([string](https://developer.roblox.com/en-us/articles/String) tagName)
Sets a tag(tagName) to the object

#### [void](https://developer.roblox.com/en-us/articles/Nil) removeTag([string](https://developer.roblox.com/en-us/articles/String) **tagName**)
Removes the object tag(tagName) from the object

#### [void](https://developer.roblox.com/en-us/articles/Nil) destroy()
Destroys the object

#### [void](https://developer.roblox.com/en-us/articles/Nil) applySymmetry()
Applies symmetry to the object

#### [void](https://developer.roblox.com/en-us/articles/Nil) fire(eventName)
Fires event(eventName) in the object

***

## Events

### Inherited from [BaseClass](https://github.com/NotReux/UpsideEngine/wiki/BaseObject):

#### [UEScriptConnection](https://github.com/NotReux/UpsideEngine/wiki/UEScriptConnection) destroyed()
Fired when the object is destroyed

#### [UEScriptConnection](https://github.com/NotReux/UpsideEngine/wiki/UEScriptConnection) loaded([boolean](https://developer.roblox.com/en-us/articles/Boolean) isLoaded)
Fired when a object is fully initialized

#### [UEScriptConnection](https://github.com/NotReux/UpsideEngine/wiki/UEScriptConnection) changed([string](https://developer.roblox.com/en-us/articles/String) propertyName)
Fired when a property is changed in the object, **propertyName** is the property that has been changed

#### [UEScriptConnection](https://github.com/NotReux/UpsideEngine/wiki/UEScriptConnection) collision([BaseObject(https://github.com/NotReux/UpsideEngine/wiki/BaseObject) hit)
Fired when a collision is detected in the object, doesn't fired if [canCollide](https://github.com/NotReux/UpsideEngine/wiki/BaseObject#boolean-cancollide) is disabled, **hit** is the object with which it collided

#### [UEScriptConnection](https://github.com/NotReux/UpsideEngine/wiki/UEScriptConnection) collisionEnded([BaseObject]((https://github.com/NotReux/UpsideEngine/wiki/BaseObject) hit)
Fired when a object finishes colliding with the object, **hit** is the the object with which it finishes colliding