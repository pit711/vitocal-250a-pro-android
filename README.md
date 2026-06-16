# Vitocal 250-A Pro — Dashboard (Android)

[![Download](https://img.shields.io/badge/Download-APK-3DDC84?logo=android&logoColor=white)](../../releases/latest)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/711it)
[![PayPal](https://img.shields.io/badge/PayPal-tip-00457C?logo=paypal&logoColor=white)](https://paypal.me/711IT)

Inoffizielle Android-App, die deine **Viessmann Vitocal 250-A Pro** Wärmepumpe
direkt per **Modbus/TCP** im lokalen Netz ausliest und live anzeigt — ohne PC,
ohne Cloud-Konto, ohne Server. **Nur lesend** (read-only).

*Unofficial Android app that reads your **Viessmann Vitocal 250-A Pro** heat pump
directly over **Modbus/TCP** on your local network and shows it live — no PC, no
cloud account, no server. **Read-only.***

<p align="center">
  <img src="docs/01-dashboard.png" width="30%" alt="Dashboard" />
  <img src="docs/02-all-data.png" width="30%" alt="Alle Daten / All data" />
  <img src="docs/03-settings.png" width="30%" alt="Einstellungen / Settings" />
</p>

---

## 🇩🇪 Deutsch

### Installation

1. **APK herunterladen:** auf der [Releases-Seite](../../releases/latest) die Datei
   `vitocal-250a-pro-v1.0.apk` laden.
2. Beim Öffnen fragt Android nach der Erlaubnis **„Unbekannte Apps installieren"** —
   für deinen Browser bzw. Dateimanager erlauben.
3. APK antippen → **Installieren**.

> Hinweis Xiaomi/HyperOS: Bei der Installation kann „aus Sicherheitsgründen
> blockiert" erscheinen — über **„Trotzdem installieren"** bestätigen.

### Voraussetzungen

- Android 8.0 oder neuer.
- Smartphone im **gleichen WLAN** wie die Wärmepumpe.
- Eine Vitocal 250-A Pro mit Siemens-Climatix-Steuerung und aktiviertem
  Modbus/TCP (Port 502).

### Bedienung

1. **Erststart:** Einmalig den Hinweis bestätigen. Die App **sucht die Wärmepumpe
   automatisch** im Netzwerk — keine IP-Eingabe nötig. (Findet sie nichts, kannst
   du die IP-Adresse manuell eingeben.)
2. **Dashboard:** Live-Werte als Kacheln (Temperaturen, Druck, Verdichter,
   Puffer, Warmwasser, Heizkreise, Energiezähler …). Farben zeigen kalt → heiß.
   Kacheln lassen sich per **langem Drücken** umsortieren.
3. **Alle Daten:** durchsuchbare Liste aller Register (Adresse, Gruppe, Wert).
4. **Teilen:** über das Teilen-Symbol oben rechts die aktuellen Werte als **PDF**
   versenden oder drucken.
5. **Einstellungen:** mehrere Wärmepumpen verwalten (hinzufügen, **umbenennen**,
   löschen, wechseln), Such-Funktion und **Abrufintervall** (2–60 s) einstellen.

### Hinweis

Diese App ist ein inoffizielles, privates Projekt und steht in **keiner Verbindung
zur Viessmann Climate Solutions SE**. „Viessmann" und „Vitocal" sind Marken ihrer
jeweiligen Inhaber. Die App liest ausschließlich Daten und **verändert keine
Einstellungen** der Wärmepumpe. Nutzung auf eigene Gefahr, keine Haftung.

### Unterstützen

Die App ist kostenlos und werbefrei. Wenn sie dir hilft:
- ☕ **Ko-fi:** https://ko-fi.com/711it
- 💸 **PayPal:** https://paypal.me/711IT

---

## 🇬🇧 English

### Installation

1. **Download the APK:** from the [Releases page](../../releases/latest), get
   `vitocal-250a-pro-v1.0.apk`.
2. When opening it, Android asks to allow **"Install unknown apps"** — allow it
   for your browser / file manager.
3. Tap the APK → **Install**.

> Xiaomi/HyperOS note: installation may be "blocked for security" — confirm with
> **"Install anyway"**.

### Requirements

- Android 8.0 or newer.
- Phone on the **same Wi-Fi** as the heat pump.
- A Vitocal 250-A Pro with Siemens Climatix controller and Modbus/TCP (port 502)
  enabled.

### Usage

1. **First launch:** acknowledge the one-time notice. The app **finds the heat
   pump automatically** on the network — no IP entry needed. (If nothing is found,
   you can enter the IP address manually.)
2. **Dashboard:** live values as tiles (temperatures, pressure, compressor,
   buffer tank, DHW, heating circuits, energy meters …). Colours show cold → hot.
   **Long-press** a tile to reorder.
3. **All data:** searchable list of every register (address, group, value).
4. **Share:** use the share icon (top right) to send the current readings as a
   **PDF** or print them.
5. **Settings:** manage several heat pumps (add, **rename**, delete, switch),
   re-run discovery, and set the **poll interval** (2–60 s).

### Disclaimer

This is an unofficial, private project and is **not affiliated with Viessmann
Climate Solutions SE**. "Viessmann" and "Vitocal" are trademarks of their
respective owners. The app only reads data and **never changes** any heat-pump
settings. Use at your own risk; no warranty.

### Support

The app is free and ad-free. If it helps you:
- ☕ **Ko-fi:** https://ko-fi.com/711it
- 💸 **PayPal:** https://paypal.me/711IT
