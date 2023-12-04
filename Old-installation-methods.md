![](https://runescape.wiki/images/thumb/Jagex_Launcher_icon.png/128px-Jagex_Launcher_icon.png)
# Jagex Launcher Linux
These are old installation methods that are not supported. We recommended using the latest method on main GitHub page for the best results<br>

<details closed>
<summary><h2>Lutris Installation</h1></summary>

### Requirements

* [Flatpak](https://www.flatpak.org/setup)<br>
* [Lutris Flatpak](https://flathub.org/apps/net.lutris.Lutris)<br>
* [Latest Release](https://github.com/TormStorm/jagex-launcher-linux/releases/)<br>

1. Get the requirements from the links above and extract the compressed source code file<br>
2. Open Lutris, click the `+` in the top left corner and select `Install from a local install script`<br>
3. Navigate to the extracted folder, select `jagex-launcher.yml`  and follow the on screen instructions<br>

### Game Clients

The official clients can be played by download them from the Jagex Launcher<br>
All of the officially approved third party clients are automatically installed<br>

### Steam Deck

Switch to desktop mode by pressing steam, power, switch to desktop and then follow the instructions above<br>
Once the installation has completed do the following steps:<br>

1. Install BoilR from the discover store<br>
2. Select `Import Games` and make sure the Jagex Launcher is checked under Lutris<br>
3. Click the import games button on the bottom left and restart steam<br>
4. Rename the Steam entry to `RuneScape` if playing RuneScape or `OSRS` if playing Old School RuneScape<br>
5. Press the steam button, controller settings, browse community layouts and select a controller layout<br>

If you are using RuneLite on the Steam Deck you can import a properties file to set it up automatically<br>

1. Launch RuneLite, open the configuration menu and select the profiles tab<br>
2. Click `import profile` navigate to `$HOME/Games/jagex-launcher` and open `steamdeck-settings.properties`
3. Double-click the imported profile to select it

</details>


<details closed>
<summary> <h2>Manual Installation</h1></summary>

### Requirements

* [Wine](https://www.gloriouseggroll.tv/how-to-get-out-of-wine-dependency-hell)
* [Latest Repo Release](https://github.com/TormStorm/jagex-launcher-linux/releases/)<br>
* WineTricks
* Python3
* Pip

## Jagex Launcher

1. Get the requirements from the links above and extract the compressed file<br>
2. install python3 and pip on your system
3. Copy `installer.py` and `requirements.txt` into the folder where you want to install the Jagex Launcher
4. Open a terminal and run the following commands:<br>
    `python3 -m venv env`<br>
    `python3 -m pip install -r requirements.txt`<br>
    `python3 installer.py`<br>

### Game Clients

The official clients can be played by download them from the Jagex Launcher<br>

To install RuneLite and HDOS do the following steps:
1. Download the Java version of the game clients from their respective websites
2. Create a new folder where you installed the Jagex Launcher called `Games`
3. Inside `Games` create a folder called `RuneLite` or `HDOS`depending on which client you want to use
4. Copy the java files and the `runelite.sh`or `hdos.sh` into their respective folders
5. Create symbolic links in their respective folders with the following commands:<br>
   `ln -s runelite.sh RuneLite.exe`<br>
   `ln -s hdos.sh HDOS.exe`<br>
6. Make the Java files and script files are executable
7. Create a new file for the game client you want to use with the `.reg` extention and the following text. Remember to fill inn installLocation with the path to the client<br>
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
8. Open Windows Registry Editor with the following command: `winetricks regedit`<br>
9. Select registry, Import Registry File.. and import the file you created<br>

## Steam Deck

Switch to desktop mode by pressing steam, power, switch to desktop and then follow the instructions to install the Jagex Launcher above except you install wine from the discover store. Once the installation has completed do the following steps:<br>

1. Install Old School Runescape on Steam, and launch it once to create the prefix
2. Enable hidden files and copy the installation files to following directory: `/home/deck/.local/share/Steam/steamapps/Old School Runescape/bin/win64`<br>
3. Open a terminal and create a symbolic link:
`ln -s JagexLauncher.exe osclient.exe`

### Game clients

1. Navigate to the following directory: `/home/deck/.local/share/Steam/steamapps/Old School Runescape`<br>
2. Follow the instructions above to set up the game clients and the Windows registry keys
3. To open WineTricks and import the registry keys use the following command:<br>
`flatpak run --env=WINEPREFIX="/home/deck/.local/share/Steam/steamapps/compatdata/1343370/pfx" --command=winetricks org.winehq.Wine regedit`<br>

If you are using RuneLite on the Steam Deck you can import a properties file to set it up automatically<br>

1. Launch RuneLite, open the configuration menu and select the profiles tab<br>
2. Click `import profile` navigate to `$HOME/Games/jagex-launcher` and open `steamdeck-settings.properties`
3. Double-click the imported profile to select it

</details>

> [!WARNING]
> I am not affiliated with Jagex and is not responsible for the maintenance and safety of content produced and hosted by third parties. Any use of third-party sites is at your own risk