---
layout: default
title: IceKIWatch
parent: Data & Tools
nav_order: 41
---

# IceKIWatch

[View on GitHub](https://github.com/icepaule/IceKIWatch){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }

***

**Monitoring für lokale KI-Agenten: Befehle, Verbindungen, Geheimnisse, Prompt-Injection (Wazuh)**

{% raw %}
Wer überwacht eigentlich Deine KI? Protokolliert, was lokale KI-Agenten ausführen und wohin sie sich verbinden, und meldet Geheimnisse, Prompt-Injection und riskante Befehle an Wazuh.

```mermaid
flowchart LR
  A[KI-Agenten] -->|Modellanfragen| P[LLM-Proxy] --> O[Ollama]
  A -->|OTLP| T[otel_rx]
  A -->|Prozesse, Verbindungen| AU[auditd] --> F[audit_fwd]
  P --> D{{Mustererkennung}}
  T --> D
  F --> D
  D -->|JSON| W[Wazuh-Regeln]
```

| Teil | Aufgabe |
|---|---|
| `llm-proxy/proxy.py` | Reverse-Proxy vor Ollama, erfasst nur Metadaten und Treffer-Kategorien |
| `ki-monitor/audit_fwd.py` | ordnet auditd-Ereignisse den Agenten zu, schwärzt Passwörter in Befehlen |
| `ki-monitor/otel_rx.py` | nimmt Telemetrie von Claude Code und Codex an |
| `ki-monitor/kimon_detect.py` | Muster für Geheimnisse, Injection und riskante Befehle |

## Einblicke

### Was erkannt wird
![Was erkannt wird](https://raw.githubusercontent.com/icepaule/IceKIWatch/main/docs/img/erkennung.png)

Echte Ausgabe von `kimon_detect.py` mit Beispieleingaben.

### Aktivität in Wazuh
![Aktivität in Wazuh](https://raw.githubusercontent.com/icepaule/IceKIWatch/main/docs/img/ki02-aktivitaet.png)

Dashboard aus meinem Betrieb, IP-Adressen unkenntlich. Das Dashboard selbst ist nicht Teil des Repos, die Regeln dafür schon.

## Datenfluss

```mermaid
flowchart TB
  AG[KI-Agenten]
  subgraph Rechner mit dem Modell
    PX[llm-proxy :11436]
    OL[Ollama :11434]
    OT[otel_rx :4318]
    AUD[auditd] -->|audit.log| AF[audit_fwd]
    DET{{kimon_detect}}
    L1[/requests-DATUM.jsonl<br/>nur Metadaten/]
    L2[/ki-otel/events.jsonl/]
    L3[/ki-audit/events.jsonl<br/>Befehle geschwärzt/]
  end
  W[Wazuh-Agent und -Manager]
  HA[Monitoring]
  AG -->|Prompt| PX -->|unverändert| OL
  OL -->|Antwort| PX --> AG
  AG -->|"OTLP: Eingaben, Werkzeuge"| OT
  AG -.->|"Prozesse, Verbindungen"| AUD
  PX --- DET
  OT --- DET
  AF --- DET
  PX --> L1
  OT --> L2
  AF --> L3
  L1 --> W
  L2 --> W
  L3 --> W
  PX -->|"/stats, /metrics"| HA
```

Prompts und Antworten werden geprüft, aber nicht gespeichert. Befehlszeilen werden vor dem Schreiben geschwärzt.

## Einrichtung
- Code nach `/opt/ki-monitor` bzw. `/opt/llm-proxy`, Units aus `systemd/` (der Proxy braucht `kimon_detect.py` im `PYTHONPATH`)
- `audit/ki.rules` nach `/etc/audit/rules.d/`, Benutzer-ID anpassen
- `wazuh/ki_monitor_rules.xml` nach `/var/ossec/etc/rules/`, die JSON-Logs als `localfile` einlesen

Die Werkzeugnamen `ice-ki` und `ice-chat` in `audit_fwd.py` sind meine lokalen Starter; passe `mark()` an Deine an.

## Grenzen
Die Erkennung arbeitet mit Mustern. Sie findet Offensichtliches und ersetzt keine Sandbox und keine Rechtebegrenzung.

## Lizenz
MIT
{% endraw %}
