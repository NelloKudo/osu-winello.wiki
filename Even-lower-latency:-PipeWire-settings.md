Thanks to **gonX's low-latency audio patch**, it's possible to achieve even lower latency than the game's default by adjusting certain PipeWire settings.

As of **wine-osu 10.8 and later**, the audio backend automatically negotiates a buffer size of **2× the minimum quantum** instead of 1×, due to recent stability issues with PipeWire at very low period sizes. (e.g. if you want 64/48000, you need to set 32/48000 in PipeWire's config files).

### Changing PipeWire settings

First of all, **create a copy** of PipeWire's default settings:
```
mkdir -p ~/.config/pipewire && cp -rv /usr/share/pipewire/* ~/.config/pipewire/ 
```

Now edit the `pipewire-pulse.conf` file in that folder:
```
nano ~/.config/pipewire/pipewire-pulse.conf
```

Here, you might want to push your latency **as far as possible**: starting from 128 (default), try to find the **closest value to 32** which makes your sound stable/not cracking. It pretty much depends on your config, **there's not a default value**!

I highly recommend starting from **64**. Uncomment the following lines under `pulse.properties`:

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

If among that bunch of options, **osu! is running at **2x quants** you've set in config**, then you're good to go!

**- (Example with 32/4800):**

![image](https://github.com/NelloKudo/osu-winello/assets/98063377/50604057-299f-4c5a-9e25-182176bca703)


