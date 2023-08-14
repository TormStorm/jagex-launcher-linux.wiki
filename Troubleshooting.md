## Common troubleshooting steps

Timeout waiting for window to load
Try to run the installer again as it might have timed out downloading the necessary dependencies

Exit with return code 256 during installation
Delete the folder inside $HOME.var/app/net.lutris.Lutris/data/lutris/runners/wine and restart the installation

The Jagex Launcher opens, but the screen is black
Simply resize the window

Lutris can't open the file selector
Run the following command: systemctl restart --user xdg-desktop-portal

The audio is crackling
Navigate to the following directory: $HOME/Games/jagex-launcher/drive_c/Program Files (x86)/Jagex Launcher/Games/RuneScape
Open runescape.sh and change the PULSE_LATENCY_MSEC

The Jagex Launcher UI is too small
Open Lutris, right click the Jagex Launcher and select Configure. Open the runner options tab and select Enable DPI Scaling

The RuneLite UI is too small
Navigate to the following directory: $HOME/Games/jagex-launcher/drive_c/Program Files (x86)/Jagex Launcher/Games/RuneLite
Open runelite.sh and add env GDK_SCALE=2 to the start of the command

Not using Flatpak
It is recommended to use flatpak to avoid dependency issues
You can try to get it working by installing wine staging[3](https://github.com/TormStorm/jagex-launcher-linux/#user-content-fn-3-96edd231f334ac65cd59de5150a5536e) and wine dependencies[4](https://github.com/TormStorm/jagex-launcher-linux/#user-content-fn-4-96edd231f334ac65cd59de5150a5536e) but your your success will vary