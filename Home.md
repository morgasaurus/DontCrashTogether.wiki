### Introduction

DontCrashTogether is a windows application for backing up and restoring worlds in the video game Don't Starve Together.

### Getting Started

First be sure that you have installed the video game Don't Starve Together and hosted at least one world in order to generate save data.  Then when you first run DontCrashTogether, the program should automatically detect the world save directory.  If it does not, then go to options > settings and set the world save directory which is usually CurrentUsersDocumentsFolder\Klei\DoNotStarveTogether.  The program will parse the world data which may take a few seconds.

Now inside the main program window you should see a list of worlds with entries that look like [1, 0123456789ABCDEF: My World - 12-31-2015 11:59 PM].  The first number is the slot number, the second 16-digit code is the session ID, after that is the world name and finally the date and time the world was last saved.  Some of the entries may look like [5, Empty Slot] which means there is no world saved to that slot.

To backup a world, select a non-empty world slot, then select World > Backup Selected Slot on the menu.  The world will be saved as an XML file, and the default name chosen for the world will be based on the world name, session ID, and date time of the last save.

In order to restore a world, you must first open it.  Select World > Open World From Backup on the menu, then open an XML file corresponding to a saved world.  Now you should see the slot data for the world under the Current Open World in the main program window.  Verify that this is the world you wish to restore.  Now under the World List, highlight the world slot you wish to restore to, then select World > Restore To Selected Slot.  If all goes well, your world should be restored to the state it was in when you backed it up.

There is a caveat to restoring worlds.  Two worlds with the same session ID may not occupy two different world slots (you may have seen this error).  This means that you cannot restore a world to a different slot unless the original world was deleted.  This is because of a limitation based on how the world data is saved on the host and client computers.  For example, if the program allowed you to backup to a different slot with a different session ID, then you tried to host the world and have players connect to it who were connected to it before, then there would be a problem because those players expect the world to have the old session ID.

Another known side effect of restoring worlds has to do with map data of connected players.  If you play as the host, then your map data will be correctly restored to the state it was in when the world was backed up.  However, the map data of other connected players will not be correctly restored because it is saved on their computer.  This means revealed areas of the map and objects on the map will not be properly "rolled back" to the state at backup for those players.  There is no fix for this because it would require all connected players to backup their client data at the same time that you backup the world.  