AFI has automatic system to compile each units loadout to briefing tab.
This is automatic for all groups, what has playable slots in it.

For vehicles, you need to define following variable for it:
```sqf
this setVariable ["AFI_vehicle_gear", "side"]; // Side must be string: "east", "west" , "guer" or "civ"
```



To disable this system, put following line to init.sqf 
```sqf
AFI_gear_allGroups = false;
```
![20231213181426_1](https://github.com/tuntematonjr/Basic-Afi-Mission-framework/assets/15962001/5b45ce85-2c8e-41fe-a284-149f9099e4a0)
