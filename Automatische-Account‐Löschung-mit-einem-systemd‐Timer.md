## Automatische Account-Löschung mit einem systemd-Timer

In deinem Notiz-Projekt auf dem Raspberry Pi haben wir eine Funktion namens **`retryAccountDeletion`** eingerichtet. Diese Funktion sorgt dafür, dass fehlgeschlagene oder unvollständige Account-Löschungen erneut verarbeitet werden.

Der Eintrag **„Schedule retryAccountDeletion hourly“** bedeutet, dass diese Funktion automatisch einmal pro Stunde ausgeführt werden soll.

### 1. Warum ist das notwendig?

Stell dir folgendes Szenario vor:

1. Ein Benutzer möchte seinen Account in deiner Android-App löschen.
2. Die App sendet eine Löschanforderung an deinen Parse Server.
3. Der Server beginnt, die Benutzerdaten, Notizen und hochgeladenen Dateien zu entfernen.
4. Währenddessen fällt die Stromversorgung des Raspberry Pi aus.
5. Der Löschvorgang wird unterbrochen.

Ohne einen Wiederherstellungsmechanismus könnten einige Daten dauerhaft auf dem Server verbleiben.

Hier kommt `retryAccountDeletion` ins Spiel.

Die Funktion überprüft ausstehende Löschvorgänge und versucht, diese abzuschließen.

### 2. Warum verwenden wir systemd?

Auf deinem Raspberry Pi laufen mehrere Komponenten:

| Komponente | Aufgabe |
|---|---|
| PostgreSQL | Speichert Benutzerdaten und Notizen |
| Parse Server | Stellt die Backend-API bereit |
| Docker | Führt PostgreSQL und Parse Server aus |
| systemd | Verwaltet Linux-Dienste und zeitgesteuerte Aufgaben |

Docker startet deine Backend-Container automatisch nach einem Neustart.

Allerdings bedeutet das nicht, dass deine Cloud-Funktion `retryAccountDeletion` automatisch jede Stunde ausgeführt wird.

Dafür benötigen wir einen Scheduler.

Unter Debian 13 bietet sich **systemd timer** an.

Ein systemd-Timer besteht aus zwei Dateien:

**Service-Datei:**

```text
/etc/systemd/system/notiz-account-deletion.service
```

Sie definiert, welcher Befehl ausgeführt werden soll.

**Timer-Datei:**

```text
/etc/systemd/system/notiz-account-deletion.timer
```

Sie definiert, wann dieser Befehl ausgeführt werden soll.

### 3. Wie funktioniert der Ablauf?

```text
Raspberry Pi
    |
    v
systemd timer
    |
    | Jede Stunde
    v
systemd service
    |
    v
Docker Compose
    |
    v
Parse Server
    |
    v
retryAccountDeletion
    |
    v
Prüft ausstehende Löschvorgänge
    |
    +-- Keine vorhanden → Fertig
    |
    +-- Löschung unvollständig
              |
              v
       Löschung erneut versuchen
              |
              v
       Ergebnis dokumentieren
```

Der Timer führt also nicht selbst Datenbankoperationen aus. Er startet lediglich den Prozess, der die Cloud-Funktion aufruft.

### 4. Deine aktuelle Konfiguration

Wir haben auf deinem Raspberry Pi bereits folgenden Timer eingerichtet:

```ini
[Unit]
Description=Run Notiz account deletion recovery hourly

[Timer]
OnCalendar=hourly
Persistent=true
RandomizedDelaySec=3min
Unit=notiz-account-deletion.service

[Install]
WantedBy=timers.target
```

Die wichtigsten Einstellungen:

| Einstellung | Bedeutung |
|---|---|
| `OnCalendar=hourly` | Führt die Aufgabe stündlich aus |
| `Persistent=true` | Holt einen verpassten Lauf nach einem Neustart nach |
| `RandomizedDelaySec=3min` | Fügt eine zufällige Verzögerung von bis zu 3 Minuten hinzu |
| `Unit=...service` | Legt fest, welcher Service gestartet wird |
| `WantedBy=timers.target` | Ermöglicht die Aktivierung beim Systemstart |

Die Bedeutung dieser Optionen ist in der [systemd-Dokumentation für Debian 13](https://manpages.debian.org/trixie/systemd/systemd.timer.5.en.html) beschrieben.

### 5. Ist der Timer bei dir bereits aktiv?

Ja. In unserer vorherigen Konversation hast du folgenden Status gezeigt:

```text
Loaded: loaded (...; enabled)
Active: active (waiting)
Trigger: Mon 2026-09-14 10:02:43 CEST
```

Das bestätigt, dass der Timer am 14. September erfolgreich aktiviert war.

Du kannst seinen aktuellen Zustand jederzeit überprüfen:

```bash
sudo systemctl status notiz-account-deletion.timer
```

Die vergangenen Ausführungen findest du mit:

```bash
sudo journalctl -u notiz-account-deletion.service
```

Und die nächste geplante Ausführung mit:

```bash
sudo systemctl list-timers --all notiz-account-deletion.timer
```

### 6. Was passiert, wenn keine Accounts gelöscht werden müssen?

Dann beendet sich die Aufgabe normalerweise nach kurzer Zeit.

Deine bisherigen Tests zeigten beispielsweise:

```text
Started retryAccountDeletion: EH36tIjYFv
Job EH36tIjYFv completed successfully
No outstanding deletion errors
```

Das bedeutet, dass die Cloud-Funktion erfolgreich ausgeführt wurde und keine ausstehenden Löschfehler gemeldet wurden.

**Wichtig:** Der Timer läuft nicht dauerhaft im Hintergrund und verbraucht daher nicht ständig CPU-Leistung. Er startet lediglich stündlich einen kurzlebigen Prozess.

### 7. Warum nicht einfach sofort erneut versuchen?

Das passiert idealerweise bereits beim ursprünglichen Löschvorgang. Der stündliche Timer ist ein zusätzlicher Wiederherstellungsmechanismus.

Er ist besonders nützlich bei Serverneustarts, Netzwerkproblemen, Datenbankfehlern oder unterbrochenen Dateioperationen.

Allerdings garantiert der Timer allein keine erfolgreiche Löschung. Wenn beispielsweise ein Dateisystem dauerhaft nicht erreichbar ist, können weitere Versuche ebenfalls fehlschlagen. Deshalb werden Fehler in `AccountDeletion` dokumentiert.

**Fazit:** Für deine selbst gehostete Notiz-App ist dieser Timer eine sinnvolle Sicherheitsmaßnahme. Er sorgt dafür, dass unterbrochene Account-Löschungen nicht allein deshalb unbearbeitet bleiben, weil der ursprüngliche Löschvorgang fehlgeschlagen ist.