**How to set up nwg-shell on minimal Arch Linux install in several simple steps:**

_NOTE: this guide does not cover all the Arch Linux installation and post-installation steps (e.g. [setting the system locale](https://wiki.archlinux.org/title/locale#Setting_the_system_locale) or [creating XDG user directories](https://wiki.archlinux.org/title/XDG_user_directories#Creating_custom_directories)). That's why The Lord gave us [ArchWiki](https://wiki.archlinux.org/)._

## Installation

1. [Download](https://archlinux.org/download) Arch Linux ISO, boot from it.
2. Run [guided installation](https://wiki.archlinux.org/title/Archinstall) with `archinstall`. Select `1: minimal` pre-programmed profile. Or you may choose `0: desktop` profile and select `sway` as the environment, to speed things up a bit. In any of above cases remember to:
- (optionally) install recommended (or some other) web browser, text editor, file manager (and `nano` in case you hate `vi`), when asked about additional packages to install:
```
chromium mousepad thunar nano
```
- select **NetworkManager** as your network interface
3. Reboot & and login as the user you created.
4. Enable **NetworkManager.service** (on `0: desktop` profile -> `sway` it should be already done for you):
```
systemctl enable NetworkManager.service
systemctl start NetworkManager.service
```
5. Add yourself to the `video` group, for the brightness control to work:
```
sudo usermod -aG video $USER
```
6. Create either `~/bin/` or `~/.local/bin/` folder, and [add it to the `$PATH` environment variable globally](https://wiki.archlinux.org/title/environment_variables#Globally), e.g. like this:
- `mkdir ~/bin`
- `sudo nano /etc/profile`, append this to the file content:

```text
if [[ $UID -ge 1000 && -d $HOME/bin && -z $(echo $PATH | grep -o $HOME/bin) ]]
then
    export PATH="${PATH}:$HOME/bin"
fi
```

7. **Reboot**
8. Install `git`, `man-db` and `vi` packages, then set up baph - [Basic AUR Package Helper](https://bitbucket.org/natemaia/baph):
```
sudo pacman -S git man-db vi
git clone https://bitbucket.org/natemaia/baph.git
cd baph
sudo make install
```
_You may use whatever AUR helper you like, but the Arch update notification icon (a preinstalled nwg-panel executor) relies on baph. baph is cool, anyway._

9. Install the nwg-shell [AUR] package. It will pull all the necessary dependencies:
```
baph -inN nwg-shell
```
10. Install configs and style sheets with:
```
nwg-shell-installer -a
```

11. Reboot, login and type `sway` at the command prompt. You should see the nwg-shell settings window now. 

![nwg-shell-config window](https://raw.githubusercontent.com/nwg-piotr/nwg-shell-resources/master/images/nwg-shell/nwg-shell-config-window.png)

12. Review the settings. Pay attention if the **Terminal**, **File manager** and **Text editor** fields contain proper values. If you were connected to the web on first run, the latitude and longitude value in the **Night light** settings should reflect your timezone settings. Otherwise the will point to `Europe/Warsaw`. Set you keyboard language it's not `us`. **Remember to press apply**. Enjoy.

## Dependencies

Just to let you know. If all above went well, you should already have them all installed.

**Arch Linux repositories**

'foot' 
'gnome-themes-extra' 
'grim' 
'jq' 
'libappindicator-gtk3' 
'light' 
'lxappearance' 
'noto-fonts' 
'pacman-contrib' 
'papirus-icon-theme' 
'playerctl' 
'polkit-gnome' 
'python-geopy' 
'slurp' 
'swappy' 
'sway' 
'swayidle' 
'swaylock' 
'wl-clipboard' 
'xorg-xwayland'

**AUR**

'autotiling' 
'azote' 
'gopsuinfo' 
'nwg-bar-bin' 
'nwg-dock-bin' 
'nwg-drawer-bin' 
'nwg-menu-bin' 
'nwg-panel' 
'nwg-shell-config' 
'nwg-wrapper' 
'python-dasbus' 
'swaync' 
'wdisplays' 
'wlsunset'

**make**

'python-setuptools' 
'python-wheel'

**optional**

'chromium: suggested web browser' 
'mousepad: suggested text editor' 
'thunar: suggested file manager' 
'nano: in case you hate vi'