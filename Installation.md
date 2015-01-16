There's mainly 5 steps of installation to get ProjectXV4 running.

Resources:
DMD: http://dlang.org/download.html

Compiling D on Windows: http://dlang.org/dmd-windows.html

Compiling D on Linux: http://dlang.org/dmd-linux.html

Compiling D on FreeBSD: http://dlang.org/dmd-freebsd.html

Compiling D on OSX: http://dlang.org/dmd-osx.html

1. Download the source
2. Download the database
3. Compiling the auth server
4. Compiling the game server
5. Running the server

# Downloading the source
Use the GitHub repo to download the latest version of the source. The "dsrc" folder is the compatible source with dmd. The "src" folder is the compatible source with easyd. Please view the wikipage for easyd and how to compile the source using that. easyd implements some features that helps debugging at runtime without a debugger, like reporting certain areas that has been executed or not, variable values etc.

# Download the database
The latest version of the database can be found here. (Always compatible with older versions.)
http://www.mediafire.com/download/y88s5g42x05b6xs/database_5.zip
If you really want an older version of the database please check back later as there will be a history page.

# Compiling the auth server
To compile the auth server pass this to dmd (For other compilers please use this as a reference.)
http://pastebin.com/LtYH7vVp (Exclude the Project Lines: x)

# Compiling the game server
To compile the game server pass this to dmd (For other compilers please use this as a reference.)
http://pastebin.com/CzmsEWv0 (Exclude the Project Lines: x)

# Running the server
First of all make sure the IP matches. Go to your database both in auth & game and open settings.ini edit the IP to match your IP address. Do not change the port unless you know what you're doing. Now in your auth database open servers.ini Each entry represents one of the servers displayed at the login screen. The syntax is SERVER_NAME=IP:PORT The IP and PORT values has to match an existing game server running on that address. The SERVER_NAME has to match an actual Conquer server.

Once the IP has been edited recompile the server and run ProjectX_Auth.exe and ProjectX_Game.exe

## Congratulations, ProjectX V4 is now running and playable.

Note: It's not necessary to compile both the auth and game server if only one of them has been modified.

If the auth folder has been modified, compile the auth server only, if the game folder or dinymaps folder has been modified compile the game server only. However if the shared folder has been modified, compile both.

Note: To compile the test folder pass this to dmd http://pastebin.com/MZiWvWww