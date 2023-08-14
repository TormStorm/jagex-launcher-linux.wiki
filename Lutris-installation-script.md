
### Introduction
The Jagex Launcher is installed using Wine which is a compatibility layer used to run Windows programs in Linux, the game clients still run natively so it shouldn't affect performance. The Jagex Launcher needs .NET framework and uses an embedded web browser (CEF) to install so you might need Firefox 51.0 (This will most likely change in the future) You also need to override jscript.dll to native in order to get the installer to run and create windows registry keys for RuneLite and RuneScape to be able to launcher them.

### Installation script breakdown

The installer starts by downloading the necessary files:

- Jagex Launcher installer
- RuneLite appimage
- Script to run RuneLite
- Script to run RuneScape
- Steamdeck configuration file for RuneLite
- Wine implementation of Internet Explorer
- Wine implementation of internet Explorer 32 bit

The installer creates a prefix, installs lutris-GE-Proton and creates the registry keys for RuneLite and RuneScape.<br>
Next the installer starts overriding jscript.dll and runs in the background to monitor the install directory size. This is because the gui window freezes normally and does not allow users to close it. If the installation directory is over 200M the installer is likely done and kills the process.<br>
Lastly the installation script set up the directories for the different game clients and puts the scripts in their respective folders.