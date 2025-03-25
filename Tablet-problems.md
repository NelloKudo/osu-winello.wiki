### Tablet not working in game

`Artist Mode` is needed for OpenTabletDriver to work in-game on Wayland: if the cursor feels slow, please refer at:
- [OpenTabletDriver's Wiki](https://opentabletdriver.net/Wiki/FAQ/Linux#libinput-smoothing)
- [Optimizing: osu! performance](https://github.com/NelloKudo/osu-winello/wiki/Optimizing:-osu!-performance)

---

If you still want to use Absolute mode on Wayland, add `WINE_ENABLE_ABS_TABLET_HACK=2` to `~/.local/share/osuconfig/configs/example.cfg`.

Example: `nano ~/.local/share/osuconfig/configs/example.cfg`

![image](https://github.com/user-attachments/assets/7f5c8c1a-f131-4835-b8f8-8a91b2294a9e)