Welcome to the EDGE-Classic wiki! Here you can find information on running the game, as well as documents on the COAL, DDF, and RTS systems that EDGE-Classic uses to leverage its advanced features.

## Running EDGE-Classic

Assuming that you don't have a graphical launcher (such as [Doom P.A.L](http://firstgen.no-ip.com/doompal/about.htm), by our very own Lobo), the most basic invocation of EDGE-Classic from the command line is:

`edge-classic.exe -iwad path/to/game/iwad`

Where the iwad file is DOOM.WAD, DOOM2.WAD, or any other IWAD supported by EDGE-Classic. If you want to run mods or additional maps,  
specify those with the `-file` parameter, like so:

`edge-classic.exe -iwad /path/to/game/iwad -file /path/to/pwad`

## Status of Currently Supported Games
* Full Support (Can be completed, all gameplay features present, minor or no bugs):
  * Doom 1/The Ultimate Doom/Freedoom Phase 1
  * Doom 2/Freedoom Phase 2
  * Final Doom
  * HacX version 1.2
  * Harmony

* Partial Support (Can be completed, some gameplay features that don't impact completion altered or not present yet, some bugs):
  * Heretic/Blasphemer (Inventory system implemented, but all item effects still need testing)
  * REKKR (Must be loaded as a PWAD for The Ultimate Doom/Freedoom Phase 1; seems to work fine but more testing is needed to see if there are issues)


