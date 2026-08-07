# Fehlerbehebung / Troubleshooting

## Die Startseite lädt keine Spiele
- **IGDB nicht konfiguriert?** Ohne `IGDB_CLIENT_ID`/`SECRET` gibt es keine Discover-Reihen und
  keine Cover. Suche funktioniert trotzdem.
- **Browser-Konsole prüfen:** ein JavaScript-Fehler stoppt die ganze Oberfläche. Ursache war
  historisch ein nicht verdoppeltes `\n` im `PAGE`-String — dagegen wacht jetzt ein Test.
- **Admin-Menü fehlt?** Meist dieselbe Ursache (JS läuft nicht) — Konsole prüfen.

## Push/PWA funktioniert nicht
Service-Worker und Web-Push aktivieren sich im Browser **nur über HTTPS** (oder `localhost`).
Romseerr hinter einen **TLS-Reverse-Proxy** hängen. Der 🔔-Knopf zeigt „Push nicht verfügbar",
wenn kein sicherer Kontext vorliegt.

## Downloads kommen nicht an
- **Usenet:** `SAB_URL`/`SAB_APIKEY` korrekt? Kategorie `roms` in SABnzbd vorhanden? Der fertige
  Ordner muss unter `/sab-complete/romsuche_<id>` erscheinen (Volume-Mapping prüfen).
- **Filehoster:** JDownloader-FolderWatch aktiv? `.crawljob` landet in `/jd-watch`, Ergebnis in
  `/jd-output`. `JD_DL_BASE` ist die Sicht **des JD-Containers**.
- **Archive.org:** wird direkt via `aria2` geladen; Fehler stehen im **Log** (Admin → Logs).

## „bereits in Bibliothek", obwohl nicht vorhanden
Der Dedup-Vergleich normalisiert Titel (Region/Version/Endung entfernt). Sehr ähnliche Titel
können kollidieren. Bibliothek prüfen und ggf. **neu indexieren** (Admin → Wartung).

## Container zeigt alten Stand nach Update
`docker restart` lädt **kein neues Image**. Nach einem Image-Update `docker rm` + `run` bzw.
`docker compose up -d --force-recreate`.

## Ich habe mich als Admin ausgesperrt
Es gibt keinen „Passwort-zurücksetzen"-Knopf ohne SMTP. Notfalls `/config` aus einem Backup
zurückspielen. Ein neuer Admin lässt sich nur anlegen, wenn **kein** Benutzer existiert.

## Actions/Checks schlagen fehl
Zuerst die **Statusseite** des Anbieters prüfen ([githubstatus.com](https://www.githubstatus.com)).
Dann das konkrete Job-Log ansehen (`gh run view --log-failed`). Häufige Fälle: gepinnte
Action-Version existiert nicht mehr (Dependabot bumpt), Bandit/Trivy-Fund, Ruff-Syntax.
