**The page is WIP.**

This page describes how to update pointer paths using CheatEngine. Steam version of Stellaris is used.

**cpdl** uses memory scanning to get and compare values like current day, current game speed and if the game is paused or not. To get these values it needs to follow a specific pointer path which describes where exactly to look for one or the other value. These pointer paths will be different for different game versions and will require updating as new patches are being rolled out. The detailed step-by-step guide can be found below. It assumes that user has little to no experience with CheatEngine and\or how the data is stored in application's memory.

1. Make sure Steam and any other software that may have anti-cheat detection (Origin, Uplay, etc.) is closed;
2. Launch the game directly from the installation folder;
![Launching the game](https://raw.githubusercontent.com/wiki/serpentskirt/clausewitz-performance-data-logger/images/001_launch.png?v06-04-2019)
3. Start a new game, open up console (` key), execute **3dstats** command and make sure game is paused;
![Setting up the game](https://raw.githubusercontent.com/wiki/serpentskirt/clausewitz-performance-data-logger/images/002_game_setup.png?v06-04-2019)
4. Launch CheatEngine and attach it to Stellaris process;
![Attaching CheatEngine](https://raw.githubusercontent.com/wiki/serpentskirt/clausewitz-performance-data-logger/images/003_attach.png?v06-04-2019)

First the pointer path to days value is found.

5. Do a **First Scan** for **792000** value, scanning for **Exact Value** of **4 Bytes** type;
![Configuring first scan](https://raw.githubusercontent.com/wiki/serpentskirt/clausewitz-performance-data-logger/images/004_days_first_scan.png?v06-04-2019)

**792000** is product of **2200** (unmodded start year) and **360** (12 months each having 30 days). As each day passes, this value is increased by 1. Adjust this value accordingly if current date is not **2200.01.01**.

6. Observe the results;
![First scan results](https://raw.githubusercontent.com/wiki/serpentskirt/clausewitz-performance-data-logger/images/005_days_first_result.png?v06-04-2019)

As there is a lot of stuff in the game's memory, it may very well be that there will be multiple results. In such case, the correct result is narrowed down by changing the value and scanning for this updated value.

7. Unpause the game to advance to the next day and pause the game again;
![Changing the current day](https://raw.githubusercontent.com/wiki/serpentskirt/clausewitz-performance-data-logger/images/006_change_day.png?v06-04-2019)

8. Do a **Next Scan** for **792001** value, scanning for **Exact Value**;
![Configuring next scan](https://raw.githubusercontent.com/wiki/serpentskirt/clausewitz-performance-data-logger/images/007_days_next_scan.png?v06-04-2019)

9. Repeat steps 7-8 until there is only one result left. Double click it to add result's address to the list;
![Days scan final result](https://raw.githubusercontent.com/wiki/serpentskirt/clausewitz-performance-data-logger/images/008_days_final_result.png?v06-04-2019)

10. Double click on the **No description** field in the address list to change its description;
![Changing description](https://raw.githubusercontent.com/wiki/serpentskirt/clausewitz-performance-data-logger/images/009_add_result.png?v06-04-2019)

11. Set description to **days_first_scan**;
![Change Description dialog](https://raw.githubusercontent.com/wiki/serpentskirt/clausewitz-performance-data-logger/images/010_rename_result.png?v06-04-2019)

The memory address which contains the current day value has been identified. However, due to the way how memory is being allocated in applications, this address will be different next time the game is launched. Correct pointer path, on the other hand, will always lead to address with value of interest.