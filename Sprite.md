## Properties

#### [table](https://developer.roblox.com/en-us/articles/Table) actions *[read-only]*


#### [table](https://developer.roblox.com/en-us/articles/Table) layers *[read-only]*


#### [number](https://developer.roblox.com/en-us/articles/Numbers) spriteSpeed
The time taken to change to next sprite

#### [number](https://developer.roblox.com/en-us/articles/Numbers) zIndex
The rendering order of the object

#### [boolean](https://developer.roblox.com/en-us/articles/Boolean) playing *[read-only]*
Returns if layers are playing

#### [Vector2](https://developer.roblox.com/en-us/api-reference/datatype/Vector2) size
The object size in the workspace

### Inherited from [BaseClass](https://github.com/NotReux/UpsideEngine/wiki/BaseObject):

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

#### [dictionary](https://developer.roblox.com/en-us/articles/Boolean) setParallax([Vector2](https://developer.roblox.com/en-us/api-reference/datatype/Vector2) tileSize)
Returns a dictionary with 2 functions:

[void](https://developer.roblox.com/en-us/articles/Nil) rotate([Vector2](https://developer.roblox.com/en-us/api-reference/datatype/Vector2)): rotates the image

[void](https://developer.roblox.com/en-us/articles/Nil) disable(): disables the parallax mode

#### [void](https://developer.roblox.com/en-us/articles/Nil) play([string](https://developer.roblox.com/en-us/articles/String) layerName, [number](https://developer.roblox.com/en-us/articles/Numbers) speed)
Plays layers starting with layer(layerName) with **speed** of speed

#### [void](https://developer.roblox.com/en-us/articles/Nil) stop([string](https://developer.roblox.com/en-us/articles/String) layerName)
Stops layers ending with layer(layerName)

#### [void](https://developer.roblox.com/en-us/articles/Nil) setLayer([string](https://developer.roblox.com/en-us/articles/String) layerName, [table](https://developer.roblox.com/en-us/articles/Table) images or [string](https://developer.roblox.com/en-us/articles/String) image, [Vector2](https://developer.roblox.com/en-us/api-reference/datatype/Vector2) rectSize [optional], [table](https://developer.roblox.com/en-us/articles/Table) frames [optional])

Sets a new Layer/Animation for the object. To learn how the third and fourth parameter works please read [this article](https://developer.roblox.com/en-us/api-reference/property/ImageLabel/ImageRectSize).


### Inherited from [BaseClass](https://github.com/NotReux/UpsideEngine/wiki/BaseObject):

#### [BaseObject]() extend([string](https://developer.roblox.com/en-us/articles/String) **className**, [table](https://developer.roblox.com/en-us/articles/Table) properties)
Can be used to create a new class

#### [boolean](https://developer.roblox.com/en-us/articles/Boolean) hasTag([string](https://developer.roblox.com/en-us/articles/String) tagName)
Retruns if object has a tag(tagName)

#### [void](https://developer.roblox.com/en-us/articles/Nil) addTag([string](https://developer.roblox.com/en-us/articles/String) tagName)
Sets a tag(tagName) to the object

#### [void](https://developer.roblox.com/en-us/articles/Nil) removeTag([string](https://developer.roblox.com/en-us/articles/String) **tagName**)
Removes the object tag(tagName) from the object

#### [void](https://developer.roblox.com/en-us/articles/Nil) applySymmetry()
Applies symmetry to the object

#### [void](https://developer.roblox.com/en-us/articles/Nil) destroy()
Destroys the object

#### [void](https://developer.roblox.com/en-us/articles/Nil) fire(eventName)
Fires event(eventName) in the object

***

## Events

#### [UEScriptSignal](https://github.com/NotReux/UpsideEngine/wiki/UEScriptSignal) layerStarted([string](https://developer.roblox.com/en-us/articles/String) layerName, [table](https://developer.roblox.com/en-us/articles/Table) layers, [Vector2](https://developer.roblox.com/en-us/api-reference/datatype/Vector2) rectSize, [table](https://developer.roblox.com/en-us/articles/Table) frames)
Fired when a layer is triggered

#### [UEScriptSignal](https://github.com/NotReux/UpsideEngine/wiki/UEScriptSignal) layerEnded([string](https://developer.roblox.com/en-us/articles/String) layerName, [table](https://developer.roblox.com/en-us/articles/Table) layers, [Vector2](https://developer.roblox.com/en-us/api-reference/datatype/Vector2) rectSize, [table](https://developer.roblox.com/en-us/articles/Table) frames)
Fired when a layer is triggered ended

### Inherited from [BaseClass](https://github.com/NotReux/UpsideEngine/wiki/BaseObject):

#### [UEScriptConnection](https://github.com/NotReux/UpsideEngine/wiki/UEScriptConnection) destroyed()
Fired when the object is destroyed

#### [UEScriptConnection](https://github.com/NotReux/UpsideEngine/wiki/UEScriptConnection) loaded([boolean](https://developer.roblox.com/en-us/articles/Boolean) isLoaded)
Fired when a object is fully initialized

#### [UEScriptSignal](https://github.com/NotReux/UpsideEngine/wiki/UEScriptSignal) changed([string](https://developer.roblox.com/en-us/articles/String) propertyName)
Fired when a property is changed in the object, **propertyName** is the property that has been changed

#### [UEScriptSignal](https://github.com/NotReux/UpsideEngine/wiki/UEScriptSignal) collision([BaseObject]((https://github.com/NotReux/UpsideEngine/wiki/BaseObject) hit)
Fired when a collision is detected in the object, doesn't fired if [canCollide](https://github.com/NotReux/UpsideEngine/wiki/BaseObject#boolean-cancollide) is disabled, **hit** is the object with which it collided

#### [UEScriptSignal](https://github.com/NotReux/UpsideEngine/wiki/UEScriptSignal) collisionEnded([BaseObject]((https://github.com/NotReux/UpsideEngine/wiki/BaseObject) hit)
Fired when a object finishes colliding with the object, **hit** is the the object with which it finishes colliding
