# Architektur / Architecture

Romseerr ist bewusst **eine schlanke Oberfläche vor bestehenden Werkzeugen** und **eine einzige
Datei ohne Build-Schritt** — Flask-Backend **und** das komplette Frontend (HTML/CSS/JS als
Strings) stecken in `app.py`.

Die maßgebliche, gepflegte Fassung inkl. Diagramm steht im Repo:
[`docs/ARCHITECTURE.md`](https://github.com/Sparxx947/romseerr/blob/main/docs/ARCHITECTURE.md).

## Datenfluss (Kurz)
```
Browser → Romseerr :8770
  Suche      → Archive.org + Prowlarr(Usenet) ; Cover/Beliebt → IGDB
  Download   → SABnzbd (Usenet) | aria2 (Archive.org) | JDownloader (Filehoster)
  fertig     → Import: entpacken (unar) → Plattform erkennen → DEDUP → /roms/<slug>/
             → Index neu, RomM-Scan, Benachrichtigung
```

## Persistenz
Alles unter `CONFIG_DIR` (Default `/config`):
- **`romseerr.db` (SQLite):** `library` (Dedup-Index), `meta`, `users`, `jobs`. Der Index wird
  beim Start **aus der DB geladen** (~1 s) statt das Dateisystem zu durchlaufen (~24 s).
- **JSON** (klein, lesbar): `settings.json`, `issues.json`, `maillog.json`, `push_subs.json`,
  plus `secret.key`, `vapid.json`.

## Nebenläufigkeit
Zwei Dauer-Threads: `worker_download` (nimmt freigegebene Jobs aus einer Queue und startet den
Download) und `worker_collect` (sucht fertige Usenet-/Filehoster-Ordner und stößt den Import an).
Ein periodischer Thread frischt den Index auf.

## Auth-Modell
Session-Cookie (signiert mit `secret.key`) **oder** API-Key (Header/Query, Admin-äquivalent).
Die Schleuse `_guard` prüft jede Anfrage; `*_required`-Decorators und `has_perm` setzen
**granulare Rechte** durch.

Tiefer einsteigen: [Entwicklung](Development) und der **Code-Rundgang** in `docs/ARCHITECTURE.md`.
