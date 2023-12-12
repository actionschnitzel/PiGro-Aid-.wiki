## Changes Version (BETA)24.0

The overall performance of PiOS Bookworm under Wayland on the Pi4 is poor to say the least. Unfortunately, this also affects PiGro's performance.

- All classes in `main.py` have been moved to logical modules. Further refinement is planned for the future.
- Added support for Raspberry Pi OS Bookworm.
- Added support for Raspberry Pi 5.
- Improved support for Ubuntu.
- MX Linux Support
- Rhino Linux Support
- Supported DEs: PIXEL, XFCE, GNOME, MATE, KDE
- Added: /bin/pigro    
    
:no_entry_sign: Changing the  de/wm theme is disabled on PiOS / not possible without breaking the wm/de

**GUI**
- Added Light/Dark-Mode depending on your theme.
- Removed PiGro-Themes.
- Removed Sudoless-Option (pkexec only).
- Geometry set to 1200x900 (smaller).
- Font-Size 11 (was 12).
- Focus on gsettings.

**Dash**
- New Dashboard.
- Added Window-Manager (wmctrl).
- Removed config.txt (redundant).
- Added Distro-Logo (Ubuntu/Debian/PiOS) with more to come.

**Update**
- Source-List moved to its own Tab.
- Arrangement: Vertical left to right.
- Added Fix Missing.
- Added Fix Broken.
- Removed dpki -i Button.
- Added Install Local .DEB Button with File-Dialog + Gdebi.
- Added Nala support (update, upgrade, fetch).
- Added Flatpak remove unused.
- Added Snap update.

**System**
- Merged: Ubuntu-Sys-Tab and PiOS.Sys-Tab.
- Removed upgrade Kernel Button.
- Removed Xfce4 Autostart Button.

**Look & Feel**
- Flushed all.
- Added New Theme Tool (works on Ubuntu).
- Added Papirus Installer and Color Changer.
- Added Wallpaper Gallery and Chooser.
- Xfce4 Support

**Autostart**
- Flushed All.
- Rewritten UI.
- Fixed Flatpak autostart errors.

**Tasks**
- Nothing new.
- Slight redesign.

**Software**
- Removed One-Click-Tab.
- Added APT Queue install.
- Info-Frame expands on search.
- Software Listbox-Select > SingleClick
- Improved startup time due to new flatpak_cache_file
- Removed libs from Flatpak-List

**Tuning**
- If buttons don't match OS or Pi-Model, they are not clickable.
- Added over_voltage_delta Option.
- Added Swap Resizer.
- Added Preload Installer.




## Changes Version 23.04
- No Flathub screenshot fixed with a more permanent solution
- Spelling errors have been ironed out

## Changes Version 23.03
- No Flathub screenshot fixed


## Changes Version 23.02
- Improved: Theme & Nav Bar Icons
- Improved: Full Ubuntu Support
- Improved: Ubuntu + XFCE4 Support
- Improved: Full DietPi Suppert(Check README.md!)
- Changed: Seperate Frame for CPU, Temp, RAM and HDD usage
- Added: Diagnostics & Recommanded Software to RPI Settings
- Changed: Source.List is displayed in Treeview
- Added: "Show Upgradeble" Button in Update
- Changed: Autostarts are displayed in a Treeview
- Added: Lots of scrollbars to scrollable content
- Added: Icons, Screenshots & Discriptions for APT, Pi-Apps & Flatpak in SOFTWARE
- Added: Brave Browser install script to Nice 2 Have
- PiGro is available als .DEB file this variant will be installed in /opt/
- NEW!: Actionschnitzel APT Repo(Check README.md!)
- Changed: Code impovements, simplifications & and removed redundencies + Bug-Fixes
- Changed: Window size to 1500x900
- Removed: Snap Plug-In 


## Changes Version 23.01

* Added: CPU Live Utilization in %
* Added: RAM Live Utilization in %
* Added: Flatpak counter
* Added: DPKG -i + file picker
* Added: Permission selector SUDO/PKEXEC
* Added: Recommenebded Software
* Added: Gnome Software
* Added: eDuke32 install tutorial
* Added: Ferdium install tutorial
* Added: Gnome Software + Flatpak install tutorial
* Added: GZDOOM install tutorial
* Added: Space Cadet Pinball install tutorial
* Added: Warpinator install tutorial
* Added: Code improvements
* Added: App pictures in Git & More
* Added: Kill process by PID number
* Added: Flatpak install/uninstall Combo/Search-Box
* Added: Pi-App install/uninstall Combo/Search-Box
* Added: Pigro Update Checker for Script/Pi-Apps Install
* Changed: Embedded Terminal is xterm, extern terminal-popups
* is default terminal
* Changed: Version number change (YEAR.REALSE OF THE YEAR/ 23.01)
* Changed: Better theme consistency
* Changed: Transparency disabled due to code conflicts


## Changes Version 9.0.2


- Changed: Massiv code revision
- Changed: Nicer seperator Lines
- Changed: Way cooler switch for sensetive Data
- Changed: Faster app start 
- Changed: Less Terminal popups
- Changed: Align shapes, spacing, and colors.
- Changed: Smaller Logo changes
- Changed: gpiozero module removed from code 
- Added: Shell Info to Dashboard
- Added: Session Info to Dashboard
- Added: Language Info to Dashboard
- Added: Performance Settings Info to Dashboard
- Added: DEB Package Counter Info to Dashboard
- Added: Implemented Repos to Update Tab
- Added: Misspell check for APT installer and uninstaller
- Security:sudo has been replaced by pkexec 






## Changes Version 9.0.1


- Fixed compiz & Gnome-pie installer
- Better access to ppa settings
- Link Tab code improvement


## Changes Version 9.0


#### Theming:
- Light/Dark Mode (matches RPiOS Theme & Linux Mint Dark Theme)
- Moste Icons are taken from Papirus Icon Theme
- Main Frames are replaced with LabelFrames

#### Dashboard:
- Welcome Tab is now Dashboard
- Added: User Name to Dashboard
- Added: MAC Address to Dashboard
- Added: Hide Sensitiv Data Button

#### System Tab:
- System Settings are now categorized 

#### Update Tab:
- Added: dpkg --configure -a button

#### Look & Feel Tab:
- Look Tab is now Look & Feel
- Buttons for Backup, Restore & Restart lxpanel
- Added: Light/Dark Theme option
- Added: Transparacy option

#### Software:
- Changed: Moved all apps from shop that are in the Repo as instant installer to Software tab

#### Git & More:
- Added: New Tab Git & More
- This tab containes stuff from github ore else where

#### PiG-Grow:
- Is now About
     
#### Removed: 
- Backgrounds, Pi-Cam Tab


## Changes Version 8.5.3

- Cancel button on APT Fast Installer
- Throbber color >#333333
- ADDED: linuxcommandlibrary.com to LINKS


## Changes Version 8.5.2

- Added: Process Viewer / Killer
- Changed: Slight design changes


## Changes Version 8.5.1

- ADDED: More [ask: yes/no/cancel popups] for critikal options
- ADDED: Disk space usage on Welcome tab
- ADDED: Autostart tab
- ADDED: Change Wallpaper for PIXEL Desktop
- CHANGED: straighter visual appearance
- CHANGED: .list,.conf files moved to ~/.pigro
- CHANGED: Removed Splash Screen
- FIXED: #arm_freq=800 bug on Tuning Display fixed


## Changes Version 8.5

- Ubuntu arm64 support
- UI improvements
- Tuning Expert Mode
- PyPiCam Go integration Github


## Changes Version 8.0

- Changed code Structure to Classes

- Live Stats in System Tab
Added IP-Address
Added PI Model

- Tuning Tab shows now current OverClocking

- Links:
Added Ubuntu
Added Pop_OS
Added RPI OS 64 Bit

- System Tab icon changed