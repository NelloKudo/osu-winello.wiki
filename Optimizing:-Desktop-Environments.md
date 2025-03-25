## Optimizing: Desktop Environments

There's a lot of desktop environments out there, and each of them has their proper implementation of stuff: here's a list of useful settings
you can apply to your favorite DE/WM in order to have the best osu! experience possible, with no input lag or graphical glitches.

When using WMs like i3 or Hyprland, to avoid weird issues when switching workspaces, please **set osu! to borderless fullscreen**, it won't bring input lag or anything.

## Index
 
- [GNOME](#gnome)    
- [KDE Plasma](#kde)  
   - [KDE - Xorg (X11)](#xorg-x11)  
   - [KDE - Wayland](#wayland)  
- [Cinnamon](#cinnamon)  
- [XFCE](#xfce)   
- [X11 Window Managers (i3, bspwm, etc.)](#x11-window-managers-i3-bspwm-etc)  
- [Hyprland](#hyprland)  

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

![image](https://github.com/user-attachments/assets/262283ab-18a5-497d-844e-791172537017)


### Wayland

Input and visual latency can be further lowered on Wayland by forcing tearing.

**WARNING**: There's been reports that tearing could lead to system freezes, please disable it in Settings > Window Rules if you get the issue. Works fine here xd

- Launch osu! and make it windowed
- Right click on the top bar, then go to: More Actions > Configure Special Application Settings
- Click on **"Add property.."**, search for **"Allow tearing"** and set it to **"Force"** and **yes**.
- Apply and save, osu! will now allow tearing and feel way better!

![image](https://github.com/user-attachments/assets/c70575c9-d3fd-43cf-9d2b-fbbcae3f0a19)

## Cinnamon

Cinnamon doesn't automatically disable compositing for fullscreen apps:
- Go to Settings > General
- Toggle **"Disable compositing for full-screen windows"**

![image](https://github.com/user-attachments/assets/56a01756-6bf9-47d7-a82e-9ccf6cd5cc6e)

## XFCE

XFCE also needs compositing to be disabled before playing:
- Go to Settings > Window Manager Tweaks
- In the "Compositor" tab, untick **"Enable display compositing"**

![image](https://github.com/user-attachments/assets/d9cc9067-0308-4b8a-806e-c6d65f50956e)

This can't sadly be automated unless you make a script that disables/enables it after launching/closing the game, something like:
 
`xfconf-query -c xfwm4 -p /general/use_compositing -s false ; osu-wine ; xfconf-query -c xfwm4 -p /general/use_compositing -s true`

Another alternative is using `picom` instead, which works even better (and it's automated) all by setting: `unredir-if-possible = true`

## X11 Window Managers (i3, bspwm etc..)

If you use `picom` for compositor in your configuration, setting `unredir-if-possible = true` in picom's config file will make sure it turns off when fullscreen apps (like osu!) are launched, so that you won't experience input lag or strange issues.

## Hyprland

Hyprland allows enabling tearing for fullscreen apps, edit `hyprland.conf` and set:
```
allow_tearing = true
windowrulev2 = immediate, class:^(osu!.exe)$
```
After this, launch osu! and you'll immediately notice the game runs way better.
