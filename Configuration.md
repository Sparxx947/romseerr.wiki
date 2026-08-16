# Konfiguration / Configuration

Alle Zugangsdaten/URLs kommen aus **Umgebungsvariablen** (`.env`, siehe `.env.example`).
Nichts ist im Code hartkodiert. Fast alles lässt sich zusätzlich in der Oberfläche
(Admin → Einstellungen → Verbindungen) überschreiben; die Oberfläche gewinnt.

*Everything comes from environment variables; nothing is hardcoded. Most values can also be
overridden in Admin → Settings → Connections, and the UI wins over the environment.*

## Wichtige Variablen / key variables

| Variable | Zweck | *purpose* |
|---|---|---|
| `SAB_URL` / `SAB_APIKEY` / `SAB_CAT` | SABnzbd, isolierte Kategorie `roms` | Usenet downloads |
| `PROWLARR_URL` / `PROWLARR_APIKEY` / `PROWLARR_CATS` | Usenet-Suche, **nur lesend** | Usenet search, read-only |
| `IGDB_CLIENT_ID` / `IGDB_CLIENT_SECRET` | Cover, Beschreibungen, „beliebt" | artwork and metadata |
| `ROMM_URL` / `ROMM_USER` / `ROMM_PASS` | RomM-Scan nach dem Import | library rescan after import |
| `JD_DL_BASE` | Download-Ordner **aus Sicht von JDownloader** | as JDownloader sees it |
| `JD_WATCH_HOST` / `JD_OUTPUT` | dieselbe Übergabe **aus Sicht des Hosts** | the host side of the same hand-off |
| `IMPORT_SHARE_HOST` | Einwurfordner für den Massenimport | drop folder for bulk import |
| `IA_ACCESS_KEY` / `IA_SECRET_KEY` | Archive.org-Schlüsselpaar | Archive.org S3 keys |
| `RETROACHIEVEMENTS_KEY` | Achievement-Anzeige auf der Detailseite | achievements on the detail page |
| `CATALOG_URLS` | Katalogquellen des Filehoster-Zweigs, eine URL je Zeile | catalogue sources, one URL per line |
| `DL_PROXY` | Proxy für **Downloads** (nicht für die Suche) | proxy for downloads only |
| `DISCORD_WEBHOOK` | Ersatz-Benachrichtigung | fallback notification |

Ohne IGDB funktioniert die Suche weiter — nur Cover und „Entdecken" fehlen. Ohne
SAB/Prowlarr fällt der Usenet-Zweig weg; reiner Archive.org-Betrieb bleibt möglich.

*Without IGDB search still works — only artwork and discover are missing. Without
SAB/Prowlarr the Usenet branch drops out; running on Archive.org alone stays possible.*

## Archive.org: eingeschränkte Titel / restricted items

Manche Archive.org-Sammlungen (`loggedin`) geben ihre Dateien nur an angemeldete Konten
heraus. Ohne Schlüssel bricht `aria2c` mit **Code 24** ab („HTTP authorization failed") —
was ohne Erklärung wie ein kaputter Link aussieht.

Deshalb: Schlüsselpaar unter <https://archive.org/account/s3.php> erzeugen und in
Einstellungen → Verbindungen eintragen. Romseerr markiert Treffer aus solchen Sammlungen
**schon in der Trefferliste** als eingeschränkt, solange kein Schlüssel hinterlegt ist.

Ein Schlüssel ist einzeln widerrufbar, hat keine Sitzung, die nachts abläuft, und wird als
Kopfzeile `Authorization: LOW <access>:<secret>` mitgegeben. Das Kontopasswort fasst
Romseerr nie an.

*Some collections only serve logged-in accounts; without keys aria2c fails with code 24,
which looks like a dead link. Create a key pair at archive.org/account/s3.php. Romseerr
marks such hits as restricted in the result list while no key is stored.*

## Angebundene Dienste / connected services

![Verbindungen in den Einstellungen](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/22-set-verbindungen.webp)


| Dienst | Rolle | Wie genutzt / how |
|---|---|---|
| **Prowlarr** | Usenet-Indexer-Suche | REST, **nur lesend** (`X-Api-Key`) |
| **SABnzbd** | Usenet-Downloads | REST `addurl`, eigene Kategorie |
| **JDownloader** | Filehoster-Downloads | `.crawljob` in `folderwatch/` |
| **RomM** | Bibliothek, Cover, Spielen | teilt die Bibliothek; Scan-Auslöser |
| **Archive.org** | Retro-Titel | öffentliche API, `aria2c` zum Laden |
| **IGDB** | Metadaten | öffentliche API |
| **Streaming-Host** | Spielen im Browser | siehe [Benutzerhandbuch](User-Guide) |

## Speicherorte unter `/config` / what lives in `/config`

- `romseerr.db` — SQLite: `library` (Index), `meta`, `users`, `jobs`
- `settings.json`, `issues.json`, `maillog.json`, `push_subs.json`, `secret.key`,
  `vapid.json`

**Sichere `/config`** — dort liegen Sitzungsschlüssel, VAPID-Schlüssel und Benutzer-Hashes.

*Back up `/config`: it holds the session secret, the VAPID key and the user hashes.*

## Geheimnisse und Berichte / secrets and reports

Werte, die in `CONN_SECRET` stehen (API-Schlüssel, Passwörter, `ia_secret`), gibt die API
**nie im Klartext** zurück — sie erscheinen maskiert. Wer die Einstellungen exportiert,
bekommt dieselbe Maskierung. Das ist Absicht: Ein Export soll in einem Fehlerbericht
landen dürfen.

*Values listed in `CONN_SECRET` are never returned in clear text; exports are masked so
they can safely go into a bug report.*
