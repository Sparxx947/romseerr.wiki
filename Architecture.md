# Architektur / Architecture

Romseerr ist bewusst **eine schlanke Oberfläche vor bestehenden Werkzeugen** und kommt
**ohne Build-Schritt** aus.

| Teil | Wo |
|---|---|
| Backend (Flask) | `app.py` |
| HTML | `templates/*.html` |
| CSS, JavaScript, Übersetzungen | `static/{css,js,i18n}/` |

**Das Frontend lag früher als Python-String (`PAGE`) in `app.py` und tut es nicht mehr.**
Wer danach sucht, sucht vergeblich; Änderungen an der Oberfläche gehören nach `templates/`
und `static/`. Statische Dateien werden **inhaltsgehasht** ausgeliefert (`serve_asset`),
deshalb steht `static_folder=None` im Flask-Aufruf — die Auslieferung ist bewusst eigen.

Die maßgebliche, gepflegte Fassung inkl. Diagramm steht im Repo:
[`docs/ARCHITECTURE.md`](https://github.com/Sparxx947/romseerr/blob/dev/docs/ARCHITECTURE.md).

*Romseerr is a thin front end over existing tools, with no build step. The front end used to
live in `app.py` as a Python string and no longer does: HTML is in `templates/`, CSS/JS/i18n
in `static/`, served content-hashed by `serve_asset` (hence `static_folder=None`).*

## Datenfluss / data flow

```
Browser → Romseerr :8770
  Suche      → Archive.org + Prowlarr(Usenet) + Katalog ; Cover/Beliebt → IGDB
  Download   → SABnzbd (Usenet) | aria2 (Archive.org) | JDownloader (Filehoster)
  fertig     → Import: entpacken (unar) → Plattform erkennen → DEDUP → /roms/<slug>/
             → Index neu, RomM-Scan, Benachrichtigung
  Einwurf    → /import wird alle 5 min geprüft → dieselbe Zuordnung → verschoben
```

**Es werden immer alle Quellen gefragt.** Früher entschied eine Vorauswahl anhand der
Plattform, welcher Zweig überhaupt gefragt wird — dann fand die Suche nach *PS Vita* oder
*Wii U* nichts, weil der zuständige Zweig gar nicht erst befragt wurde. Jetzt fragt jede
Suche jede Quelle; sortiert wird erst danach, wobei bestätigte Plattformtreffer nach oben
rücken.

*Every search asks every source. A pre-filter used to decide which branch was worth
asking, and platforms that only exist in one branch simply returned nothing. Ranking
happens after the fact.*

## Plattform-Erkennung / platform detection

Drei Stufen, in dieser Reihenfolge:

1. **Spielordner** — manche Titel *sind* ein Verzeichnis, keine Datei. Wii U (`code`,
   `content`, `meta`), PS3 (`PS3_GAME`), GameCube (`sys`, `files`), Xbox
   (`default.xbe`). Diese Ordner werden **als Ganzes** verschoben; ihre Einzeldateien
   werden danach übersprungen.
2. **Dateiendung** — `EXT2PLAT` bildet eindeutige Endungen ab. Mehrdeutige (`.iso`,
   `.bin`, `.tap`, `.sna`, `.car`) stehen bewusst **nicht** darin.
3. **Titel/Ordnername** — Namensmuster als letzte Stufe.

Bleibt alles ohne Ergebnis, landet die Datei unter **`.unsortiert`** und wird gemeldet.
Eine Sammelplattform `Mixed` gibt es nicht mehr: Sie sah aus wie eine Zuordnung, war aber
das Gegenteil, und der Index zählte sie als Spiele.

*Three stages: game directories (moved whole), unambiguous extensions, then name
patterns. What matches nothing goes to `.unsortiert` and gets reported — the old catch-all
`Mixed` platform is gone because it looked like a classification and was the opposite.*

## Massenimport / bulk import

Der Einwurfordner (`/import`) wird alle fünf Minuten geprüft, zusätzlich von Hand über
Einstellungen → Import. Eine Datei wird erst angefasst, wenn Größe **und** Änderungszeit
zwei Durchgänge lang gleich geblieben sind — sonst würde ein noch laufender Upload
mitten im Schreiben verschoben.

Verschoben wird über Dateisystemgrenzen hinweg (Einwurf und Bibliothek liegen in der
Regel nicht auf demselben Speicher), deshalb: kopieren nach `.teil` → Größe prüfen →
`os.replace` → Quelle löschen. Scheitert das Löschen, gilt der Import trotzdem als
erfolgreich — der Titel ist angekommen, und eine Doppelung fängt die Deduplizierung ab.

*The drop folder is scanned every five minutes. A file is only touched once size and mtime
have been stable across two passes. Moves cross filesystems, so it is copy → verify →
replace → delete; a failed delete still counts as success because the title arrived.*

## Persistenz / persistence

Alles unter `CONFIG_DIR` (Vorgabe `/config`):

- **`romseerr.db` (SQLite):** `library` (Dedup-Index), `meta`, `users`, `jobs`. Der Index
  wird beim Start **aus der DB geladen** (~1 s) statt das Dateisystem zu durchlaufen (~24 s).
- **JSON** (klein, lesbar): `settings.json`, `issues.json`, `maillog.json`,
  `push_subs.json`, plus `secret.key`, `vapid.json`.

## Nebenläufigkeit / concurrency

Dauer-Threads: `worker_download` (nimmt freigegebene Jobs aus einer Queue), `worker_collect`
(sucht fertige Usenet-/Filehoster-Ordner und stößt den Import an), `periodic_einwurf`
(Einwurfordner) und ein Auffrischer für den Index.

## Streaming-Host / streaming host

Das Spielen im Browser läuft **nicht** in Romseerr, sondern auf einem separaten Host
(`contrib/streaming-host/`). Romseerr fragt dessen `/status` nach Fähigkeiten
(`can_decrypt_3ds`, `can_install_cia`) und **merkt sich die Antwort 60 Sekunden**. Ist der
Host nicht erreichbar, gilt jede Fähigkeit als abwesend — die Oberfläche bietet dann nichts
an, was ohnehin scheitern würde.

3DS-Abbilder werden **beim Start** entschlüsselt, nicht beim Import (gemessen 0,07 s: nur
Kopf und ExeFS werden neu geschrieben). CIA-Dateien werden installiert; Update- und
DLC-Titel (Kennung `0x0004000E` / `0x0004008C`) sind für sich nicht startbar und werden
abgewiesen statt als Spiel angeboten.

*Streaming runs on a separate host. Romseerr asks its `/status` for capabilities and caches
the answer for 60 s; an unreachable host means every capability is absent. 3DS images are
decrypted at launch (0.07 s measured), CIAs are installed, and update/DLC title IDs are
refused rather than offered as games.*

## Auth-Modell / auth model

Sitzungs-Cookie (signiert mit `secret.key`) **oder** API-Schlüssel (Kopfzeile/Query,
Admin-äquivalent). Die Schleuse **`_guard` als `before_request`** prüft jede Anfrage —
das ist der Mechanismus. Die `*_required`-Decorators und `has_perm` setzen zusätzlich
**granulare Rechte** durch; sie sind Tiefenstaffelung, nicht die Sperre selbst.

Wer das prüfen will, prüft nicht die Decorators an den Routen (das meldet Fehlalarme),
sondern schaltet `_guard` ab und sieht, dass dann eine ungeschützte Route antwortet.

*`_guard` as `before_request` is the mechanism; the per-route decorators are defence in
depth. Checking for decorators produces false alarms — disable the guard and watch an
unprotected route answer instead.*

Tiefer einsteigen: [Entwicklung](Development) und der Code-Rundgang in `docs/ARCHITECTURE.md`.
