### Compositing

If you're experiencing input lag (assuming you're using [OpenTabletDriver](https://github.com/OpenTabletDriver/OpenTabletDriver)), then the one at fault is probably **compositing**, which is enabled by default on many **desktop environments.**

If you're using **Lutris** to run osu!, you can **disable it from the rule** as you can see here:

![ezgif-1-a28fe9cad9](https://github.com/NelloKudo/osu-winello/assets/98063377/125f2fce-acbd-460e-ac21-2f254bd6c1b6)

Otherwise, depending on your DE:
* **GNOME:** Compositing is disabled on fullscreen apps by default.
* **KDE Plasma:** Go to Settings > KWin scripts > Install from KDE Store > Download **Autocomposer**.
* **XFCE:** Go to Window Manager > Tweaks and disable **display compositing**.

If you're still experiencing lag, then refer at the section below.

### Wayland

First of all, check whether you're on **Wayland** or **X11** with this command:
```
echo $XDG_SESSION_TYPE
```

If you're on **Wayland**, then refer to [this](https://github.com/NelloKudo/osu-winello/wiki/Tablet-problems#tablet-not-working-in-game) and set tweaks for Artist Mode as written there.



