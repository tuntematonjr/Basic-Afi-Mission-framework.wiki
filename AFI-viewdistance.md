To limit player max view distance, set this variable for clients (no need for setting it for server).

You can put this in `initPlayerLocal.sqf`

```sqf
afi_viewdistance_max  = 1000; // Set maximum view distance (default: 12000)
```