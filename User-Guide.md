# Benutzerhandbuch / User Guide

## Anmelden / signing in

Beim allerersten Aufruf legst du den **Admin** an. Danach Anmeldung mit
Benutzername/Passwort. „Passwort vergessen?" schickt bei konfiguriertem SMTP einen zeitlich
begrenzten Link.

*The first visit creates the admin. After that it is username and password; the forgot-password
link needs SMTP configured.*

## Startseite (Entdecken) / discover

Zeigt **beliebte Spiele je Konsole** und **je Genre** (via IGDB). Über „⚙ anpassen" lassen
sich Reihen ein- und ausblenden (pro Browser gespeichert). Ein Klick auf ein Poster sucht
den Titel.

## Suchen & anfragen / search and request

1. Optional oben die **Plattformen** vorwählen (Chips). Das ist ein **Filter für die
   Sortierung**, kein Filter für die Quellen: Gesucht wird immer überall, und bestätigte
   Plattformtreffer rücken nach oben. Deshalb findet die Suche auch Systeme, die nur in
   einer einzigen Quelle vorkommen (PS Vita, Wii U).
2. Titel eingeben, Enter. Treffer kommen aus **Archive.org** (🗄), **Usenet** (📡) und dem
   **Katalog**.
3. Ein Treffer, der **schon in der Bibliothek** ist, zeigt „✓ in Bibliothek" und kann nicht
   erneut angefragt werden (Deduplizierung).
4. **⬇ Download** legt eine Anfrage an — je nach Konto sofort ladend oder
   **⏳ Wartet auf Freigabe**.

*Platform chips rank results, they do not restrict the sources — every search asks every
source, so platforms that live in only one branch are findable too.*

### Eingeschränkte Treffer / restricted hits

Treffer aus Archive.org-Sammlungen, die eine Anmeldung verlangen, sind **in der Liste
markiert**, solange kein Schlüsselpaar hinterlegt ist. Ohne Schlüssel bricht der Download mit
„die Quelle verlangt eine Anmeldung" ab. Einrichtung: [Konfiguration](Configuration).

*Hits from login-only collections are flagged in the list while no key pair is stored.*

## Detailansicht / detail page

Klick auf Titel oder Cover öffnet die Karte: Beschreibung, Wertung, Jahr, Entwickler,
Genres, Screenshots, ähnliche Spiele und die verfügbaren Versionen. Dort stehen auch
**Bewertung und Kommentare** anderer Nutzer und — falls ein RetroAchievements-Schlüssel
hinterlegt ist — die **Achievements** des Titels.

**Anfragen verlinken auf ihre Karte.** Ein Klick auf einen Eintrag unter „Anfragen" öffnet
nicht mehr eine neue Suche, sondern genau die Karte des angefragten Spiels.

*Requests link straight to the game's own card rather than starting a fresh search.*

## Spielen im Browser / play in the browser

Bei unterstützten Plattformen erscheint **▶ Spielen**. Zwei Wege:

- **EmulatorJS** direkt im Browser — für die klassischen Systeme.
- **Streaming-Host** — ein separater Rechner mit echten Emulatoren, für alles Schwerere
  (Wii U, PS Vita, 3DS, Dreamcast). Der Knopf erscheint nur, wenn der Host erreichbar ist
  **und** die nötige Fähigkeit meldet.

Bei 3DS-Titeln entschlüsselt der Host das Abbild beim Start (Bruchteil einer Sekunde);
`.cia`-Dateien werden installiert. **Update- und DLC-Pakete sind keine Spiele** — sie werden
mit Begründung abgewiesen, statt einen Start anzubieten, der scheitern müsste.

Ist **▶ Spielen** ausgegraut, obwohl der Titel da ist, fehlt meist die Fähigkeit auf dem
Host (kein Emulator installiert) oder das Format ist nicht startbar — die Karte nennt den
Grund.

*Supported platforms get a Play button: EmulatorJS in the browser, or a separate streaming
host for the heavier systems. The button only appears when the host is reachable and reports
the capability. Update and DLC packages are refused with a reason instead of failing later.*

## Merkliste / wishlist

Titel, die (noch) nicht zu finden sind, kommen auf die **Merkliste**. Romseerr sucht sie
regelmäßig nach und meldet sich, wenn einer auftaucht. Eine bestehende Liste lässt sich als
**CSV importieren** — das Format zeigt `/api/wishlist/example.csv`.

## Anfragen-Status / request status

Unter **📥 Anfragen**: `Angefragt → Lädt… → Wird verarbeitet → ✅ Verfügbar` (oder
`Fehler`/`Abgelehnt`). Bei Verfügbarkeit wirst du benachrichtigt (Discord/E-Mail/Push).

Scheitert ein Download, steht in der Anfrage **warum** — nicht nur eine Fehlernummer.
Häufig: Quelle verschwunden, Anmeldung nötig, Platte voll, Zeitüberschreitung.

*A failed download states the reason in words, not just an exit code.*

## Probleme melden / reporting problems

Unter **🐞 Probleme** ein Problem zu einem ROM melden (defekt, falsche Region/Plattform,
sonstiges). Es entsteht ein Verlauf mit Kommentaren.

## Profil / profile

Anzeigename, E-Mail, **Sprache** (DE/EN/FR/ES), Avatar, **persönlicher Discord-Webhook**,
Passwort ändern, **Push aktivieren** (🔔, nur über HTTPS/localhost).

## Als App installieren (PWA)

Im Browser „Zum Startbildschirm hinzufügen" bzw. das Installationssymbol nutzen.
Voraussetzung: Zugriff über **HTTPS** oder `localhost`.
