# Home Assistant on a Mac Mini: Full Setup + Tips (UTM)

**Support my work:** https://buymeacoffee.com/marktiddy

This guide walks through running **Home Assistant OS** on a Mac mini (or any always-on Mac) inside a **UTM** virtual machine. It also covers making sure everything restarts on its own after a power cut, and shares a few tips from running this setup for 8 months.

---

## Why a Mac Mini?

- It's **low power**, **silent**, and can still be used as a normal Mac at the same time.
- You can run other things alongside Home Assistant (local AI, other VMs, a NAS, and so on).
- Running Home Assistant OS in a VM is better than Docker on a Mac, because Docker doesn't give you **network discovery**, **one-click backups** and a few other features.

This works just as well on an older M1 Mac mini, or an iMac that's always on.

---

## What You'll Need

- A Mac that's **always on**, ideally connected via **Ethernet**
- **UTM**, a free virtual machine app for Mac: https://mac.getutm.app
  > The App Store version (£9.99) is identical but gives you automatic updates.
- The **Home Assistant OS (HAOS)** image from:
  https://github.com/home-assistant/operating-system/releases
  1. Click the name of the latest release (18.3 at the time of recording)
  2. Scroll down to **Assets**
  3. Download `haos_generic_aarch64-XX.X.qcow2.xz`
- **A powered USB-C hub** (recommended), such as the [UGreen powered USB-C hub](https://geni.us/Is2Agz) I use, if you plan to connect external hard drives as well as a Zigbee, Matter or Bluetooth dongle (e.g. a Home Assistant ZBT-1/ZBT-2 or SONOFF stick). See [Tip 1: USB Devices](#tip-1-usb-devices) for why.

---

## 1. Unzip the HAOS Image

1. Open your **Downloads** folder.
2. Double-click the `.qcow2.xz` file to unzip it.
3. You can delete the original `.xz` file afterwards.

---

## 2. Create the Virtual Machine in UTM

1. Open UTM and choose **Create a New Virtual Machine**.
2. Choose **Virtualize**.
3. For the operating system, choose **Other**.
4. Set **Memory** to between **4 GB and 6 GB** (4 GB should be fine).
5. Set **CPU Cores** to **2**.
6. For **Boot Device**, choose **None**, but keep **UEFI Boot** ticked.
7. Leave **Storage** as it is. We'll replace the drive in the settings later.
8. Optionally, choose a **shared directory** between the Mac and the VM.
9. On the summary screen:
   - Name it `Home Assistant`
   - Toggle on **Open VM Settings**
   - Hit **Save**

---

## 3. Configure the VM Settings

In the VM settings window, check the following:

**System**

- **Architecture:** ARM64

**QEMU**

- **UEFI Boot:** ticked
- **RNG Device:** ticked
- **Use Hypervisor:** ticked

**Input**

This is important if you want to use USB dongles like a ZBT-1/ZBT-2 or a SONOFF Zigbee stick.

- **USB Support:** USB 3.0 (XHCI)
- **USB Sharing:** ticked

**Network**

- **Network Mode:** Bridged (Advanced)
  > This gives Home Assistant its own IP address on your network, which you can later fix as a static IP in your router.
- **Bridged Interface:** Ethernet (if you're connected via Ethernet)
- **Emulated Network Card:** `virtio-net-pci`
- **MAC Address:** leave it random

---

## 4. Install Home Assistant (Replace the Drive)

At this point the settings are right, but Home Assistant isn't installed yet.

1. Click the existing **VirtIO** drive at the bottom of the sidebar and **Delete** it.
2. Click **New** to add a drive, choose **Import**, then select the HAOS `.qcow2` file you unzipped and hit **Open**.
3. This adds a new VirtIO drive. Hit **Save**.

---

## 5. Configure UTM to Keep Running

In the top menu bar, go to **UTM → Settings** and toggle on:

- **Show menu bar icon**
- **Prevent system from sleeping when any VM is running**
- **Do not quit when the last window is closed** (keeps UTM running)

Then right-click the UTM icon in the Dock and choose **Options → Open at Login**.

---

## 6. Stop the Mac from Sleeping

Open **System Settings → Energy** and turn on:

- **Prevent automatic sleeping when the display is off**
- **Wake for network access**
- **Start up automatically after a power failure**

### Optional: Automatic Login

So everything starts by itself after a power cut, you may want the Mac to log in automatically:

**System Settings → Users & Groups → Automatically log in as…**

> This only works with **FileVault turned off**, so there's a security trade-off here.

### Optional: Control macOS Updates

To avoid surprise restarts, go to **System Settings → General → Software Update** and turn off automatic updates, so you're in control of when the Mac updates.

---

## 7. Start the VM Automatically at Login

UTM opening at login isn't enough. The VM itself needs to start too. We'll use **Automator** for this.

1. Go to **Applications → Other** and open **Automator**.
2. Click **New**, select **Application**, and add a **Run Shell Script** action.
3. Paste in:

```bash
open -a UTM
sleep 20
/Applications/UTM.app/Contents/MacOS/utmctl start "Home Assistant" --hide
```

> If you named your VM something other than `Home Assistant`, update the name in the last line.

4. Save it as `Start Home Assistant.app`.
5. Go to **System Settings → General → Login Items** and add the app.

---

## 8. First Start and USB Devices

1. Go back into UTM and press **Play** to start the VM.
2. On first start, click the **USB icon** in the VM window's toolbar.
3. For each USB device you want Home Assistant to use (e.g. a ZBT-1 dongle):
   - Choose **Connect**
   - Turn on **Auto Connect on Start**, so the VM grabs the device every time it boots

You now have a brand new Home Assistant ready to set up in your browser at:

```
http://homeassistant.local:8123
```

From here it's the normal Home Assistant onboarding. If you're new to Home Assistant, my [Apple HomeKit + Home Assistant overview](https://www.youtube.com/watch?v=dbyViAYE1ec) is a good place to start.

---

## Tips from 8 Months of Running This Setup

### Tip 1: USB Devices

The Mac's USB power management is fine until you connect power-hungry devices like **hard drives**. At that point, Zigbee or Matter sticks can **randomly disconnect** because they lose power.

**The fix:**

- Connect your Home Assistant dongles **directly to the Mac**
- Connect **everything else** (drives and so on) through a **powered USB hub**, like this [UGreen powered USB-C hub](https://geni.us/Is2Agz)

This solved the only real issue I had with this setup.

### Tip 2: Matter Reliability

For reliable **Matter**, turn on **IPv6** in your router settings. While you're there, it's a good idea to set a **static IP** for your Home Assistant VM.

### Tip 3: Bluetooth

- Bluetooth 5 USB dongles for Macs are very hard to find
- Bluetooth 4 dongles don't have the range
- You **can't share the Mac's built-in Bluetooth** with a virtual machine

The best approach is a **Bluetooth proxy**. I have a separate video showing how easy and affordable this is to set up:

- 📺 [Home Assistant Bluetooth Proxy Setup That Actually Works](https://www.youtube.com/watch?v=5IKp-zkVcf0)
- 🛒 [The ESP32 proxy device I use](https://ebay.us/TbD7ug)

---

## Related Videos

- 📺 [Apple HomeKit + Home Assistant: The Perfect Smart Home?](https://www.youtube.com/watch?v=dbyViAYE1ec): my overview of getting started with Home Assistant
- 📺 [Home Assistant Bluetooth Proxy Setup That Actually Works](https://www.youtube.com/watch?v=5IKp-zkVcf0)

---

## Wrap Up

That's it: Home Assistant OS running in a UTM virtual machine on your Mac mini, starting automatically after a reboot or power cut. Your Mac stays free for everything else.

If you found this useful, buy me a beer! ☕

**Support my work:** https://buymeacoffee.com/marktiddy
📺 YouTube: https://youtube.com/MarksTechVlogs
