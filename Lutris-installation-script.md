
### Introduction
The Jagex Launcher is installed with a python script that grabs the necessary files directly from Jagex then processes and validates them. It runs with Wine which is a compatibility layer used to run Windows programs in Linux. It also automatically installs all of the officially approved third party clients.

### Installation script breakdown

The installer starts by downloading the necessary files:

- Installer script
- Requirements file
- RuneLite
- Script to run RuneLite
- HDOS
- Script to run HDOS
- Steam Deck settings file for RuneLite

Next it overrides jscript.dll and opens the EULA. After accepting it the script creates a prefix, sets up the registry keys and runs the installer which grabs the Jagex Launcher files then processes and validates them. Lastly the installation script sets up the directories for the officially approved third party clients and puts the scripts in their respective folders and make them executable.