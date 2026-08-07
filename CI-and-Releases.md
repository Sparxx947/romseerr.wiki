# CI & Releases

## Merge-Gate
`main` ist über ein **Ruleset** geschützt: Pull-Request-Pflicht (0 Reviews), **kein Force-Push**
und **alle Status-Checks müssen grün sein**, bevor gemergt werden kann.

## Workflows
| Workflow | Jobs |
|---|---|
| **CI** | Lint (Ruff), Byte-Compile, Dockerfile-Lint (hadolint), Docker-Build, **Tests** (pytest + Inline-JS-Guard) |
| **Security** | CodeQL, Bandit, Trivy (Deps/Secrets/Misconfig), Gitleaks, Dependency-Review (auf PRs) |
| **release-please** | pflegt einen Release-PR (Version + Changelog), erstellt bei Merge Release + Tag |
| **Publish image** | baut bei jedem Release ein Image nach `ghcr.io/sparxx947/romseerr` (`X.Y.Z`, `X.Y`, `latest`) |
| **Dependabot** | wöchentliche Updates für docker, github-actions, pip |

**Pflicht-Checks** (müssen grün sein): Lint & compile, Dockerfile lint, Docker build, Tests,
Bandit, Gitleaks, Trivy. CodeQL läuft mit, ist aber **advisory** (kein Blocker).

## Tests
`tests/test_smoke.py` prüft **Verhalten** (Health, Normalisierung/Dedup, Index+DB, Sperrliste,
Setup/Login, Auth), dass die **OpenAPI-Spec jede Route abdeckt** und mit `docs/openapi.yaml`
in Sync ist, sowie dass das **eingebettete JavaScript gültig parst** (`node --check`). Letzteres
fängt genau die Fehlerklasse, die reine Syntaxprüfung übersieht.

## Release schneiden
1. Feature-PRs mit Conventional Commits mergen.
2. **release-please** öffnet/aktualisiert automatisch einen „chore(main): release X.Y.Z"-PR.
3. Diesen PR mergen → Release + Tag entstehen → **Publish image** pusht das versionierte Image.

## Ein Release zurückrollen / Gate lockern
- Ruleset im Repo unter *Settings → Rules* bearbeiten/deaktivieren.
- Die Merge-Gate-Voraussetzung (Branch-Schutz/Rulesets) verlangt ein **öffentliches Repo** oder
  GitHub Pro.
