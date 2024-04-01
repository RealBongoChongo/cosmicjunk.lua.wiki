# PowerStorage
### Inherited from [BaseType](https://github.com/RealBongoChongo/cosmicjunk.lua/wiki/BaseType)

The base class for PowerCells and Batteries

## Properties

## Methods

`GetPower() : Object`

Gathers the power stats from the part

Example from getting power stats from a powercell:

```lua
local powercell = GetPartFromPort(1, "PowerCell")

print(powercell:GetPower())
>>> { ["Power"] = 1; ["MaxPower"] = 50000; }
```