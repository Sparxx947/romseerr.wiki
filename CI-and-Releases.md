# CI & Releases

## Zweige / branches

`main` ist der Standardzweig und trägt die Releases. **Entwickelt wird auf `dev`**; Pull
Requests gehen gegen `dev` und wandern erst mit einem Release nach `main`.

*`main` carries releases; development happens on `dev` and PRs target `dev`.*

## Merge-Gate / the merge gate

`main` ist über ein **Ruleset** geschützt: Pull-Request-Pflicht (0 Reviews), **kein
Force-Push**, **alle Status-Checks grün**.

## Workflows

| Workflow | Jobs |
|---|---|
| **CI** | Lint (Ruff), Byte-Compile, Dockerfile-Lint (hadolint), Docker-Build, **Tests** (pytest + Inline-JS-Prüfung) |
| **Security** | CodeQL, Bandit, Trivy (Deps/Secrets/Misconfig), Gitleaks, Dependency-Review |
| **release-please** | pflegt einen Release-PR (Version + Changelog), erzeugt bei Merge Release + Tag |
| **Publish image** | baut bei jedem Release nach `ghcr.io/sparxx947/romseerr` (`X.Y.Z`, `X.Y`, `latest`) |
| **Dependabot** | wöchentlich für docker, github-actions, pip |

**Pflicht-Checks:** Lint & compile, Dockerfile lint, Docker build, Tests, Bandit, Gitleaks,
Trivy. CodeQL läuft mit, blockiert aber nicht.

*Required checks: lint and compile, Dockerfile lint, Docker build, tests, Bandit, Gitleaks,
Trivy. CodeQL runs alongside but does not block.*

> **`.gitleaks.toml` muss auf beiden Zweigen liegen.** Ein PR gegen `main` scannt einen
> Baum, der auf `main` beruht — die Konfiguration von `dev` gilt dort nicht. Ein PR kann
> deshalb an seiner eigenen Gitleaks-Prüfung scheitern, obwohl auf `dev` alles grün war.
>
> *A PR against `main` scans a main-based tree, so `dev`'s allowlist does not apply.*

## Tests

`tests/test_smoke.py` prüft **Verhalten**: Health, Normalisierung und Deduplizierung, Index
und DB, Sperrliste, Setup/Login, Auth, Plattform-Zuordnung, Einwurfordner. Dazu kommen
Strukturprüfungen: dass die **OpenAPI-Spezifikation jede Route abdeckt** und mit
`docs/openapi.yaml` übereinstimmt, dass das **eingebettete JavaScript gültig parst**
(`node --check`), und dass **beide READMEs dieselben Abschnitte tragen**.

Wirkende Prüfungen laufen bewusst **nicht** gegen die Produktivinstanz. Aufrufe wie
`save_users` **ersetzen** eine Liste, statt zu ergänzen — ein Testaufbau, der dorthin
zeigt, löscht echte Konten.

*Behaviour tests plus structural ones. Live-affecting checks never run against the
production instance: calls like `save_users` replace a list rather than appending.*

## Ein Release schneiden / cutting a release

**Der Release entsteht aus `dev`, nicht über `main`.** `release-please` läuft mit
`target-branch: dev` (siehe `release-please-config.json` und den Workflow) und öffnet seinen
PR **gegen `dev`**. Wer erst nach `main` bringt und dort einen Release-PR erwartet, wartet
vergeblich.

1. Feature-PRs mit Conventional Commits nach `dev` mergen.
2. **release-please** pflegt fortlaufend einen `chore(dev): release X.Y.Z`-PR. Er wird bei
   jedem Push auf `dev` neu geschrieben — man muss ihn nicht anstoßen.
3. Der PR ist ein **Entwurf** (`draft-pull-request: true`). GitHub verweigert das
   Zusammenführen eines Entwurfs; ein Release kostet damit eine bewusste Handlung.
4. Auf „bereit" setzen, dann **schließen und wieder öffnen** (siehe unten), und erst
   danach zusammenführen → Tag + Release entstehen, und `release-image.yml` wird als Job
   **desselben** Workflows aufgerufen (`workflow_call`), nicht über `on: release`.
*EN: cutting a release. **The release comes out of `dev`, not through `main`** —
`release-please` runs with `target-branch: dev` and opens its PR **against `dev`**, so waiting
for a release PR on `main` waits forever. Merge feature PRs with Conventional Commits into
`dev`; release-please keeps a `chore(dev): release X.Y.Z` PR rewritten on every push, so it
never needs prodding. That PR is a **draft**, which GitHub refuses to merge — a release
therefore costs a deliberate act. Mark it ready, then **close and reopen it** (see below), and
only then merge: the tag and release appear, and `release-image.yml` runs as a job of the
**same** workflow through `workflow_call` rather than on the release event. **Expect to do the
close-and-reopen more than once**: every further merge into `dev` makes release-please rewrite
the branch, and the checks are gone again.*


### Der Handgriff, ohne den nichts durchgeht

GitHub löst für Ereignisse aus dem voreingestellten `GITHUB_TOKEN` **keine Workflows** aus.
Das verhindert, dass ein Workflow sich selbst endlos anstößt — und trifft ausgerechnet den
einen PR, der ein öffentliches Artefakt erzeugt:

```
$ gh pr checks 188
no checks reported on the 'release-please--branches--dev' branch
```

`dev-ci-gate` verlangt acht Prüfungen, es erscheint keine, der Merge bleibt blockiert.
**Schließen und wieder öffnen aus einem Benutzerkonto** löst die Auslöser erneut aus; danach
laufen alle acht.

**`gh pr merge --admin` ist der falsche Ausweg** — er übergeht die Prüfungen und erzeugt
einen Release, der grün aussieht und nie geprüft wurde.

Strukturell ließe sich das mit einem PAT oder einer GitHub-App für den Bot lösen, damit
seine PRs unter einer Kennung entstehen, deren Ereignisse Workflows auslösen. Das kostet ein
dauerhaftes Geheimnis — dieselbe Abwägung, die in `release-image.yml` schon einmal getroffen
wurde. Offen als Issue #435.

*GitHub fires no workflows for `GITHUB_TOKEN`-caused events, so the release PR — the one PR
producing a public artefact — gets no checks at all. Closing and reopening it from a user
account re-fires them. `--admin` would ship a release that was never checked.*

*Releases are cut from `dev`: release-please runs with `target-branch: dev` and opens its PR
against `dev`. The PR is a draft, so merging it is a deliberate act, and the image build is
called from the same workflow rather than triggered by the release event.*

**Releases werden nur auf ausdrückliche Ansage geschnitten.** Der Release-PR bleibt bis
dahin ein Entwurf und wird nicht nebenbei zusammengeführt.

*Releases are cut only on explicit instruction; the release PR stays a draft until then.*

## Zurückrollen / rolling back

- Ein früheres Image ziehen: `ghcr.io/sparxx947/romseerr:X.Y.Z`, dann `docker rm` + `run`
  (`docker restart` lädt kein neues Image).
- `/config` bleibt dabei unangetastet — die Daten überleben einen Rücksprung der Version.
- Gate lockern: Ruleset unter *Settings → Rules*. Branch-Schutz verlangt ein öffentliches
  Repo oder GitHub Pro.
