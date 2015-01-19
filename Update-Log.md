Here is a complete list of updates done to ProjectX V4
## TODO
* Documentation
* NPCs (info, spawn, dialogues)
* Shops (item buy+sell)
* Warehouse
* Thread-safe random
* Mobs (info,spawn, movement, targetting)
* Battle (attack handler, physical, magic, range)
* Guilds
* Time checks
* Commands

### Bugs known
* N/A

### 01-19-2015 (Not yet pushed to the git)
* Fixed item drops yet again (There was a bug with the remove time etc.)
* Fixed the screen system again (clearSpawn() was bugged)
* Added basic whisper implementation
* Fixed the createSpawn() for players to display items
* Fixed minor bugs
* Fixed multi login
* Added player permissions
* Implemented more parallele & "LINQ" programming.
* Added Portals

### 01-17-2015
* Implement parallele programming
* Implemented usage of filter
* Removed unecessary synchronized scopes
* Rewrote threading.task.d
* Fixed item drops
* Fixed the screen system
* Optimized some systems
* Finished equipments

### 01-16-2015
* Started to implement item drop (Unfinished...)
* Wrote a new "compiler" for more information view Installation and/or easyd here in the wiki
* Restructured the source to be compatible with dmd and easyd.

### 01-15-2015
* Change direction + action
* Restructured the source (src, examples and test folders has been added)
* Equipments added
* Item usage handling added
* Basic stats and hp calculations added
* Fixed bugs and optimized codes
* Added a task system which executes a task afer a specific amount of time on the task thread.

### 01-14-2015
* Added documentation to missing code
* Optimized features such as sockets, threading, scope variables etc.
* Fixed bugs
* Added dmaps
* Added settings file
* Added a server map to match addresses with names

### 01-13-2015
* Added base items
* Added inventory