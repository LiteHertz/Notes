# OS-Setup note file

## All systems

### Install

- QCAD
- Spotify
- Vscode (VSCodium)
- AI
- Brave
- Samsung Flow
- MyIpHide
- GitHub Desktop
- TeamViewer
- Tailscale
- 7-Zip
- Sublime text
- Handbrake
- Anki
- Raycast
- Logi options +
- Typst

### Install (Optional)

- Terminator.exe (RS232)
- Samsung notes
- CrystalDiskInfo
- CrystalDiskMark
- Docker Desktop
- Facebook (Messenger)
- Kleopatra (Gpg4Win)
- FileZilla
- VirtualBox
- VLC
- Sonic Pi
- Python
- Zotero
- SyncThing
- Camera utilities (Canon or Sony)
- Wireshark
- OBS Studio
- Camo
- Hex viewer tool
- Diff checker
- qBit

### Change

- Set Wallpapers to those of OS DATA Folder
- Set date to ISO 8601 format

---

## Windows

### Install (Windows)

- PowerToys
- Devtoys
- [AutoHotkey](https://www.autohotkey.com/download/ahk-v2.exe) ([AutoHotkey.ahk](Windows%2011/AutoHotkey.ahk))
- [WindHawk](https://ramensoftware.com/downloads/windhawk_setup.exe)

### Change (Windows)

- Install [MacOS cursors by antiden](https://github.com/antiden/macOS-cursors-for-Windows), [Direct link](https://github.com/antiden/macOS-cursors-for-Windows/archive/refs/heads/main.zip)
- Turn on clipboard history (Win + V)
    (Settings -> Personalisation)
- Turn on transparency effects
- Set accent color to automatic
- Turn on show accent color on title bars and windows borders
- Setup lock screen settings
- Setup window snap (Settings -> System -> Multi-tasking -> SnapWindows -> Snap windows On, all the rest off)
- Setup Start
- Setup AutoHotKey
    > Win + R
    >
    > `shell:startup`
    >
    > Enter
    >
    > Right click -> New -> Shortcut
    >
    > Browse to `Windows 11\AutoHotkey.ahk` script file.

- Run [CTT Tool](https://christitus.com/windows-tool/)  
Command : `iwr -useb https://christitus.com/win | iex`  
Tweaks : Standard
    > Remove widgets
    > Brave debloat
    > Disable copilot
    > Remove Microsoft Edge
    > Remove Xbox and Gaming components
Config :
    > NFS
    > Windows Sandbon
    > WSL

- Turn off narator shortcut (Settings &rarr; Accessibility &rarr; Narrator)
- Turn off sticky keys shortcut (Settings &rarr; Accessibility &rarr; Keyboard)
- Show battery percentage
- Disable Windows Search (Win + r, `services.msc` (as admin (ctrl + shift + enter)), Windows Search, right click, stop, right click, properties, startup, diable)
- Stop 400ms delay (Win + r, `regedit`, `Computer\HKEY_CURRENT_USER\Control Panel\Desktop`, `MenuShowDelay` &rarr; 0)
- [USB driver linksys WUSB](https://oemdrivers.com/network-linksys-wusb6100m-ac600-wi-fi-usb-adapter)
- [Controller annoyance](https://github.com/AveYo/Gaming/blob/main/ms-gamebar-annoyance.bat)

---

## Linux

### Change (Linux)

- Setup .bashrc file
- Install neofetch (for .bashrc)

## MacOS

### Change (MacOS)

- Mos : Activate start a login, disable keys and smooth scrolling
- Alttab : set command + tab shorcut and deactivate capture windows in the background

### Install (MacOS)

- [Mos](https://mos.caldis.me/) `brew install --cask mos`
- Alttab
- SwiftQuit
- iTerm2
- Amphetamine
- Onyx
- Raycast
- Rectangle
- Neardrop
- OmniDiskSweeper
- Whisky
- Eject SSD and UTM
