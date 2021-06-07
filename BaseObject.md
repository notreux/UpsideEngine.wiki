# Properties

###### `string` class *[readonly]*
A read-only string representing the object class name

###### `string` name
Is the object name, can be used to identify multiple objects with the same class

###### `number` rotation
The object rotation at an angle

###### `number` zIndex
The rendering order of the object

###### `boolean` loaded *[readonly]*
Returns if object is fully initialized

###### `boolean` canCollide
If object can collide with other objects

###### `boolean` visible
If object should be rendered

###### `Vector2` size
The object size in the workspace

###### `Vector2` position
The object position in the workspace

###### `Vector2` hitbox
The collision range of the object

***

# Methods
###### `boolean` hasTag(`string` tagName)
Retruns if object has a tag(tagName)

###### `void` addTag(`string` tagName)
Sets a tag(tagName) to the object

###### `void` removeTag(`string` **tagName**)
Removes the object tag(tagName) to the object

###### `void` destroy()
Destroys the object

###### `void` fire(eventName)
Fires event(eventName) in the object
