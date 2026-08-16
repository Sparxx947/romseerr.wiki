# Romseerr Wiki

**Romseerr** = „Seerr für ROMs": eine selbstgehostete Such-/Anfrage-Oberfläche im Stil von
Overseerr/Jellyseerr, die Titel über **Archive.org** (Retro) und **Usenet** (Prowlarr → SABnzbd)
findet, herunterlädt, entpackt und **dedupliziert** in eine ROM-Bibliothek einsortiert — für
[RomM](https://github.com/rommapp/romm) und RetroNAS.

**Romseerr** = "Seerr for ROMs": a self-hosted Overseerr/Jellyseerr-style search & request
front-end that finds titles via Archive.org and Usenet, downloads, extracts and **de-duplicates**
them into a ROM library.

> Romseerr lädt bewusst **nicht selbst** herunter und verwaltet keine Bibliothek — es
> **orchestriert** vorhandene Werkzeuge (Prowlarr, SABnzbd, JDownloader, RomM). /
> Romseerr orchestrates existing tools rather than reimplementing them.

![Romseerr — Startseite](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/11-entdecken.webp)

## Schnelleinstieg / Quick links

| Ich möchte … | Seite |
|---|---|
| Romseerr installieren | [Installation](Installation) |
| Env-Variablen & Dienste verstehen | [Konfiguration](Configuration) |
| Suchen, anfragen, Probleme melden | [Benutzerhandbuch](User-Guide) |
| Benutzer, Rechte, Einstellungen, API-Key | [Admin-Handbuch](Admin-Guide) |
| Die API programmatisch nutzen | [API](API) |
| Verstehen, wie es aufgebaut ist | [Architektur](Architecture) · [Entwicklung](Development) |
| Mitentwickeln / PRs | [Development](Development) · [CI & Releases](CI-and-Releases) |
| Ein Problem lösen | [Fehlerbehebung](Troubleshooting) |

## Funktionen (Überblick) / features

- Suche über **Archive.org, Usenet und Katalog** — es wird immer **jede** Quelle gefragt,
  die Plattform-Chips sortieren nur. Discover-Startseite (beliebt je Konsole & Genre via
  IGDB), Detailansicht mit Wertung, Screenshots, Ähnlichem, Kommentaren und Achievements.
- **Anfrage-Ablauf** wie Seerr: Auto-Freigabe oder Freigabe durch Admin, Anfrage-Status,
  Anfragen verlinken auf die Karte des Spiels.
- **Deduplizierung**: nur laden, was noch nicht in der Bibliothek liegt.
- **Massenimport** über einen Einwurfordner — automatisch alle fünf Minuten, mit
  Trockenlauf, verschiebend statt kopierend.
- **Spielen im Browser**: EmulatorJS direkt, schwerere Systeme über einen separaten
  Streaming-Host (inkl. 3DS-Entschlüsselung beim Start und CIA-Installation).
- **Merkliste** mit CSV-Import und Nachsuche; **Abdeckung** je Plattform.
- Benutzerverwaltung mit **granularen Rechten**, Kontingente, Sperrliste.
- Benachrichtigungen: Discord, Telegram, generischer Webhook, E-Mail, persönlicher
  Discord-Webhook je Nutzer, **Web-Push** (PWA), Mail-Protokoll.
- Probleme mit Kommentaren, Passwort-Reset per E-Mail.
- Admin-Bereich (Einstellungen, Warnungen, Dienste-Status, Protokoll, Wartung), API-Key,
  Sicherung der Einstellungen als Export/Import.
- Oberfläche auf **Deutsch, Englisch, Französisch, Spanisch**; installierbare **PWA**.
- Selbstdokumentierende **API** (OpenAPI 3.1 unter `/api/docs`), aus dem Code erzeugt.

*Search across Archive.org, Usenet and a catalogue — every source is always asked. Seerr-style
request workflow, de-duplication, a bulk-import drop folder, in-browser play plus a separate
streaming host, wishlist, coverage per platform, granular permissions, quotas, blocklist,
notifications including web push, and a self-documenting API.*

Details je Thema in den verlinkten Seiten.

*Each topic is covered in detail on the linked pages.*
