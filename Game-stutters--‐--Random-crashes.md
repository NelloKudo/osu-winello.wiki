## Game stuttering

While there might be a lot of reasons behind this, what mostly matter are:
- **CPU Scheduler**
- **Kernel in-use**

The easiest way to change **CPU Scheduler** is to use [Gamemode](https://github.com/NelloKudo/osu-winello/wiki/(Possibly)-optimize-your-game:-Gamemode); you can refer to the link below:
- [Installing Gamemode](https://github.com/NelloKudo/osu-winello/wiki/(Possibly)-optimize-your-game:-Gamemode)

Changing kernel is _a bit_ more long of a process, but if you're using Grub I suggest:
- Install [Liquorix Kernel](https://liquorix.net/) according to their website [here](https://liquorix.net/).
- Run `sudo update-grub`
- Reboot and select `linux-lqx` from **Advanced Options** in Grub.

This will probably fix your problems! 🥳 

## Random crashes / freezes

The easiest fix to many problems is to simply **recreate your Wineprefix**, you can do that with:
```
osu-wine --fixprefix
```

If that didn't help, you might need to **disable fsync** or **not hide Wine version**. Edit `~/.local/bin/osu-wine`:

```
nano ~/.local/bin/osu-wine
```

And comment out `WINEFSYNC=1` or `WINE_BLOCK_GET_VERSION=1` just like in the picture below:

![image](https://github.com/NelloKudo/osu-winello/assets/98063377/6ed897d2-4d4d-4a53-a0b1-3c953afbadbe)

Save with CTRL+O and exit with CTRL+X. **Open the game** and see whether anything changed! :)