# Installation

Romseerr läuft als Docker-Container (Port **8770**). Es gibt zwei Wege.

*Romseerr runs as a Docker container on port 8770. There are two routes.*

## Variante A — Full-Stack / Option A — full stack

Die `docker-compose.yml` im Repo bringt Romseerr **plus** den umliegenden Stack (SABnzbd,
Prowlarr, FlareSolverr, JDownloader, RomM + MariaDB) mit.

```bash
git clone https://github.com/Sparxx947/romseerr
cd romseerr
cp .env.example .env      # Werte eintragen (siehe Konfiguration)
docker compose up -d
# Romseerr: http://<host>:8770  — beim ersten Aufruf Admin anlegen
```

**Erststart-Reihenfolge:** Stack hochfahren → in SABnzbd & Prowlarr je einen **API-Key**
erzeugen und Indexer/Server einrichten → Keys in `.env` → `docker compose up -d` erneut →
Romseerr öffnen und Admin anlegen.

*The compose file brings the whole stack. Start it, create API keys in SABnzbd and
Prowlarr, put them in `.env`, bring it up again, then open Romseerr and create the admin.*

## Variante B — nur Romseerr / Option B — Romseerr only

Wenn SABnzbd/Prowlarr/RomM schon laufen, nur den `romseerr`-Dienst aus der Compose-Datei
verwenden und dessen `.env`-URLs auf deine Hosts zeigen lassen.

### Fertiges Image aus GHCR / prebuilt image

```yaml
services:
  romseerr:
    image: ghcr.io/sparxx947/romseerr:1.6.0
    ports: ["8770:8770"]
    env_file: .env
    volumes:
      - /pfad/zur/library/roms:/roms
      - /pfad/zum/einwurfordner:/import
      - ./romseerr-config:/config
```

> **`:latest` folgt der neuesten stabilen Fassung.** Das war nicht immer so: In der
> Beta-Zeit stand hier die Warnung, das Tag zeige auf einen Bau von *vor* v1.0.0-beta.1 —
> es wird nur für **stabile** Releases gesetzt, und lange gab es keinen. Seit v1.0.0 gibt es
> welche; nachgeprüft am 2026-08-16 zeigt `:latest` auf **1.6.0**.
>
> Für eine Maschine, die sich nicht unter dir bewegen soll, ist die **Versionsnummer**
> trotzdem die bessere Wahl — sonst holt das nächste `docker compose pull` eine neue
> Hauptfassung, ohne dass jemand danach gefragt hat.
>
> *`:latest` follows the newest stable release. During the beta phase it pointed at a build
> predating v1.0.0-beta.1, because the tag is only set for stable releases and there were
> none; verified on 2026-08-16 it now points at 1.6.0. Pin the version anyway on a machine
> you do not want moving under you.*

## Volumes

| Container-Pfad | Zweck | *purpose* |
|---|---|---|
| `/config` | Datenbank (`romseerr.db`), Einstellungen, Schlüssel — **persistent halten!** | database and settings — keep it |
| `/roms` | die ROM-Bibliothek (`/roms/<plattform>/…`), geteilt mit RomM/RetroNAS | the shared library |
| `/import` | **Einwurfordner** für den Massenimport (optional) | drop folder for bulk import |
| `/sab-complete`, `/jd-output`, `/jd-watch` | Übergabepunkte für Usenet-/Filehoster-Downloads | hand-off points |

> **Achtung bei den Host-Variablen.** Die Variablen, die im Compose einen **Host**-Pfad
> einhängen, tragen `_HOST` im Namen: `JD_WATCH_HOST`, `IMPORT_SHARE_HOST`. Die App liest
> im Container `/jd-watch` bzw. `/import`. Wer beides gleich benennt, reicht per
> `env_file` den Host-Pfad in den Container durch — und Romseerr schreibt dann in einen
> Pfad, den außen niemand sieht.
>
> *Variables that mount a host path carry `_HOST`; the app sees the container path. Naming
> both the same passes the host path into the container through `env_file`, and Romseerr
> writes somewhere nobody can see.*

## Der erste Start / the first run

| Anmeldung — der erste Aufruf legt den Admin an | Assistent — verbindet die Dienste Schritt für Schritt |
|---|---|
| ![Anmeldung](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/01-anmeldung.webp) | ![Einführungstour](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/08-einfuehrungstour.webp) |

Der Assistent lässt sich überspringen; alles darin steht später unter **Einstellungen →
Verbindungen**. Er erscheint, solange keine Verbindung eingerichtet ist.

*The wizard can be skipped — everything in it is available later under Settings →
Connections. It keeps appearing while no connection is configured.*

## Reverse Proxy / HTTPS

Für **Web-Push** und die PWA-Installation muss Romseerr über **HTTPS** (oder `localhost`)
erreichbar sein — dafür hinter einen TLS-Reverse-Proxy hängen. Ohne HTTPS funktioniert
alles außer Push/PWA.

Romseerr kann auch **selbst** HTTPS sprechen: Zertifikat und Schlüssel unter
Einstellungen → Verbindungen hinterlegen, dann läuft zusätzlich ein Listener auf 8443.

*Web push and PWA install need HTTPS. Either put a TLS proxy in front, or upload a
certificate in the settings — Romseerr then listens on 8443 as well.*

## Was im Image steckt / what the image contains

`unar` (Entpacken) und `aria2` (Archive.org-Downloads). Die Python-Abhängigkeiten stehen
**exakt gepinnt** in `requirements.txt`, einschließlich der transitiven, und werden mit
`--no-deps` installiert: Die Datei **ist** damit das Image. Was dort fehlt, fällt beim Bau
auf und nicht im Betrieb.

*Dependencies are pinned exactly, transitive closure included, installed with `--no-deps`
so the file IS the image.*
