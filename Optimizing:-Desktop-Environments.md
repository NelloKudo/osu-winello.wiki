## Optimizing: Desktop Environments

There's a lot of desktop environments out there, and each of them has their proper implementation of stuff: here's a list of useful settings
you can apply to your favorite DE/WM in order to have the best osu! experience possible, with no input lag or graphical glitches.

## GNOME

- GNOME X11 sessions disable compositor for fullscreen apps by default, hence there should be no problems with it by default.
- GNOME Wayland doesn't support (_yet_) allowing tearing for fullscreen apps, so for the time being the default experience is the best possible.

## KDE

KDE works great for osu!, in both X11 and Wayland, but there are some needed changes.

### Xorg (X11)

Without disabling compositing (which you can do with `shift + alt + f12`), osu! will probably feel very iffy.

If you don't want to permanently disable it, you can add a rule that only disables it for osu! this way:
- Launch osu! and make it windowed
- Right click on the top bar, then go to: More Actions > Configure Special Application Settings
- Click on **"Add property.."**, search for **"Block compositing"** and set it to **"Force"** and **yes**.
- Apply and save, osu! will now block compositing when it's launched!
