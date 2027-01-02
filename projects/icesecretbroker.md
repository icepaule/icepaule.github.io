---
layout: default
title: IceSecretBroker
parent: Data & Tools
nav_order: 1
---

# IceSecretBroker

[View on GitHub](https://github.com/icepaule/IceSecretBroker){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }

***

**KI-Agenten nutzen Passwörter aus Infisical, ohne sie zu sehen**

{% raw %}
KI-Agenten benutzen Passwörter, ohne sie zu sehen. `secret-run` holt Werte aus [Infisical](https://infisical.com) und gibt sie nur an den Prozess weiter, der sie braucht.

```mermaid
flowchart LR
  A[KI-Agent] -->|"secret-run -e VAR=NAME -- befehl"| S[secret-run]
  S -->|Machine Identity| I[(Infisical)]
  I --> S
  S -->|Umgebung oder stdin| B[Befehl]
  B -->|Ausgabe| F[Maskierung]
  F --> A
```

## Einblicke

### secret-run im Einsatz
![secret-run im Einsatz](https://raw.githubusercontent.com/icepaule/IceSecretBroker/main/docs/img/secret-run.png)

Echte Ausgabe des Skripts gegen ein nachgestelltes Infisical. Das letzte Beispiel zeigt die Grenze: Abgeleitetes wie die Länge wird nicht maskiert.

## Datenfluss

```mermaid
sequenceDiagram
  participant A as KI-Agent
  participant S as secret-run
  participant I as Infisical
  participant C as Befehl
  participant Z as Zielsystem
  A->>S: -e SSHPASS=**** -- sshpass -e ssh ...
  S->>I: Anmeldung mit Machine Identity
  I-->>S: kurzlebiges Zugriffstoken
  S->>I: Secrets des Projekts abrufen
  I-->>S: Namen und Werte
  S->>C: Start, Wert nur in Umgebung oder stdin
  C->>Z: Anmeldung
  Z-->>C: Ergebnis
  C-->>S: stdout und stderr
  S->>S: Werte durch *** ersetzen
  S-->>A: maskierte Ausgabe und Exit-Code
```

Der Agent kennt nur den Namen des Secrets. Der Wert steht weder im Aufruf noch in der Antwort.

## Benutzung
```sh
secret-run list                                  # nur Namen und Beschreibung
secret-run -e SSHPASS=**** -- sshpass -e ssh user@host
secret-run -s NAME -- befehl                     # Wert auf stdin
secret-run set NAME "Kommentar" --random         # neu anlegen, nie überschreiben
```

## Einrichtung
1. In Infisical eine Machine Identity (Universal Auth) mit Leserecht anlegen.
2. `bin/secret-run` nach `/usr/local/bin`, `sbin/secret-run-setup` nach `/usr/local/sbin`.
3. Das CA-Zertifikat Deiner Infisical-Instanz als `/usr/local/share/secret-run/ca.crt` ablegen.
4. `secret-run-setup` als root starten.
5. Für Claude Code: `claude-code/CLAUDE.md` und `claude-code/managed-settings.json` nach `/etc/claude-code/`.

`secret-run set` braucht Schreibrecht der Identity.

## Grenzen
Die Maskierung schützt vor Versehen, nicht vor Absicht: Wer einen Befehl frei wählen kann, kann einen Wert umkodiert ausgeben. Die Zugangsdatei ist für freigegebene Benutzer lesbar, und die Sperre in `managed-settings.json` betrifft nur die Datei-Werkzeuge des Agenten, nicht jede Shell. Deshalb gehört in das Projekt nur, was der Agent wirklich braucht.

## Lizenz
MIT
{% endraw %}
