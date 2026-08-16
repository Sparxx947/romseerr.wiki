# Entwicklung / Development

Siehe auch [`.github/CONTRIBUTING.md`](https://github.com/Sparxx947/romseerr/blob/dev/.github/CONTRIBUTING.md).

> **Der Standardzweig ist `main`, entwickelt wird auf `dev`.** Pull Requests gehen gegen
> **`dev`**. Ein `Closes #…` schließt deshalb **nichts** automatisch — Issues werden von Hand
> geschlossen, wenn der Stand wirklich läuft.
>
> *Development happens on `dev`; PRs target `dev`, not the default branch. `Closes #…`
> therefore closes nothing automatically.*

## Lokal entwickeln & testen / local development

```bash
pip install -r requirements.txt
pip install pytest pyyaml
pytest -q      # laeuft gegen temporaere Verzeichnisse, nie gegen echte Daten
```

Datenpfade kommen aus `ROMSEERR_CONFIG` (Vorgabe `/config`) und `ROMSEERR_ROMS` (Vorgabe
`/roms`); für einen echten Lauf `cp .env.example .env`.

**`requirements.txt` ist exakt gepinnt**, transitive Abhängigkeiten eingeschlossen, und wird
im Image mit `--no-deps` installiert. Eine neue Abhängigkeit gehört mitsamt ihrer eigenen
Abhängigkeiten in die Datei — sonst baut das Image nicht.

*Requirements are pinned exactly including the transitive closure and installed with
`--no-deps`, so a new dependency has to be added together with its own dependencies.*

## Wo was liegt / where things live

| Teil | Wo |
|---|---|
| Backend | `app.py` |
| HTML | `templates/*.html` |
| CSS, JavaScript, Übersetzungen | `static/{css,js,i18n}/` |
| Tests | `tests/` |
| Werkzeuge rund um die Bibliothek | `contrib/library-tools/` |
| Streaming-Host | `contrib/streaming-host/` |

**Das Frontend ist kein Python-String mehr.** Es lag früher als `PAGE` in `app.py`; wer dort
sucht, findet nichts. Oberflächenänderungen gehören nach `templates/` und `static/`.

Ganz oben in `app.py` steht ein ausführliches Modul-Docstring. Abschnitte in Lesereihenfolge:
Konfiguration → Plattform-Zuordnung → Normalisierung/Index → SQLite → IGDB → Suche → Jobs →
Download/Import/Worker → Einwurfordner → Auth → Web-Push → Auslieferung → Routen → OpenAPI →
Start. Der vollständige Code-Rundgang steht in `docs/ARCHITECTURE.md`.

*The front end is no longer a Python string: HTML in `templates/`, assets in `static/`.*

## Eine neue Route hinzufügen / adding a route

1. Funktion mit `@app.route(...)` und passendem `*_required`-Decorator.
2. Öffentlich? → Pfad in die `PUBLIC`-Menge aufnehmen.
3. Im `OPENAPI`-Dict dokumentieren (sonst schlägt `test_openapi_covers_all_routes` fehl).
4. `python scripts/build_openapi.py` ausführen (aktualisiert `docs/openapi.yaml`).
5. Einen Test in `tests/` ergänzen, der das **Verhalten** prüft, nicht die Form.

## Konventionen / conventions

- **Conventional Commits auf Englisch** (`feat(scope): …`), Zweig → PR → Squash-Merge
- **Doku zweisprachig** (DE + EN) — README, `docs/`, Changelog, dieses Wiki
- **Keine Geheimnisse** committen (Gitleaks scannt jeden PR)

*Conventional Commits in English, branch → PR → squash merge, documentation in German and
English, and no secrets in commits — Gitleaks scans every PR.*

## Fallstricke / gotchas

- **`_op(summary, tag, security, params, body, responses)`** — der **dritte** Parameter ist
  `security`, nicht `responses`. Ein Dict an dritter Stelle bricht später mit
  `TypeError: unhashable type: 'dict'` an einer ganz anderen Stelle ab.
- **Das JavaScript wird geprüft, nicht nur ausgeliefert.** `test_inline_js_parses` lässt
  `node --check` darüberlaufen — ein Syntaxfehler in `static/js/index.js` legt sonst die
  ganze Oberfläche lahm, ohne dass irgendein Python-Test das merkt.
- **Statische Dateien sind inhaltsgehasht.** Eine Vorlage darf nicht auf `/static/js/x.js`
  zeigen, sondern muss den Helfer benutzen; `test_pages_reference_external_assets_only`
  wacht darüber.
- **SQLite-Verbindungen** immer über `contextlib.closing` schließen.
- **Der Bytecode-Cache prüft auf ganze Sekunden.** Wird eine Datei zweimal innerhalb
  derselben Sekunde geändert, laufen

*EN: gotchas. **`_op(summary, tag, security, params, body, responses)`** — the **third**
parameter is `security`, not `responses`; a dict in third place fails later with
`TypeError: unhashable type: 'dict'` somewhere else entirely. **The JavaScript is checked, not
just served**: `test_inline_js_parses` runs `node --check` over it, because a syntax error in
`static/js/index.js` would otherwise disable the whole interface without any Python test
noticing. **Static files are content-hashed**, so a template must not point at
`/static/js/x.js` but use the helper — `test_pages_reference_external_assets_only` watches
that. Always close **SQLite connections** through `contextlib.closing`. And **the bytecode
cache works in whole seconds**: a file changed twice within the same second can be served from
a stale cache.* die Tests gegen die ältere Fassung. Testhelfer laden
  Quellen deshalb mit `compile()` + `exec()` statt mit `SourceFileLoader`.
- **Kommafehler in Mengen-Literalen sind stumm**: `{"ws" "wux"}` ergibt `{"wswux"}`, nicht
  zwei Einträge. Eine Wächterprüfung, die nur die Länge misst, sieht das nicht.
- **Deployment:** neues Image = `docker rm` + `run`. `docker restart` lädt **kein** neues
  Image.

## Prüfungen, die nichts prüfen / checks that check nothing

Ein Test, der auch dann grün bleibt, wenn die geprüfte Eigenschaft fehlt, ist schlimmer als
kein Test — er beweist Sorgfalt, die es nicht gibt. Beim Schreiben deshalb **einmal
absichtlich kaputtmachen** und sehen, dass es rot wird.

Wiederkehrende Muster, die hier schon Fehlalarme erzeugt haben:

- **Beide Seiten einer Naht gemockt.** Wenn Test und Code dieselbe Annahme über einen
  fremden Dienst treffen, prüft der Test nur sich selbst. Der falsche Dateiname
  `decrypt.py` überlebte so bis in den Betrieb.
- **Der Gutfall war schon der Standard.** Ein Test auf gruppenschreibbare Rechte bestand,
  weil die Standard-`umask` das ohnehin liefert.
- **Ein Zweig vor dem geprüften griff früher.** Eine Zuordnung wurde nie erreicht, weil eine
  Liste davor schon ablehnte.
- **Auf einer leeren Instanz übersprungen.** Ein Test, der ohne Daten `skip` macht, meldet
  nie einen Fehler.

*A test that stays green when the property is missing is worse than none. Break it on
purpose once and watch it fail.*
