# Installation

Romseerr läuft als Docker-Container (Port **8770**). Es gibt zwei Wege.

## Variante A — Full-Stack (empfohlen zum Ausprobieren)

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

## Variante B — nur Romseerr (bestehender Stack)

Wenn SABnzbd/Prowlarr/RomM schon laufen, nur den `romseerr`-Dienst aus der Compose-Datei
verwenden und dessen `.env`-URLs auf deine Hosts zeigen lassen.

### Fertiges Image aus GHCR

Statt lokal zu bauen, kann das veröffentlichte Image gezogen werden:

```yaml
services:
  romseerr:
    image: ghcr.io/sparxx947/romseerr:latest   # oder :X.Y.Z
    ports: ["8770:8770"]
    env_file: .env
    volumes:
      - /pfad/zur/library/roms:/roms
      - ./romseerr-config:/config
```

## Volumes

| Container-Pfad | Zweck |
|---|---|
| `/config` | Datenbank (`romseerr.db`), Einstellungen, Keys — **persistent halten!** |
| `/roms` | die ROM-Bibliothek (`/roms/<plattform>/…`), geteilt mit RomM/RetroNAS |
| `/sab-complete`, `/jd-output`, `/jd-watch` | Übergabepunkte für Usenet-/Filehoster-Downloads |

## Reverse Proxy / HTTPS

Für **Web-Push** (Benachrichtigungen im Browser) und die PWA-Installation muss Romseerr
über **HTTPS** (oder `localhost`) erreichbar sein — dafür hinter einen TLS-Reverse-Proxy
(Traefik, Caddy, NGINX Proxy Manager, …) hängen. Ohne HTTPS funktioniert alles außer Push/PWA.

## Voraussetzungen im Image

Das Image enthält `unar` (Entpacken) und `aria2` (Archive.org-Downloads); Python-Abhängigkeiten
stehen in `requirements.txt` (Flask, requests, pywebpush).
