
<img src="https://github.com/actionschnitzel/tingsandstuff/blob/main/9/Bildschirmfoto_2022-11-09_18-17-13.png" data-canonical-src="https://gyazo.com/eb5c5741b6a9a16c692170a41a49c858.png" width="700" height="500" />
    
    
     
Every time pigro starts it searches for the current apt cache and the installed apt packages and pi apps.
APT and Pi-Apps  have combo boxes where you can select and install a package.
The combo boxes also has a search function.

Snap and Flatpack don't have a combo box because I haven't found a good way to extract a list of available packs anywhere. If that's even possible.

**How do I use the Fast Installer?**

For APT, Pi-Apps, and Snap, all you have to do is enter the package name and click INSTALL.

The installation command for flatpaks looks like this:

**"flatpak install flathub org.mozilla.firefox"**

The Fast Installer only needs:
**"org.mozilla.firefox"**

    
    

# How to install Snap and Flatpak support :

## Snap:
```
sudo apt update
sudo apt install snapd
```
```
sudo reboot
```
```
sudo snap install core
```
https://snapcraft.io/docs/installing-snap-on-raspbian

## Flatpak/Flathub:
```
sudo apt install flatpak
```
```
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```
https://flatpak.org/setup/Raspberry%20Pi%20OS
