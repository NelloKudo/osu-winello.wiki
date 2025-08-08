## Issues with playing on external disks

Using external disks when playing on Linux can be a bit tricky, especially when coming from Windows:
- Unlike Windows, most distros **don't mount** other disks other than your main Linux one at startup.
  - That means that if you pointed your game to an external disk, you need to make sure it's mounted before playing.
- You need to have **read/write permissions** on that disk for games to run properly!
  - `NTFS` disks need some other special settings to be usable without issues. Please read below!

In the paragraph below, I'll show how to mount an **NTFS disk** at startup, and make sure it works without issues.

---

## Mounting an NTFS disk at startup

For starters, we'll need the `ntfs-3g` package: you can install it using your distro's package manager.

--- 
### Notes 
- You can do this with multiple drives, just create a mount point for each of them.
  - The guide pretty much works for non-NTFS drives too, just replace the launch options with `rw,defaults` for them.
- I'm aware of the `ntfs3` driver, but ntfs-3g has proven to be more consistent, hence why I recommend it.
- The launch options for ntfs are taken from [Proton's documentation](https://github.com/ValveSoftware/Proton/wiki/Using-a-NTFS-disk-with-Linux-and-Windows).
---

### Step 1: Identify the disk

- Run `sudo fdisk -l` in your terminal, the output will show all the drives connected to your pc
- Find the drive you want to mount, then save its device name: e.g. `/dev/sdb1`
<img width="675" height="228" alt="image" src="https://github.com/user-attachments/assets/008640e3-7010-4b1f-b9bf-8a1f0c826dda" />

- Run `sudo blkid` in your terminal, look for the device name you saved earlier and copy its **UUID**, you'll need it in the next step.
<img width="710" height="153" alt="image" src="https://github.com/user-attachments/assets/6e2134a3-aff0-488b-86be-23c221a04b9b" />

---

### Step 2: Add the disk to fstab

First of all, choose where you want to mount your disk (usually in /mnt) and create the folder. I'll use `/mnt/HDD`:
```
sudo mkdir -p /mnt/HDD
```

We can now add the entry to the `fstab`, which is responsible for mounting the disk at startup.
- Open /etc/fstab: `sudo nano /etc/fstab`
- At the end of the file, add a line looking like this:
```
UUID=your-uuid  /mnt/HDD  ntfs  uid=1000,gid=1000,rw,user,exec,umask=000,nofail 0 0
```
- Replace **your-uuid** with the one you saved earlier from step 1
- Replace **/mnt/HDD** with where you wanted to mount the disk (or leave it like this if you used the default path!)

This is an example of a working line:

<img width="837" height="56" alt="image" src="https://github.com/user-attachments/assets/8db2bb81-0ce6-41ea-a2ff-69412d3585ac" />

- Save with `CTRL+O`, exit with `CTRL+X`
- Run `sudo mount -a` or reboot to have your disk finally setup.

And that's pretty much it, you'll then have your drive mounted and working at `/mnt/HDD`!
- Read below how to point `osu-wine` to it.

---

## Using the osu! folder on the external disk

Once the setup above is completed, you only need one command:
- Run `osu-wine --changedir`
- Point it to the osu! folder on your external disk

And that's it, the script will now use it to launch the game 🥳 


