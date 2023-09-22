### Timeout waiting for window to load
Try to run the installer again as it might have timed out downloading the necessary dependencies<br>

### Exit with return code 256 during installation
Delete the folder inside `$HOME/.var/app/net.lutris.Lutris/data/lutris/runners/wine` and restart the installation<br>

### The Jagex Launcher opens, but the screen is black
Try to resize the window<br>

### Lutris can't open the file selector
Run the following command: `systemctl restart --user xdg-desktop-portal`

### The audio is crackling
Navigate to the following directory: `$HOME/Games/jagex-launcher/drive_c/Program Files (x86)/Jagex Launcher/Games/RuneScape`<br>
Open `runescape.sh` and change the `PULSE_LATENCY_MSEC`

### The Jagex Launcher UI is too small
Open Lutris, right click the Jagex Launcher and select Configure. Open the runner options tab and select `Enable DPI Scaling`

### The RuneLite UI is too small
Navigate to the following directory: `$HOME/Games/jagex-launcher/drive_c/Program Files (x86)/Jagex Launcher/Games/RuneLite`<br>
Open `runelite.sh` and add `env GDK_SCALE=2` to the start of the command

### Jagex Launcher doesn't start (D-Bus error: Could not call method 'RegisterGame' on 'org.freedesktop.portal.Desktop': Did not receive a reply)
Right click Jagex Launcher -> Configure -> System Options<br>
Disable "Enable Feral GameMode"

### Not using Flatpak
It is recommended to use flatpak to avoid dependency issues<br>
You can try to get it working by installing [wine staging](https://wiki.winehq.org/Download) and [wine dependencies](https://github.com/lutris/docs/blob/master/WineDependencies.md) but the results will vary