# API

Romseerr ist **selbstdokumentierend**:

- **Interaktiv:** `http://<host>:8770/api/docs` (Redoc)
- **OpenAPI 3.1 (JSON):** `/api/openapi.json`
- **Im Repo:** [`docs/openapi.yaml`](https://github.com/Sparxx947/romseerr/blob/main/docs/openapi.yaml)
  und die Anleitung [`docs/API.md`](https://github.com/Sparxx947/romseerr/blob/main/docs/API.md)

## Authentifizierung
Zwei gleichwertige Wege:

1. **Session-Cookie** — `POST /api/login` mit `{"username","password"}`.
2. **API-Key** (programmatisch, **Admin-äquivalent**) — Admin → Allgemein. Übergabe per Header
   `X-Api-Key: <key>` **oder** Query `?apikey=<key>`.

```bash
# API-Key im Header
curl -H "X-Api-Key: $KEY" http://host:8770/api/jobs

# Session (Cookie-Jar)
curl -c jar -X POST http://host:8770/api/login \
     -H 'Content-Type: application/json' -d '{"username":"admin","password":"…"}'
curl -b jar "http://host:8770/api/search?q=zelda"
```

## Konventionen
- JSON-Bodies (`Content-Type: application/json`).
- Erfolg meist `{"ok": true, …}`; Fehler `{"error": "…"}` mit passendem HTTP-Status.
- Fehlt ein **Recht** → `403`; fehlt Auth → `401`.
- `/api/forgot` antwortet **generisch** (verrät keine Kontoexistenz).

## Wichtige Endpunkte (Auszug)
| Gruppe | Beispiele |
|---|---|
| System | `GET /health`, `GET /api/auth/status` |
| Auth | `POST /api/setup\|login\|logout`, `/api/forgot`, `/api/reset` |
| Suche | `GET /api/search?q=&platforms=`, `/api/discover/rows`, `/api/detail` |
| Anfragen | `POST /api/download`, `GET /api/jobs`, `POST /api/jobs/{id}/approve\|deny` |
| Probleme | `GET/POST /api/issues`, `/api/issues/{id}/comment\|close` |
| Admin | `/api/users`, `/api/settings`, `/api/blocklist`, `/api/logs`, `/api/apikey` |

Vollständig mit Parametern, Bodies und Antworten: **`/api/docs`**.
