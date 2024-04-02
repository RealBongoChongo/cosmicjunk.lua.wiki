# PowerSensor
### Inherited from [BaseType](https://github.com/RealBongoChongo/cosmicjunk.lua/wiki/BaseType)

***

The base class for all power sensors

## Properties

## Methods

`GetReading()` : number

Gets the power reading from the power sensor

Example:

```lua
local powerSensor = GetPartFromPort(1, "PowerSensor")

print(powerSensor:GetReading())
>>> 449.10000000000000003
```