# 📡 Rclone Pro Dashboard | Multi-Client Edition

[![Docker](https://img.shields.io/badge/Docker-supported-blue.svg?logo=docker&logoColor=white)](https://www.docker.com/)
[![PHP](https://img.shields.io/badge/PHP-8.2-777bb4.svg?logo=php&logoColor=white)](https://www.php.net/)
[![Rclone](https://img.shields.io/badge/Rclone-v1.6x-orange.svg?logo=rclone&logoColor=white)](https://rclone.org/)
[![Hardware](https://img.shields.io/badge/Hardware-HP--Gen8-orange.svg)](https://www.hpe.com)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

Ein hochspezialisiertes Web-Interface zur Steuerung und Überwachung von **OneDrive-Backups**. Ursprünglich für den **HP ProLiant MicroServer Gen8** entwickelt, bietet dieses Dashboard eine plattformunabhängige Lösung, um komplexe rclone-Prozesse auf jedem Rechner übersichtlich zu visualisieren und zu verwalten.

<img width="1920" height="1080" alt="2026-04-24 22_51_33-RClone __ OneDrive Pro Dashboard" src="https://github.com/user-attachments/assets/4e60340a-3001-45ab-8df1-b91e124c9496" />
---

## 🌟 Kern-Features

* **🚀 Live-Monitoring:** Echtzeit-Visualisierung von Fortschritt (%), Übertragungsrate (MB/s) und Dateistatistiken.
* **📟 Smart Terminal:** Intelligentes Log-Fenster, das technisches "Rauschen" filtert und nur relevante Datei-Aktionen sowie Validierungsergebnisse zeigt.
* **🛡️ Hash-Validierung:** Automatischer bit-genauer Check nach jedem Transfer zur Sicherstellung der Datenintegrität.
* **📊 Storage-Insights:** Live-Status des lokalen Speichers (z.B. SAS-Arrays) und des Cloud-Kontingents.
* **🎛️ Master-Manager:** Ein leistungsstarkes CLI-Tool (V8) für Wartung, 1-Klick-Restores und Log-Bereinigung.

---

## 📂 Verzeichnisstruktur

Das Dashboard ist modular aufgebaut und lässt sich einfach auf mehrere Rechner ausrollen:

```text
/opt/rclone-dashboard/
├── 🐋 docker-compose.yml   # Container-Orchestrierung
├── 🏗️ Dockerfile           # PHP-Apache Environment
├── 🌐 index.php            # Modernes Frontend (JS/CSS)
├── ⚙️ api.php              # JSON-Backend & Log-Parser
├── 🕹️ control.php          # Befehls-Schnittstelle
├── 🚀 engine.sh            # rclone Transfer-Logik
└── 🛠️ dashboard-manager.sh # Master-Management Skript (V8)

## 🚀 Installation & Deployment

### 1. Voraussetzungen
* **Docker & Docker-Compose** müssen installiert sein.
* **rclone** muss auf dem Host-System konfiguriert sein (Standard-Remote: `OneDrive:`).

### 2. Schnellstart
Klone das Repository nach `/opt` und wechsle direkt in den Projektordner:

```bash
cd /opt && \
git clone [https://github.com/DEIN-PROFIL/rclone-dashboard.git](https://github.com/DEIN-PROFIL/rclone-dashboard.git) && \
cd rclone-dashboard
