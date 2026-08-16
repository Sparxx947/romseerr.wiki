# Fehlerbehebung / Troubleshooting

## Die Startseite lädt keine Spiele / the home page loads nothing

- **IGDB nicht konfiguriert?** Ohne `IGDB_CLIENT_ID`/`SECRET` gibt es keine Discover-Reihen
  und keine Cover. Die Suche funktioniert trotzdem.
- **Browser-Konsole prüfen:** ein JavaScript-Fehler stoppt die ganze Oberfläche.
- **Admin-Menü fehlt?** Meist dieselbe Ursache — Konsole prüfen.

*Without IGDB there are no discover rows and no artwork; search still works. A single
JavaScript error stops the whole interface — check the browser console, which is usually
also why the admin menu is missing.*

## Ein Spiel wird nicht gefunden / a game is not found

Die Plattform-Chips **filtern die Quellen nicht**, sie sortieren nur. Findet die Suche einen
Titel trotzdem nicht, liegt es an der Quelle, nicht an der Vorauswahl. Prüfen: Steht
Prowlarr? Gibt Archive.org bei direkter Suche etwas her? Der Dienste-Status
(Admin → Dienste) zeigt, ob eine Quelle stumm ist.

*Platform chips rank results, they do not restrict sources — a missing title is a source
problem, not a filter problem.*

## Download bricht mit „Anmeldung nötig" ab / download fails asking for a login

Archive.org-Sammlungen mit der Kennung `loggedin` geben ihre Dateien nur an angemeldete
Konten heraus; `aria2c` bricht dann mit **Code 24** ab. Abhilfe: Schlüsselpaar unter
<https://archive.org/account/s3.php> erzeugen und in Einstellungen → Verbindungen eintragen.
Ohne Schlüssel markiert Romseerr solche Treffer schon in der Liste.

*Code 24 is "HTTP authorization failed" — the collection needs an account. Store an
Archive.org key pair.*

## Downloads kommen nicht an / downloads never arrive

- **Usenet:** `SAB_URL`/`SAB_APIKEY` korrekt? Kategorie vorhanden? Der fertige Ordner muss
  unter `/sab-complete/romsuche_<id>` erscheinen — Volume-Zuordnung prüfen.
- **Filehoster:** JDownloader-FolderWatch aktiv? Die `.crawljob` landet in `/jd-watch`, das
  Ergebnis in `/jd-output`. `JD_DL_BASE` ist die Sicht **des JD-Containers**.
- **Beide Seiten desselben Ordners.** `JD_WATCH_HOST` mountet den **Host**-Pfad;
  Romseerr schreibt im Container nach `/jd-watch`. Wer den Host-Pfad per `env_file` in den
  Container reicht, lässt Romseerr in ein Verzeichnis schreiben, das JDownloader nie
  ansieht — und es sieht aus, als würde nichts passieren. Einstellungen → Warnungen zeigt
  solche Widersprüche.
- **Archive.org:** wird direkt über `aria2` geladen; der Grund steht in der Anfrage und im
  Protokoll (Admin → Logs).

*Check both halves of the hand-off. `JD_WATCH_HOST` mounts the host path while Romseerr
writes to `/jd-watch` inside the container; passing the host path in through `env_file` makes
Romseerr write somewhere JDownloader never looks, and it appears as if nothing happens.
Settings → Warnings surfaces contradictions like that. Archive.org downloads go through
aria2 and state their reason in the request and in the log.*

## Der Einwurfordner tut nichts / the drop folder does nothing

- **Eingehängt?** `/api/import/status` antwortet mit `aktiv: false` und dem erwarteten Pfad,
  wenn das Volume fehlt.
- **Noch nicht ruhig.** Eine Datei wird erst angefasst, wenn Größe und Änderungszeit über
  zwei Durchgänge (also gut fünf Minuten) gleich geblieben sind. Während eines laufenden
  Uploads passiert absichtlich nichts.
- **Keine Zuordnung möglich.** Dann steht die Datei mit Grund unter „offen" und wandert
  nach `.unsortiert` statt geraten zu werden.
- **`.teil`-Reste** stammen von einem abgebrochenen Lauf und sind gefahrlos zu löschen.

*Not mounted → `/api/import/status` answers `aktiv: false` and names the expected path. Not
settled yet → a file is only touched once size and mtime stayed equal across two passes, so
nothing happens during an upload, on purpose. No platform match → the file is listed under
"offen" with a reason and goes to `.unsortiert` rather than being guessed at. `.teil` files
are remnants of an interrupted run and are safe to delete.*

## „bereits in Bibliothek", obwohl nicht vorhanden / "already in library" but it is not

Der Dedup-Vergleich normalisiert Titel (Region, Version, Endung entfernt). Sehr ähnliche
Titel können kollidieren. Bibliothek prüfen und **neu indexieren** (Admin → Wartung).

*De-duplication normalises titles by stripping region, version and extension, so very
similar titles can collide. Check the library and re-index under Admin → Maintenance.*

## „▶ Spielen" fehlt oder ist ausgegraut / Play is missing or greyed out

- **Streaming-Host nicht erreichbar.** Romseerr merkt sich die gemeldeten Fähigkeiten
  60 Sekunden; ein neu gestarteter Host erscheint also mit bis zu einer Minute Verzug.
- **Emulator nicht installiert.** Der Host meldet die Fähigkeit dann nicht, und Romseerr
  bietet nichts an, was scheitern würde. Nachinstallieren unter
  Einstellungen → Streaming-Hosts.
- **Update oder DLC statt Spiel.** Eine `.cia` mit der Kennung `0x0004000E` (Update) oder
  `0x0004008C` (DLC) ist für sich nicht startbar und wird mit Begründung abgewiesen.
- **Format nicht startbar.** Ein Archiv muss erst entpackt sein; die Karte sagt, woran es
  liegt.

*Host unreachable → capabilities are cached for 60 s, so a freshly started host appears with
up to a minute of delay. Emulator not installed → the host does not report the capability and
Romseerr offers nothing that would fail; install it under Settings → Streaming hosts. Update
or DLC instead of a game → title IDs `0x0004000E` and `0x0004008C` do not boot on their own
and are refused with a reason. Format not bootable → an archive has to be extracted first;
the card says which case applies.*

## Der Controller kommt im Stream nicht an / the gamepad never reaches the stream

![Gamepad-Prüfseite](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/40-gamepad-pruefung.webp)

`https://<host>:<HTTPS_PORT>/gamepad-check.html` beantwortet die eine Frage, die den Fehler
halbiert: **Sieht ihn der Browser überhaupt?**

- **Ja** → Rechner und Browser sind in Ordnung, der Fehler liegt an der Stream-Seite oder
  der Übertragung.
- **Nein** → auf dem Streaming-Host kann nichts ankommen. Dort zu suchen wäre vergeudet.

**Die Reihenfolge ist nicht naheliegend:** Erst die Seite anklicken (Fokus), dann eine
**Taste am Controller drücken**. Die Gamepad-API meldet aus Datenschutzgründen nichts,
bevor das passiert ist — ein angeschlossener, unberührter Controller ist für den Browser
unsichtbar. Das Bild oben zeigt genau diesen Zustand: drei Zeilen „ja", null Pads.

*The check page answers the one question that halves the problem: does the browser see it
at all? The order is not obvious — click the page for focus, then press a button, because
the Gamepad API reports nothing until then.*

## Container zeigt alten Stand nach dem Update / the container still shows the old build

`docker restart` lädt **kein** neues Image. Nach einem Image-Update `docker rm` + `run`
bzw. `docker compose up -d --force-recreate`.

**Danach ins Protokoll des Containers sehen.** Eine grüne CI beweist nur, dass es baut —
nicht, dass es wirkt. Fehler, die erst am echten Dienst auftreten (falscher Werkzeugname,
fehlende Datei auf dem Host), stehen ausschließlich dort.

*Check the container log after deploying: green CI only proves it builds.*

## Ich habe mich als Admin ausgesperrt / locked out as admin

Ohne SMTP gibt es keinen Zurücksetzen-Knopf. Notfalls `/config` aus einer Sicherung
zurückspielen. Ein neuer Admin lässt sich nur anlegen, wenn **kein** Benutzer existiert.

*Without SMTP there is no reset button. Restore `/config` from a backup; a new admin can
only be created while no user exists at all.*

## Actions/Checks schlagen fehl / CI checks fail

Zuerst die **Statusseite** des Anbieters prüfen
([githubstatus.com](https://www.githubstatus.com)), dann das Job-Log
(`gh run view --log-failed`). Häufig: gepinnte Action-Version verschwunden,
Bandit-/Trivy-Fund, Ruff-Syntax, oder eine fehlende `.gitleaks.toml` auf dem Zielzweig
(siehe [CI & Releases](CI-and-Releases)).

*Check the provider's status page first, then the job log (`gh run view --log-failed`).
Common causes: a pinned action version that no longer exists, a Bandit or Trivy finding, Ruff
syntax, or a missing `.gitleaks.toml` on the target branch.*
