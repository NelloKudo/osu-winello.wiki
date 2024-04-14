### Tablet not working in game

If you noticed your tablet isn't working in-game but only on your desktop, that's because of **Absolute mode**:

![image](https://github.com/NelloKudo/osu-winello/assets/98063377/931a0d2c-b6e4-41f8-a1ed-e4534d735bd1)

The fix to this is to set OTD to **Artist mode** instead, but that'll have a massive impact on input latency.

To make up for it, you need to set some stuff in `/etc/libinput/local-overrides.quirks`. You can quickly do it like this:

```
sudo mkdir -p /etc/libinput
echo '[OpenTabletDriver Virtual Tablets]
MatchName=OpenTabletDriver*
AttrTabletSmoothing=0' | sudo tee -a /etc/libinput/local-overrides.quirks
```

Reboot, and your tablet should now be working.

### osu! fps locked to refresh ratio (60fps/144fps etc...)

The fix for this is to install a patched package for XWayland, you can use the following:

* **Ubuntu and deriv. / OpenSUSE**: Follow the instructions at here: [Patched XWayland](https://software.opensuse.org//download.html?project=home%3Ahwsnemo%3Axwayland&package=xwayland)
* **Arch Linux**: Grab [xorg-xwayland-osu](https://aur.archlinux.org/packages/xorg-xwayland-osu) from AUR.
* **Fedora**: Follow the instructions at here: [Patched XWayland](https://software.opensuse.org//download.html?project=home%3Ahwsnemo%3Axwayland&package=xorg-x11-server-Xwayland)

Note for Fedora users: you might need to run `sudo dnf distro-sync --repo home_hwsnemo_xwayland` to properly install it.

Reboot and you should be good.