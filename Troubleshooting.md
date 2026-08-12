# Fehlerbehebung / Troubleshooting

## Die Startseite lädt keine Spiele

- **IGDB nicht konfiguriert?** Ohne `IGDB_CLIENT_ID`/`SECRET` gibt es keine Discover-Reihen
  und keine Cover. Die Suche funktioniert trotzdem.
- **Browser-Konsole prüfen:** ein JavaScript-Fehler stoppt die ganze Oberfläche.
- **Admin-Menü fehlt?** Meist dieselbe Ursache — Konsole prüfen.

## Ein Spiel wird nicht gefunden

Die Plattform-Chips **filtern die Quellen nicht**, sie sortieren nur. Findet die Suche einen
Titel trotzdem nicht, liegt es an der Quelle, nicht an der Vorauswahl. Prüfen: Steht
Prowlarr? Gibt Archive.org bei direkter Suche etwas her? Der Dienste-Status
(Admin → Dienste) zeigt, ob eine Quelle stumm ist.

*Platform chips rank results, they do not restrict sources — a missing title is a source
problem, not a filter problem.*

## Download bricht mit „Anmeldung nötig" ab

Archive.org-Sammlungen mit der Kennung `loggedin` geben ihre Dateien nur an angemeldete
Konten heraus; `aria2c` bricht dann mit **Code 24** ab. Abhilfe: Schlüsselpaar unter
<https://archive.org/account/s3.php> erzeugen und in Einstellungen → Verbindungen eintragen.
Ohne Schlüssel markiert Romseerr solche Treffer schon in der Liste.

*Code 24 is "HTTP authorization failed" — the collection needs an account. Store an
Archive.org key pair.*

## Downloads kommen nicht an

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

## Der Einwurfordner tut nichts

- **Eingehängt?** `/api/import/status` antwortet mit `aktiv: false` und dem erwarteten Pfad,
  wenn das Volume fehlt.
- **Noch nicht ruhig.** Eine Datei wird erst angefasst, wenn Größe und Änderungszeit über
  zwei Durchgänge (also gut fünf Minuten) gleich geblieben sind. Während eines laufenden
  Uploads passiert absichtlich nichts.
- **Keine Zuordnung möglich.** Dann steht die Datei mit Grund unter „offen" und wandert
  nach `.unsortiert` statt geraten zu werden.
- **`.teil`-Reste** stammen von einem abgebrochenen Lauf und sind gefahrlos zu löschen.

## „bereits in Bibliothek", obwohl nicht vorhanden

Der Dedup-Vergleich normalisiert Titel (Region, Version, Endung entfernt). Sehr ähnliche
Titel können kollidieren. Bibliothek prüfen und **neu indexieren** (Admin → Wartung).

## „▶ Spielen" fehlt oder ist ausgegraut

- **Streaming-Host nicht erreichbar.** Romseerr merkt sich die gemeldeten Fähigkeiten
  60 Sekunden; ein neu gestarteter Host erscheint also mit bis zu einer Minute Verzug.
- **Emulator nicht installiert.** Der Host meldet die Fähigkeit dann nicht, und Romseerr
  bietet nichts an, was scheitern würde. Nachinstallieren unter
  Einstellungen → Streaming-Hosts.
- **Update oder DLC statt Spiel.** Eine `.cia` mit der Kennung `0x0004000E` (Update) oder
  `0x0004008C` (DLC) ist für sich nicht startbar und wird mit Begründung abgewiesen.
- **Format nicht startbar.** Ein Archiv muss erst entpackt sein; die Karte sagt, woran es
  liegt.

## Container zeigt alten Stand nach dem Update

`docker restart` lädt **kein** neues Image. Nach einem Image-Update `docker rm` + `run`
bzw. `docker compose up -d --force-recreate`.

**Danach ins Protokoll des Containers sehen.** Eine grüne CI beweist nur, dass es baut —
nicht, dass es wirkt. Fehler, die erst am echten Dienst auftreten (falscher Werkzeugname,
fehlende Datei auf dem Host), stehen ausschließlich dort.

*Check the container log after deploying: green CI only proves it builds.*

## Ich habe mich als Admin ausgesperrt

Ohne SMTP gibt es keinen Zurücksetzen-Knopf. Notfalls `/config` aus einer Sicherung
zurückspielen. Ein neuer Admin lässt sich nur anlegen, wenn **kein** Benutzer existiert.

## Actions/Checks schlagen fehl

Zuerst die **Statusseite** des Anbieters prüfen
([githubstatus.com](https://www.githubstatus.com)), dann das Job-Log
(`gh run view --log-failed`). Häufig: gepinnte Action-Version verschwunden,
Bandit-/Trivy-Fund, Ruff-Syntax, oder eine fehlende `.gitleaks.toml` auf dem Zielzweig
(siehe [CI & Releases](CI-and-Releases)).
