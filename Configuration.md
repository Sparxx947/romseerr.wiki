# Konfiguration / Configuration

Alle Zugangsdaten/URLs kommen aus **Umgebungsvariablen** (`.env`, siehe `.env.example`).
Nichts ist im Code hartkodiert. Viele Werte lassen sich zusätzlich in der Oberfläche
(Admin → Einstellungen) überschreiben.

## Wichtige Variablen

| Variable | Zweck | Full-Stack | Standalone (Beispiel) |
|---|---|---|---|
| `SAB_URL` / `SAB_APIKEY` | SABnzbd (Usenet-Downloads) | `http://sabnzbd:8080` | `http://192.168.1.10:8081` |
| `SAB_CAT` | isolierte SAB-Kategorie | `roms` | `roms` |
| `PROWLARR_URL` / `PROWLARR_APIKEY` | Usenet-Suche (nur lesend) | `http://prowlarr:9696` | `http://192.168.1.10:9696` |
| `PROWLARR_CATS` | Kategorie-IDs (1000 = Console) | `1000` | `1000` |
| `IGDB_CLIENT_ID` / `IGDB_CLIENT_SECRET` | Cover, Beschreibungen, „beliebt" (optional) | — | [dev.twitch.tv](https://dev.twitch.tv/console) |
| `ROMM_URL` / `ROMM_USER` / `ROMM_PASS` | RomM-Scan nach Import (optional) | `http://romm:8080` | `http://192.168.1.10:8998` |
| `DISCORD_WEBHOOK` | Fallback-Benachrichtigung | — | — |
| `JD_DL_BASE` | Download-Ordner **aus Sicht des JD-Containers** | `/output/rom-suche` | dito |
| `PORT` | Web-Port | `8770` | `8770` |
| `ROMSEERR_CONFIG` / `ROMSEERR_ROMS` | Datenpfade (selten nötig) | `/config` / `/roms` | dito |

Ohne IGDB funktioniert die Suche weiter — nur Cover/Discover fehlen. Ohne SAB/Prowlarr fällt
der Usenet-Zweig weg (reiner Archive.org-Betrieb bleibt möglich).

## Angebundene Dienste

| Dienst | Rolle | Wie genutzt |
|---|---|---|
| **Prowlarr** | Usenet-Indexer-Suche | REST, **nur lesend** (`X-Api-Key`) |
| **SABnzbd** | Usenet-Downloads | REST `addurl`, Kategorie `roms` |
| **JDownloader** | Filehoster-Downloads | `.crawljob` in `folderwatch/` |
| **RomM** | Bibliothek/Cover/Spielen | teilt die Bibliothek; Scan-Trigger |
| **Archive.org / IGDB** | Retro-Titel / Metadaten | öffentliche APIs |

## Speicherorte (unter `/config`)

- `romseerr.db` — SQLite: `library` (Index), `meta`, `users`, `jobs`.
- `settings.json`, `issues.json`, `maillog.json`, `push_subs.json`, `secret.key`, `vapid.json`.

**Sichere `/config`** (enthält Session-Secret, VAPID-Key, Benutzer-Hashes). Für Backups reicht
das Verzeichnis `/config`.

## In der Oberfläche konfigurierbar (Admin → Einstellungen)

App-Name & Standardsprache, Discord/Telegram/Webhook/**SMTP**, Kontingente, Sperrliste,
Benutzer & Rechte, **API-Key**. Siehe [Admin-Handbuch](Admin-Guide).
