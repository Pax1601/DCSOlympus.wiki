**This document is in a draft state.**

Key | Value type | Description
---|---|---
alive | numeric | 1=alive, 0=dead.
altitude | float | Altitude of the unit, AGL in feet.
ammo | don't know | Ordinance the plane is carrying.
category | string | One of: "GroundUnit", "Aircraft", "Navy".
flags | object literal | A series of key-value pairs (booleans).
flags.AI_ON | boolean | Don't know.
flags.Born | boolean | Don't know.
flags.Human | boolean | Whether the unit is human-controlled or not.
name | string | The name of the unit model, e.g. "F-14B".