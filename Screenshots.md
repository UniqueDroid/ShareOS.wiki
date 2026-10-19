# ShareOS – Dokumentation & Funktionsübersicht (UI-Tour)

**ShareOS** ist eine freie, moderne Firmware für D-Link NAS-Geräte (wie die D-Link DNS-320L-rev-Ax), die als Weiterentwicklung von Alt-F entstanden ist[cite: 47]. Das System basiert auf Buildroot, Linux (Kernel 6.18.57) und BusyBox, nutzt das bewährte Betriebsmodell von OpenWrt (UCI, ubus, rpcd, ucode) und steht unter der GPLv2-Lizenz[cite: 47].

Diese Wiki-Seite führt durch sämtliche Bereiche der Weboberfläche und dokumentiert alle Funktionen anhand der entsprechenden System-Screenshots.

---

## Inhaltsverzeichnis

1. [Login & Authentifizierung](#1-login--authentifizierung)
2. [Overview (Systemübersicht & Live-Monitoring)](#2-overview-systemübersicht--live-monitoring)
3. [Storage (Laufwerke, RAID & Flash-Speicher)](#3-storage-laufwerke-raid--flash-speicher)
4. [Shares (Freigaben, Dateimanager, Benutzer & Gruppen)](#4-shares-freigaben-dateimanager-benutzer--gruppen)
5. [Services (Systemdienste & Autostart)](#5-services-systemdienste--autostart)
6. [Apps (App-Verwaltung, Store & Web-Applikationen)](#6-apps-app-verwaltung-store--web-applikationen)
7. [Cloud (Cloud-Sync mit rclone)](#7-cloud-cloud-sync-mit-rclone)
8. [Paperless-ngx Integration](#8-paperless-ngx-integration)
9. [System (Firmware, Benachrichtigungen, Netzwerk, Hardware & Design)](#9-system-firmware-benachrichtigungen-netzwerk-hardware--design)

---

## 1. Login & Authentifizierung

Vor dem Zugriff auf die Systemverwaltung erfolgt die Anmeldung über eine aufgeräumte Login-Maske[cite: 49, 50, 51]. Administratoren melden sich hier standardmäßig mit dem Benutzer `root` an[cite: 13, 49]. Über den Schalter **Stay logged in (7 days)** bleibt die Sitzung im Browser für sieben Tage gespeichert[cite: 49, 50, 51]. Die Login-Seite übernimmt automatisch das systemweit eingestellte Farbschema (Hell/Dunkel sowie die gewählte Akzentfarbe und den optionalen Scanline-Effekt)[cite: 4, 39, 49, 50, 51].

### Login im Hellen Design (Light Mode, Akzentfarbe Blau)
![Login Light Mode](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-21_00_45.png)[cite: 50]

### Login im Dunklen Design (Dark Mode, Akzentfarbe Blau)
![Login Dark Mode Blue](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-21_00_11.png)[cite: 49]

### Login im Retro-Terminal-Look (Dark Mode, Akzentfarbe Grün mit Scanlines)
![Login Dark Mode Green](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-21_01_05.png)[cite: 51]

---

## 2. Overview (Systemübersicht & Live-Monitoring)

Der Reiter **OVERVIEW** ist das zentrale Dashboard von ShareOS und aktualisiert sämtliche Systemmetriken live alle 5 Sekunden[cite: 5, 6, 48]:

* **Kopfbereich:** Zeigt den Hostnamen (`shareos`), das Hardware-Modell (`D-Link DNS-320L-rev-Ax`), die installierte Version (`ShareOS 0.1.0-beta.10`), die aktuelle IP-Adresse sowie rechts oben den Online-Status, den Umschalter für das Farbschema (Mond-Icon), den Power-Button und die Systemuhrzeit[cite: 5, 6, 48].
* **LOAD:** Überwacht CPU-Auslastung, RAM-Verbrauch, Systemtemperatur (inkl. Hinweis `board control active`), Lüfterstatus und Flash-Speicherbelegung[cite: 5, 6, 48].
* **NETWORK (eth0):** Stellt den Netzwerkdurchsatz (Empfangen `rx` / Senden `tx`) der letzten 10 Minuten als Live-Diagramm dar und listet Verbindungsgeschwindigkeit (`1000 Mbit/s`), IPv4-Adresse, Gateway, DNS und MAC-Adresse auf[cite: 5, 6, 48].
* **STATUS, DRIVES & SERVICES:** Zeigt die Eckdaten zur gebooteten Firmware, den erkannten Festplatten (`sda`, `sdb`) sowie den laufenden Hintergrunddiensten[cite: 5, 6, 48]. Über das kleine Umschalt-Icon am rechten Rand jeder Sektion lässt sich die Darstellung flexibel zwischen einer **Kachelansicht (Cards)** und einer kompakten **Tabellenansicht (List)** wechseln[cite: 5, 6, 48].

### Übersicht in der Kachelansicht (Card View)
![Overview Card View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_26_25.png)[cite: 5]

### Übersicht in der Tabellenansicht (Table View)
![Overview Table View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_26_59.png)[cite: 6]

### Übersicht im Dark Mode (Tabellenansicht)
![Overview Dark Mode](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_59_47.png)[cite: 48]

---

## 3. Storage (Laufwerke, RAID & Flash-Speicher)

Unter **STORAGE** werden Datenträger, RAID-Verbünde und der interne Speicher des NAS verwaltet[cite: 7, 8]:

* **VOLUMES:** Zeigt eingerichtete Speicher-Pools wie das Volume `daten` (`/mnt/daten` auf `/dev/md0`), das hier als **Mirror (RAID 1)** mit `ext4` formatiert ist und auch als Speicherort für Apps (`APPS`) dient[cite: 7, 8]. Volumes lassen sich hier aushängen (**Unmount**) oder entfernen (**Remove**)[cite: 7, 8].
* **DRIVES:** Listet die physischen Laufwerke in den Einschüben auf (z. B. `Bay · sda` mit 2 TB und `Bay · sdb` mit 1 TB), inklusive ihrer Partitionierung (`swap` und `RAID member of md0`)[cite: 7, 8]. Über **Read SMART** lassen sich Diagnosedaten abrufen und über **Erase & format** einzelne Platten formatieren[cite: 7, 8].
* **SETTINGS (Spindown & Setup-Assistent):**
  * **Spindown:** Konfiguriert die Ruhezeit der Festplatten (z. B. `10 minutes`), um Strom zu sparen und Verschleiß zu reduzieren, und zeigt die aktive Swap-Nutzung sowie das App-Verzeichnis (`/mnt/daten/.shareos`) an[cite: 7, 8].
  * **Set up again:** Über **Start wizard** kann der Einrichtungsassistent erneut gestartet werden, um ausgewählte Laufwerke komplett neu zu formatieren und einzurichten[cite: 7, 8].
* **INTERNAL FLASH:** Visualisiert die Belegung des internen 128 MB NAND-Flashspeichers (`UBI`), aufgeteilt in `/overlay` (für Einstellungen & Pakete), `/rom` (das schreibgeschützte Basissystem) und `/tmp` (RAM-Disk)[cite: 7, 8].

### Storage-Verwaltung in der Kachelansicht
![Storage Card View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_27_22.png)[cite: 7]

### Storage-Verwaltung in der Tabellenansicht
![Storage Table View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_27_51.png)[cite: 8]

---

## 4. Shares (Freigaben, Dateimanager, Benutzer & Gruppen)

Der Menüpunkt **SHARES** bündelt die gesamte Datei- und Zugriffsverwaltung in vier Untermenüs: **SHARES**, **FILES**, **USER** und **GROUPS**[cite: 9].

### 4.1 Netzwerkfreigaben (Shares) & Protokolle (SMB / NFS)
Hier werden freigegebene Ordner verwaltet und die Dateidienste konfiguriert[cite: 9, 10, 11]:
* **Eingerichtete Freigaben:** Zeigt bestehende Shares (wie `test` unter `/mnt/daten/test`) samt aktivem Protokoll (`SMB`), Berechtigungen (`rw`) und Netzwerkpfad (`\\shareos\test`) in Kachel- oder Tabellenform[cite: 9, 10].
* **SMB (Windows, macOS, Linux):** Aktiviert den SMB-Server, legt die Arbeitsgruppe (`SKYNETGROUP`) fest und zeigt die direkten Verbindungsadressen für Windows (`\\shareos\<freigabe>`) sowie macOS/Linux (`smb://10.242.1.20/<freigabe>`)[cite: 9, 10].
* **NFS (Linux, Proxmox):** Ermöglicht die Bereitstellung von NFS-Shares ohne Benutzerkonten auf Basis von IP-/Netzwerkfreigaben (inkl. Beispielbefehl zum Mounten)[cite: 9, 10].

#### Freigaben in der Kachelansicht
![Shares Card View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_28_10.png)[cite: 9]

#### Freigaben in der Tabellenansicht
![Shares Table View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_29_11.png)[cite: 10]

#### Neue Freigabe anlegen (New Share)
Ein Klick auf **New share** öffnet das Formular zum Erstellen einer Freigabe[cite: 10, 11]. Hier werden Name, Laufwerk, Zielordner und Beschreibung festgelegt[cite: 11]. Darunter lässt sich der Zugriff per **SMB** (inkl. optionalem Gastzugriff ohne Passwort sowie granularen Rechten wie `no access`, `read only` oder `read & write` pro Benutzer und Gruppe) und per **NFS** (inkl. Schreibrechten und erlaubten Client-IPs/Subnetzen wie `192.168.1.0/24`) steuern[cite: 11].

![New Share Form](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_29_26.png)[cite: 11]

---

### 4.2 Integrierter Dateibrowser (Files)
Unter **SHARES → FILES** bietet ShareOS einen vollwertigen Web-Dateimanager, um direkt im Browser durch die Volumes (z. B. `daten`) zu navigieren[cite: 12]. Dateien und Ordner lassen sich per Drag-and-Drop hochladen oder über die Aktionsleiste erstellen (**New folder**), hochladen (**Upload**), umbenennen (**Rename**), verschieben (**Move**), kopieren (**Copy**) und löschen (**Delete**)[cite: 12]. Über den Schalter **Hidden** werden versteckte Systemdateien ein- oder ausgeblendet[cite: 12].

![File Browser](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_29_54.png)[cite: 12]

---

### 4.3 Benutzerverwaltung (User) & Alt-F-Migration
Im Bereich **SHARES → USER** werden die Benutzerkonten verwaltet[cite: 13, 14, 15]. ShareOS unterscheidet dabei drei Rollen[cite: 13, 14, 15]:
1. **Administrator:** Vollzugriff auf das gesamte System inklusive SSH (`root` ist immer Administrator)[cite: 13, 14, 15].
2. **User:** Besitzt einen eigenen persönlichen Bereich („My ShareOS“) in der Weboberfläche[cite: 13, 14, 15].
3. **Shares only:** Kann ausschließlich auf Netzwerkfreigaben zugreifen, hat jedoch keinen Login für die Weboberfläche[cite: 13, 14, 15].

#### Benutzerliste in der Tabellenansicht
![User Table View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_30_30.png)[cite: 13]

#### Benutzerliste in der Kachelansicht
![User Card View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_30_48.png)[cite: 14]

#### Rückwechsel zur Tabellenansicht vor dem Anlegen/Importieren
![User Table View Return](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_31_15.png)[cite: 15]

#### Neuen Benutzer anlegen (New User)
Über **New user** werden Benutzername, vollständiger Name, Rolle, das Laufwerk für den persönlichen Ordner sowie ein optionales Speicherlimit in GB (`0 = unlimited`) und das Passwort vergeben[cite: 15, 16]. Zudem lässt sich per Schalter festlegen, ob der Nutzer eigene Cloud-Sync-Jobs erstellen darf und ob er Zugriff auf den Web-Dateibrowser für seinen persönlichen Ordner erhält, sowie welchen Gruppen er angehört[cite: 16].

![New User Form](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_31_27.png)[cite: 16]

#### Benutzer aus Alt-F importieren (Import from Alt-F)
Für Umsteiger von der Vorgänger-Firmware Alt-F bietet der Button **Import from Alt-F** eine direkte Migrationsfunktion: Bestehende Benutzer und Gruppen samt Passwörtern und persönlichen Ordnern werden aus den gespeicherten Alt-F-Einstellungen automatisch übernommen (mit der Rolle „Shares only“)[cite: 17].

![Import Users from Alt-F Modal](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_31_54.png)[cite: 17]

---

### 4.4 Gruppenverwaltung (Groups)
Unter **SHARES → GROUPS** lassen sich Benutzergruppen (wie `testgroup`) übersichtlich einsehen, löschen oder über den Dialog **New group** neu erstellen, um Zugriffsrechte auf Freigaben effizient für mehrere Nutzer gleichzeitig zu vergeben[cite: 18, 19].

#### Gruppenübersicht
![Groups Overview](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_32_19.png)[cite: 18]

#### Neue Gruppe erstellen (New Group Dialog)
![New Group Modal](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_32_49.png)[cite: 19]

---

## 5. Services (Systemdienste & Autostart)

Der Reiter **SERVICES** erlaubt die direkte Kontrolle über sämtliche System- und Netzwerkdienste der Box[cite: 20, 21, 22]:
* **Netzwerkname (mDNS / `avahi-daemon`):** Macht das NAS unter `<name>.local` im lokalen Netz auffindbar[cite: 20, 21, 22].
* **Board control (`board`):** Steuert Lüfter, Temperatursensoren, Gehäusetasten und die MCU-Uhr[cite: 20, 21, 22].
* **Scheduler (`crond`):** Führt zeitgesteuerte Hintergrundaufgaben aus[cite: 20, 21, 22].
* **SSH / SFTP (`dropbear`):** Stellt den verschlüsselten Terminal- und Dateizugriff über Port 22 bereit[cite: 20, 21, 22].
* **Time (NTP / `ntpd`):** Synchronisiert die System- und Hardwareuhrzeit über das Netzwerk[cite: 20, 21, 22].
* **API (`rpcd`), System log (`syslogd`), System bus (`ubus`) & Web interface (`uhttpd`):** Essenzielle Kerndienste für den Betrieb der Weboberfläche und die interne Prozesskommunikation[cite: 20, 21, 22].

### 5.1 Dienststatus (Status – Start, Stop, Restart)
Im Untermenü **STATUS** können Dienste im laufenden Betrieb per Klick neu gestartet (**Restart**) oder gestoppt (**Stop**) werden (systemkritische Dienste wie `board`, `rpcd`, `ubus` und `uhttpd` lassen sich nur neu starten, damit die Box bedienbar bleibt)[cite: 20, 21, 22].

#### Dienste in der Tabellenansicht
![Services Table View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_33_07.png)[cite: 20]

#### Dienste in der Kachelansicht
![Services Card View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_33_21.png)[cite: 21]

### 5.2 Autostart-Konfiguration
Unter **SERVICES → AUTOSTART** wird über Schalter festgelegt, welche optionalen Dienste beim Einschalten der Box automatisch mitstarten sollen[cite: 22].

![Services Autostart](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_33_36.png)[cite: 22]

---

## 6. Apps (App-Verwaltung, Store & Web-Applikationen)

Über das Modul **APPS** lässt sich ShareOS modular um Web-Anwendungen erweitern[cite: 23, 24, 25, 26]. Aus Sicherheitsgründen laufen Web-Apps auf einem eigenen Port (`8081` bzw. `8444` für HTTPS) getrennt vom Administrations-Login[cite: 2, 3, 23, 24].

### 6.1 Installierte Apps (Installed)
Listet alle auf dem System installierten Anwendungen wie **Webpad** und **WebTerm** inklusive Versionsnummer, verfügbaren Updates, Sichtbarkeitseinstellungen (**User**) sowie Buttons zum Öffnen (**Open**), Aktualisieren (**Refresh**) oder Deinstallieren (**Remove**) auf[cite: 23, 24].

#### Installierte Apps in der Kachelansicht
![Installed Apps Card View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_33_57.png)[cite: 23]

#### Installierte Apps in der Tabellenansicht
![Installed Apps Table View](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_34_11.png)[cite: 24]

### 6.2 App Store & Manuelle Paketinstallation (Store)
Unter **APPS → STORE** kann der gewünschte Release-Kanal (z. B. `Beta (also pre-releases)`) gewählt und der Katalog aktualisiert werden[cite: 25]. Rechts daneben bietet **INSTALL PACKAGE** die Möglichkeit, eigene oder heruntergeladene `.sapp`-Pakete (erstellt mit `tools/build.py`) direkt vom PC hochzuladen und zu installieren[cite: 25]. Darunter werden alle im Katalog verfügbaren Apps samt Release-Notes aufgelistet[cite: 25].

![App Store and Package Upload](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_34_37.png)[cite: 25]

### 6.3 App-Anwendungen im Einsatz: Webpad & WebTerm
* **Webpad:** Ein umfangreicher, komplett offlinefähiger Text- und Code-Editor im Browser (im Stil von Notepad++) mit Syntax-Highlighting für zahlreiche Sprachen, Code-Folding, Tabs, Suchen & Ersetzen, Lesezeichen und Makros[cite: 2, 23, 24].
* **WebTerm:** Ein Browser-Terminal im Stil von Windows Terminal / Bash mit Tab-Unterstützung, eigenem Dateisystem im Browser, JavaScript-Sandbox, direkter Brücke zu Webpad sowie Zugriff auf Systemdaten (`sysinfo`) und Logdateien der Box[cite: 3, 23, 24].

#### Webpad Code-Editor im Browserfenster
![Webpad Editor](shareos_Screenshots/Bildschirmfoto_20261019_203519.jpg)[cite: 2]

#### WebTerm Terminal im Browserfenster
![WebTerm Terminal](shareos_Screenshots/Bildschirmfoto_20261019_203538.jpg)[cite: 3]

### 6.4 Paketquellen (Sources)
Unter **APPS → SOURCES** werden die Katalog-URLs (`index.json`) verwaltet[cite: 26]. Neben dem offiziellen GitHub-Repository (`UniqueDroid/ShareOS-Apps`) können hier beliebige eigene, vertrauenswürdige App-Kataloge hinzugefügt werden[cite: 26].

![App Sources](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_36_11.png)[cite: 26]

---

## 7. Cloud (Cloud-Sync mit rclone)

Der Reiter **CLOUD** integriert **rclone (v1.75.2)** direkt in die Oberfläche, um lokale Ordner manuell oder nach Zeitplan mit Cloud-Speichern zu kopieren oder zu spiegeln[cite: 27, 28, 29]. Alle Zugangsdaten werden verschlüsselt auf der Box abgelegt, und die Jobs arbeiten äußerst ressourcenschonend im Hintergrund[cite: 27, 28, 29].

### Cloud-Sync Übersicht
![Cloud Sync Overview](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_36_29.png)[cite: 27]

### Neues Cloud-Konto per WebDAV / Nextcloud anlegen
Über **Add account** lassen sich Dienste wie **Nextcloud, ownCloud oder WebDAV** direkt durch Eingabe von Name, Server-URL, Provider, Benutzer und Passwort/App-Passwort einbinden[cite: 27, 28].

![New Cloud Account WebDAV](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_36_40.png)[cite: 28]

### Neues Cloud-Konto per `rclone.conf` (Google Drive, OneDrive, Dropbox etc.)
Für Anbieter mit OAuth-Login (wie Google Drive, OneDrive oder Dropbox) wählt man unter Typ **other - paste rclone conf** aus und fügt einfach den am PC über `rclone config` erzeugten Konfigurationsblock ein[cite: 29].

![New Cloud Account rclone conf](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_37_23.png)[cite: 29]

---

## 8. Paperless-ngx Integration

Unter **PAPERLESS** bietet ShareOS eine dedizierte Schnittstelle zu einem **Paperless-ngx** Dokumentenmanagementsystem im Netzwerk[cite: 30]:
* Man hinterlegt die Adresse des Paperless-Servers (z. B. `http://paperless.local:8000`), das Prüfintervall (z. B. `2 min`) sowie die gewünschte Aktion nach erfolgreichem Upload (z. B. `Delete file`)[cite: 30].
* Anschließend lassen sich persönliche oder gemeinsame **Inboxes (Eingangsordner)** definieren (ideal für Netzwerk-Scanner), aus denen ShareOS neue PDF-, Bild- oder Office-Dokumente vollautomatisch per API-Token an den jeweiligen Paperless-Nutzer überträgt[cite: 30].

![Paperless-ngx Integration](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_37_43.png)[cite: 30]

---

## 9. System (Firmware, Benachrichtigungen, Netzwerk, Hardware & Design)

Der Reiter **SYSTEM** umfasst neun Untermenüs zur tiefgehenden Systemkonfiguration und Wartung[cite: 31].

### 9.1 Firmware-Update & Versionsverwaltung (Firmware)
Unter **SYSTEM → FIRMWARE** prüft ShareOS direkt über GitHub (`UniqueDroid/ShareOS`) auf neue Releases[cite: 31]:
* **Online-Update & Rollback:** Zeigt die aktuell installierte Version im Vergleich zum neuesten Release, listet alle bisherigen Versionen samt Direkt-Download und Release-Notes auf und zeigt unten das vollständige Changelog[cite: 31].
* **Offline-Update & Rückwechsel zu Alt-F:** Über **INSTALL FIRMWARE FILE** können `.tar`- oder `.bin`-Dateien (optional mit `.sha256`-Prüfsumme) lokal hochgeladen werden – inklusive Unterstützung für D-Link-Firmwareformate, um bei Bedarf jederzeit problemlos zu Alt-F zurückwechseln zu können[cite: 31]. Alle Einstellungen und Pakete bleiben bei Updates erhalten[cite: 31].

![System Firmware Update](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_37_59.png)[cite: 31]

---

### 9.2 Systemmeldungen, E-Mail & Push-Benachrichtigungen (Messages)
ShareOS überprüft alle 10 Minuten automatisch RAID-Status, Volumes, Temperaturen, SMART-Werte und Updates[cite: 32]. Unter **SYSTEM → MESSAGES** werden Warnungen angezeigt und externe Benachrichtigungskanäle konfiguriert[cite: 32]:
* **E-Mail (SMTP):** Versand von Warnungen und Fehlern über einen eigenen Mailserver (inkl. STARTTLS/TLS-Verschlüsselung)[cite: 32].
* **Push-Dienst (ntfy / Gotify):** Direkte Smartphone-Push-Nachrichten über Dienste wie `ntfy` oder `Gotify`[cite: 32].
* **Grenzwerte (Limits):** Individuelle Schwellenwerte für Temperaturwarnungen (z. B. ab `55 °C`) und Speicherplatzbelegung (z. B. ab `90 %`)[cite: 32].

![System Messages and Notifications](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_39_46.png)[cite: 32]

---

### 9.3 Allgemeine Einstellungen, Backup & PWA/Widgets (General)
Unter **SYSTEM → GENERAL** finden sich zentrale Administrationswerkzeuge[cite: 33]:
* **Ersteinrichtung & Zugang:** Erneutes Starten des Setup-Assistenten (**Run first-time setup again**), Änderung des Hostnamens (**DEVICE NAME**) sowie des `root`-Passworts für Web-UI und SSH[cite: 33].
* **Back up & Restore Settings:** Exportiert sämtliche Einstellungen, Benutzer (inkl. Passwort-Hashes), Freigaben, Netzwerkkonfigurationen und das HTTPS-Zertifikat samt Schlüssel in eine `.json`-Datei (wahlweise mit **AES-256** passwortverschlüsselt) und stellt sie bei Bedarf wieder her[cite: 33].
* **App & Widgets:** Ermöglicht die Installation von ShareOS als Progressive Web App (**Install as an app**) mit eigenem Icon und Android-Shortcuts sowie die Aktivierung eines passwortfreien JSON-Status-Endpunkts (**Status for widgets**) für Smart-Home-Systeme wie Home Assistant, KWGT oder eigene Skripte[cite: 33].

![System General Settings](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_40_54.png)[cite: 33]

---

### 9.4 Uhrzeit, Zeitzone & NTP-Server (Time)
Unter **SYSTEM → TIME** wird die Systemuhrzeit verwaltet[cite: 34]. Neben der Auswahl der Zeitzone (z. B. `Europe/Berlin`) und bis zu fünf NTP-Zeitservern (oder dem heimischen Router wie `fritz.box`) synchronisiert ShareOS bei jedem Abgleich automatisch die batteriegepufferte Hardware-Uhr (RTC)[cite: 34]. Für den Offline-Betrieb lässt sich die Uhrzeit auch manuell setzen oder direkt vom verwendeten Endgerät übernehmen (**Take this device's time**)[cite: 34].

![System Time Settings](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_41_32.png)[cite: 34]

---

### 9.5 Netzwerkkonfiguration & HTTPS-Zertifikate (Network)
Unter **SYSTEM → NETWORK** werden IP-Einstellungen und Verschlüsselung gesteuert[cite: 35]:
* **IPv4 & Schutz vor Aussperrung:** Wechsel zwischen DHCP und statischer IP[cite: 35]. Bei einer Änderung wartet die Box 120 Sekunden auf eine Bestätigung unter der neuen Adresse und stellt andernfalls automatisch die vorherige Einstellung wieder her, sodass man sich nicht aussperren kann[cite: 35].
* **HTTPS & Certificate:** Aktiviert HTTPS auf Port 443, leitet HTTP-Anfragen automatisch auf HTTPS um, definiert den Domainnamen für App-Links (`shareos.skynet.lan`) und erlaubt entweder die Generierung eines neuen selbstsignierten Zertifikats oder den Upload eines eigenen PEM-Zertifikats samt Private Key[cite: 35].

![System Network and Certificates](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_42_55.png)[cite: 35]

---

### 9.6 Stromversorgung, Werksreset, Lüftersteuerung & LEDs (Power & Reset)
Das Menü **SYSTEM → POWER & RESET** steuert die Hardware-Funktionen des NAS-Gehäuses[cite: 36]:
* **Power & Factory Reset:** Sauberes Neustarten (**Restart**) oder Herunterfahren (**Power off**) des Geräts sowie Zurücksetzen aller Einstellungen auf den Werkszustand (**Reset to factory settings**), wobei das Passwort wieder auf `shareos` gesetzt wird[cite: 36].
* **Fan (Lüfterprofile):** Auswahl zwischen vordefinierten Profilen (**Quiet**, **Balanced**, **Cool**) oder komplett eigenen Temperaturschwellenwerten (**Custom values**) für die dreistufige Lüfterregelung (Aus, Halbe Kraft, Volle Kraft)[cite: 36].
* **LEDs:** Individuelle Konfiguration der Gehäuse-LEDs (blaue Status-LED z. B. als `Heartbeat`, Power-LED und rote Disk-Activity-LEDs)[cite: 36].

![System Power, Fan and LEDs](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_47_28.png)[cite: 36]

---

### 9.7 System- und Kernel-Protokolle (Logs)
Unter **SYSTEM → LOGS** lassen sich zur Fehlerdiagnose sowohl das laufende Systemprotokoll (**System (syslog)**) als auch die Hardware- und Treibermeldungen des Linux-Kernels (**Kernel (dmesg)**) direkt im Browser einsehen und per **Refresh** aktualisieren[cite: 37, 38].

#### Ansicht des Systemprotokolls (syslog)
![System Log syslog](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_48_10.png)[cite: 37]

#### Ansicht des Kernel-Protokolls (dmesg)
![Kernel Log dmesg](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_48_50.png)[cite: 38]

---

### 9.8 Erscheinungsbild, Designs & Sprachen (Appearance)
Unter **SYSTEM → APPEARANCE** lässt sich die Oberfläche umfassend personalisieren[cite: 4, 39, 40, 41, 42, 43, 44, 45, 46]:
* **Light or Dark Mode:** Wechsel zwischen hellem (**Light**) und dunklem (**Dark**) Design[cite: 4, 39, 44].
* **Accent Colour:** Vier wählbare System-Akzentfarben (**Grün**, **Rot**, **Blau** und **Grau/Schwarz bzw. Weiß**), die automatisch auch das ShareOS-Logo, das Browser-Favicon und die Login-Seite einfärben[cite: 4, 39, 40, 41, 42, 43, 44, 45, 46].
* **Scanlines & Logo:** Optionaler Retro-Scanline-Effekt für den aktuellen Browser sowie ein Schalter zum Ein- oder Ausblenden der Logo-Grafik[cite: 39].
* **Interface Language:** Mehrsprachige Oberfläche mit direkter Auswahl zwischen *English, Deutsch, 中文, हिन्दी, Español, Français, العربية, বাংলা, Português* und *Русский*[cite: 4].

#### Light Mode – Akzentfarbe Blau (mit aktivierten Scanlines)
![Appearance Light Blue Scanlines](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_49_10.png)[cite: 39]

#### Light Mode – Akzentfarbe Grün
![Appearance Light Green](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_49_30.png)[cite: 40]

#### Light Mode – Akzentfarbe Rot
![Appearance Light Red](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_50_19.png)[cite: 41]

#### Light Mode – Akzentfarbe Blau (Standardansicht)
![Appearance Light Blue](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_50_35.png)[cite: 42]

#### Light Mode – Akzentfarbe Grau / Monochrom
![Appearance Light Monochrome](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_50_57.png)[cite: 43]

#### Dark Mode – Akzentfarbe Grün
![Appearance Dark Green](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_51_12.png)[cite: 44]

#### Dark Mode – Akzentfarbe Rot
![Appearance Dark Red](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_56_09.png)[cite: 45]

#### Dark Mode – Akzentfarbe Weiß / Monochrom
![Appearance Dark White](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_57_37.png)[cite: 46]

#### Sprachauswahl-Menü (10 unterstützte Oberflächensprachen)
![Language Selection Dropdown](shareos_Screenshots/Bildschirmfoto_20261019_205754.jpg)[cite: 4]

---

### 9.9 System- & Projektinformationen (About)
Der letzte Reiter **SYSTEM → ABOUT** fasst die wichtigsten Eckdaten zur laufenden Installation (Version `0.1.0-beta.10`, Entwicklungsstadium `beta`, Hardware-Plattform `D-Link DNS-320L-rev-Ax NAS`, Kernel `Linux 6.18.57` und Boot-Medium `flash`) sowie zum Open-Source-Projekt samt Link zum offiziellen GitHub-Repository zusammen[cite: 47].

![System About](shareos_Screenshots/screencapture-shareos-skynet-lan-2026-10-19-20_59_29.png)[cite: 47]