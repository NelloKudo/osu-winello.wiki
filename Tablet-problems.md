### Tablet not working in game

`Artist Mode` is needed for OpenTabletDriver to work in-game on Wayland: if the cursor feels slow, please refer at:
- [OpenTabletDriver's Wiki](https://opentabletdriver.net/Wiki/FAQ/Linux#libinput-smoothing)
- [Optimizing: osu! performance](https://github.com/NelloKudo/osu-winello/wiki/Optimizing:-osu!-performance)

---

If you still want to use Absolute mode on Wayland, add `WINE_ENABLE_ABS_TABLET_HACK=2` to `~/.local/share/osuconfig/configs/example.cfg`.

Example: `nano ~/.local/share/osuconfig/configs/example.cfg`

![image](https://github.com/user-attachments/assets/7f5c8c1a-f131-4835-b8f8-8a91b2294a9e)

- `Artist mode` seems to have issues on GNOME, please use this instead.
---

### KDE Plasma issues with Artist mode

If your tablet is only active on half of your screen, that's because KDE applies its own mapping to monitors to OTD's already existing config:
- Open KDE's settings, head to tablet settings and set the tablet to cover all monitors.

That way, it will just respect OpenTabletDriver's settings.

----

### Hyprland issues with OpenTabletDriver

Hyprland needs some special configuration for OpenTabletDriver to work properly:

- Edit your Hyprland config file: `nano ~/.config/hypr/hyprland.conf`
- Add a `device` section to your config looking like this:

```
device {
    name = opentabletdriver-virtual-artist-tablet 
    output = DP-1
}
```
- Replace `name` with the correct one from `hyprctl devices` (if you're not using Artist mode)
- Replace `output` with the correct monitor you're mapping your tablet to in `hyprctl monitors`
- Set OTD's area to cover the whole monitor (if you have multiple monitors, let it cover both!)