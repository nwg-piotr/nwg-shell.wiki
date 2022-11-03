**How to set up nwg-shell on minimal Arch Linux install in several simple steps**:

_NOTE: last tested with `archlinux-2022.10.01-x86_64.iso`_

_NOTE: this guide does not cover all the Arch Linux installation and post-installation steps. That's why The Lord gave us [ArchWiki](https://wiki.archlinux.org/)._

## Installation

It's going to take 25 minutes.

1. [Download](https://archlinux.org/download) Arch Linux ISO, boot from it.
2. Run [guided installation](https://wiki.archlinux.org/title/Archinstall) with `archinstall`.
3. Specify profile -> desktop -> sway. _NOTE: probably any other profile will do the job, but for instance the i3 session comes with the lidhtdm display manager, that does not work with sway._
4. Select audio -> pipewire or pulseaudio.
5. Configure network -> Use NetworkManager.
6. Install recommended (or some other) web browser, text editor, file manager (and `nano` in case you hate `vi`).

```
chromium mousepad thunar nano
```

7. **Reboot** & and login as the user you created.
8. Add yourself to the `video` group, for the brightness control to work:

```
sudo usermod -aG video $USER
```

9. Install xdg-user-dirs, update:

```
sudo pacman -S xdg-user-dirs
xdg-user-dirs-update
```

10. **Reboot**
11. Install `git`, `man-db` and `vi` packages, then set up baph - [Basic AUR Package Helper](https://bitbucket.org/natemaia/baph):
```
sudo pacman -S git man-db vi
git clone https://bitbucket.org/natemaia/baph.git
cd baph
sudo make install
```
_You may use whatever AUR helper you like, but the Arch update notification icon (a preinstalled nwg-panel executor) relies on baph. baph is cool, anyway._

12. Install the nwg-shell [AUR] package. It will pull all the necessary dependencies:
```
baph -inN nwg-shell
```
13. Install configs and style sheets with:
```
nwg-shell-installer -a
```

14. Type `sway` at the command prompt. You should see the nwg-shell settings window now:

![2022-05-08-005239_screenshot](https://user-images.githubusercontent.com/20579136/167274409-cae5faad-e0a3-4fbf-b144-9f5ae7e79148.png)

15. Review the 'Applications' settings. If you were connected to the web on first run, the latitude and longitude value in the **Night light** settings should reflect your timezone settings. Otherwise you may need to press the 'Calculate Lat/Long' button. Set you keyboard language if it's not `us`. **Remember to press apply**. Enjoy.

## Dependencies

Just to let you know. If all above went well, you should already have them installed.

**Arch Linux repositories**

'foot' 
'gnome-themes-extra' 
'grim' 
'jq' 
'libappindicator-gtk3' 
'light' 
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

'azote' 
'gopsuinfo' 
'nwg-bar-bin'
'nwg-displays' 
'nwg-dock-bin' 
'nwg-drawer-bin'
'nwg-look-bin'
'nwg-menu-bin' 
'nwg-panel' 
'nwg-shell-config' 
'python-dasbus' 
'swaync' 
'wlsunset'

**make**

'python-setuptools' 
'python-wheel'

**optional**

'chromium: suggested web browser' 
'mousepad: suggested text editor' 
'thunar: suggested file manager' 
'nano: in case you hate vi'

_NOTE: To speed up updates, you may want to keep `go` and `python-wheel` build dependencies installed on your system._