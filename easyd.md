(easyd.exe may have another extension on other platforms)

It's simple to compile ProjectX V4 using easyd. Simply put the src folder from the GitHub repo in the same folder as the compiled easyd.exe along with 2 folders named "cmpl" and "dsrc". "dsrc" is only necessary if the dsource setting is enabled. The next step is the settings files. All settings files has to be placed in the same folder as easyd.exe. To compile the project simply drag the settings file into easyd.exe and it will compile the whole project. This is simple because you don't have to worry about paths etc.

There is an extension to easyd which enables a report feature. The report feature can report certain things at runtime such as variable values and certain areas of functions reached etc. It provides a simple interface for doing such things. The feature can be enabled and disabled using the "report" setting. All report related code is not compiled with the d source into the dsrc folder which enables you to compile your source with reports and still distribute it to dmd with no problems.

authsettings.ini
http://pastebin.com/4Y8SAEYR

gamesettings.ini
http://pastebin.com/V8ZRVa4J

easy.d (Compile this with dmd using "dmd easy.d -m32 -ofeasyd.exe")
http://pastebin.com/90jLciEB

Report examples:
http://pastebin.com/bNU0sx4a

Abstract switch examples:
https://github.com/BaussProjects/ProjectXV4/blob/master/src/game/packets/packethandler.d