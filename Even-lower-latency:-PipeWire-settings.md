Thanks to **gonX's low-latency audio patch**, it is possible to get even lower latency than
the one the game defaults to after changing some settings in PipeWire.

### Changing PipeWire settings

First of all, **create a copy** of PipeWire's default settings:
```
mkdir -p ~/.config/pipewire && cp -rv /usr/share/pipewire/* ~/.config/pipewire/ 
```

Now edit the `pipewire-pulse.conf` file in that folder:
```
nano ~/.config/pipewire/pipewire-pulse.conf
```

Here, you might want to push your latency **as far as possible**: starting from 256, try to find the **closest value to 32** which makes your sound stable/not cracking. It pretty much depends on your config, **there's not a default value**!

I highly recommend starting from 128/64, I'll use 64. Uncomment the following lines under `pulse.properties`:

```
pulse.min.req          = 64/48000
pulse.min.quantum      = 64/48000
```

Save with CTRL+O and exit with CTRL+X.  **It should look like this:**

<img src="https://github.com/NelloKudo/osu-winello/assets/98063377/5d8bef7d-ceee-4770-88f1-a32e11248979" width="700" height="350">

### Testing settings

After changing PipeWire's config, either **restart it** or reboot:

```
systemctl --user restart pipewire pipewire-pulse
```

Then **launch osu!** and run the following:

```
pw-top
```

If among that bunch of options, **osu! is running at the quants you've set in config**, then you're good to go!

![image](https://github.com/NelloKudo/osu-winello/assets/98063377/50604057-299f-4c5a-9e25-182176bca703)


