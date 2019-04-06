This page describes how to update pointer paths using CheatEngine. Steam version of Stellaris is used.

cpdl uses memory scanning to get and compare values like current day, current game speed and if the game is paused or not. To get these values it needs to follow a specific pointer path which describes where exactly to look for one or the other value. These pointer paths will be different for different game versions and will require updating as new patches are being rolled out. The detailed step-by-step guide can be found below. It assumes that user has little to no experience with CheatEngine and\or how the data is stored in application's memory.

1. Make sure Steam and any other software that may have anti-cheat detection (Origin, Uplay, etc.) is closed.
2. Launch the game directly from the installation folder.
![Launching the game](https://raw.githubusercontent.com/wiki/serpentskirt/clausewitz-performance-data-logger/images/001_launch.png?v06-04-2019)
3. Start a new game, open up console (` key) and execute 3dstats command.
4. Launch CheatEngine and attach it to Stellaris process.
5. First the pointer path to days value is found. Do a First Scan for the Exact Value of 4 Bytes type, value 792000. 792000 is product of 2200 (unmodded start year) and 360 (12 months each having 30 days).