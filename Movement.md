## Usage

Adjusts the sprite state

    spritebehave 0x<Map Object ID> 0x[Behaviour Type]

## Parameters

* ```Map Object ID``` The instance ID of the object, as stated as ```No``` right under the Event-type select box
* ```Behaviour Type``` The new behaviour, see the table below for specific values

|ID|Description|
|---|---|
|0x0|Face Down|
|0x1|Face Up|
|0x2|Face Left|
|0x3|Face Right|
|0x8|Step Down (Normal)|
|0x9|Step Up (Normal)|
|0xA|Step Left (Normal)|
|0xB|Step Right (Normal)|
|0x13|Delay4|
|0x15|Slide Down|
|0x16|Slide Up|
|0x17|Slide Left|
|0x18|Slide Right|
|0x25|Step on the Spot Down (Fastest)|
|0x26|Step on the Spot Up (Fastest)|
|0x27|Step on the Spot Left (Fastest)|
|0x28|Step on the Spot Right (Fastest)|
|0x46|Jump in Place (Facing Down)|
|0x47|Jump in Place (Facing Up)|
|0x48|Jump in Place (Facing Left)|
|0x49|Jump in Place (Facing Right)|
|0xFE|End of Movements|