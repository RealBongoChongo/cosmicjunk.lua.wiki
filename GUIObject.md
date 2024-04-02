# GUIObject

***

The base class for every GUI object made from a [Screen](https://github.com/RealBongoChongo/cosmicjunk.lua/wiki/Screen)

## Properties

## Methods

`Destroy()` : void

Destroys the GUIObject

***

`ChangeProperties(Properties)` : void

Changes the properties of a GUI object

Example using a TextLabel

```lua
local screen = GetPartFromPort(1, "Screen")

local textLabel = screen:CreateGUI("TextLabel", {
  Size = UDim2.new(0, 100, 0, 100);
  Position = UDim2.new(0, 100, 0, 100);
  BackgroundColor3 = Color3.new(1,0,0);
  TextColor3 = Color3.new(1,1,1);
})

textLabel:ChangeProperties({Text = "White text"})
```