## Optimizing: gamemode

One way to optimize osu! and prevent lag/stutters is using [gamemode](https://github.com/FeralInteractive/gamemode):

- Install it with your package manager: ex. `sudo apt install gamemode`
- Add `gamemoderun` to your `LAUNCH_ARGS` with: `nano ~/.local/share/osuconfig/configs/example.cfg`

![image](https://github.com/user-attachments/assets/766e1b22-4a7c-46d8-a3cd-16be12ee0499)

Save with `ctrl+x`, try launching osu! and see if it runs any better.
- If you feel like it introduced input lag, make sure to remove gamemode.


While your game's running, you can check if your CPU's governor has changed to performance with:

```
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```
If it didn't, please troubleshoot more at [here](https://wiki.archlinux.org/title/GameMode) or consider using something else like [auto-cpufreq](https://github.com/AdnanHodzic/auto-cpufreq).

## Optimizing: NTSync

Our `wine-osu` supports [NTSync](https://gitlab.winehq.org/wine/wine/-/merge_requests/7226), the new (and better) alternative to esync/fsync: to use it, please make sure you're on Kernel >= 6.14 or on a patched kernel like `CachyOS`, `Nobara` or `Xanmod`.

Enabling it only takes setting `WINENTSYNC=1` in config files: `nano ~/.local/share/osuconfig/configs/example.cfg`

![image](https://github.com/user-attachments/assets/95edd6de-1976-4d61-996a-13e001695d36)

## Optimizing: Realtime permissions

`wine-osu` also supports setting Wine-Staging's [realtime permissions](https://gitlab.winehq.org/wine/wine-staging/-/wikis/Configuration/Environment-Variables#realtime-priorities):

Add the required file with:

```
sudo mkdir -p /etc/security
sudo nano /etc/security/limits.conf
```

Then paste the following into it:

```
@userOrGroup         -       rtprio          90
@userOrGroup         -       nice           -10
```

Save with `ctrl+x`, rhen reboot.