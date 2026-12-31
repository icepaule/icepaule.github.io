---
layout: default
title: IceLagebild
parent: Data & Tools
nav_order: 47
---

# IceLagebild

[View on GitHub](https://github.com/icepaule/IceLagebild){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }

***

**IceLagebild**

{% raw %}
![IceLagebild](https://raw.githubusercontent.com/icepaule/IceLagebild/main/docs/social/titel.png)

Tägliches Cyber- und Sicherheitslagebild aus öffentlichen Telegram-Kanälen, amtlichen Warnungen und RSS-Feeds:
Suchindex mit Dashboard (Wazuh Dashboard oder OpenSearch Dashboards) und eine gestaltete Lage-Mail.

> Alle Daten in diesem Repository (Screenshots, Beispiel-Mail, Demo-Konfiguration) sind **frei erfunden**.

## Schnellstart (Demo, ohne Telegram-Konto, ohne Mailversand)
```sh
git clone https://github.com/icepaule/IceLagebild.git && cd IceLagebild
sudo sysctl -w vm.max_map_count=262144
docker compose -f lab/docker-compose.yml up -d --build
```
Nach etwa zwei Minuten: Dashboard <http://localhost:5601/app/dashboards>, Lage-Mail in der Testsenke <http://localhost:8025>.
Im AWS-Sandbox-Konto: [docs/LAB-AWS.md](https://github.com/icepaule/IceLagebild/blob/main/docs/LAB-AWS.md). Echtbetrieb: [docs/PORTIERUNG.md](https://github.com/icepaule/IceLagebild/blob/main/docs/PORTIERUNG.md), alle Einstellungen: [docs/KONFIGURATION.md](https://github.com/icepaule/IceLagebild/blob/main/docs/KONFIGURATION.md).

## Datenfluss
```mermaid
flowchart LR
  subgraph Quellen
    TG[Öffentliche Telegram-Kanäle]
    NINA[warnung.bund.de]
    RSS[RSS-Feeds, z. B. DDoSecrets]
    DW[ransomware.live und eigene RansomLook-Instanz über Tor]
    HR[Hudson Rock: Infostealer-Zahlen]
  end
  TG -->|nur Texte| COL[collector] --> DB[(SQLite: Meldungen)]
  DB --> SYNC[sync.py: bewerten, Stichwörter, Passwörter maskieren] --> IDX[(Wazuh Indexer / OpenSearch)]
  IDX --> DASH[Dashboard]
  IDX --> DIG[digest.py]
  RSS --> CRAWL[rss.py] --> RDB[(SQLite: Feeds)] --> DIG
  NINA --> DIG
  DW -->|nur Metadaten| DIG
  DIG <-->|Domains, optional| HR
  CRAWL <-->|einordnen| LLM[Sprachmodell: Ollama oder Bedrock, optional]
  DIG <-->|zusammenfassen| LLM
  DIG --> FIRM[firmen.py: Lieferkette, Domains prüfen] --> DIG
  VEND[Hersteller- und BSI-Feeds] --> TOP[bedrohungen.py: Top 15]
  IDX --> TOP
  FACT[CISA KEV, EPSS, NVD, Exploit-Verzeichnisse] -->|Belege je CVE| TOP
  TOP <-->|einordnen| LLM
  TOP --> DIG
  DIG -->|SMTP| MAIL[Lage-Mail + CSV]
  DIG -->|JSON je Kachel| HA[Home-Assistant-Dashboard]
  HA -->|geprüfte Änderungen| CONF[(Konfiguration)] --> DIG
  SYNC --> HEALTH[Störungsmail]
```

## Was der Bericht enthält
- Ampel und Kennzahlen, TLP-Kennzeichnung
- Kurzlage (Sprachmodell, mit Verweis auf die Meldungsnummern)
- **Lieferkette:** deutsche Firmen aus Leak- und Angriffsmeldungen der letzten 28 Tage mit Domain und Quellen, dazu CSV
- **Top 15 Bedrohungen** des Tages mit Belegen (CISA KEV, EPSS, Metasploit, Exploit-DB, NVD) und Einordnung durch ein lokales Modell
- RSS-Lage zu Politik, Militär und Zivilschutz
- Rechtlicher Hinweis am Ende jeder Mail (anpassbar, siehe Konfiguration)
- [Home-Assistant-Dashboard](https://github.com/icepaule/IceLagebild/blob/main/docs/HOMEASSISTANT.md) mit denselben Inhalten und Konfig-Editor
- Darkweb: Suche nach eigenen Namen, Opferlisten (ransomware.live, RansomLook) und Infostealer-Zahlen je Domain
- Amtliche Warnungen für konfigurierte Landkreise
- Abschnitte nach eigenen Domains, Organisation, Dienstleistern, Branche und eingesetzter Technik

## Screenshots
Dashboard (Wazuh-Dashboard-Image 4.14.7, Demo-Daten):

![Dashboard](https://raw.githubusercontent.com/icepaule/IceLagebild/main/docs/img/dashboard.png)

Lage-Mail ([HTML](https://github.com/icepaule/IceLagebild/blob/main/docs/beispiel-lagemail.html), Demo-Daten):

![Lage-Mail](https://raw.githubusercontent.com/icepaule/IceLagebild/main/docs/img/lagemail.png)

## Aufbau
| Pfad | Inhalt |
|---|---|
| `lagebild/` | Bewertung, Index-Sync, Dashboard, Bericht, Warnungen, RSS, Lieferkette |
| `collector/` | schlanker Sammler für öffentliche Kanäle (**noch nicht gegen Telegram getestet**) |
| `config/demo/` | vollständige Beispielkonfiguration |
| `lab/` | Docker-Compose-Demo |
| `aws/` | CloudFormation für ein Sandbox-Konto |
| `tools/leakcheck.py` | Prüfung auf private Begriffe vor dem Push |

## Grenzen
- Nennungen von Tätergruppen und Kanälen sind unbestätigte Behauptungen.
- Domains stehen nur da, wenn sie in der Meldung stehen oder die Website den Firmennamen nennt. Auch das kann eine gleichnamige Firma sein.
- Das Lab läuft **ohne Anmeldung** und ist nur für erfundene Daten gedacht.
- Keine Lizenzdatei: Nutzung und Weitergabe bitte mit dem Autor klären.

Tests: `python3 -m unittest discover tests`. RSS-Feeds werden in `report.yaml` unter `rss` eingetragen; der Sammler speichert sie in `rss.db`.
DDoSecrets schliesst KI-Crawler aus und untersagt KI-Training; gelesen wird nur der angebotene RSS-Feed.
{% endraw %}
