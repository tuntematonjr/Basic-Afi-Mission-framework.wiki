AFI has a JIP system that locks each slot for the first player who has it when the mission moves to the briefing screen. So if someone disconnects, nobody can "steal" their slot.

If someone is late, all remaining free slots will be open for a safe start + 5 minutes. After that, new players can't JIP.

During the mission, if a player disconnects, the unit lies down, and if it does not take damage, the player can JIP and resume from that position with the same gear.

To disable this, put following line at init.sqf and make sure it is run for everyone.

`afi_jip_enabled = false;`