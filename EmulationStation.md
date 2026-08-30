# Emulation Station

dArkOSen uses a customized fork of [**EmulationStation-fcamod**](https://github.com/christianhaitian/EmulationStation-fcamod) by [@christianhaitian](https://github.com/christianhaitian), , with numerous additions and integrations specifically for dArkOSen.

The EmulationStation interface has been expanded to provide access to many system-level settings and tools that previously required running scripts manually.

---

## ⚠️ Updating dArkOSen

> **Important:** The dArkOSen update function has been moved into EmulationStation.

To update dArkOSen:

1. Open the **Main Menu**.
2. Select **Distro Version**.
3. Follow the prompts to check for and install available updates.

The `Update.sh` script has been moved to:

```text
/usr/local/bin/Update.sh
```

---

# New Settings & Features

## Display Settings

### Gamma

A **Gamma** slider has been added to **Display Settings**, allowing the display's gamma level to be adjusted directly from EmulationStation.

<p align="center">
<img width="320" height="240" alt="display-settings" src="https://github.com/user-attachments/assets/1894f031-0060-48d2-b09b-6cd509060105" />
</p>

---

## Sound Settings

### Boot Volume

A **Boot Volume** setting has been added to **Sound Settings**.

This controls the volume level used when dArkOSen starts up.

<p align="center">
<img width="320" height="240" alt="sound-settings" src="https://github.com/user-attachments/assets/e9f3bbe5-fe26-448a-ab25-62e81ca9ef6e" />
</p>

---

## Advanced Settings

Several new options have been added to **Advanced Settings**.

### Joystick Deadzone

A **Joystick Deadzone** setting allows the deadzone applied to the analog sticks to be adjusted.

<p align="center">
<img width="320" height="240" alt="advanced-settings1" src="https://github.com/user-attachments/assets/95497daa-4857-4fa4-9d9e-004b0426f747" />
<img width="320" height="240" alt="advanced-settings2" src="https://github.com/user-attachments/assets/1b57dfd2-8013-4169-9f68-8c1730576651" />
</p>

### Date & Time

Date and time can now be configured directly from EmulationStation.

Features include:

* Manual time adjustment.
* Network time synchronization.
* Network synchronization takes priority over a manually configured time.

### Root File Access

A **Root File Access** toggle has been added.

This allows root-level file access to be enabled or disabled directly from the Advanced Settings menu.

### BatteryPlus Settings

**BatteryPlus Settings** have been integrated into Advanced Settings.

Contributed by **@Jason3x**.

---

# Network Settings

A complete **Network Settings** menu has been integrated into EmulationStation.

Contributions to the Network Settings integration were made by **@Jason3x** and **@lcdyk0517**.

<p align="center">
<img width="320" height="240" alt="network-settings" src="https://github.com/user-attachments/assets/ec458756-cec3-45ec-a92e-56496bda978a" />
</p>

The menu provides access to the primary network-related tools and configuration options without having to launch separate scripts.

### Wi-Fi Manager

The **Wi-Fi Manager** has been completely integrated into the Network Settings menu.

All of the Wi-Fi Manager's functionality is available from the top level of **NETWORK SETTINGS**.

### Bluetooth Manager

A menu entry provides direct access to the **Bluetooth Manager**.

The Bluetooth Manager script has been moved to:

```text
/usr/local/bin/
```

### Hostname

The system **HOSTNAME** can be edited directly from the Network Settings menu.

### Remote Services

If **SD2** is enabled, the **REMOTE SERVICES** toggle can be used to activate the `roms2` partition for Samba network sharing.

> If you use SD2 and want to access `roms2` over the network, enable **REMOTE SERVICES**.

### Wi-Fi Monitor Service

The **WIFI MONITOR SERVICE** toggle controls the background Wi-Fi monitoring service.

When enabled, the service monitors the network connection and attempts to recover from unexpected connection failures.

The service:

* Attempts to automatically reconnect broken network connections.
* Continues attempting to reconnect for up to **10 minutes**.
* Turns Wi-Fi off if the connection cannot be restored within the timeout period, helping conserve battery power.
* Uses minimal system resources.

The monitor can be disabled if its behavior is undesirable or if automatic Wi-Fi recovery is not wanted.

Configuration parameters such as the retry interval and timeout can be edited in:

```text
/usr/local/bin/wifi_monitor.sh
```

---

# Performance Settings

A dedicated **Performance Settings** menu has been added to EmulationStation.

This work includes contributions from **@lcdyk0517**.

<p align="center">
<img width="320" height="240" alt="performance-settings" src="https://github.com/user-attachments/assets/7bf27310-ff78-480f-85a8-dd4fdc8b9744" />
</p>

### CPU Manager Integration

All functions from the previous **CPU Manager** have been ported into the EmulationStation Performance Settings menu.

This provides access to performance-related CPU controls directly from the main interface.

### Temperature & CPU Cores

Temperature and CPU core controls from the **A4C EmulationStation menu** have also been integrated.

---

# UI Settings

Two new UI options have been added.

### Battery Icon

A **Battery Icon** option has been added to the UI Settings.

Contributed by **@Jason3x**.

### Network Icon

A **Network Icon** option has been added to the UI Settings.

Contributed by **@Jason3x**.

<p align="center">
<img width="320" height="240" alt="UI-settings" src="https://github.com/user-attachments/assets/51386b69-a0bb-4e49-8263-56c4de1f4d57" />
</p>

---

# Ports Scraping Fix

Game scraping for **Ports** has been fixed.

Port games are now linked to the **PC Windows** category, allowing them to be scraped correctly by EmulationStation.

---

# Wi-Fi Monitor

The Wi-Fi monitoring functionality is fully integrated into dArkOSen.

The monitor runs as a background service and is designed to automatically recover from unexpected network disconnections.

### How It Works

1. The service monitors the active Wi-Fi connection.
2. If an unexpected connection failure occurs, it attempts to reconnect.
3. It continues retrying according to the configured retry interval.
4. If the connection cannot be restored within the configured timeout — **10 minutes by default** — Wi-Fi is disabled to conserve power.

### Configuration

The monitoring parameters can be customized by editing:

```text
/usr/local/bin/wifi_monitor.sh
```

The service uses minimal system resources and can be disabled from:

**Main Menu → Network Settings → WIFI MONITOR SERVICE**

---

# Feature Screenshots

Screenshots of the new EmulationStation features are below.

<p align="center">
<img width="320" height="240" alt="main-menu" src="https://github.com/user-attachments/assets/7feeb6f7-8491-4972-a96f-1b4468697b43" />
<img width="320" height="240" alt="display-settings" src="https://github.com/user-attachments/assets/2fa33912-5763-4eaf-ac1d-f2e4c698e7cc" />
<img width="320" height="240" alt="UI-settings" src="https://github.com/user-attachments/assets/08ca98dc-fd13-4b9b-bc21-728fb127ed46" />
<img width="320" height="240" alt="network-settings" src="https://github.com/user-attachments/assets/eff454a4-6959-4852-8430-13ab0025524c" />
<img width="320" height="240" alt="sound-settings" src="https://github.com/user-attachments/assets/ea8b675d-5d7e-4e51-8114-1a32481fff05" />
<img width="320" height="240" alt="performance-settings" src="https://github.com/user-attachments/assets/d8e93d19-0056-44b4-a759-d8f8424b0d9d" />
<img width="320" height="240" alt="advanced-settings1" src="https://github.com/user-attachments/assets/25a15d3c-00ee-4dc9-831a-5f14d0342ef7" />
<img width="320" height="240" alt="advanced-settings2" src="https://github.com/user-attachments/assets/42c54ecd-3753-484e-9d0d-e09c52b2bd08" />
</p>