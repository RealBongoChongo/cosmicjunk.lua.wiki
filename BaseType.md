# BaseType

The base class for every part

## Properties

## Methods

`GetConfigurations() : Objects`

Gathers the configurations for the part

Example from getting a configuration from a light:

```lua
local light = GetPartFromPort(1, "Light")

print(light:GetConfigurations())
>>> { ["Brightness"] = 1; ["Range"] = 16; }
```

***

`SetConfiguration(Attribute, NewValue) : void`

Sets a configuration for a part

Example:

```lua
local light = GetPartFromPort(1, "Light")

light:SetConfiguration("Range", 60)
```