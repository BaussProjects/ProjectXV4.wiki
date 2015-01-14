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
Use the GitHub repo to download the latest version of the source.

# Download the database
The latest version of the database can be found here. (Always compatible with older versions.)
http://www.mediafire.com/download/v9boe9vbjuo9vi7/database+3.zip
If you really want an older version of the database please check back later as there will be a history page.

# Compiling the auth server
To compile the auth server pass this to dmd (For other compilers please use this as a reference.)
http://pastebin.com/cUSxuVzL (Exclude the Project Lines: x)

# Compiling the game server
To compile the game server pass this to dmd (For other compilers please use this as a reference.)
http://pastebin.com/54tWARij (Exclude the Project Lines: x)

# Running the server
First of all make sure the IP matches (Open main.d in the auth folder and main.d in the game folder.)
The IP can be edited in the run() function call. Do not edit the port unless you know what you're doing as it uses the standard ports for Conquer Online.

Once the IP has been edited recompile the server.

## Congratulations, ProjectX V4 is now running and playable.

Note: It's not necessary to compile both the auth and game server if only one of them has been modified.

If the auth folder has been modified, compile the auth server only, if the game folder or dinymaps folder has been modified compile the game server only. However if the shared folder has been modified, compile both.