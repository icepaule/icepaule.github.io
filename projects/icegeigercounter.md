---
layout: default
title: IceGeigerCounter
parent: Data & Tools
nav_order: 39
---

# IceGeigerCounter

[View on GitHub](https://github.com/icepaule/IceGeigerCounter){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }

***

**IceGeigerCounter**

{% raw %}
Mobiler Geigerzähler/Strahlungslogger mit **Home Assistant, WLAN/MQTT, GNSS, microSD und EU868-LoRaWAN**.

> IceGeiger ist kein geeichtes Dosimeter. CPM/Impulse bleiben der Primärmesswert; µSv/h ist eine röhrenabhängige Ableitung.

## Project description

**IceGeiger V2** is a rugged, 3D-printable enclosure and electronics expansion platform built around the **AHGSUP / GC-1602-NANO Geiger counter module**.

The original Geiger counter board provides the radiation detection function. IceGeiger extends it into a portable, network-connected environmental radiation monitor with GPS positioning, local data logging, Wi-Fi/MQTT connectivity and optional LoRaWAN telemetry.

The enclosure was designed for field use, mobile measurements and experimental drone-mounted radiation mapping.

### Main functions

The AHGSUP Geiger counter remains the actual radiation detector. IceGeiger adds an independent ESP32-based telemetry system that reads the pulse output of the Geiger counter and combines it with position, time and power information.

The system can record measurements locally even when no network connection is available. Once connectivity becomes available again, stored measurements can be synchronized to a backend such as Home Assistant, MQTT, InfluxDB or Grafana.

### Additional hardware integrated into IceGeiger

Compared with the standard AHGSUP Geiger counter module, the enclosure provides space and mounting provisions for:

- **Heltec-V4-compatible LoRa board** (ESP32-S3, tested with the diymore LoRa V4 set)
- **SX1262 LoRa radio** with on-board front end
- **L76K GNSS/GPS module**
- **0.96" OLED status display**
- **microSD card module for offline measurement logging**
- **dual 18650 battery shield**
- **2 × replaceable 18650 Li-ion cells**
- **Wi-Fi connectivity**
- **MQTT communication**
- **LoRaWAN / ChirpStack support**
- **battery voltage monitoring**
- external antenna connection
- service and cable routing space
- removable beta-particle measurement window cover

The Geiger module itself remains electrically and mechanically separate from the telemetry electronics, which means the original detector can continue to operate with its own display and buzzer.

### Data recorded by the system

Every 10 seconds the firmware records:

- timestamp (from GNSS, or NTP over Wi-Fi)
- GPS latitude and longitude
- CPM – counts per minute (60 s sliding window) and the pulses of the last 10 s
- satellite count

Live messages and LoRaWAN uplinks additionally carry status values such as battery voltage and sequence number. LoRaWAN uplinks also carry the peak CPM since the previous uplink, with its position and age.

While the MQTT server is not reachable, records are stored in the internal flash and sent later. A microSD card, if fitted, keeps a second copy of the measurements as an archive.

### Home Assistant and mapping

IceGeiger was designed to integrate with a local monitoring environment.

Typical data flow:

**Geiger Counter → ESP32 → Wi-Fi / LoRaWAN → MQTT → Home Assistant / InfluxDB / Grafana**

This makes it possible to display current radiation level, device position, battery level, measurement history and GPS-tagged radiation measurements on a map.

Because the data is also stored locally, measurements are kept when the device is temporarily outside Wi-Fi coverage, as long as the device knows the time.

A custom Home Assistant card shows the driven route on a map, colored by CPM, with day and time range filters. See [integrations/home-assistant](https://github.com/icepaule/IceGeigerCounter/blob/main/integrations/home-assistant/README.md).

### Enclosure design

The enclosure is divided into separate electronics areas for the Geiger counter and the telemetry / battery section.

Current design features include:

- dedicated compartment for the AHGSUP / GC-1602-NANO Geiger counter module
- mounting area for a dual-18650 battery shield
- 90 mm battery-shield support rails
- mounting pads for heat-set threaded inserts
- 10 × 10 mm internal cable passages
- 11 mm external charging / power cable feed-through
- internal service bridge for ESP32 / tracker and microSD hardware
- removable beta measurement window cover
- sealing groove for silicone cord
- multiple M3 lid fastening points
- external antenna position
- reinforced suspension eye for experimental drone or rope mounting
- separate rear identification badge

### Multi-color IceGeiger badge

A separate rear badge is included.

For printers with a multi-material system such as the **Anycubic Kobra S1 with ACE Pro**, the badge is provided as separate meshes:

- **Badge Base** – typically printed in black
- **Radiation symbol + IceGeiger lettering** – typically printed in yellow

The artwork is partially embedded into the base rather than simply being printed on top, improving mechanical bonding between the two colors.

A one-color version is also included.

### Intended applications

IceGeiger can be used for portable background-radiation measurements, environmental monitoring, field surveys, GPS-tagged radiation logging, Home Assistant radiation monitoring, LoRaWAN remote monitoring, experimental radiation mapping, drone-carried measurement experiments and educational electronics projects.

### Important note

IceGeiger is a **DIY / experimental measurement project** and is not a certified radiation safety instrument.

Calculated dose values depend strongly on the Geiger tube type, calibration factor and radiation energy. For scientific or safety-critical applications, the detector must be calibrated against a known reference instrument.

The drone suspension point is also an experimental FDM-printed structure. Always perform static load testing and use a secondary safety tether before airborne operation.


## V2 – aktueller Aufbau

Stand Dezember 2026. Der zuerst eingesetzte HITT-Tracker V1.2 ging als Reklamation zurück. Seither läuft ein Heltec-V4-kompatibles Board. Details, Verkabelung und Testergebnisse: **[docs/v2/14-heltec-v4-umbau.md](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/14-heltec-v4-umbau.md)**.

- **GC-1602-NANO** als eigenständige Geigerplattform mit Nano/LCD/Buzzer
- **diymore LoRa V4** (Heltec-V4-kompatibel): ESP32-S3, **SX1262**, OLED 0,96", **L76K**-GNSS
- dualer 18650-Halter als Stromversorgung
- microSD-Modul (3,3 V) als Archiv
- Aufzeichnung im internen Flash, wenn MQTT nicht erreichbar ist, mit automatischem Nachsenden
- WLAN/MQTT zuhause, optional zweites WLAN (Handy-Hotspot), Uhrzeit per NTP oder GNSS
- EU868 LoRaWAN/ChirpStack mit Spitzenwert im Paket
- Strahlungskarte in Home Assistant

| GC-1602 / SD-Modul | Heltec V4 |
|---|---|
| GC `INT` (über 150 kΩ) | GPIO6 |
| GC `GND`, SD `GND` | GND |
| GC `5V` | nicht anschließen |
| SD `VCC` | 3V3 |
| SD `SCK` / `MOSI` / `MISO` / `CS` | GPIO47 / 48 / 33 / 4 |

Bauen und Flashen (`PartitionScheme=fatflash` ist für den Flash-Log nötig):

```bash
arduino-cli compile --fqbn "Heltec-esp32:esp32:heltec_wifi_lora_32_V4:CDCOnBoot=cdc,PartitionScheme=fatflash" firmware/icegeiger_v2
```

Das Gehäuse unter `hardware/v2/` entstand vor dem Boardwechsel. Die Passform mit dem V4-Board ist hier nicht dokumentiert.

![Field Case](https://raw.githubusercontent.com/icepaule/IceGeigerCounter/main/docs/v2/images/field_case_v151_assembled.png)

## Gekaufter Geiger-Bausatz

Amazon: https://amzn.eu/d/0cK2H3rO

## Architektur

```mermaid
flowchart LR
  GM[GM-Rohr] --> GC[GC-1602-NANO]
  GC -->|INT über 150 kOhm| T[Heltec V4]
  T --> SD[microSD Archiv]
  T --> FL[Flash-Log]
  FL -->|Nachsenden| MQ
  T -->|WLAN MQTT| MQ[Mosquitto]
  T -->|EU868 LoRaWAN| GW[Gateway]
  GW --> CS[ChirpStack]
  CS --> MQ
  MQ --> BR[IceGeiger Bridge]
  BR --> HA[Home Assistant]
  BR --> DB[InfluxDB/Grafana]
  BR --> TR[(SQLite Track)]
  TR --> MAP[HA-Strahlungskarte]
```

## Dokumentation

Die Kapitel 1 bis 12 beschreiben den ursprünglichen Aufbau mit dem HITT-Tracker. Wo sie abweichen, gilt Kapitel 14.

1. [BOM](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/01-bom.md)
2. [Elektrik](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/02-electrical-wiring.md)
3. [Firmware](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/03-firmware.md)
4. [Offline-Logging/Backfill](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/04-mobile-logging-sync.md)
5. [LoRaWAN/ChirpStack](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/05-lorawan-chirpstack.md)
   - [ChirpStack als Docker-Stack (integrations/chirpstack)](https://github.com/icepaule/IceGeigerCounter/blob/main/integrations/chirpstack/README.md)
6. [Home Assistant](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/06-home-assistant.md)
7. [Field Case / OpenSCAD / STL](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/07-enclosure.md)
8. [Assembly](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/08-assembly.md)
   - [Phase D Schritt für Schritt: INT-Schnittstelle](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/08a-phase-d-int-schnittstelle.md)
9. [Testplan](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/09-commissioning-test.md)
10. [Kalibrierung](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/10-calibration-data-quality.md)
11. [Schuppenbetrieb](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/11-shed-operation.md)
12. [Quellen](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/12-sources.md)
13. [Validierungsstatus](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/13-validation-status.md)
14. **[Umbau auf Heltec V4 (aktueller Stand)](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/v2/14-heltec-v4-umbau.md)**
15. [Sicherheitsregeln & Strahlungsgrundlagen (Einheiten, Grenzwerte, Entladen der Hochspannung)](https://github.com/icepaule/IceGeigerCounter/blob/main/docs/07-safety-and-radiation-basics.md)

## CAD

Aktueller Gehäuse-Druckstand: **`hardware/v2/field_case_v151/`**.

v1.5.1 integriert die Ergebnisse des ersten physischen Battery-Shield-Passformtests:

- Battery Shield 100,2 × 48,0 mm
- gemessene Lochmitten in Längsrichtung: 97,0 mm
- Auflageschienen auf **90,0 mm** gekürzt; ca. 5,1 mm Endfreiheit pro PCB-Seite
- vier 10 × 10 mm Insert-Auflagen für M3-Gewindeeinsätze
- zwei 10 × 10 mm Kabelöffnungen durch die Zwischenwand
- 11-mm-Kabeldurchführung beim Shield
- verstärkte 12-mm-Aufhängeöse für Seil/Drone-Sling
- jedes Druckteil besitzt eine eigene OpenSCAD-Wrapperdatei; die COMPLETE-SCAD enthält das Gesamtmodell

### ACE Zweifarben-Badge v1.5.3

Unter **`hardware/v2/field_case_v151/badge_v153/`** liegt die aktuelle Zweifarben-Version des Rear Badges für Kobra S1 + ACE Pro:

- schwarze Grundplatte als eigener STL-Körper
- Radioaktivsymbol + **`IceGeiger`** als eigener gelber STL-Körper
- beide Körper verwenden dieselben Koordinaten für Multi-Part-Import
- fertige Multi-Part-3MF für Anycubic Slicer Next
- 0,40-mm-Verzahnung zwischen Grundplatte und Schrift/Logo
- 0,90 mm sichtbare Erhöhung von Schrift und Symbol

`badge_v152/` bleibt als historischer Stand erhalten und enthält noch den supersedierten Schriftzug `IceDrone`.

Die älteren `field_case_v14/` und `field_case_v12/` bleiben als historische Stände erhalten.

## Sicherheit

- GC-1602 erzeugt intern mehrere hundert Volt.
- GC-INT nie direkt an 3,3-V-GPIO; Pegel zuerst messen und teilen.
- Bei zwei 18650 vor parallelem Einsetzen nahezu gleiche Zellspannung sicherstellen und Polarität strikt beachten.
- Das Battery Shield erst nach Multimeter-/Lasttest als Lade-/Schutz-/5-V-Versorgung verwenden; Clone-Revisionen können sich unterscheiden.
- Externe 5 V nicht blind auf als Ausgang beschriftete `5V`-Pads einspeisen; zunächst den vorgesehenen USB-C-/Micro-USB-Ladeeingang verwenden.
- keine LoRaWAN-/WLAN-/MQTT-Schlüssel committen; siehe `SECURITY.md`.
{% endraw %}
