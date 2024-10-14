![](https://runescape.wiki/images/thumb/Jagex_Launcher_icon.png/128px-Jagex_Launcher_icon.png)
# Jagex Launcher Linux
> [!NOTE]  
> These are old installation methods that are no longer being updated  
> We recommended using one of the latest methods on main GitHub page for the best results  

## Manual Installation

### Requirements

* [Wine](https://www.gloriouseggroll.tv/how-to-get-out-of-wine-dependency-hell)
* [Latest Repo Release](https://github.com/TormStorm/jagex-launcher-linux/releases/)<br>
* WineTricks
* Python3
* Pip

### Jagex Launcher

Get the requirements from the links above and extract the compressed file  
install python3 and pip on your system  
Copy `installer.py` and `requirements.txt` into the folder where you want to install the Jagex Launcher  
Open a terminal and run the following commands:  
    `python3 -m venv env`  
    `source env/bin/activate`   
    `python3 -m pip install -r requirements.txt`  
    `python3 installer.py`  

### Game Clients

The official clients can be played by download them from the Jagex Launcher  

To install RuneLite and HDOS do the following steps:  
Download the Java version of the game clients from their respective websites  
Create a new folder where you installed the Jagex Launcher called `Games`  
Inside `Games` create a folder called `RuneLite` or `HDOS`depending on which client you want to use  
Copy the java files and the `runelite.sh`or `hdos.sh` into their respective folders  
Create symbolic links in their respective folders with the following commands:  
   `ln -s runelite.sh RuneLite.exe`  
   `ln -s hdos.sh HDOS.exe`  
Make the Java files and script files are executable  
Create a new file for the game client you want to use with the `.reg` extention and the following text. Remember to fill inn installLocation with the path to the client  
```
Windows Registry Editor Version 5.00
[HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Uninstall\RuneLite Launcher_is1]
"InstallLocation"=""
```

```
Windows Registry Editor Version 5.00
[HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Uninstall\HDOS Launcher_is1]
"InstallLocation"=""
```
Open Windows Registry Editor with the following command: `winetricks regedit`  
Select registry, Import Registry File.. and import the file you created  

### Steam Deck

Switch to desktop mode by pressing steam, power, switch to desktop and then follow the instructions to install the Jagex Launcher above except you install wine from the discover store. Once the installation has completed do the following steps:  

Install Old School Runescape on Steam, and launch it once to create the prefix  
Enable hidden files and copy the installation files to following directory: `/home/deck/.local/share/Steam/steamapps/Old School Runescape/bin/win64`  
Open a terminal and create a symbolic link: `ln -s JagexLauncher.exe osclient.exe`  

#### Game clients

Navigate to the following directory: `/home/deck/.local/share/Steam/steamapps/Old School Runescape`  
Follow the instructions above to set up the game clients and the Windows registry keys  
To open WineTricks and import the registry keys use the following command:  
`flatpak run --env=WINEPREFIX="/home/deck/.local/share/Steam/steamapps/compatdata/1343370/pfx" --command=winetricks org.winehq.Wine regedit`  

If you are using RuneLite on the Steam Deck you can import a properties file to set it up automatically  

Launch RuneLite, open the configuration menu and select the profiles tab  
Click `import profile` navigate to `$HOME/Games/jagex-launcher` and open `steamdeck-settings.properties`  
Double-click the imported profile to select it

## Lutris Installation ![GitHub all releases](https://img.shields.io/github/downloads/TormStorm/jagex-launcher-linux/total)

### Requirements

* [Flatpak](https://www.flatpak.org/setup)  
* [Lutris Flatpak](https://flathub.org/apps/net.lutris.Lutris)  
* [Latest Release](https://github.com/TormStorm/jagex-launcher-linux/releases/)  

1. Get the requirements from the links above and extract the compressed source code file  
2. Open Lutris, click the `+` in the top left corner and select `Install from a local install script`  
3. Navigate to the extracted folder, select `jagex-launcher.yml`  and follow the on screen instructions  

### Game Clients

The official clients can be played by download them from the Jagex Launcher  
All of the officially approved third party clients are automatically installed  

### Steam Deck

Switch to the desktop and open the application menu. Right click the Jagex Launcher and select add to Steam  
Switch back to Gaming Mode, your new shortcut should now be in your library under Non-Steam  
Rename the Steam entry to RuneScape if playing RuneScape or OSRS if playing Old School RuneScape  
You can configure your controls by going into the game's controller settings and browse community layouts  

If you are using RuneLite on the Steam Deck you can import a properties file to set it up automatically  

Launch RuneLite, open the configuration menu and select the profiles tab  
Click `import profile` navigate to `$HOME/Games/jagex-launcher` and open `steamdeck-settings.properties`  
Double-click the imported profile to select it  

> [!WARNING]
> I am not affiliated with Jagex and is not responsible for the maintenance and safety of content produced and hosted by third parties. Any use of third-party sites is at your own risk