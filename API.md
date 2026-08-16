# API

Romseerr ist **selbstdokumentierend** / Romseerr documents its own API:

- **Interaktiv:** `http://<host>:8770/api/docs` (Redoc)
- **OpenAPI 3.1 (JSON):** `/api/openapi.json`
- **Im Repo:** [`docs/openapi.yaml`](https://github.com/Sparxx947/romseerr/blob/dev/docs/openapi.yaml)
  und die Anleitung [`docs/API.md`](https://github.com/Sparxx947/romseerr/blob/dev/docs/API.md)

Die Spezifikation ist **nicht handgeschrieben**: Sie entsteht aus `app.py` und ein Test
scheitert, sobald eine Route ohne Eintrag existiert. Eine undokumentierte Route kommt also
gar nicht erst durch die CI.

*The spec is generated from `app.py`, and a test fails if any route lacks an entry — an
undocumented route cannot pass CI.*

## Authentifizierung / authentication

Zwei gleichwertige Wege:

1. **Sitzungs-Cookie** — `POST /api/login` mit `{"username","password"}`.
2. **API-Schlüssel** (**Admin-äquivalent**) — Admin → Allgemein. Übergabe per Kopfzeile
   `X-Api-Key: <key>` **oder** Query `?apikey=<key>`.

```bash
# API-Schluessel in der Kopfzeile / key in the header
curl -H "X-Api-Key: $KEY" http://host:8770/api/jobs

# Sitzung / session
curl -c jar -X POST http://host:8770/api/login \
     -H 'Content-Type: application/json' -d '{"username":"admin","password":"…"}'
curl -b jar "http://host:8770/api/search?q=zelda"
```

Geprüft wird zentral in `_guard` als `before_request` — **jede** Anfrage, bevor irgendein
Handler läuft. Öffentlich ist nur, was ausdrücklich in der `PUBLIC`-Menge steht.

*Every request passes through `_guard` as a `before_request` hook; only paths explicitly in
the `PUBLIC` set are open.*

## Konventionen / conventions

- JSON-Bodies (`Content-Type: application/json`)
- Erfolg meist `{"ok": true, …}`; Fehler `{"error": "…"}` mit passendem HTTP-Status
- Fehlt ein **Recht** → `403`; fehlt Auth → `401`
- `/api/forgot` antwortet **generisch** und verrät nicht, ob ein Konto existiert
- Geheime Einstellungswerte kommen **maskiert** zurück; Klartext nur über
  `/api/settings/connections/reveal`

*JSON bodies; success is usually `{"ok": true}` and errors `{"error": "…"}` with a matching
status. A missing permission gives 403, missing auth 401. `/api/forgot` answers generically so
it cannot be used to probe for accounts, and secret settings come back masked.*

## Endpunkte nach Gruppen / endpoints by group

![Redoc unter /api/docs](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/41-api-docs.webp)

Die Liste unten ist eine Übersicht. **Maßgeblich ist `/api/docs`** — sie wird aus
`app.OPENAPI` erzeugt und kann deshalb nicht veralten.

*The list below is an overview; `/api/docs` is the reference, generated from `app.OPENAPI`.*


| Gruppe | Beispiele |
|---|---|
| System | `GET /health`, `/metrics`, `/api/version`, `/api/auth/status`, `/api/config/warnings` |
| Auth | `POST /api/setup\|login\|logout`, `/api/forgot`, `/api/reset` |
| Suche | `GET /api/search?q=&platforms=`, `/api/discover/rows`, `/api/detail`, `/api/platforms` |
| Anfragen | `POST /api/download`, `GET /api/jobs`, `/api/jobs/{id}/approve\|deny\|retry\|reimport` |
| Bibliothek | `/api/library/platforms`, `/api/library/{slug}/titles`, `/api/coverage`, `/api/coverage/{slug}/missing` |
| Einwurfordner | `GET /api/import/status`, `POST /api/import/scan` |
| Merkliste | `GET /api/wishlist`, `POST /api/wishlist/import`, `/api/wishlist/remove`, `/api/wishlist/example.csv` |
| Spielen | `/api/play`, `/api/play/cores`, `/api/stream`, `/api/stream/status\|start\|stop` |
| Streaming-Host | `/api/stream/emulators`, `/api/stream/emulators/install\|update\|rollback`, `/api/stream/firmware` |
| Titel-Metadaten | `/api/titlemeta`, `/api/titlemeta/rating`, `/api/titlemeta/comment`, `/api/ra/status` |
| Probleme | `GET/POST /api/issues`, `/api/issues/{id}/comment\|close` |
| Admin | `/api/users`, `/api/settings`, `/api/blocklist`, `/api/logs`, `/api/maillog`, `/api/apikey`, `/api/admin/reindex`, `/api/leftovers` |
| Sicherung | `GET /api/export`, `POST /api/import` (**Einstellungen**, nicht ROMs) |

> **Zwei Dinge, die „import" heißen.** `POST /api/import` spielt eine **Einstellungs**-Sicherung
> zurück (Gegenstück zu `/api/export`). Der **Einwurfordner** für ROMs liegt unter
> `/api/import/status` und `/api/import/scan`. Die Namen sind historisch gewachsen und
> bezeichnen nichts Gemeinsames.
>
> *Two unrelated things are called "import": `POST /api/import` restores a settings backup,
> while `/api/import/status` and `/api/import/scan` drive the ROM drop folder.*

Vollständig mit Parametern, Bodies und Antworten: **`/api/docs`**.

## Beispiel: Einwurfordner prüfen / example: check the drop folder

```bash
# Was liegt bereit und was nicht — mit Grund. Das IST der Trockenlauf, er
# verschiebt nichts. Jede angemeldete Rolle darf das.
curl -H "X-Api-Key: $KEY" http://host:8770/api/import/status

# Wirklich einsortieren, ohne auf den 5-Minuten-Takt zu warten (nur Admin).
# Kein Body, keine Parameter.
curl -H "X-Api-Key: $KEY" -X POST http://host:8770/api/import/scan
```
