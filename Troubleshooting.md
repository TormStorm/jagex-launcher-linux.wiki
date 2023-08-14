### Timeout waiting for window to load**<br>
Try to run the installer again as it might have timed out downloading the necessary dependencies<br>

### Exit with return code 256 during installation**<br>
Delete the folder inside `$HOME.var/app/net.lutris.Lutris/data/lutris/runners/wine` and restart the installation<br>

### The Jagex Launcher opens, but the screen is black**<br>
Simply resize the window<br>

### Lutris can't open the file selector**<br>
Run the following command: `systemctl restart --user xdg-desktop-portal`<br>

### The audio is crackling**<br>
Navigate to the following directory: `$HOME/Games/jagex-launcher/drive_c/Program Files (x86)/Jagex Launcher/Games/RuneScape`<br>
Open `runescape.sh` and change the `PULSE_LATENCY_MSEC`

### The Jagex Launcher UI is too small**<br>
Open Lutris, right click the Jagex Launcher and select Configure. Open the runner options tab and select `Enable DPI Scaling`

### The RuneLite UI is too small**<br>
Navigate to the following directory: `$HOME/Games/jagex-launcher/drive_c/Program Files (x86)/Jagex Launcher/Games/RuneLite`<br>
Open `runelite.sh` and add `env GDK_SCALE=2` to the start of the command

### Not using Flatpak**<br>
It is recommended to use flatpak to avoid dependency issues<br>
You can try to get it working by installing wine staging and wine dependencies but your your success will vary