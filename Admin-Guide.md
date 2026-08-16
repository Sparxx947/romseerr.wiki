# Admin-Handbuch / Admin Guide

Der Admin-Bereich liegt unter **⚙️ Einstellungen** (nur für Admins sichtbar).

## Benutzer & Rechte / users and permissions

![Benutzerverwaltung](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/23-set-benutzer.webp)

Statt nur Rollen gibt es **granulare Rechte** (Admins haben implizit alle):

| Recht | Erlaubt | *allows* |
|---|---|---|
| `request` | Anfragen stellen | making requests |
| `autoapprove` | Anfragen ohne Freigabe | requests without approval |
| `manage_requests` | freigeben/ablehnen, fertige entfernen | approve, deny, clear |
| `manage_users` | Benutzerverwaltung | user management |
| `manage_issues` | Probleme schließen/kommentieren | issue handling |
| `manage_settings` | Einstellungen ändern | settings |
| `quota_exempt` | vom Kontingent ausgenommen | exempt from quota |

**Freigabe-Ablauf:** Anfragen von Nutzern ohne `autoapprove` landen als **pending**.

## Massenimport / bulk import

![Einwurfordner](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/26-set-einwurf.webp)

Der Einwurfordner (`IMPORT_SHARE_HOST` → im Container `/import`) nimmt ROMs auf, die nicht
über eine Anfrage kommen — eine ganze Sammlung, ein Karton alter Downloads, ein Ordner vom
Stick. Romseerr prüft ihn **alle fünf Minuten** von selbst (`IMPORT_SCAN_SEC`). Unter
**Einstellungen → Einwurf** steht dieselbe Sache zum Ansehen und Auslösen:

- **die Liste** — was einsortiert wird und was liegen bleibt, jeweils **mit Grund**. Die
  Ansicht verschiebt nichts, sie rechnet die Zuordnung nur durch; sie ist der Trockenlauf.
- **Jetzt einlesen** — führt aus, ohne auf den Takt zu warten.
- Fehlt das Volume, sagt der Bereich das und nennt den **erwarteten Pfad**, statt leer zu
  bleiben.

**Es wird verschoben, nicht kopiert.** Einwurfordner und Bibliothek liegen in der Regel auf
verschiedenen Speichern, deshalb: kopieren → Größe prüfen → an Ort und Stelle setzen →
Quelle löschen. Ein Abbruch mittendrin lässt eine `.teil`-Datei zurück, nie eine halbe ROM
in der Bibliothek.

Eine Datei wird erst angefasst, wenn Größe **und** Änderungszeit über zwei Durchgänge gleich
geblieben sind — ein noch laufender Upload wird also nicht mitten im Schreiben verschoben.

Was sich keiner Plattform zuordnen lässt, landet unter **`.unsortiert`** und steht im
Bericht. Es verschwindet nicht und es wird nicht geraten.

*The drop folder takes ROMs that do not come from a request. It is scanned every five
minutes, plus on demand, with a dry run available. Files are moved, not copied: copy →
verify → place → delete, so an interruption leaves a `.teil` file and never half a ROM in
the library. A file is only touched after size and mtime have been stable across two passes.
Anything unclassifiable goes to `.unsortiert` and is reported rather than guessed at.*

## Kontingente / quotas

Optional X Anfragen pro Y Tage. Nutzer mit `quota_exempt` sind ausgenommen.

*Optionally X requests per Y days; `quota_exempt` users are excluded.*

## Sperrliste / blocklist

![Sperrliste](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/24-set-sperrliste.webp)

Stichwörter; passende Titel werden aus Suche und Startseite gefiltert (Teilstring,
Groß-/Kleinschreibung egal).

*Keywords; matching titles are filtered out of search and discover — substring match,
case-insensitive.*

## Verbindungen / connections

![Verbindungen](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/22-set-verbindungen.webp)

Alle Zugangsdaten (SABnzbd, Prowlarr, IGDB, RomM, Archive.org, RetroAchievements,
Streaming-Hosts) stehen hier und **überschreiben die Umgebung**. Geheime Werte werden
maskiert zurückgegeben; zum Prüfen gibt es „anzeigen" (`/api/settings/connections/reveal`).

*All credentials live here and override the environment. Secret values come back masked;
there is an explicit reveal action for checking them.*

Unter **Warnungen** meldet Romseerr Einstellungen, die sich widersprechen oder ins Leere
zeigen — etwa ein Übergabeordner, den nur eine der beiden Seiten sieht.

## Streaming-Hosts / streaming hosts

Bis zu **zwei Plätze**. Je Platz: Browser-URL und optionaler Start-Dienst. Der Bereich zeigt
die gemeldeten **Fähigkeiten** des Hosts (welche Emulatoren, 3DS-Entschlüsselung,
CIA-Installation) und erlaubt es, Emulatoren zu **installieren, zu aktualisieren und
zurückzurollen** sowie Firmware hochzuladen. Ein nicht erreichbarer Host gilt als „kann
nichts" — die Oberfläche bietet dann nichts an, was scheitern würde.

*Up to two seats. The panel shows the host's reported capabilities and can install, update
and roll back emulators. An unreachable host counts as having no capabilities.*

## Benachrichtigungen / notifications

![Benachrichtigungen](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/21-set-benachrichtigungen.webp)

Discord (global), Telegram, generischer Webhook, **E-Mail bei Verfügbarkeit** (SMTP, mit
Testmail), persönlicher Discord-Webhook je Nutzer, **Web-Push** (HTTPS nötig),
**Mail-Protokoll** (Zeit, Empfänger, Betreff, Erfolg/Fehler).

*Discord, Telegram, a generic webhook, e-mail on availability over SMTP with a test mail, a
per-user Discord webhook, web push (needs HTTPS), and a mail log.*

## Abdeckung / coverage

![Abdeckung je Plattform](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/05-abdeckung.webp)

Zeigt je Plattform, wie viel der bekannten Titel in der Bibliothek liegt, und listet die
fehlenden auf. Grundlage ist der Katalog, nicht eine Schätzung.

*Shows, per platform, how much of the known catalogue is in the library and lists what is
missing. It is based on the catalogue, not an estimate.*

## Dienste-Status, Protokoll, Wartung / status, log, maintenance

![Logs und Wartung](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/28-set-wartung.webp)

Erreichbarkeit und Version der angebundenen Dienste; die letzten Protokollzeilen; Statistik;
**Cache leeren**, **neu indexieren**, **fertige Anfragen entfernen**. Unter **Reste** stehen
Dateien, die ein Import zurückgelassen hat.

*Reachability and version of the connected services, the last log lines, statistics, and the
maintenance actions. Leftovers lists files a failed import left behind.*

## Bibliothek organisieren / library organiser

![Bibliothek organisieren](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/27-set-organisieren.webp)

Der Umbau sortiert die Bibliothek so, dass **RomM, Romseerr und RetroNAS dasselbe sehen** —
drei Programme, die bis dahin drei Zählweisen hatten. Er läuft über Stunden, verschiebt
Dateien und ist deshalb der eingreifendste Knopf der Oberfläche.

Drei Dinge, die man vorher wissen sollte:

- **Diese Ansicht startet nichts von allein.** Sie zeigt, was gerade läuft und was zuletzt
  lief. Gestartet wird ausdrücklich, mit Bestätigung.
- **Ein Testlauf verschiebt nichts** und hinterlässt auch keinen Wiederaufsetzpunkt — er
  rechnet nur durch, was passieren würde.
- **Jede Aktion steht als Zeile in einem Protokoll, und jedes Protokoll ist ein Rückweg.**
  Ein Umbau lässt sich damit zurücknehmen, auch teilweise.

Ein Neustart des Containers bricht einen laufenden Umbau ab. Das kostet keine Arbeit: Der
nächste Lauf setzt dort fort, wo dieser stand. Die geschätzte Restzeit rechnet aus dem
bisherigen Tempo hoch — Plattformen sind sehr verschieden groß, sie ist eine Orientierung
und kein Versprechen.

*The organiser rearranges the library so RomM, Romseerr and RetroNAS agree on what is
there. It moves files and runs for hours, so: this view starts nothing by itself, a dry run
moves nothing and leaves no resume point, and every action is a line in a log that doubles
as the way back. Restarting the container aborts a run without losing work — the next one
resumes where it stopped.*

## API-Schlüssel / API key

Unter „Allgemein" anzeigen, kopieren, neu erzeugen. Admin-äquivalent — siehe [API](API).

*Under General: show, copy, regenerate. Admin-equivalent.*

## Sicherung / backup

Sichere `/config` (Datenbank, Einstellungen, Schlüssel). Ein neuer Admin lässt sich **nur**
anlegen, wenn kein Benutzer existiert — für den Notfall also `/config` sichern, statt sich
auszusperren.
