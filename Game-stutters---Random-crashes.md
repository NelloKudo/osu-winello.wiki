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

## Random crashes

The easiest fix to many problems is to simply **recreate your Wineprefix**, you can do that with:
```
osu-wine --fixprefix
```
Open the game and see whether anything changed!