# Benutzerhandbuch / User Guide

## Anmelden
Beim allerersten Aufruf legst du den **Admin** an (Ersteinrichtung). Danach meldest du dich mit
Benutzername/Passwort an. Passwort vergessen? → „Passwort vergessen?" auf der Login-Seite
schickt (bei konfiguriertem SMTP) einen zeitlich begrenzten Reset-Link.

## Startseite (Entdecken)
Zeigt **beliebte Spiele je Konsole** und **je Genre** (via IGDB). Über „⚙ anpassen" lassen sich
Reihen ein-/ausblenden (pro Browser gespeichert). Ein Klick auf ein Poster sucht den Titel.

## Suchen & anfragen
1. Optional oben die **Plattformen** vorwählen (Chips), damit nicht über jedes System gesucht wird.
2. Titel eingeben, Enter. Treffer kommen aus **Archive.org** (🗄) und **Usenet** (📡).
3. Ein Treffer, der **schon in der Bibliothek** ist, zeigt „✓ in Bibliothek" und kann nicht
   erneut angefragt werden (Dedup).
4. **⬇ Download** legt eine Anfrage an. Je nach Konto:
   - **Auto-Freigabe** → lädt sofort.
   - sonst **⏳ Wartet auf Freigabe**, bis ein Admin sie freigibt.

## Detailansicht
Klick auf Titel/Cover öffnet Details: Beschreibung, **Wertung/Jahr/Entwickler/Genres**,
**Screenshots**, **ähnliche Spiele** (anklickbar) und die verfügbaren Versionen/Quellen.

## Anfragen-Status
Unter **📥 Anfragen** siehst du deine Anfragen mit Status:
`Angefragt → Lädt… → Wird verarbeitet → ✅ Verfügbar` (oder `Fehler`/`Abgelehnt`).
Bei Verfügbarkeit wirst du benachrichtigt (je nach Einstellung Discord/E-Mail/Push).

## Probleme melden
Unter **🐞 Probleme** ein Problem zu einem ROM melden (defekt, falsche Region/Plattform,
sonstiges). Es entsteht ein Verlauf mit **Kommentaren** — Melder und Bearbeiter können antworten.

## Profil
Unter **👤 Profil**: Anzeigename, E-Mail, **Sprache** (DE/EN/FR/ES), **Avatar-Bild**,
**persönlicher Discord-Webhook** (zusätzlich zum globalen), Passwort ändern und **Push
aktivieren** (🔔, nur über HTTPS/localhost).

## Als App installieren (PWA)
Romseerr ist eine **installierbare PWA** — im Browser „Zum Startbildschirm hinzufügen" bzw.
das Installations-Symbol nutzen. Voraussetzung: Zugriff über **HTTPS** (oder localhost).
