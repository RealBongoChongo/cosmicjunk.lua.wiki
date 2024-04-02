# Screen

A screen can be a powerful part when used correctly, allowing for custom statuses, interfaces, or even games to be displayed on them.

## Properties

`Screen.Objects` : Object

Returns a table of all the gui objects on the screen

## Methods

`CreateGUI(GUIName : string, Properties : Object)` : [GUIObject](https://github.com/RealBongoChongo/cosmicjunk.lua/wiki/GUIObject)

Creates an element with a given gui object name and the properties of that gui object.

Example:

```lua
local screen = GetPartFromPort(1, "Screen")

local frame = screen:CreateGUI("Frame", {
  Size = UDim2.new(0, 100, 0, 100);
  Position = UDim2.new(0, 100, 0, 100);
  BackgroundColor3 = Color3.new(1,0,0);
})
```

***

`ClearGUI()` : void

Clears the screen of all objects