# nwg-shell-config 0.3.7 (2022.07.12)

Added Idle & Locks screen configuration tab. You may use either `swaylock` or `gtklock` as the locker and either local or Unsplash random images as the background. Of course you may also opt-out, by unchecking the "Use these settings" box and leave everything the old way.

![image](https://user-images.githubusercontent.com/20579136/178376627-aad63b58-3405-4046-abe7-f919662d90fe.png)

**Hint**: use the `nwg-lock` command system-wide (well, wlroots only) to lock screen with the locker and background defined in this tab.

## Current users note

Please **remove 'swayidle'** from your `~/.config/sway/config` file! On fresh installations it'll be already done.

```text
### Idle configuration
exec swayidle -w \
    timeout 3000 'swaylock -f -c 212121' \
    timeout 3300 'swaymsg "output * dpms off"' \
    resume 'swaymsg "output * dpms on"' \
    before-sleep 'swaylock -f -c 212121'
# This will lock your screen after 3000 seconds of inactivity, then turn off
# your displays after another 3300 seconds, and turn your screens back on when
# resumed. It will also lock your screen before your computer goes to sleep.
```