
PolyRCL - Version 1.1
=====================

## Table of Contents
	Setting up PolyRCL
	Creating a New Gun
	Known Bugs
	Changelog
	Credits

### SETTING UP POLYRCL
1. Import the model
2. Unlink and ungroup the model
3. Place the following objects in the respective areas:
	RCL 						-> PlayerDefaults/Inventory
	PolyRCLGUI 			-> PlayerGUI
	PolyRCLShootNE 	-> ScriptService
	PolyRCLServer		-> Script Service
	Readme					-> Can be deleted (unless you want to look at it later)
4. Enjoy PolyRCL!

### CREATING A NEW GUN
Weapon creation in PolyRCL was made as streamlined as possible (I think) however, due to Polytoria's
questionable scripting practices, we are stuck with the LinkedScript system, causing many headaches
during developent, and usage testing.
Please follow this guide carefully, especially the portions considering scripts, as to not make bugs.
1. Duplicate the existing RCL gun
2. Copy the contents of RCL2/PolyRCLGunClient
3. Delete PolyRCLGunClient
4. Create a new ClientScript named PolyRCLGunClient (IT HAS TO BE NAMED THE EXACT SAME)
5. Paste the contents from the old script into the new script
6. Edit the existing model RCL Gun Model
7. Place the "barrel" part at the end of the barrel of your new gun
8. Edit the variables in /Variables to alter the gun's behavior
9. Edit the sound IDs of the sounds in /Sounds to alter the gun's noises
10. Enjoy your new gun!

### KNOWN BUGS
Gun can hit player/itself
Latency can cause high innacuracy
Rays will hit EVERYTHING that has CanCollide true
add more to list later

### CHANGELOG
Added support for sounds (firing, firing while empty, reloading, equipping and unequipping)
Cleaned everything up
More stuff

### Credits
PolyRCL is HEAVILY based off of the RCL gun system created by owen0202 and SilentSwords for the
Roblox Clan League.

Programming done by setyaa (Oreosforlife404/setyaatwo)

