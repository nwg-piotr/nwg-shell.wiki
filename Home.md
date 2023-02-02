**How to set up nwg-shell on the Arch Linux sway session in several simple steps**:

_NOTE: last tested with `archlinux-2023.01.01-x86_64.iso`_.

_NOTE: this guide does not cover all the Arch Linux installation and post-installation steps. That's why The Lord gave us [ArchWiki](https://wiki.archlinux.org/)._

## Install Arch Linux

1. [Download](https://archlinux.org/download) Arch Linux ISO, boot from it.
2. Run [guided installation](https://wiki.archlinux.org/title/Archinstall) with `archinstall`.
3. Specify profile -> desktop -> sway.
4. Select audio -> pipewire or pulseaudio.
5. Configure network -> Use NetworkManager.
6. **Reboot** & and login as the user you created.

At this point you may either:

### Trust the simple [installer script](https://github.com/nwg-piotr/nwg-shell/blob/main/install/arch.sh)

```bash
wget https://raw.github.com/nwg-piotr/nwg-shell/main/install/arch.sh && chmod u+x arch.sh && ./arch.sh && rm arch.sh
```

or

### Reboot and take all the steps on your own, modifying what you want

In this case, in the last step you'll need to run the installer with the `-a` argument (instead of `-w`):

```
nwg-shell-installer -a
```

_You may use whatever AUR helper you like, but the Arch update trasy notifier relies on baph. baph is cool, anyway._

7. Type `sway` at the command prompt. You should see the nwg-shell settings window now:

![2022-05-08-005239_screenshot](https://user-images.githubusercontent.com/20579136/167274409-cae5faad-e0a3-4fbf-b144-9f5ae7e79148.png)

8. Review the 'Applications' settings. If you were connected to the web on first run, the latitude and longitude value in the **Night light** settings should reflect your timezone settings. Otherwise you may need to press the 'Calculate Lat/Long' button. Set you keyboard language if it's not `us`. **Remember to press apply**. Enjoy.

_NOTE: You may delete the `waybar` and `dmenu` packages. They come with the default Arch sway session, but nwg-shell doesn't use them._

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