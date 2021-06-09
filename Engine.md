## Objects

* [Static](https://github.com/NotReux/UpsideEngine/wiki/Static)
* [Sprite](https://github.com/NotReux/UpsideEngine/wiki/Sprite)
* [Light](https://github.com/NotReux/UpsideEngine/wiki/Light)

## Constructor

#### [Object](https://github.com/NotReux/UpsideEngine/wiki/Engine#objects) new([string](https://developer.roblox.com/en-us/articles/String) objectName: "static" | "sprite" | "light", [table](https://developer.roblox.com/en-us/articles/Table) properties)
Returns a new engine object with properties given in **properties**

## Properties

#### [table](https://developer.roblox.com/en-us/articles/Table) workspace *[read-only]*
Returns the engine workspace, parent of all objects

#### [Frame](https://developer.roblox.com/en-us/api-reference/class/Frame) ambient *[read-only]*
Returns the engine ambient, can be used to change ambientation, contains a method which is called "getAmbient", returns the instance created by roblox

## Methods

#### [void](https://developer.roblox.com/en-us/articles/Nil) start([GuiBase](#) renderIn)
Starts the engine internally and renders objects in **renderIn**

#### [void](https://developer.roblox.com/en-us/articles/Nil) robloxGuiEnabler([table](https://developer.roblox.com/en-us/articles/Table) coreTypes, [boolean](https://developer.roblox.com/en-us/articles/Table) state)
Enables or disables(**state**) the roblox core gui's in the **coreTypes**, every element in **coreTypes** must be a [CoreGuiType](https://developer.roblox.com/en-us/api-reference/enum/CoreGuiType)
