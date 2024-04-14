[Gosumemory](https://github.com/l3lackShark/gosumemory) is now built-in with the script!

## Installing Gosumemory

To install it simply run:
```
osu-wine --gosumemory
```
and make sure to launch if **after** your game is already running!

## Updating to latest Gosumemory version

When a Gosumemory update ever releases, I'll probably update the script with the newer link. In order to update though, you'll need to remove the old version and update like this:

```
rm -rf ~/.local/share/osuconfig/gosumemory
osu-wine --gosumemory
```

If I miss the update though, you can manually update it by downloading the latest **Windows** release from their GitHub and replace the files within it with the ones in `~/.local/share/osuconfig/gosumemory`. Launching `osu-wine --gosumemory` after that should do the trick!