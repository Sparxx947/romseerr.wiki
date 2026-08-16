# Benutzerhandbuch / User Guide

## Anmelden / signing in

Beim allerersten Aufruf legst du den **Admin** an. Danach Anmeldung mit
Benutzername/Passwort. „Passwort vergessen?" schickt bei konfiguriertem SMTP einen zeitlich
begrenzten Link.

*The first visit creates the admin. After that it is username and password; the forgot-password
link needs SMTP configured.*

## Startseite (Entdecken) / discover

![Startseite mit Reihen je Konsole](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/11-entdecken.webp)

Zeigt **beliebte Spiele je Konsole** und **je Genre** (via IGDB). Über „⚙ anpassen" lassen
sich Reihen ein- und ausblenden (pro Browser gespeichert). Ein Klick auf ein Poster sucht
den Titel.

## Suchen & anfragen / search and request

![Suchergebnisse](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/02-suche.webp)

Ein Treffer, der schon in der Bibliothek liegt, trägt das grüne Abzeichen und bietet
statt „Download" nur noch „Details" an — im Bild oben der rechte.

*A hit already in the library carries the green badge and offers Details instead of
Download — the right-hand one above.*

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

![Detailkarte eines Titels](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/03-detailkarte.webp)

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

## Anfragen-Status / request status

![Anfragenliste mit allen Zuständen](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/10-anfragen.webp)

Das Bild zeigt alle vier Zustände nebeneinander: **Fehler** mit „Erneut"-Knopf, eine
**wartende** Anfrage mit Freigeben/Ablehnen, eine **laufende** und eine **verfügbare**.
Die Filterleiste oben zählt je Gruppe mit.

*All four states side by side: failed with a retry button, one waiting for approval,
one downloading and one available. The filter row counts each group.*

Unter **📥 Anfragen**: `Angefragt → Lädt… → Wird verarbeitet → ✅ Verfügbar` (oder
`Fehler`/`Abgelehnt`). Bei Verfügbarkeit wirst du benachrichtigt (Discord/E-Mail/Push).

Scheitert ein Download, steht in der Anfrage **warum** — nicht nur eine Fehlernummer.
Häufig: Quelle verschwunden, Anmeldung nötig, Platte voll, Zeitüberschreitung.

*A failed download states the reason in words, not just an exit code.*

## Meine Listen: Merkliste und Favoriten / my lists

![Meine Listen](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/16-listen.webp)

Zwei Listen im selben Bereich, und sie beantworten verschiedene Fragen:

| | Merkliste (Wunschliste) | Favoriten |
|---|---|---|
| Wofür | was du **noch nicht hast** | was du **schnell wiederfinden** willst |
| Verschwindet von selbst | ja — sobald der Titel ankommt | **nie** |
| Romseerr sucht nach | ja, regelmäßig | nein |

Deshalb ist ein Titel, den du besitzt und liebst, ein **Favorit** und kein Wunsch: Die
Merkliste räumt sich selbst auf, und er wäre nach dem ersten Treffer weg.

Beides steht unter **Meine Listen** im Nutzermenü oben rechts. Ein Herz auf einer Karte
setzt oder entfernt den Favoriten direkt.

Romseerr sucht die Merkliste **regelmäßig von selbst nach** und meldet sich, wenn ein Titel
auftaucht. Eine bestehende Liste lässt sich über **Import** einlesen (TXT/CSV, ein Titel je
Zeile, optional `Titel;Plattform`) — eine Beispieldatei liefert
`/api/wishlist/example.csv`. Nichts wird geschrieben, bevor du die Vorschau bestätigst.

*The wishlist is re-searched automatically. An existing list can be imported as TXT/CSV;
nothing is written before you confirm the preview.*

*Two lists in one place answering different questions: the wishlist holds what you do not
have yet and clears itself when a title arrives; favourites hold what you want to find
again and never disappear. That is why something you own and like belongs in favourites —
the wishlist would drop it after the first hit.*

## Nachrichten / messages

![Nachrichten](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/17-nachrichten.webp)

Kurznachrichten zwischen den Nutzern **dieser Instanz** — gedacht für genau die Fragen, die
sonst neben Romseerr per Telefon laufen: „kannst du das anfragen?", „das Abbild ist
kaputt". Empfänger oben wählen, schreiben, **Strg+Enter** sendet.

Ungelesene Nachrichten zählt der Menüpunkt mit. Es gibt **keine** Gruppen und keine
Anhänge; wer mehr braucht, ist hier falsch bedient. Für Meldungen zu einem bestimmten
Titel ist **Probleme** der bessere Weg — dort hängt der Verlauf am Spiel und nicht an
einer Unterhaltung.

*Short messages between users of this instance, for the questions that would otherwise
happen by phone. Ctrl+Enter sends; unread messages are counted in the menu. No groups, no
attachments — and for anything about a specific title, Issues keeps the thread attached to
the game instead of to a conversation.*

## Probleme melden / reporting problems

![Problemliste](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/15-probleme.webp)

Unter **🐞 Probleme** ein Problem zu einem ROM melden (defekt, falsche Region/Plattform,
sonstiges). Es entsteht ein Verlauf mit Kommentaren.

## Profil / profile

![Profileinstellungen](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/07-profil.webp)

Anzeigename, E-Mail, **Sprache** (DE/EN/FR/ES), Avatar, **persönlicher Discord-Webhook**,
Passwort ändern, **Push aktivieren** (🔔, nur über HTTPS/localhost).

## Als App installieren (PWA)

Im Browser „Zum Startbildschirm hinzufügen" bzw. das Installationssymbol nutzen.
Voraussetzung: Zugriff über **HTTPS** oder `localhost`.
