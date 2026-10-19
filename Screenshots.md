# ShareOS – Documentation & UI Walkthrough

**ShareOS** is a free, modern firmware for D-Link NAS boxes (such as the D-Link DNS-320L-rev-Ax), derived from Alt-F[cite: 47]. Built on Buildroot, Linux (Kernel 6.18.57), and BusyBox, it adopts the proven operating model of OpenWrt (UCI, ubus, rpcd, ucode) and is released under the GPLv2 license[cite: 47].

This wiki page provides a complete visual tour of the ShareOS web interface and explains every feature in detail.

---

## Table of Contents

1. [Login & Authentication](#1-login--authentication)
2. [Overview (System Dashboard & Live Monitoring)](#2-overview-system-dashboard--live-monitoring)
3. [Storage (Volumes, Drives, RAID & Internal Flash)](#3-storage-volumes-drives-raid--internal-flash)
4. [Shares (Network Shares, File Browser, Users & Groups)](#4-shares-network-shares-file-browser-users--groups)
5. [Services (System Daemons & Autostart)](#5-services-system-daemons--autostart)
6. [Apps (App Management, Store & Web Applications)](#6-apps-app-management-store--web-applications)
7. [Cloud (Cloud Sync via rclone)](#7-cloud-cloud-sync-via-rclone)
8. [Paperless-ngx Integration](#8-paperless-ngx-integration)
9. [System (Firmware, Notifications, Network, Hardware & Appearance)](#9-system-firmware-notifications-network-hardware--appearance)

---

## 1. Login & Authentication

Before accessing the administration interface, users authenticate via a clean, terminal-inspired login screen[cite: 49, 50, 51]. Administrators log in using the `root` account[cite: 13, 49]. Enabling the **Stay logged in (7 days)** toggle keeps the session active in the current browser for a full week[cite: 49, 50, 51]. The login page automatically reflects the globally configured theme (Light or Dark mode), the chosen system accent color, and the optional CRT scanline effect[cite: 4, 39, 49, 50, 51].

### Login Screen – Light Mode (Blue Accent)
![Login Light Mode](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-21_00_45.png)[cite: 50]

### Login Screen – Dark Mode (Blue Accent)
![Login Dark Mode Blue](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-21_00_11.png)[cite: 49]

### Login Screen – Retro Terminal Look (Dark Mode, Green Accent & Scanlines)
![Login Dark Mode Green](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-21_01_05.png)[cite: 51]

---

## 2. Overview (System Dashboard & Live Monitoring)

The **OVERVIEW** tab serves as the central dashboard of ShareOS, automatically refreshing all live system metrics every 5 seconds[cite: 5, 6, 48]:

* **Header Bar:** Displays the device hostname (`shareos`), hardware model (`D-Link DNS-320L-rev-Ax`), firmware version (`ShareOS 0.1.0-beta.10`), and IPv4 address on the left[cite: 5, 6, 48]. On the top right, it shows the current uptime status (`ONLINE`), quick theme toggle (moon icon), power menu button, system clock, and current date[cite: 5, 6, 48].
* **LOAD:** Monitors real-time CPU usage, RAM consumption, board temperature (with `board control active` status), fan state, Flash usage, and Linux system load averages[cite: 5, 6, 48].
* **NETWORK (eth0):** Features a live 10-minute traffic graph for incoming (`rx`) and outgoing (`tx`) data rates alongside link speed (`1000 Mbit/s`), IPv4 address/subnet, gateway, DNS server, and MAC address[cite: 5, 6, 48].
* **STATUS, DRIVES & SERVICES:** Summarizes firmware and boot state (`Flash (UBI)`), installed hard drives (`sda`, `sdb`), and active background services (`9 / 9 running`)[cite: 5, 6, 48]. Using the toggle icon on the right side of each section header, users can seamlessly switch between a visual **Card View** and a compact **Table View**[cite: 5, 6, 48].

### Overview Dashboard – Card View (Light Mode)
![Overview Card View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_26_25.png)[cite: 5]

### Overview Dashboard – Table View (Light Mode)
![Overview Table View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_26_59.png)[cite: 6]

### Overview Dashboard – Table View (Dark Mode)
![Overview Dark Mode](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_59_47.png)[cite: 48]

---

## 3. Storage (Volumes, Drives, RAID & Internal Flash)

The **STORAGE** tab manages physical disks, RAID arrays, power-saving settings, and internal flash memory[cite: 7, 8]:

* **VOLUMES:** Displays configured storage pools such as `daten` (`/mnt/daten` on `/dev/md0`), shown here as an `ext4` **Mirror (RAID 1)** array with both disks active (`UU`) and designated as the storage location for `APPS`[cite: 7, 8]. Volumes can be unmounted (**Unmount**) or removed (**Remove**) directly from this panel[cite: 7, 8].
* **DRIVES:** Lists all detected physical hard drives (`Bay · sda` with 2 TB and `Bay · sdb` with 1 TB), their partition layout (`swap` and `RAID member of md0`), and provides actions to query drive health (**Read SMART**) or wipe individual disks (**Erase & format**)[cite: 7, 8].
* **SETTINGS (Spindown & Storage Wizard):**
  * **Spindown:** Configures the idle timeout (e.g., `10 minutes`) before disks spin down to save power and reduce wear, while also displaying active swap usage (`sda1, sdb1`) and the application directory (`/mnt/daten/.shareos`)[cite: 7, 8].
  * **Set up again:** Clicking **Start wizard**