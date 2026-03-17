Many custom keypads nowadays provide a web interface to interact with the device: however, access to such devices from browser is not given by default on Linux. This snippet should help you installing them properly, I'll be using my **SayoDevice O3C** for it.

These steps only need to be done once, they'll persist on reboot.

**IMPORTANT**: Only Chromium-based browsers will work with this, as they implement the WebHID API. Please use Chromium, Brave, Edge or your favourite chrome-based browser for this.

---

### Identifying the device

Open a terminal and run the following command: `lsusb`

<img width="550" alt="image" src="https://github.com/user-attachments/assets/c7f398c0-26f4-4e0a-9b7f-ef05d08580f8" />

That will print all the devices currently connected to your PC with USB: identify your keypad between those and save the ID. 

In my case it's `8089:0009`, where `8089` is the **idVendor**, `0009` is the **idProduct**.

---

### Creating device rules

Once the device is identified, time to create an udev rule to be able to access to it:

```
sudo nano /etc/udev/rules.d/99-keypad.rules
```

Paste the following inside of the file, **replacing my IDs** with the ones you got in the previous step for your keypad:

```
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="8089", ATTRS{idProduct}=="0009", MODE="0666"
```

Save with CTRL+X and go to the next step.

---

### Reloading devices

Run the following in a terminal:

```
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Now simply unplug and re-plug your device. Upon going to the driver website, you should now be able to access your device normally!

<img width="650" alt="image" src="https://github.com/user-attachments/assets/74aed819-e128-4a02-a13e-4db9eac85b82" />

<img width="650" alt="image" src="https://github.com/user-attachments/assets/5b867b5a-17ef-4d12-88fd-17ec03e89a85" />


