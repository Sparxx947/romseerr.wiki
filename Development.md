# Entwicklung / Development

Siehe auch [`.github/CONTRIBUTING.md`](https://github.com/Sparxx947/romseerr/blob/main/.github/CONTRIBUTING.md).

## Lokal entwickeln & testen
```bash
pip install -r requirements.txt pytest pyyaml
pytest -q            # Tests laufen gegen temporäre Verzeichnisse, nie gegen echte Daten
```
Datenpfade kommen aus `ROMSEERR_CONFIG` (Default `/config`) und `ROMSEERR_ROMS` (Default `/roms`);
für einen echten Lauf `cp .env.example .env` und Werte setzen.

## Aufbau von `app.py`
Ganz oben steht ein ausführliches **Modul-Docstring**. Abschnitte in Lesereihenfolge:
Konfiguration → Plattform-Zuordnung → Normalisierung/Index → SQLite → IGDB → Suche → Jobs →
Download/Import/Worker → Auth → Web-Push → **Web-UI (das Frontend als String)** → Routen →
OpenAPI → Start. Der vollständige **Code-Rundgang** steht in `docs/ARCHITECTURE.md`.

## Eine neue Route hinzufügen
1. Funktion mit `@app.route(...)` + passendem `*_required`-Decorator.
2. Öffentlich? → Pfad in die `PUBLIC`-Menge aufnehmen.
3. Im `OPENAPI`-Dict dokumentieren (sonst schlägt `test_openapi_covers_all_routes` fehl).
4. `python scripts/build_openapi.py` ausführen (aktualisiert `docs/openapi.yaml`).
5. Möglichst einen Smoke-Test in `tests/` ergänzen.

## Konventionen
- **Conventional Commits auf Englisch** (`feat(scope): …`), Feature-Branch → PR → Squash-Merge.
- **Doku zweisprachig** (DE + EN), z. B. im `CHANGELOG.md`.
- **Keine Geheimnisse** committen (Gitleaks scannt jeden PR).

## Fallstricke / gotchas
- **JS-Escapes im `PAGE`-String verdoppeln** (`\\n`) — sonst zerbricht das ganze Inline-Skript
  (der Test `test_inline_js_parses` fängt das).
- **SQLite-Verbindungen** immer via `contextlib.closing` schließen (sonst FD-Leck pro Request).
- **Deployment:** neues Image = `docker rm`+`run`; `docker restart` lädt **kein** neues Image.
