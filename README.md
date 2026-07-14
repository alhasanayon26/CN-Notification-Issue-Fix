# Fix CN ROM Notification Delay

A simple guide to fix delayed or missing notifications on **Xiaomi, Redmi, and POCO devices running Chinese (CN) ROMs**. This method disables aggressive battery optimization through **Shizuku** and **AShell**, allowing apps to receive notifications more reliably without requiring root access.

> **Note:** This method requires **Shizuku** to be running. Root is **not** required.

---

## Features

- 🔔 Fix delayed or missing notifications
- ⚡ Improves background app reliability
- 🔋 Reduces aggressive battery optimization
- 🔒 No root required
- 📱 Works on supported Xiaomi, Redmi, and POCO CN ROM devices

---

## Requirements

- Xiaomi, Redmi, or POCO device running a CN ROM
- Shizuku
- AShell
- USB Debugging enabled (only required when starting Shizuku via ADB)

---

## Installation

### Step 1 — Start Shizuku

Launch **Shizuku** and start the service using your preferred method.

Make sure Shizuku is running before continuing.

---

### Step 2 — Install AShell

Download and install **AShell**.

Grant Shizuku permission when prompted.

---

### Step 3 — Run the Command

Open **AShell** and execute the following command:

```bash
adb shell dumpsys deviceidle disable
```

Wait until the command completes successfully.

---

### Step 4 — Configure the Affected Apps

For each app experiencing notification issues:

1. Open **App Info**.
2. Enable **Auto Start**.
3. Set **Battery Saver** to **No Restrictions**.
4. Enable **All Notifications**.

---

### Step 5 — Reboot

Restart your device once.

Your notification delay issue should now be resolved.

---

## Compatibility

- ✅ Xiaomi
- ✅ Redmi
- ✅ POCO
- ✅ Chinese (CN) ROMs

> Compatibility may vary depending on your HyperOS or MIUI version.

---

## Troubleshooting

### Notifications are still delayed

- Verify that Shizuku is running.
- Make sure the command executed successfully.
- Confirm Auto Start is enabled.
- Set Battery Saver to **No Restrictions**.
- Ensure all notification permissions are enabled.
- Reboot the device again if necessary.

---

## Disclaimer

This guide is provided **as-is** without any warranty. Results may vary depending on your device model and software version. You are responsible for any changes made to your device.

---

## License

This repository contains documentation only.
