---
layout: default
title: Ice-Traffic-Data
parent: Data & Tools
nav_order: 10
---

# Ice-Traffic-Data

[View on GitHub](https://github.com/icepaule/Ice-Traffic-Data){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }

***

**Ice-Traffic-Data**

{% raw %}
![Ice-Traffic-Data](https://raw.githubusercontent.com/icepaule/Ice-Traffic-Data/main/docs/social/titel.png)

Mobiler Empfang von **C-ITS / ITS-G5 (802.11p)** Verkehrsdaten im Auto – Ampeldaten (SPATEM/MAPEM), Fahrzeugmeldungen (CAM) und Gefahrenmeldungen (DENM) – mit zwei günstigen ESP32-Boards und Anzeige über das iPhone.

> **Status (28.11.2026):** Firmware (C5, C3, GPS-LoRa-Knoten) und Decoder laufen auf echter Hardware. Erste **echte ITS-G5-Pakete** wurden empfangen (89 signierte CAM eines Pkw, −89 bis −79 dBm, im Stand). Neu: automatische Abholung des Mitschnitts im Heim-WLAN ([25](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/25-automatische-abholung.md)), Dashboard-Anzeige des Auto-Knotens per LoRa und eigener Menüpunkt in Home Assistant. Offene Punkte: [docs/07-offene-punkte.md](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/07-offene-punkte.md). Noch offen: ein vollständiger Mitschnitt einer Fahrt (die Fahrt vom 27.11. ging verloren), Upload großer Dateien ungetestet. Auch als Webseite: <https://icepaule.github.io/Ice-Traffic-Data/>

## Idee in einem Bild

![Diagramm readme-0](https://raw.githubusercontent.com/icepaule/Ice-Traffic-Data/main/docs/diagrams/readme-0.png)

<details><summary>Mermaid-Quelltext</summary>

```mermaid
flowchart LR
    RSU["Ampel / RSU<br/>Fahrzeuge / Baustellenwarner"] -- "ITS-G5 5,9 GHz" --> C5["ESP32-C5<br/>Sniffer"]
    C5 -- "UART 921600, ITS6-Format" --> C3["ESP32-C3<br/>WLAN/MQTT-Bruecke"]
    C3 -- "WLAN 2,4 GHz" --> HS["iPhone<br/>Hotspot"]
    HS -- "LTE/5G, MQTT/TLS" --> SRV["Heimserver<br/>Decoder + Dashboard"]
    SRV --> SAF["Safari auf dem iPhone"]
```

</details>


## So sieht das Dashboard aus (Demo-Daten)
![Dashboard mit erfundenen Demo-Daten](https://raw.githubusercontent.com/icepaule/Ice-Traffic-Data/main/docs/screenshots/dashboard-demo.png)

## Anleitung (Schritt für Schritt)

| Schritt | Thema |
|---|---|
| 0 | [Architektur, Setup und Datenfluss (Mermaid)](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/00-architektur.md) |
| 1 | [Grundlagen: Verkehrsdaten-Techniken & Nachrichtentypen](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/01-grundlagen.md) |
| 2 | [Hardware & Einkaufsliste](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/02-hardware.md) |
| 3 | [Verdrahtung](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/03-verdrahtung.md) |
| 4 | [Firmware bauen & flashen](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/04-firmware.md) |
| 5 | [iPhone-Hotspot & MQTT](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/05-iphone-mqtt.md) |
| 6 | [Testfahrt München / Ottobrunn](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/06-testfahrt.md) |
| 7 | [Offene Punkte & Ausbau](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/07-offene-punkte.md) |
| 8 | [Anbindung an den Heimserver (DDNS, TLS-MQTT)](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/08-heimserver.md) |
| 9 | [Lokaler Decoder & Dashboard](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/09-decoder.md) |
| 10 | [Analyse: LoRa(WAN) vom Auto nach Hause](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/10-lorawan.md) |
| 11 | [Antennen](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/11-antennen.md) |
| 12 | [Stückliste & Bestellung DigiKey](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/12-bestellung.md) |
| 13 | [Dashboard öffentlich (its.mpauli.de, Vorlage THW-Barbeleg)](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/13-dashboard-veroeffentlichen.md) |
| 14 | [Inbetriebnahme & Vorbereitung ohne Hardware](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/14-inbetriebnahme.md) |
| 15 | [TEMPUS: Recherche & Unterstützungsangebot (Mail-Entwurf)](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/15-tempus.md) |
| 16 | [ToDo nach Liefereingang & Zugänge](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/16-todo-nach-lieferung.md) |
| 17 | [Umsetzungsplan (Phasen 0–9, mit Teilen)](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/17-umsetzungsplan.md) |
| 18 | [Stand Schreibtischtest, Statusseite & Mitschnitt](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/18-schreibtischtest-und-mitschnitt.md) |
| 19 | [Gehäuse (3D-Druck, SolidWorks-STEP)](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/19-gehaeuse.md) |
| 20 | [Auswertung der ersten Testfahrt (echte CAM/DENM, Beifang)](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/20-auswertung-testfahrt-1.md) |
| 21 | [Testfahrt 1: Empfangs-Timeline, Karte, Verbesserungen](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/21-testfahrt-1-timeline-karte-verbesserungen.md) |
| 22 | [Plan und Umsetzung Verbesserungen V1–V9](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/22-plan-verbesserungen.md) |
| 23 | [TEMPUS-Nachfolge, heutige Einsätze, Erweiterungen](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/23-tempus-nachfolge-und-erweiterungen.md) |
| 24 | [Messfahrt 2: Vorbereitung und Checkliste](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/24-messfahrt-2-vorbereitung.md) |
| 25 | [Automatische Abholung des Mitschnitts](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/25-automatische-abholung.md) |
| 26 | [SD-Karte als Mitschnitt-Speicher (Plan)](https://github.com/icepaule/Ice-Traffic-Data/blob/main/docs/26-sd-karte-erweiterung.md) |

## Quellen

- Firmware: <https://github.com/bertrik/its-g5-receiver> (Ordner `esp32-c5-sniffer/`, `esp32-c3-bridge/`)
- Projektbeschreibung des Autors: <https://revspace.nl/Its-g5>
- OpenTrafficMap Wiki: <https://wiki.opentrafficmap.org>
- Alternative (Android): V2X2MAP, CITS-to-go
{% endraw %}
