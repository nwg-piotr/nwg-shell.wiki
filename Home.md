**How to set up nwg-shell on minimal Arch Linux install in several simple steps:**

_NOTE: this guide does not cover all the Arch Linux installation and post-installation steps (e.g. [setting the system locale](https://wiki.archlinux.org/title/locale#Setting_the_system_locale) or [creating XDG user directories](https://wiki.archlinux.org/title/XDG_user_directories#Creating_custom_directories)). That's why The Lord gave us [ArchWiki](https://wiki.archlinux.org/)._

## Installation

It's going to take about 30 minutes.

1. [Download](https://archlinux.org/download) Arch Linux ISO, boot from it.
2. Run [guided installation](https://wiki.archlinux.org/title/Archinstall) with `archinstall`. As for July 2022, you may encounter the `archlinux-keyring`-related issue. See [this post](https://www.reddit.com/r/archlinux/comments/wbroq8/archinstall_error_on_updating_keyring/?utm_source=share&utm_medium=web2x&context=3).
3. Specify profile -> desktop -> sway. 
4. Install recommended (or some other) web browser, text editor, file manager (and `nano` in case you hate `vi`), when asked about additional packages to install:
```
chromium mousepad thunar nano
```
5. Select audio -> pipewire or pulseaudio
6. Configure network -> Use NetworkManager
7. Reboot & and login as the user you created.
8. Add yourself to the `video` group, for the brightness control to work:
```
sudo usermod -aG video $USER
```
9. [Set the system locale](https://wiki.archlinux.org/title/locale#Setting_the_system_locale)
10. Install xdg-user-dirs, update:

```
sudo pacman -S xdg-user-dirs
xdg-user-dirs-update
```

11. Create either `~/bin/` or `~/.local/bin/` folder, and [add it to the `$PATH` environment variable globally](https://wiki.archlinux.org/title/environment_variables#Globally), e.g. like this:
- `mkdir ~/bin`
- `sudo nano /etc/profile`, append this to the file content:

```text
if [[ $UID -ge 1000 && -d $HOME/bin && -z $(echo $PATH | grep -o $HOME/bin) ]]
then
    export PATH="${PATH}:$HOME/bin"
fi
```

12. **Reboot**
13. Install `git`, `man-db` and `vi` packages, then set up baph - [Basic AUR Package Helper](https://bitbucket.org/natemaia/baph):
```
sudo pacman -S git man-db vi
git clone https://bitbucket.org/natemaia/baph.git
cd baph
sudo make install
```
_You may use whatever AUR helper you like, but the Arch update notification icon (a preinstalled nwg-panel executor) relies on baph. baph is cool, anyway._

14. Install the nwg-shell [AUR] package. It will pull all the necessary dependencies:
```
baph -inN nwg-shell
```
15. Install configs and style sheets with:
```
nwg-shell-installer -a
```

16. Type `sway` at the command prompt. You should see the nwg-shell settings window now:

![2022-05-08-005239_screenshot](https://user-images.githubusercontent.com/20579136/167274409-cae5faad-e0a3-4fbf-b144-9f5ae7e79148.png)

17. Review the 'Applications' settings. If you were connected to the web on first run, the latitude and longitude value in the **Night light** settings should reflect your timezone settings. Otherwise you may need to press the 'Calculate Lat/Long' button. Set you keyboard language if it's not `us`. **Remember to press apply**. Enjoy.

## Dependencies

Just to let you know. If all above went well, you should already have them installed.

**Arch Linux repositories**

'foot' 
'gnome-themes-extra' 
'grim' 
'jq' 
'libappindicator-gtk3' 
'light' 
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
'nwg-displays' 
'nwg-dock-bin' 
'nwg-drawer-bin'
'nwg-look-bin'
'nwg-menu-bin' 
'nwg-panel' 
'nwg-shell-config' 
'nwg-wrapper' 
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