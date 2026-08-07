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

## Funktionen (Überblick)

- Suche über Archive.org + Usenet, **Plattform-Vorauswahl**, Discover-Startseite (beliebt je
  Konsole & Genre via IGDB), Detailansicht mit Wertung/Screenshots/Ähnlichem.
- **Anfrage-Workflow** wie Seerr: Auto-Freigabe oder Freigabe durch Admin, Anfrage-Status.
- **Dedup**: nur ROMs herunterladen, die noch nicht in der Bibliothek sind.
- Benutzerverwaltung mit **granularen Rechten**, Kontingente (Quotas), Sperrliste.
- Benachrichtigungen: Discord, Telegram, generischer Webhook, **E-Mail**, **persönlicher
  Discord-Webhook** je Nutzer, **Web-Push** (PWA).
- Probleme/Issues mit Kommentaren, Passwort-Reset per E-Mail, Mail-Protokoll.
- Admin-Bereich (Einstellungen, Dienste-Status, Logs & Wartung), **API-Key**.
- Oberfläche auf **Deutsch, Englisch, Französisch, Spanisch**; installierbare **PWA**.
- Selbstdokumentierende **API** (OpenAPI 3.1 unter `/api/docs`).

Details je Thema in den verlinkten Seiten.
