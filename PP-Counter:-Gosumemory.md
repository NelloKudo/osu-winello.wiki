[Gosumemory](https://github.com/l3lackShark/gosumemory) actually works flawlessly with this script!

### Downloading Gosumemory

Let's start from **downloading the latest release from their GitHub** and make sure to grab the **Linux binary**: 
- [Gosumemory download](https://github.com/l3lackShark/gosumemory/releases/)

Then just extract it and make the binary executable. A short way I'd do it is:
```
mkdir -p ~/Downloads/gosumemory
unzip -q ~/Downloads/gosumemory_linux_amd64.zip -d ~/Downloads/gosumemory/
chmod +x ~/Downloads/gosumemory/gosumemory
ln -s /home/$USER/Downloads/gosumemory/gosumemory /home/$USER/.local/bin
```
This will make so that `gosumemory` can be launched from your terminal after relaunching it.

### Config setup

Run the command once and **ignore any error output**:
```
gosumemory
```

Now **edit the following file**:

```
nano ~/Downloads/gosumemory/config.ini
```

And set the following options ((remember you can get your Songs folder path with `osu-wine --info`)):

```
wine = true
path = /path/to/osu!/Songs
```

Save with CTRL+O, exit with CTRL+X and you're done. Now you can launch gosumemory whenever with:
```
sudo gosumemory
```

Yeah, sudo is **needed to read /proc**!