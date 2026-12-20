# ⚡ Deye Wallbox & Inverter Watcher Suite

[![Release](https://img.shields.io/badge/release-v1.5-blue.svg)](https://github.com/juergen874/wallbox-watcher/releases)
[![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-green.svg)](https://www.python.org/)
[![Platform Termux/Linux](https://img.shields.io/badge/platform-Termux%20%7C%20Linux-orange.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Eine modulare Python-Suite zur Überwachung, Regelung und Fernsteuerung von:
- **Deye Smart EV Wallbox** (192.168.188.130 via Modbus TCP Port 8899, Slave 3 / Register 18 & Web-Telemetrie)
- **Deye SUN-12K-SG04LP3 Hybrid-Wechselrichter** (192.168.188.128 via Solarman V5 / Modbus TCP Port 8899, Slave 1)
- **Opel Corsa Electric** (SoC- & Ladeüberwachung über die offizielle Stellantis / Opel API)
- **Telegram Bot** mit interaktiven Inline-Buttons & Sonnenschein-Vorhersage für Zellertal

---

## 🚀 Hauptfunktionen

- ⚡ **Automatische Ladeerkennung:**  
  Erkennt in Echtzeit, sobald ein Fahrzeug an der Wallbox lädt (> 1.200 W), und sendet eine formatierte Push-Nachricht an Telegram.
- 🎯 **Dynamische Ladedauer-Berechnung (Ziel: 66% SoC):**  
  Berechnet anhand des aktuellen Fahrzeug-SoC und der Live-Ladeleistung die benötigte Energie (kWh), verbleibende Ladedauer und konkrete Ziel-Uhrzeit.
- 🔋 **Intelligente Heimspeicher-Überwachung:**  
  - **$\le$ 30% Speicher:** Automatische Empfehlung zum Pausieren des Ladevorgangs, um den Hausakku nicht tiefzuentladen.  
  - **$\ge$ 85% Speicher:** Automatische Empfehlung zum Starten des Ladens, um reichlich PV-Überschuss direkt ins Auto zu laden.
- 🌤️ **Sonnenschein-Vorhersage (Zellertal):**  
  Tägliche Abfrage der erwarteten Sonnenstunden der nächsten 3 Tage über die Open-Meteo-API.
- 🔘 **Direkte Hardware-Steuerung via Telegram:**  
  Echte Leistungsregelung der Wallbox über Modbus TCP (Port 8899, Slave 3, Register 18):
  - `[ ⏸️ Pause (0W) ]`: Setzt Ladelimit sofort auf `0 W` (stoppt Stromabgabe).
  - Stufen-Buttons: Schnellauswahl für `4.1 kW`, `5 kW` und `7.4 kW` (kein `11 kW`-Button mehr; über `/set <kW>` weiterhin bis 11 kW einstellbar).
  - Schrittweise Regelung: `[ ➖ 1 kW ]` und `[ ➕ 1 kW ]` sowie `/set <kW>` zur feinen Anpassung.
  - `[ 📊 Status ]` / `/status`: Fragt Wallbox, Inverter, Fahrzeug (inkl. Opel-Zeitstempel `Stand HH:MM`) und Wetter ab.
  - `[ 🚘 Corsa ]` / `/corsa`: Ausführliche Opel-Corsa-Electric-Details (VIN, km-Stand, SoC + kWh, SOH, Restreichweite, Ladekabel/Ladevorgang/Restladezeit, Außentemp., 12V-Batterie, Zündung, Klimatisierung, GPS-Position und Zeitstempel des Autos).
  - `[ ☀️ Deye ]` / `/deye`: Ausführliche Deye SUN-12K Live-Details über alle 4 Modbus-Registerblöcke (Betriebsstatus, PV1/PV2 W/V/A, Speicher SoC/W/V/A/Temp, Netz L1–L3 W/V & Hz, Hauslast L1–L3, Wechselrichter L1–L3 & DC-/AC-Temp, Tageszähler Heute).
- 🔒 **Kein ungewolltes Auto-Resume (Dauerhafte Leistungswahl):**  
  Die gewählte Ladeleistung bzw. Pause bleibt auch beim Ausstecken des Ladekabels exakt so eingestellt, wie vom Nutzer gewünscht. Es erfolgt kein eigenmächtiges Zurücksetzen oder automatisches Hochregeln.
- 🛡️ **Verbindungs- und API-Schutz:**  
  - Asynchrone Button-Quittierung (verhindert das Einfrieren der Telegram-App).
  - Automatischer Retry-Mechanismus und Socket-Bereinigung (`disconnect()`) für den Deye-Modbus-Port 8899.
  - Schnelles Opel-API-Timeout (`6 s`) mit bis zu **2 Retries**, **`vehicle_id`-Cache** (spart unnötige `/vehicles`-Abfragen) und **getrenntes Fehler-Handling pro Fahrzeug**, sodass ein API-Hänger bei einem Fahrzeug das andere nicht blockiert.
  - Fehler-Logging für Telegram-API und Corsa-Abrufe im Daemon-Log.
  - 5-Minuten In-Memory-Cache für Fahrzeugdaten zur Vermeidung von Opel-API-Drosselungen.

---

## 📦 Komponenten im Detail

### 1. `wallbox_watcher.py` (Hauptdienst)
Führt die 24/7-Überwachungsschleife und den Telegram-Long-Polling-Bot aus. Reagiert auf Button-Klicks, berechnet die Ladezeiten und schickt Push-Mitteilungen bei Ladebeginn/-ende oder Speicher-Schwellenwerten.

### 2. `corsa_status.py` (Opel Corsa Electric Integration)
- **Funktionsweise:** Fragt Akkustand (SoC %), Restreichweite, Kabel- und Ladestatus aller im MyOpel-Konto registrierten Fahrzeuge über die offizielle Stellantis Connected Car API ab.
- **Eigenständige Nutzung:**
  ```bash
  # Einmalige Statusabfrage beider Fahrzeuge:
  python3 corsa_status.py
  # Live-Überwachung im Terminal (alle 5 Minuten aktualisiert):
  python3 corsa_status.py --watch
  ```
- **Login & Authentifizierung:**
  Einmalig per `python3 corsa_status.py --login`. Unterstützt Tokens via `psa-token-helper.exe` oder PKCE-Webflow; Tokens werden automatisch per `refresh_token` im Hintergrund erneuert und lokal in `~/.corsa_tokens.json` gesichert.

### 3. `deye_wallbox.py` (Wallbox & Inverter Monitor)
- **Funktionsweise:** Verbindet Wallbox- und Wechselrichterdaten in einer gemeinsamen Konsolen-Übersicht.
  - **Wallbox (192.168.188.130):** Liest Ladeleistung pro Phase (L1, L2, L3), Gesamtleistung und aktives Ladelimit per HTTP-Status aus.
  - **Wechselrichter (192.168.188.128):** Fragt per Modbus TCP (Port 8899) PV-Erzeugung, Batteriespeicher-SoC und Netzbezug ab.
- **Eigenständige Nutzung:**
  ```bash
  # Einmaliger Status:
  python3 deye_wallbox.py
  # Live-Terminal-Monitor (alle 3 Sekunden aktualisiert):
  python3 deye_wallbox.py --watch 3
  # JSON-Export für Skripte oder Home Automation:
  python3 deye_wallbox.py --json
  ```

### 4. `deye-reader/` (Umfassender Deye SUN-12K Modbus Reader)
Enthält das vollwertige Telemetrie- und Webserver-Tool für den Deye-Hybrid-Wechselrichter:
- **`deye_reader.py`:** Liest über 50 Modbus-Register aus (Solar-Strings PV1/PV2, Batteriedaten, 3-Phasen-Netzmessungen, Hauslast, Temperaturen).
- **Web-Dashboard:** Integrierter lokaler HTTP-Server mit REST-API:
  ```bash
  python3 deye-reader/deye_reader.py --web 8080
  ```
- **`deye_reader_pocketpy.py`:** Extrem leichtgewichtige Version für MicroPython / PocketPy.

### 5. `start_watcher.sh`
Start- und Watchdog-Skript für Termux. Aktiviert `termux-wake-lock`, beendet alte Instanzen sauber und startet den Watcher als stabilen Hintergrund-Daemon.

---

## 📚 Ausführliche Dokumentationen / Detailed Documentation

Für jede einzelne Komponente steht eine ausführliche Anleitung in **Deutsch** und **Englisch** im Verzeichnis [`docs/`](docs/) zur Verfügung:

| Komponente | Deutsch (DE) | English (EN) |
| :--- | :--- | :--- |
| **Deye Reader** | [📖 DEYE_READER_DE.md](docs/DEYE_READER_DE.md) | [📖 DEYE_READER_EN.md](docs/DEYE_READER_EN.md) |
| **Corsa Status** | [🚗 CORSA_STATUS_DE.md](docs/CORSA_STATUS_DE.md) | [🚗 CORSA_STATUS_EN.md](docs/CORSA_STATUS_EN.md) |
| **Deye Wallbox** | [⚡ DEYE_WALLBOX_DE.md](docs/DEYE_WALLBOX_DE.md) | [⚡ DEYE_WALLBOX_EN.md](docs/DEYE_WALLBOX_EN.md) |
| **Wallbox Watcher** | [🤖 WALLBOX_WATCHER_DE.md](docs/WALLBOX_WATCHER_DE.md) | [🤖 WALLBOX_WATCHER_EN.md](docs/WALLBOX_WATCHER_EN.md) |

---

## 🛠️ Voraussetzungen & Installation

### 1. Repository klonen & vorbereiten
```bash
git clone https://github.com/juergen874/wallbox-watcher.git
cd wallbox-watcher
chmod +x *.py *.sh deye-reader/*.py
```

### 2. Abhängigkeiten installieren
```bash
pip install -r requirements.txt
```

### 3. Konfiguration einrichten (Assistent)
```bash
python3 configure.py
# oder: python3 wallbox_watcher.py --setup
```
*(Führt interaktiv durch Telegram-Token, IP-Adressen von Wallbox & Wechselrichter, Akkugröße und Wetter-Standort).*

### 4. Dienst starten
```bash
./start_watcher.sh
```

---

## 🔒 Sicherheitshinweise
- Dieses Repository enthält **keine privaten Tokens, Passwörter, IP-Adressen oder Chat-IDs**.
- Konfigurations- und Tokendateien (`config.json`, `.wallbox_telegram.json`, `.corsa_tokens.json`) sind in `.gitignore` eingetragen und verbleiben ausschließlich lokal auf Ihrem Gerät.

---

# 🇬🇧 English Overview & Documentation

A modular Python automation and monitoring suite for:
- **Deye Smart EV Wallbox** (192.168.188.130 via Modbus TCP Port 8899, Slave 3 / Register 18 & Web Telemetry)
- **Deye SUN-12K-SG04LP3 Hybrid Inverter** (192.168.188.128 via Solarman V5 / Modbus TCP Port 8899, Slave 1)
- **Opel Corsa Electric** (Battery SoC & telemetry via the official Stellantis Connected Car API)
- **Telegram Bot** featuring interactive inline buttons & weather forecast for Zellertal

---

## 🚀 Key Features

- ⚡ **Automated Charging Session Detection:**  
  Detects when a vehicle starts charging (> 1,200 W) and sends an immediate push notification to Telegram.
- 🎯 **Dynamic Charge Time Calculation (Target: 66% SoC):**  
  Calculates required energy (kWh), remaining charge duration, and target clock time based on vehicle SoC and real charging power.
- 🔋 **Smart Home Storage Management:**  
  - **$\le$ 30% Storage:** Advisory alert to pause EV charging to prevent draining the home storage battery.  
  - **$\ge$ 85% Storage:** Advisory alert recommending EV charging to consume solar surplus.
- 🌤️ **Solar Forecast (Zellertal):**  
  Daily sunshine hours forecast for the upcoming 3 days via the Open-Meteo API.
- 🔘 **Direct Hardware Control via Telegram:**  
  Real-time power limit control via Modbus TCP (Port 8899, Slave 3, Register 18):
  - `[ ⏸️ Pause (0W) ]`: Immediately sets charge limit to `0 W` (suspends charging).
  - Quick power buttons: Preset buttons for `4.1 kW`, `5 kW`, and `7.4 kW` (`11 kW` button removed; `/set <kW>` still supports up to 11 kW).
  - Fine adjustment: `[ ➖ 1 kW ]`, `[ ➕ 1 kW ]`, and `/set <kW>` command.
  - `[ 📊 Status ]` / `/status`: Live refresh of Wallbox, Inverter, Vehicle (including Opel `Stand HH:MM` timestamp), and Weather.
  - `[ 🚘 Corsa ]` / `/corsa`: Detailed Opel Corsa Electric telemetry (VIN, odometer, SoC + kWh, SOH, range, plug/charging status/remaining time, ambient temp, 12V battery, ignition, preconditioning, GPS coordinates, and vehicle timestamp).
  - `[ ☀️ Deye ]` / `/deye`: Detailed Deye SUN-12K live view across all 4 Modbus register blocks (status, PV1/PV2 W/V/A, battery SoC/W/V/A/temp, grid L1–L3 W/V & Hz, load L1–L3, inverter L1–L3 & DC/AC temps, and daily energy totals).
- 🔒 **Persistent Power Settings (No Auto-Resume):**  
  The selected charging limit or pause state remains persistent even when unplugging the vehicle cable. No unexpected automatic resumption or resetting to full power occurs.
- 🛡️ **Network & API Resilience:**  
  - Instant asynchronous callback acknowledgement for Telegram buttons.
  - Automatic retry and socket cleanup (`disconnect()`) for the Deye Modbus port 8899.
  - Fast Opel API timeout (`6 s`) with up to **2 retries**, **`vehicle_id` caching** (avoids redundant `/vehicles` calls), and **per-vehicle error isolation** so a timeout on one vehicle does not block the other.
  - Error logging for Telegram API and Corsa fetches in the daemon log.
  - 5-minute in-memory cache for vehicle data to prevent Stellantis API throttling.

---

## 📦 Detailed Module Documentation

| Component | German (DE) | English (EN) |
| :--- | :--- | :--- |
| **Deye Reader** | [📖 DEYE_READER_DE.md](docs/DEYE_READER_DE.md) | [📖 DEYE_READER_EN.md](docs/DEYE_READER_EN.md) |
| **Corsa Status** | [🚗 CORSA_STATUS_DE.md](docs/CORSA_STATUS_DE.md) | [🚗 CORSA_STATUS_EN.md](docs/CORSA_STATUS_EN.md) |
| **Deye Wallbox** | [⚡ DEYE_WALLBOX_DE.md](docs/DEYE_WALLBOX_DE.md) | [⚡ DEYE_WALLBOX_EN.md](docs/DEYE_WALLBOX_EN.md) |
| **Wallbox Watcher** | [🤖 WALLBOX_WATCHER_DE.md](docs/WALLBOX_WATCHER_DE.md) | [🤖 WALLBOX_WATCHER_EN.md](docs/WALLBOX_WATCHER_EN.md) |

---

## 🛠️ Quick Installation

```bash
# 1. Install dependencies
pip install requests pysolarmanv5

# 2. Clone repository
git clone https://github.com/juergen874/wallbox-watcher.git
cd wallbox-watcher
chmod +x *.py *.sh deye-reader/*.py

# 3. Configure Telegram Bot
python3 wallbox_watcher.py --setup

# 4. Start 24/7 background daemon
./start_watcher.sh
```

---

## 📄 License
MIT License - Free to use and adapt.
