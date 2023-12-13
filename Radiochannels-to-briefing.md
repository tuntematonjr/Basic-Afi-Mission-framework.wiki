# Radiochannels to briefing
We have automatic system for creating command and signal. 

Defaulty you dont need to change anythig, but there is settings at addon options -> `"Tun Utilities - Radio channels"`. Every option should have tooltip.

Most important setting there is ability to create custom long range channels.

## Disable radiochannel for squad
To disable creation of radiochannels based on squad. 

You can set following variable to `true` on group: `tunuti_radiochannels_skipSquad`

Exaplmes
Put this to groups init field 
```sqf
this setVariable ["tunuti_radiochannels_skipSquad", true];
```

or put this to one of the units init field 
```sqf
(group this) setVariable ["tunuti_radiochannels_skipSquad", true];
```


Also there is toggle button for this at units atributes. You need to toggle it from group leader to have affect. (If this is not precent, mod is not yet updated to include it)