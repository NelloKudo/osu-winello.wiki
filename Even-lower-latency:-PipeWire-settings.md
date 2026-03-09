Thanks to **gonX's low-latency audio patch**, it's possible to achieve even lower latency than the game's default by adjusting certain PipeWire settings.

As of **[wine-osu 10.15-8](https://github.com/NelloKudo/osu-winello/commit/8e771e2475ee512b97ee78cf6528b9934617983c)  and later**, the audio backend automatically negotiates a buffer size of **1× the minimum quantum**, due to this [recent PipeWire change](https://gitlab.freedesktop.org/pipewire/pipewire/-/commit/7bd65cfe9385b4e005b7f5a85c9f1bdfa8a7b6d6).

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

I highly recommend starting from **128 or 64**. Uncomment the following lines under `pulse.properties`:

```
pulse.min.req          = 128/48000
pulse.min.quantum      = 128/48000
```

Save with CTRL+O and exit with CTRL+X.  **It should look like this:**

<img width="496" height="148" alt="image" src="https://github.com/user-attachments/assets/95134165-fbbe-4aaf-94ea-b87996d72649" />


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

**- (Example with 128/48000):**

<img width="826" height="328" alt="image" src="https://github.com/user-attachments/assets/82f30e69-291c-41aa-93f6-276021ce0952" />





