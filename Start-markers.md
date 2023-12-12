AFI has automatic system for creating start position markers for vehicles and squads. This system also supports showing diffrent sides markers to each other, if they are set to friendly.

This system also has BFT.

There is lots of settings at addon options -> `Tun Utilities - Startmakers & BFT`

### For vehicles
Each vehicle needs to have side variable set.

Side needs to be: `west, east, resistance, civilian`

```sqf
_vehicle setVariable ["tunuti_startmarkers_vehicleSide", side, true];
```