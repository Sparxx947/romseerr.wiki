# Admin-Handbuch / Admin Guide

Der Admin-Bereich liegt unter **⚙️ Einstellungen** (nur für Admins sichtbar) mit Unterbereichen.

## Benutzer & Rechte
Benutzer anlegen/löschen, Rolle (`user`/`admin`) setzen. Statt nur Rollen gibt es **granulare
Rechte** (Admins haben implizit alle):

| Recht | Erlaubt |
|---|---|
| `request` | Anfragen stellen |
| `autoapprove` | Anfragen ohne Freigabe (laden sofort) |
| `manage_requests` | Anfragen freigeben/ablehnen, fertige entfernen |
| `manage_users` | Benutzerverwaltung |
| `manage_issues` | Probleme schließen/löschen/kommentieren |
| `manage_settings` | Einstellungen ändern |
| `quota_exempt` | vom Kontingent ausgenommen |

**Freigabe-Workflow:** Anfragen von Nutzern ohne `autoapprove` landen als **pending** und
müssen unter „Anfragen" freigegeben (oder abgelehnt) werden.

## Kontingente / Quotas
Optional X Anfragen pro Y Tage. Nutzer mit `quota_exempt` sind ausgenommen; das Rest-Kontingent
sehen Nutzer im Profil.

## Sperrliste / Blocklist
Stichwörter pflegen; passende Titel werden aus Suche und Startseite gefiltert und können nicht
angefragt werden (Teilstring, case-insensitive).

## Benachrichtigungen
- **Discord** (global), **Telegram**, **generischer Webhook** (Slack/Gotify/Pushover-kompatibel).
- **E-Mail bei Verfügbarkeit** (SMTP) an den anfragenden Nutzer.
- **SMTP** (Host/Port/User/Pass/Absender/TLS) mit Testmail — Grundlage für Passwort-Reset.
- Jeder Nutzer kann zusätzlich einen **persönlichen Discord-Webhook** hinterlegen.
- **Web-Push** (PWA) je Nutzer im Profil (HTTPS nötig).
- **Mail-Protokoll**: Versand-Log (Zeit, Empfänger, Betreff, Erfolg/Fehler).

## Dienste-Status
Zeigt Erreichbarkeit/Version der angebundenen Dienste (SABnzbd, Prowlarr, RomM …).

## Logs & Wartung
- **Protokoll** (letzte Log-Zeilen), **Statistik** (Anfragen, Bibliotheksgröße, Cache).
- **Cache leeren** (IGDB/Discover), **neu indexieren** (Bibliotheks-Index), **fertige Anfragen
  entfernen**.

## API-Key
Unter „Allgemein" anzeigen/kopieren/regenerieren. Ermöglicht programmatischen Zugriff
(Admin-äquivalent) — siehe [API](API).

## Wartung/Backup
Sichere das **`/config`-Verzeichnis** (DB, Einstellungen, Keys). Ein neuer Admin lässt sich nur
über die Ersteinrichtung anlegen, wenn **kein** Benutzer existiert — für Notfälle also `/config`
sichern statt sich auszusperren.
